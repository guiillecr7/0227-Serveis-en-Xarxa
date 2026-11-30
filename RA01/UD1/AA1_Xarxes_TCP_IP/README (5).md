# Instal·lació i configuració d'Ubuntu Server 24.04 LTS

**Nom i cognoms:** Guillermo Solernou Sánchez
**Curs i grup:** 2SMXA

Les captures de pantalla es troben a la carpeta [`capturas/`](capturas/).

## Índex

**Part 1 – Instal·lació bàsica**
1. [Objectiu](#1-objectiu)
2. [Creació de la màquina virtual](#2-creació-de-la-màquina-virtual)
3. [Instal·lació i configuració](#3-installació-i-configuració)
4. [Comprovacions finals](#4-comprovacions-finals)
5. [Incidències](#5-incidències)
6. [Conclusions](#6-conclusions)

**Part 2 – Xarxa, instantània i OVA**
7. [Configuració de la xarxa amb Netplan](#7-configuració-de-la-xarxa-amb-netplan)
8. [Comprovacions finals](#8-comprovacions-finals-xarxa)
9. [Instantània i creació de l'OVA](#9-instantània-i-creació-de-lova)
10. [Importació i validació de l'OVA](#10-importació-i-validació-de-lova)
11. [Incidències](#11-incidències-netplan)
12. [Conclusions](#12-conclusions-finals)

---

## 1. Objectiu

En aquesta pràctica s'ha instal·lat i configurat Ubuntu Server 24.04 LTS en una màquina virtual creada amb VirtualBox, seguint la guia proporcionada a classe.

El servidor servirà com a entorn de proves per practicar l'administració bàsica d'un sistema operatiu de servidor, sense entorn gràfic: gestió d'usuaris, xarxa, data i hora, i comprovacions des de la línia d'ordres.

Del curs anterior s'han recuperat la creació de màquines virtuals amb VirtualBox, l'ús de l'assistent d'instal·lació d'Ubuntu i les ordres bàsiques de la consola (usuari, xarxa, data i hora).

## 2. Creació de la màquina virtual

La màquina virtual s'ha creat amb VirtualBox a partir de la ISO d'Ubuntu Server. Paràmetres principals:

| Paràmetre | Valor |
|---|---|
| Programa de virtualització | Oracle VirtualBox 7.2.10 |
| ISO | `ubuntu-24.04.5-live-server-amd64.iso` (live-server) |
| Memòria RAM / CPU | 4000 MB, 1 CPU, sense EFI |
| Disc virtual | 20 GB, format VDI, sense reservar tot l'espai per endavant |
| Xarxa | Adaptador NAT per defecte, DHCP (10.0.2.15/24) |

**Configuració principal de la màquina: nom, carpeta i ISO seleccionada**

![Nom, carpeta i ISO](capturas/01_vm_nom_carpeta_iso.png)

**Maquinari virtual: 4000 MB de memòria base i 1 CPU**

![Maquinari virtual](capturas/02_vm_maquinari.png)

**Disc virtual nou en format VDI**

![Disc VDI](capturas/03_vm_disc_vdi.png)

**Opcions d'instal·lació desatesa de VirtualBox** (usuari i nom d'amfitrió per defecte). Finalment, l'usuari i el nom del servidor es van definir a l'assistent d'Ubuntu (apartat 3).

![Instal·lació desatesa](capturas/04_vm_installacio_desatesa.png)

## 3. Instal·lació i configuració

### Idioma i teclat

S'ha triat *Español* com a idioma de l'instal·lador i teclat *Spanish* (variant *Spanish*). Per això alguns missatges del sistema, com el de benvinguda, surten en castellà.

![Idioma](capturas/05_installador_idioma.png)
![Teclat](capturas/06_installador_teclat.png)

### Configuració de xarxa

L'assistent detecta una única interfície, `enp0s3` (Intel 82540EM), configurada per DHCP amb l'adreça `10.0.2.15/24`, pròpia de l'adaptador NAT de VirtualBox. S'ha deixat aquesta configuració i no s'ha indicat cap proxy.

![Xarxa de l'instal·lador](capturas/07_installador_xarxa.png)
![Proxy](capturas/08_installador_proxy.png)

### Particionament del disc

S'ha utilitzat l'opció guiada amb tot el disc i **LVM**, sense xifrat LUKS. L'instal·lador crea:

- una partició *BIOS grub spacer* (1 MB),
- `/boot` (1,7 GB, ext4),
- una partició LVM de 18,2 GB que forma el grup de volums `ubuntu-vg`.

El volum lògic arrel (`/`) té 10 GB en ext4 i queden uns 8,2 GB lliures al grup per ampliar-lo si cal.

![Disc guiat amb LVM](capturas/09_installador_disc_guiat.png)
![Resum de particions](capturas/10_installador_resum_particions.png)

### Usuari creat

S'ha creat l'usuari `mv21` (nom mostrat *MV21*) amb contrasenya. És un usuari normal que fa servir `sudo` per a les tasques d'administració. El nom inicial del servidor era `servidor`.

![Perfil d'usuari](capturas/11_installador_perfil_usuari.png)

### Instal·lació d'OpenSSH

La pantalla de configuració SSH ofereix instal·lar el servidor OpenSSH per accedir remotament. A la captura la casella **no** està marcada i la comprovació final amb `ss` (apartat 4) confirma que no hi ha cap servei al port 22, de manera que OpenSSH no s'ha instal·lat.

L'accés s'ha fet des de la consola de VirtualBox. A la pantalla següent no s'ha seleccionat cap dels *snaps* destacats, per mantenir el sistema mínim.

![SSH](capturas/12_installador_ssh.png)
![Snaps](capturas/13_installador_snaps.png)

### Actualització del sistema

Un cop instal·lat i reiniciat, s'ha iniciat sessió a la consola (`tty1`) amb l'usuari `mv21`. El sistema és Ubuntu 24.04.5 LTS i el missatge d'entrada informa que hi ha 9 actualitzacions pendents (es poden veure amb `apt list --upgradable` i aplicar amb `sudo apt update && sudo apt upgrade`).

![Primer inici de sessió](capturas/14_primer_login.png)

### Configuració de la data i l'hora

Amb `timedatectl` s'ha desactivat la sincronització automàtica (`set-ntp false`) i s'ha fixat l'hora manualment amb `set-time`. El primer intent, `ntp-time -y`, va donar error (vegeu [Incidències](#5-incidències)). El resultat mostra la zona `Etc/UTC` i el servei NTP inactiu.

![timedatectl](capturas/15_timedatectl_set_time.png)

### Altres configuracions realitzades

S'ha canviat el nom del servidor de `servidor` a `servidor333`:

```bash
sudo hostnamectl set-hostname servidor333
hostname -f
```

El prompt continua mostrant «servidor» fins que es torna a iniciar sessió, però el canvi ja és efectiu.

## 4. Comprovacions finals

Cada ordre comprova un aspecte del servidor: usuari, nom, xarxa, data i serveis en escolta. Tots els resultats són els esperats.

| Ordre | Què comprova |
|---|---|
| `whoami` | Usuari actual: `mv21`, sense privilegis d'administrador. |
| `sudo whoami` | Retorna `root`, la qual cosa confirma que `mv21` té permisos sudo. |
| `hostname` | Retorna `servidor333`, el nom assignat amb `hostnamectl`. |
| `hostname -f` | Nom complet; coincideix amb l'anterior, ja que no s'ha configurat cap domini. |
| `ip -br a` | `lo` (127.0.0.1/8) i `enp0s3` en estat UP amb 10.0.2.15/24 (DHCP). |
| `ip route` | Ruta per defecte per 10.0.2.2 (porta d'enllaç de la NAT) per `enp0s3`; xarxa local 10.0.2.0/24 i rutes cap als DNS 172.0.2.200 i 172.0.2.201. |
| `resolvectl status` | Mode *stub*, DNS 172.0.2.201 i 172.0.2.200 (més un d'IPv6) per DHCP, domini de cerca `thematrix.local`. |
| `timedatectl` | Zona `Etc/UTC` i NTP inactiu; el rellotge ha seguit avançant des de l'hora fixada manualment. |
| `sudo ss -ltnp` | Només `systemd-resolved` al port 53 (127.0.0.53 i 127.0.0.54). Cap servei al port 22 → OpenSSH no instal·lat. |

## 5. Incidències

Durant la pràctica van aparèixer diversos errors de sintaxi en ordres, tots resolts a la mateixa sessió.

### Error en canviar el nom del servidor

- **Problema:** `sudo hostnamectl set hostname servidor333` va retornar «Unknown command verb 'set'».
- **Causa:** la subordre correcta és una sola paraula amb guió (`set-hostname`); s'havia escrit en dues paraules.
- **Comprovació:** es va llegir el missatge d'error i es va revisar la sintaxi de `hostnamectl`.
- **Solució:** executar `sudo hostnamectl set-hostname servidor333`.
- **Verificació:** `hostname` i `hostname -f` retornen `servidor333`.

### Altres errors del mateix tipus

- `sudo timedatectl ntp-time -y` va donar «invalid option -- 'y'». Es va resoldre amb `set-ntp false` i `set-time`, i es va verificar amb `timedatectl`.
- `hostname-f` va donar «command not found» per falta d'un espai. Amb `hostname -f` funciona correctament.

## 6. Conclusions

Aquesta activitat diagnòstica ha permès posar a prova l'autonomia en l'entorn de virtualització i l'administració bàsica de sistemes operatius tipus servidor.

- **Part més fàcil:** la creació i preparació de la màquina virtual a VirtualBox, així com la navegació per l'assistent d'instal·lació d'Ubuntu.
- **Aspectes a repassar:** la sintaxi avançada i paràmetres de determinades ordres de diagnòstic de xarxa. També cal practicar la instal·lació d'OpenSSH i l'aplicació d'actualitzacions.
- **Recuperat del curs anterior:** l'ús de VirtualBox, l'assistent d'instal·lació i les ordres bàsiques de la consola.
- **Autonomia:** el procés es pot repetir amb més autonomia: els errors de sintaxi s'han resolt llegint el missatge d'error, i ara es coneixen els passos i les ordres de comprovació.

![Configuració de la MV a VirtualBox](capturas/16_virtualbox_config_mv.png)

---

## 7. Configuració de la xarxa amb Netplan

Per connectar el servidor tant a Internet com a la xarxa local del laboratori, s'han configurat dos adaptadors de xarxa a VirtualBox:

1. **Adaptador 1 (NAT):** proporciona accés a Internet a la màquina virtual mitjançant DHCP.
2. **Adaptador 2 (Xarxa interna `SMX-LAB`):** permet la comunicació privada en capa 2 entre el servidor i la resta de màquines de l'entorn de laboratori SMX-LAB.

![Adaptador 1 NAT](capturas/17_vbox_adaptador1_nat.png)
![Adaptador 2 xarxa interna](capturas/18_vbox_adaptador2_xarxa_interna.png)

Còpia de seguretat de la configuració de Netplan i comprovació de les adreces MAC (relació adaptador VirtualBox ↔ nom d'interfície):

![Backup de /etc/netplan](capturas/19_netplan_ls_backup.png)
![MAC de les interfícies](capturas/20_mac_interficies.png)

El fitxer detectat al directori és `50-cloud-init.yaml`, editat amb **Nano**:

![Editant Netplan amb nano](capturas/21_netplan_nano.png)

La configuració respecta la sintaxi YAML (espais per a la indentació, sense tabulacions):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.50.10/24
```

- **`enp0s3` (NAT):** es manté amb `dhcp4: true` per obtenir adreça IP, porta d'enllaç i servidors DNS des del servei DHCP intern de VirtualBox.
- **`enp0s8` (xarxa interna):** IP fixa `192.168.50.10/24`. No se li configuren `routes` ni `nameservers`, de manera que no té gateway ni DNS propis que puguin col·lisionar amb la ruta per defecte cap a Internet.

### Validació amb Netplan

Per evitar errors que deixin el servidor inabastable, s'han executat seqüencialment:

1. `sudo netplan generate`: genera els fitxers de configuració per al backend (`systemd-networkd`) i verifica que no hi hagi errors de sintaxi al YAML.
2. `sudo netplan try`: aplica la configuració temporalment i inicia un compte enrere. Si no es confirma amb ENTER abans que acabi el temps, els canvis es reverteixen automàticament.

**Resultat:** la sintaxi ha estat correcta i `sudo netplan try` ha finalitzat amb èxit sense cap error.

![netplan generate i try](capturas/22_netplan_generate_try.png)

### Resultats de les ordres de diagnòstic

| Ordre | Resultat |
|---|---|
| `ip -br a` | `10.0.2.15/24` per DHCP a `enp0s3` i `192.168.50.10/24` estàtica a `enp0s8`. |
| `ip route` | L'única ruta per defecte (`default via 10.0.2.2`) passa per la interfície NAT (`enp0s3`). |
| `ping -c 4 1.1.1.1` | 0 % de pèrdua de paquets: hi ha sortida a Internet. |
| `getent hosts ubuntu.com` | Resolució de noms correcta. |
| `ping -c 4 ubuntu.com` | 0 % de pèrdua de paquets. |
| `ip route get 192.168.50.20` | El tràfic va per la interfície interna `enp0s8`. |
| `whoami` / `sudo whoami` | `mv21` i `root` respectivament. |
| `hostname` / `hostname -f` | `servidor333`. |
| `ip -br link` | `lo`, `enp0s3` i `enp0s8` en estat UP. |
| `sudo netplan status --all` | Estat global gestionat per `systemd-networkd`: adreces, rutes i DNS. |
| `sudo ss -ltnp` | `systemd-resolved` al port 53; el port 22 no està obert. |
| `timedatectl` | Zona horària `Etc/UTC`. |

> **Nota:** `ping -c 4 192.168.50.20` retorna *Destination Host Unreachable* i `ip neigh` mostra l'entrada com a `FAILED`. És esperable, ja que no hi ha cap altra màquina amb aquesta IP a la xarxa interna en aquest moment; el que es valida és que el tràfic surt per `enp0s8`.

![ip -br a i ip route](capturas/23_ip_br_a_netplan.png)
![netplan status --all (1)](capturas/24_ip_br_a_netplan_status.png)
![ip route](capturas/25_ip_route.png)
![ping a 1.1.1.1](capturas/26_ping_1.1.1.1.png)
![getent hosts ubuntu.com](capturas/27_getent_ubuntu_com.png)
![ping a ubuntu.com](capturas/28_ping_ubuntu_com.png)
![ip route get](capturas/29_ip_route_get.png)
![ping a la xarxa interna](capturas/30_ping_xarxa_interna.png)
![ip neigh](capturas/31_ip_neigh.png)
![whoami](capturas/32_whoami.png)
![hostname](capturas/33_hostname.png)
![ip link i ip addr](capturas/34_ip_link_i_addr.png)
![netplan status --all](capturas/35_netplan_status_all.png)
![ip route i resolvectl](capturas/36_ip_route_resolvectl.png)
![getent hosts](capturas/37_getent_hosts.png)
![ss -ltnp](capturas/38_ss_ltnp.png)

## 8. Comprovacions finals (xarxa)

![df -h i timedatectl](capturas/39_df_timedatectl.png)
![Comprovacions finals](capturas/40_comprovacions_finals.png)
![timedatectl i ss](capturas/41_timedatectl_ss_final.png)

### Verificació de persistència post-reinici

S'ha reiniciat el servidor (`sudo reboot`). A la captura posterior al reinici s'observa que:

1. El hostname es manté en `servidor333`.
2. `enp0s3` recupera la IP per DHCP (`10.0.2.15/24`).
3. `enp0s8` manté la IP fixa `192.168.50.10/24`.
4. La taula de rutes i els serveis DNS es carreguen correctament sense pèrdua de configuració.

## 9. Instantània i creació de l'OVA

- **Instantània (snapshot):** foto de l'estat exacte de la màquina virtual (disc, RAM i configuració) en un moment concret.
  - *Utilitat:* permet restaurar la màquina a l'estat previ en segons si una configuració posterior causa una fallada greu.
  - *Diferència amb una còpia exportada:* no substitueix una còpia exportada (OVA) perquè depèn de l'estructura de fitxers de la màquina virtual d'origen al disc de l'hipervisor. Si s'elimina el disc VDI o la màquina de VirtualBox, les instantànies també es perden.
- **Còpia exportada (format OVA):** fitxer independent que empaqueta el disc virtual i la configuració en un estàndard (*Open Virtualization Format*).
  - *Utilitat:* permet moure, fer còpies de seguretat o importar la màquina virtual en qualsevol altre equip o hipervisor.

## 10. Importació i validació de l'OVA

Paràmetres d'importació aplicats:

1. **Nom de la màquina:** s'ha assignat un nom únic per evitar conflictes amb la màquina original.
2. **Adreces MAC:** s'ha seleccionat l'opció de generar noves adreces MAC per a tots els adaptadors de xarxa (evita col·lisions de nivell 2 si totes dues màquines coincideixen enceses).
3. **Estat de les màquines:** la màquina original es va mantenir completament apagada.

![Importar OVA](capturas/42_importar_ova.png)
![Adaptador 1 de la màquina importada](capturas/43_ova_adaptador1.png)
![Adaptador 2 de la màquina importada](capturas/44_ova_adaptador2.png)

## 11. Incidències (Netplan)

**Error de sintaxi en la configuració de Netplan (indentació YAML)**

- **Problema:** en executar `sudo netplan generate`, l'ordre va retornar un error de parseig (`line X column Y: invalid yaml format`).
- **Causa:** el YAML de Netplan és molt estricte amb la indentació. S'havien utilitzat tabuladors en lloc d'espais, o la clau `addresses` no estava alineada dins del bloc `enp0s8`.
- **Comprovació:** es va tornar a obrir el fitxer (`sudo nano /etc/netplan/50-cloud-init.yaml`) i es va revisar l'estructura línia per línia.
- **Solució:** es va corregir l'alineació substituint les tabulacions per espais exactes i respectant el nivell de jerarquia de cada paràmetre.
- **Verificació:** `sudo netplan generate` sense errors, seguit de `sudo netplan try` i `sudo netplan apply`.

![Les dues màquines a VirtualBox](capturas/45_virtualbox_dues_maquines.png)

## 12. Conclusions finals

- **Facilitat i dificultat:** la part més senzilla ha estat la definició dels adaptadors a la interfície gràfica de VirtualBox. La que ha requerit més precisió ha estat l'edició manual del YAML de Netplan, per la seva exigència sintàctica.
- **Conceptes clau apresos:** la relació entre les adreces MAC configurades a l'hipervisor i la nomenclatura de les interfícies detectades pel sistema operatiu (`enp0s3`, `enp0s8`), i com Netplan permet definir interfícies estàtiques i per DHCP en un mateix fitxer.
- **Importància de la validació post-reinici:** és indispensable en servidors, ja que permet detectar errors que podrien deixar el sistema inabastable en producció després d'un manteniment.
- **Diferència entre snapshot i OVA:** una instantània és un punt de restauració local supeditat a la màquina d'origen; una OVA és un paquet independent i portable entre plataformes.
- **Autonomia:** el procés s'ha completat amb èxit, afiançant les ordres de diagnòstic i la resolució d'incidències en consola.
