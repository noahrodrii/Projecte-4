# AA3 - Configuració d'un Servidor DNS a Linux (BIND9)

---

## 1. Configuracions prèvies de l'entorn

Abans de desplegar el servei DNS, configurem els paràmetres bàsics de sistema i xarxa tant al servidor com a la màquina client perquè operin dins la mateixa subxarxa (`192.168.4.0/24`) amb adreces IP estàtiques.

### 1.1. Canvi de nom del servidor (Hostname)

Assignem un nom identificatiu a la màquina servidor mitjançant `hostnamectl` i comprovem que s'ha aplicat correctament (nota: en algunes captures inicials pot aparèixer el nom anterior de la màquina abans d'aquest canvi):

```bash
sudo hostnamectl set-hostname ns1.serveis24.test
hostnamectl
```

<img src="/Tasca09/img/hostname.png" width="400">

### 1.2. Configuració de la xarxa al Servidor (Netplan)

Editem l'arxiu de configuració de Netplan (`/etc/netplan/00-installer-config.yaml` o equivalent) per establir una IP estàtica (`192.168.4.24/24`), definir la porta d'enllaç per defecte (`192.168.4.254`) i fer que el servidor s'utilitzi a si mateix (`192.168.4.24`) com a servidor DNS:

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: no
      addresses: [192.168.4.24/24]
      routes:
        - to: default
          via: 192.168.4.254
      nameservers:
        addresses: [192.168.4.24]
```

Apliquem la nova configuració de xarxa amb:

```bash
sudo netplan apply
```

<img src="/Tasca09/img/netplan2.png" width="400">

### 1.3. Configuració de la xarxa al Client

A la interfície de xarxa cablejada del client configurem el perfil IPv4 en mode **Manual** amb les dades següents:

* **Adreça IP:** `192.168.4.124`
* **Màscara de xarxa:** `255.255.255.0`
* **Porta d'enllaç:** `192.168.4.254`
* **Servidor DNS:** `192.168.4.24`

<img src="/Tasca09/img/conf_xarxa_client.png" width="400">

---

## 2. Instal·lació i configuració inicial de BIND9

### 2.1. Instal·lació del paquet `bind9`

Actualitzem la llista de paquets i instal·lem el servidor DNS BIND9 a Ubuntu:

```bash
sudo apt update
sudo apt install bind9 -y
```

### 2.2. Configuració de les opcions generals (`/etc/bind/named.conf.options`)

Editem l'arxiu `/etc/bind/named.conf.options` per definir la política de seguretat i reenviament de consultes:


```bind
acl "trusted" {
    192.168.4.0/24;
};

options {
    directory "/var/cache/bind";

    recursion yes;
    allow-recursion { trusted; };
    listen-on { 192.168.4.24; };
    allow-transfer { none; };

    forwarders {
        8.8.8.8;
    };
};
```

<img src="/Tasca09/img/conf.options.png" width="300">

### 2.3. Reinici del servei i comprovació dels reenviadors
Reiniciem `bind9`, verifiquem que el servei s'està executant sense errors (`active (running)`)

```bash
sudo systemctl restart bind9.service
sudo systemctl status bind9.service
```

<img src="/Tasca09/img/restart_bind.png" width="500">

---

## 3. Declaració de les Zones Locals (`named.conf.local`)

Perquè el servidor sigui autoritatiu sobre el nostre domini `noah.local`, declarem dues zones de tipus `master` a l'arxiu `/etc/bind/named.conf.local`:

* **Zona directa (`noah.local`):** resol noms de domini a adreces IP.
* **Zona inversa (`4.168.192.in-addr.arpa`):** resol adreces IP de la xarxa `192.168.4.0/24` a noms de domini.

```bind
zone "noah.local" {
    type master;
    file "/etc/bind/zones/noah.local";
};

zone "4.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192.168.4.24";
};
```

<img src="/Tasca09/img/arxiu_zones.png" width="500">

---

## 4. Configuració de la Zona Directa

Creem el directori `/etc/bind/zones` i copiem la plantilla base `db.local` per generar l'arxiu de la nostra zona directa:

```bash
sudo mkdir -p /etc/bind/zones
sudo cp /etc/bind/db.local /etc/bind/zones/noah.local
```

### 4.1. Edició de `/etc/bind/zones/noah.local`

Configurem el registre **SOA** (Start of Authority) i el registre **NS** (Name Server) apuntant a `ns1.noah.local.`. A continuació, afegim els registres **A** (adreça IPv4) i **CNAME** (àlies) requerits per a la infraestructura (recordant acabar sempre els noms FQDN amb un punt `.`):

```bind
;
; BIND data file for noah.local
;
$TTL    604800
@       IN      SOA     ns1.noah.local. root.noah.local. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.noah.local.

