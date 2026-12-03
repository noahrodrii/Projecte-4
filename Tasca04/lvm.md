# Guia Tècnica d'Usuari: Gestió d'Emmagatzematge amb LVM a Zorin OS

Aquesta guia detalla el procediment complet per configurar, administrar, protegir i escalar volums d'emmagatzematge mitjançant **Logical Volume Manager (LVM)** en entorns Linux basats en Ubuntu/Debian (com **Zorin OS**).

---

## Preparació de l'Entorn i Requisits

Per dur a terme aquesta implementació sobre **Zorin OS**, cal disposar d'una màquina virtual amb accés a terminal (`sudo`) i incorporar els discos virtuals necessaris des del programari de virtualització (VirtualBox o VMware).

![Discos en virtualbox](/Tasca04/img/crea_disc.png)

![Discos totals](/Tasca04/img/discos_totals.png)


1. **Instal·lació de les utilitats LVM:**
   Obre el terminal i instal·la el paquet d'administració `lvm2`:

   ```bash
   sudo apt update && sudo apt install lvm2 -y
   ```
---
   > 💡 **Resolució d'incidències de xarxa:** Si la descàrrega falla per un error de resolució DNS (`Fallo temporal al resolver...`), assegura't que l'adaptador de xarxa de la màquina virtual estigui configurat en mode **NAT**.

---

2. **Identificació dels dispositius de bloc:**
   Abans de manipular discos, verifica quins noms els ha assignat el sistema per evitar tocar el disc principal del sistema operatiu (`/dev/sda`):

   ```bash
   lsblk
   ```

   ![lsblk](/Tasca04/img/lsblk.png)

> 🚨 En la captura es veu 3 discos d'un 1GB cadascun, aixo es perque em vaig equivocar al principi i al tornar a fer l'activitat amb els dos discos de 10 GB s'hem va oblidar fer la captura.


---

## Fase 1: Configuració Inicial i Muntatge Persistent

En aquesta primera etapa es connecten **dos discos durs de 10 GB** (`/dev/sdb` i `/dev/sdc`) per construir la base de l'emmagatzematge i automatitzar-ne la disponibilitat en arrencar l'equip.

### 1.1. Inicialització dels Volums Físics i creació del Grup de Volums

1. Prepara els dos discos de 10 GB perquè formin part de l'ecosistema LVM:

   ```bash
   sudo pvcreate /dev/sdb /dev/sdc
   ```

   ![crear devs](/Tasca04/img/crea_devs.png)
   
2. Crea un grup de volums anomenat `vg_practica` agrupant tots dos discos (generant un espai total aproximat de 20 GB):

   ```bash
   sudo vgcreate vg_practica /dev/sdb /dev/sdc
   ```

   ![vgcreate](/Tasca04/img/vgcreate.png)

   <br>

   > 🔔 **Comprovació:** Executa `sudo vgs` per veure un resum de l'espai total i lliure del grup, o `sudo vgdisplay` si necessites inspeccionar els detalls tècnics interns (com la mida dels *Physical Extents*).

### 1.2. Creació, Formatació i Muntatge Automàtic del Volum Lògic

1. Crea un primer volum lògic de **6 GB** anomenat `lv_inicial` i dota'l d'un sistema de fitxers `ext4`:

   ```bash
   sudo lvcreate -L 6G -n lv_inicial vg_practica
   sudo mkfs.ext4 /dev/vg_practica/lv_inicial
   ```

   ![crear volum](/Tasca04/img/lvcreate.png)

   ![sistema ext4](/Tasca04/img/mkfs.png)

2. Crea el directori destí i consulta l'identificador únic (**UUID**) del nou volum:

   ```bash
   sudo mkdir -p /mnt/inicial
   sudo blkid /dev/vg_practica/lv_inicial
   ```

   ![crear mount](/Tasca04/img/crear_mnt.png)

3. Per evitar haver de muntar el volum manualment després de cada reinici, edita l'arxiu `/etc/fstab` (`sudo nano /etc/fstab`) i afegeix-hi la línia següent al final (substituint el valor del teu UUID sense cometes):

   ```text
   UUID=el-teu-codi-uuid-aqui  /mnt/inicial  ext4  defaults  0  2
   ```
   ![fcstab](/Tasca04/img/fcstab.png)

