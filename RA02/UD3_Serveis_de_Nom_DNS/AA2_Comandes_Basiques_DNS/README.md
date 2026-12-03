# AA2 – Comandes bàsiques DNS

Activitat adaptada de la **Tasca09 del Projecte 4**. L'objectiu és interpretar les consultes `dig` de tipus A, SOA i PTR, identificar quin servidor respon i comprovar la sincronització entre dos servidors BIND9.

> **Estat de les evidències.** Les imatges de la Tasca09 es conserven com a exemples. Les adreces, les respostes i la incidència descrita pertanyen al cas documentat. Pendent de repetir les proves a les màquines virtuals i adjuntar-hi les captures pròpies.

---

## 1. Dades prèvies i topologia de xarxa

Abans de modificar cap fitxer de configuració, s'ha verificat l'adreçament de xarxa i la comunicació a través de l'adaptador en pont (*Bridged Adapter*), ja que la interfície NAT s'utilitza únicament per a la sortida a Internet del client.

| Rol / Equip | Sistema Operatiu | Interfície | Adreça IP / Màscara | Funció |
| :--- | :--- | :--- | :--- | :--- |
| **Client** | Zorin OS | `enp0s3` (NAT) | `10.0.2.5/24` | Sortida a Internet |
| **Client** | Zorin OS | `enp0s8` (Pont) | `192.168.1.10/24` | Xarxa local de proves (`dig`) |
| **Servidor Primari** | Ubuntu Server 24.04 | `enp0s8` (Pont) | `192.168.1.50/24` | Mestre autoritatiu (`digicore-05.test`) |
| **Servidor Secundari** | Ubuntu Server (Company) | `enp0s8` (Pont) | `192.168.1.51/24` | Esclau de transferència de zona |

---

## 2. Fase 1: Verificació de xarxa, connectivitat i accés SSH

### 2.1. Comprovació d'interfícies i connectivitat ICMP al client
S'han revisat les interfícies actives al client mitjançant `ip a` i s'ha comprovat la connectivitat directa per IP contra el servidor Ubuntu (`192.168.1.50`).