; Registres de la zona directa
ns1     IN      A       192.168.4.24
server  IN      CNAME   ns1.noah.local.
gw      IN      A       192.168.4.254
```

<img src="/Tasca09/img/registers.png" width="400">

### 4.2. Comprovació de sintaxi de la zona directa

Validem que l'arxiu de zona directa no tingui errors de sintaxi amb l'eina `named-checkzone`:

```bash
sudo named-checkzone noah.local /etc/bind/zones/noah.local
```

<img src="/Tasca09/img/comprovació_zones.png" width="600">

---

## 5. Configuració de la Zona Inversa

Copiem la plantilla `db.127` per crear l'arxiu de resolució inversa `/etc/bind/db.192.168.4.24`:

```bash
sudo cp /etc/bind/db.127 /etc/bind/db.192.168.4.24
```

### 5.1. Edició de `/etc/bind/db.192.168.4.24`

Adaptem el registre **SOA**, definim el servidor de noms **NS** (`ns1.noah.local.`) i donem d'alta els registres **PTR** (Pointer) associant l'últim octet de cada adreça IP al seu nom FQDN corresponent:

```bind
;
; BIND reverse data file for 192.168.4.0/24
;
$TTL    604800
@       IN      SOA     ns1.noah.local. root.noah.local. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.noah.local.

24      IN      PTR     ns1.noah.local.
124     IN      PTR     client.noah.local.
254     IN      PTR     gw.noah.local.
```

<img src="/Tasca09/img/soa.png" width="400">

### 5.2. Validació global i reinici del servei
Comprovem la sintaxi de tota la configuració de BIND9 amb `named-checkconf`, validem la zona inversa amb `named-checkzone`:

```bash
sudo named-checkconf
sudo named-checkzone 4.168.192.in-addr.arpa /etc/bind/db.192.168.4.24
```

<img src="/Tasca09/img/checkzone.png" width="500">

---

## 6. Comprovacions finals de funcionament

Per verificar que el servidor DNS funciona correctament en tota la xarxa, realitzem proves de resolució directa, resolució inversa, resolució d'àlies i connectivitat externa tant des del servidor com des del client.

### 6.1. Proves des del Servidor (`ns1`)

Executem les consultes `dig` sobre els registres del domini `noah.local`, les cerques inverses amb `dig -x` i una prova de connectivitat exterior amb `ping`:

```bash
dig ns1.noah.local
dig -x 192.168.4.24
dig google.com
```

<img src="/Tasca09/img/server_dig_domini.png" width="400">

<img src="/Tasca09/img/dig -x.png" width="400">

<img src="/Tasca09/img/dig_google.png" width="400">

### 6.2. Proves des del Client

Des de la màquina client (`192.168.4.124`), verifiquem que el servidor DNS (`192.168.4.24`) li resol correctament tant els equips i àlies interns de `noah.local` com la connectivitat exterior:

```bash
dig ns1.noah.local
dig -x 192.168.4.24
dig google.com
```
<img src="/Tasca09/img/client_dig_domini.png" width="400">

<img src="/Tasca09/img/dig -x_client.png" width="400">

<img src="/Tasca09/img/dig_google_client.png" width="400">


---

## 7. Reenviadors condicionals (Conditional Forwarders)

A diferència dels reenviadors generals definits a `named.conf.options` (que envien qualsevol petició externa desconeguda al mateix servidor DNS), un **reenviador condicional** permet redirigir les consultes d'un domini concret cap a un servidor DNS específic.

### 7.1. Configuració a `/etc/bind/named.conf.local`

Per definir un reenviador condicional per al domini `escolapia.cat`, afegim un bloc `zone` de tipus `forward` a l'arxiu `/etc/bind/named.conf.local` indicant el servidor DNS (`forwarders`) encarregat de resoldre aquest domini:

```bind
zone "escolapia.cat" {
    type forward;
    forwarders { 8.8.8.8; };
};
```
<img src="/Tasca09/img/renviador.png" width="450">

### 7.2. Validació, recàrrega i comprovació del reenviament

Comprovem que no hi hagi errors de sintaxi amb `named-checkconf`, recarreguem la configuració del servidor DNS sense aturar el servei mitjançant `rndc reload` i verifiquem amb `dig` que el nostre servidor (`192.168.4.24`) resol correctament el domini `escolapia.cat`:

```bash
sudo named-checkconf
sudo rndc reload
dig @192.168.4.24 escolapia.cat
```

Com s'observa a la secció `ANSWER SECTION`, la consulta retorna `status: NOERROR` i resol l'adreça IP `185.66.41.252` per a `escolapia.cat`.

<img src="/Tasca09/img/dig_escolapia.png" width="500">