4. Aplica la configuració de muntatge immediatament i verifica que el volum està operatiu:

   ```bash
   sudo mount -av
   df -h /mnt/inicial
   ```

   ![mount](/Tasca04/img/mount.png)

---
## Fase 2: Alta Disponibilitat mitjançant Volum Mirall (`lvm_mirror`)

Per protegir informació crítica davant la fallada física d'un disc dur, LVM permet configurar volums en mirall (equivalent a un RAID 1 per programari). Cada bloc d'escriptura es duplica simultàniament en dos dispositius físics separats.

1. **Desplegament del volum mirall:**
   Aprofitant l'espai lliure restant a `/dev/sdb` i `/dev/sdc`, crea un volum de **3.9 GB** anomenat `lvm_mirror`. El modificador `-m 1` indica al sistema que mantingui una còpia rèplica addicional:

   > (*no son 4 GB perque lvm reserva una petita part per gestió interna*)

   ```bash
   sudo lvcreate -L 3.9G -m 1 -n lvm_mirror vg_practica
   ```

   ![lvm mirror](/Tasca04/img/crear_lvm_mirror.png)

2. **Formatació, muntatge i verificació d'escriptura:**

   ```bash
   sudo mkfs.ext4 /dev/vg_practica/lvm_mirror
   sudo mkdir -p /mnt/mirror
   sudo mount /dev/vg_practica/lvm_mirror /mnt/mirror
   echo "Informacio redundant protegida contra fallades de maquinari" | sudo tee /mnt/mirror/seguretat.txt
   ```

   ![lvm mirror](/Tasca04/img/mkfs_lvm_mirror.png)

   ![formatació etc](/Tasca04/img/formatació.png)

---

## Fase 3: Instantànies (Snapshots) i Recuperació de Dades

Les instantànies capturen l'estat exacte d'un volum en un instant concret. A diferència d'una còpia tradicional, un *snapshot* es crea en segons perquè només emmagatzema els blocs que van canviant respecte a l'original (*Copy-on-Write*).

### 3.1. Incorporació de nous discos i preparació de `lvm_dades`

1. Connecta **dos nous discos de 10 GB** (`/dev/sdd` i `/dev/sde`), inicialitza'ls i incorpora'ls al grup existent:

   ```bash
   sudo pvcreate /dev/sdd /dev/sde
   sudo vgextend vg_practica /dev/sdd /dev/sde
   ```

   ![nous discos](/Tasca04/img/pvcreate.png)

2. Crea un volum de **5 GB** anomenat `lvm_dades` ubicant-lo específicament al primer disc nou (`/dev/sdd`), formata'l i munta'l:

   ```bash
   sudo lvcreate -L 5G -n lvm_dades vg_practica /dev/sdd
   sudo mkfs.ext4 /dev/vg_practica/lvm_dades
   sudo mkdir -p /mnt/dades
   sudo mount /dev/vg_practica/lvm_dades /mnt/dades
   ```

   ![lvm_dades](/Tasca04/img/lvm_dades.png)

3. Desa contingut real dins el volum (per exemple, una imatge descarregada de la xarxa i un fitxer de control):

   ```bash
   ls ~/Descargas
   sudo cp ~/Descargas/nom_imatge.jpg /mnt/dades/
   echo "Fitxer integre abans de la prova" | sudo tee /mnt/dades/control.txt
   ls -lh /mnt/dades/
   ```

   ![contingut](/Tasca04/img/contingut.png)

### 3.2. Creació de l'Snapshot (`lv_snapshot`)

1. Utilitza el segon disc nou (`/dev/sde`) per allotjar una instantània de **2 GB** vinculada a `lvm_dades` mitjançant l'opció `-s`:

   ```bash
    sudo lvcreate -L 2G -s -n lv_snapshot /dev/vg_practica/lvm_dades /dev/sde
   ```

   ![lv_snapshot](/Tasca04/img/snapshot.png)

   > 🔔 **Dimensionament:** La mida d'un snapshot sol calcular-se entre un 15% i un 30% de la mida del volum origen. Si s'omple al 100% per excessives modificacions al volum original, la instantània queda invalidada.

### 3.3. Simulació de Desastre i Restauració