![Verificació d'interfícies i ping al client](img/01_ip_ping_client.png)

* **Interpretació:** El client disposa de la IP `192.168.1.10/24` a la interfície `enp0s8` (adaptador pont) i obté resposta ICMP amb `0% packet loss` des del servidor `192.168.1.50`.

### 2.2. Connexió remota per SSH i verificació de `dnsutils`
S'ha accedit al servidor Ubuntu per SSH per administrar el servei i es mostren l'adreça del servidor i la versió de `dig`. Per confirmar que l'adreça és estàtica, cal revisar també la configuració de xarxa.

![Connexió SSH i verificació del servidor](img/02_ssh_servidor.png)

* **Interpretació:** L'accés SSH funciona correctament. El servidor mostra la IP `192.168.1.50/24` a `enp0s8` i té instal·lat `DiG 9.18.28`.

---

## 3. Fase 2: Configuració de BIND9 i validació sintàctica

Abans d'editar els fitxers a `/etc/bind/`, s'han realitzat còpies de seguretat (`.bak`) de `named.conf.local` i `named.conf.options`.

### 3.1. Declaració de zones directa i inversa i comprovació
S'ha editat `/etc/bind/named.conf.local` per definir la zona directa `digicore-05.test` i la zona inversa `1.168.192.in-addr.arpa` com a `master`, autoritzant la transferència (`allow-transfer`) i notificació (`also-notify`) cap a la IP del servidor secundari del company (`192.168.1.51`).

![Configuració de named.conf.local i validació](img/03_bind_config_check.png)

* **Interpretació:** 
  * `sudo named-checkconf` no retorna cap sortida, fet que confirma l'absència d'errors sintàctics als fitxers de configuració globals.
  * `sudo named-checkzone` valida tant el fitxer de zona directa (`db.digicore-05.test`) com el d'inversa (`db.192.168.1`), carregant el número de sèrie `2026111201` i retornant `OK` en ambdós casos.

---

## 4. Fase 3: Proves de resolució des del client (`dig`)

Per demostrar que és el nostre servidor BIND9 qui resol les peticions (i no la memòria cau o el resolutor per defecte `127.0.0.53`), totes les consultes s'envien explícitament mitjançant el paràmetre `@192.168.1.50`.

### 4.1. Resolució directa (Registre `A`)
Consulta de l'adreça IPv4 associada al nom `www.digicore-05.test`.

![Consulta dig registre A](img/04_dig_A_autoritatiu.png)

* **Interpretació:** 
  * **Servidor consultat:** `192.168.1.50#53` (UDP).
  * **Nom i tipus:** `www.digicore-05.test` de tipus `A`.
  * **Resposta:** Estat `NOERROR` amb la bandera `aa` (*Authoritative Answer*) activa, retornant la IP `192.168.1.50`.

### 4.2. Resolució d'inici d'autoritat (Registre `SOA`)
Consulta dels paràmetres de gestió i sincronització de la zona `digicore-05.test`.

![Consulta dig registre SOA](img/05_dig_SOA.png)

* **Interpretació:** El servidor retorna el registre `SOA` identificant `ns1.digicore-05.test.` com a servidor primari, `admin.digicore-05.test.` com a responsable, i el número de sèrie `2026111201` utilitzat per controlar les actualitzacions cap al secundari.

### 4.3. Resolució inversa (Registre `PTR`)
Consulta inversa a partir de la IP `192.168.1.50` mitjançant el modificador `-x`.

![Consulta dig inversa PTR](img/06_dig_PTR.png)

* **Interpretació:** `dig` tradueix automàticament la consulta a `50.1.168.192.in-addr.arpa` de tipus `PTR`. El servidor respon de manera autoritària (`aa`) retornant els dos noms associats a aquesta IP: `ns1.digicore-05.test.` i `www.digicore-05.test.`.

---

## 5. Fase 4: Transferència de zones i actualització de Serial

### 5.1. Ubicació i permisos de zones secundàries a Ubuntu
A Ubuntu Server, les zones configurades com a `type slave` s'han de desar al directori `/var/cache/bind/` (amb propietari `root:bind` i permisos `drwxrwxr-x`), ja que el perfil de seguretat **AppArmor** impedeix que el procés `named` escrigui fitxers temporals o de zona dins de `/etc/bind/`.

### 5.2. Comprovació de propagació i transferència AXFR (Port TCP 53)
S'ha afegit un nou registre `A` (`nouhost.digicore-05.test` -> `192.168.1.99`) al fitxer de zona primària i s'ha incrementat el número de sèrie SOA a `2026111202`. Després de reiniciar el servei, s'ha verificat la recepció al servidor secundari (`192.168.1.51`).

![Transferència de zona AXFR al servidor secundari](img/07_dig_AXFR_secundari.png)

* **Interpretació:** La consulta `AXFR` demana una còpia completa de la zona al servidor indicat i utilitza TCP. A la imatge, els dos SOA mostren números de sèrie diferents. Per verificar la propagació, cal comparar amb `dig` els registres SOA del primari i del secundari i comprovar que el secundari també retorna el registre A de `nouhost.digicore-05.test`.

---

## 6. Registre d'incidències

La documentació de la Tasca09 descriu el diagnòstic següent per a un problema a la zona secundària del company.

1. **Símptoma observat:** En consultar la zona secundària des del client (`dig @192.168.1.50 digicore-06.test SOA`), el servidor retornava `status: SERVFAIL` i el fitxer de zona no apareixia al sistema.
2. **Hipòtesi:** Error de permisos d'escriptura o bloqueig d'AppArmor en intentar emmagatzemar el fitxer de zona secundària dins `/etc/bind/`.
3. **Prova realitzada:** Inspecció dels missatges recents del dimoni mitjançant `sudo journalctl -u named -n 20`.
4. **Resultat:** El registre mostrava l'error `dumping master file: /etc/bind/tmp-XXXX: open: permission denied`.
5. **Correcció:** S'ha modificat la ruta `file` de la zona `slave` dins `/etc/bind/named.conf.local` perquè apuntés a `/var/cache/bind/db.digicore-06.test` i s'ha reiniciat el servei (`sudo systemctl restart named`).
6. **Comprovació final:** El fitxer `db.digicore-06.test` s'ha generat automàticament dins `/var/cache/bind/` amb propietari `bind:bind` i les consultes amb `dig` han començat a retornar `NOERROR`.

## 7. Fonts i ús de la intel·ligència artificial

- **Tasca09 del Projecte 4.** Origen de la topologia, la documentació i les imatges d'exemple.
- **Documentació oficial d'Ubuntu Server.** Referència sobre la validació de fitxers i el directori de zones secundàries. [Guia del servei DNS](https://documentation.ubuntu.com/server/how-to/networking/install-dns/)
- **ChatGPT.** S'ha utilitzat per preparar exemples de la pràctica de BIND9 i adaptar la documentació a aquesta carpeta. La conversa completa queda pendent d'adjuntar.