1. **Pèrdua simulada de dades:** Esborra tots els fitxers del directori de treball:

   ```bash
   sudo rm -rf /mnt/dades/*
   ls -la /mnt/dades
   ```

   ![rm fitxers](/Tasca04/img/remove.png)

2. **Restauració des de la instantània:** Per revertir els canvis i retornar el volum al seu estat original, cal desmuntar-lo prèviament i executar l'ordre de fusió (`--merge`):

   ```bash
   sudo umount /mnt/dades
   sudo lvconvert --merge /dev/vg_practica/lv_snapshot
   sudo mount /dev/vg_practica/lvm_dades /mnt/dades
   ```

   ![restauració](/Tasca04/img/restaurar.png)

   > ❗ **Important:** En completar-se la fusió, LVM elimina automàticament el volum `lv_snapshot`, ja que el seu contingut s'ha reintegrat dins de `lvm_dades`. Comprova amb `ls -lh /mnt/dades` que tant `mostra.png` com `control.txt` s'han recuperat intactes.

---

## Fase 4: Escalabilitat i Ampliació en Calent

Quan un volum es queda sense espai lliure, LVM permet fer-lo créixer aprofitant la capacitat disponible del grup de volums sense necessitat de desmuntar el directori ni aturar l'activitat dels usuaris.

1. **Verificació de l'espai disponible al grup:**
   Consulta la columna `VFree` per assegurar-te que hi ha prou gigabytes lliures:

   ```bash
   sudo vgs
   ```

   ![vgs](/Tasca04/img/vgs.png)

2. **Ampliació del volum i del sistema de fitxers:**
   Incrementa la capacitat de `lvm_dades` en **4 GB** addicionals (passant de 5 GB a 9 GB). L'ús del paràmetre `-r` (`--resizefs`) indica a LVM que executi automàticament l'eina `resize2fs` sobre el sistema de fitxers `ext4` de manera segura i en calent:

   ```bash
   sudo lvextend -r -L +4G /dev/vg_practica/lvm_dades
   ```

   ![extend](/Tasca04/img/extend.png)

3. **Validació final:**
   Confirma que el sistema operatiu reconeix la nova mida total de 9 GB aproximadament i que els fitxers preexistents continuen accessibles:

   ```bash
   df -h /mnt/dades
   ls -lh /mnt/dades
   ```

   ![final](/Tasca04/img/validacio.png)

---

## Pràctica: Espais d'Emmagatzematge (Storage Spaces) a Windows 11

---

## 1. Preparació de l'Entorn de Treball

Per dur a terme aquesta pràctica s'ha utilitzat una màquina virtual amb **Windows 11**. Abans d'iniciar el sistema operatiu (amb la màquina completament apagada), s'han afegit **3 discs durs virtuals addicionals de 10 GB** cadascun des de la configuració de l'hipervisor (VirtualBox / VMware).


![Configuració discs VM](/Tasca04/img/discs_vm.png)

Un cop iniciat Windows 11, comprovem des de l'**Administració de discs** (*Disk Management*) que el sistema detecta correctament les tres noves unitats sense assignar.

![Administració de discs inicial](/Tasca04/img/discs_managemnt.png)

---

## 2. Configuració Inicial: Creació de l'Storage Pool

El primer pas consisteix a agrupar els tres discs físics simulats en un únic bloc lògic anomenat **Grup d'emmagatzematge (Storage Pool)**.

1. Accedim a **Configuració > Sistema > Emmagatzematge > Configuració avançada d'emmagatzematge > Espais d'emmagatzematge**.
2. Seleccionem l'opció **Crea un grup nou i un espai d'emmagatzematge**.
3. Seleccionem els **3 discs de 10 GB** disponibles i creem el grup (capacitat total bruta de ~30 GB).

![Selecció de discs per al Pool](/Tasca04/img/creació_pool.png)

---

## 3. Estudi de Configuracions de Resiliència

A continuació, s'analitzen i s'implementen les diferents configuracions de tolerància a fallades que ofereix Windows 11.

### 3.1. Resiliència de Mirall Doble (Two-way Mirror)

Aquesta configuració escriu una còpia exacta de les dades en dos discs diferents simultàniament.

* **Discs utilitzats:** 2 discs de 10 GB.
* **Capacitat útil resultant:** ~10 GB (eficiència del 50%, ja que la meitat de l'espai es destina a la redundància).
* **Tolerància a fallades:** Suporta la fallada d'**1 disc** sense pèrdua de dades.

![Creació Mirall Doble](/Tasca04/img/mirall_doble.png)

#### Comprovació d'alta disponibilitat

Per verificar la tolerància a fallades, s'ha copiat un fitxer de prova a la nova unitat creada i, posteriorment, s'ha desconnectat virtualment un dels dos discs del mirall (o se n'ha simulat l'extracció).

* **Resultat:** L'espai d'emmagatzematge mostra un avís d'estat degradat (*Reduïda*), però **les dades continuen sent totalment accessibles** i el sistema segueix operant amb normalitat.

![Prova alta disponibilitat](/Tasca04/img/deshabilitar.png)
![Prova alta disponibilitat](/Tasca04/img/avis.png)

---

### 3.2. Resiliència de Paritat (Parity)

En aquesta configuració, Windows distribueix tant les dades com la informació de paritat (càlculs matemàtics per reconstruir dades perdudes) entre tots els discs del grup.

* **Discs utilitzats:** 3 discs de 10 GB.
* **Capacitat útil resultant:** ~20 GB (eficiència del 66,6% amb 3 discs).
* **Tolerància a fallades:** Suporta la fallada d'**1 disc**.

![Creació Paritat](/Tasca04/img/parity.png)

#### Comparativa d'eficiència d'espai: Paritat vs. Mirall

* **Mirall doble:** Té una penalització d'espai fixa del **50%** ($1/2$ de la capacitat total), independentment de quants discs s'hi afegeixin. Ofereix millor rendiment en escriptura, però menys aprofitament.
* **Paritat:** Només sacrifica l'equivalent a **1 disc** ($N - 1$) per emmagatzemar la informació de paritat. Amb 3 discs de 10 GB s'aprofiten 20 GB (66,6%), i com més discs s'afegeixin al grup, més augmenta la seva eficiència percentual respecte al mirall.

---

### 3.3. Resiliència de Mirall Triple (Three-way Mirror)

El mirall triple guarda **tres còpies idèntiques** de cada dada en tres discs físics diferents, oferint la màxima protecció disponible a Windows 11.

* **Requisit de discs:** Aquesta configuració exigeix un **mínim de 5 discs físics** al grup d'emmagatzematge.
* **Ampliació del Pool:** Com que inicialment només teníem 3 discs de 10 GB, ha calgut apagar la màquina virtual, crear **2 discs addicionals de 10 GB** (arribant a un total de 5 discs de 10 GB) i afegir-los al *Storage Pool* existent.

![Ampliació del Pool a 5 discs](/Tasca04/img/+disc.png)

Un cop el grup compta amb els 5 discs (50 GB bruts), creem el nou espai amb **Mirall triple**:

* **Capacitat útil resultant:** ~16,6 GB (eficiència del 33,3%, ja que cada dada s'escriu 3 vegades).
* **Tolerància a fallades:** Suporta la fallada simultània de fins a **2 discs** sense pèrdua de dades.

![Creació Mirall Triple](/Tasca04/img/mirall_triple.png)

---

## 4. Demostració de la Gestió i Manteniment

Finalment, es comprova la facilitat d'administració i monitoratge de l'estat de salut dels discs i dels espais virtuals des de la consola de gestió de Windows 11 (i opcionalment via PowerShell).

Des del panell d'**Espais d'emmagatzematge** podem visualitzar de manera centralitzada:

1. L'estat general de salut del grup (*Correcte / Healthy*).
2. L'ús real de la capacitat de cada disc físic i la distribució de les dades.
3. Les opcions ràpides de manteniment: **Optimitza l'ús de la unitat** (rebalanceig de dades), **Canvia el nom**, **Afegeix discs** o **Prepara per treure** un disc avariat sense interrompre el servei.

![Gestió i estat del Pool](/Tasca04/img/capacitat.png)
![Gestió i estat del Pool](/Tasca04/img/propietats.png)

Si hi ha un disc averiat
![Gestió i estat del Pool](/Tasca04/img/advertencia.png)

Solució
![Gestió i estat del Pool](/Tasca04/img/solucio.png)