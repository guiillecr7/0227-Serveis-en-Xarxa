# Projecte de Consultoria DNS – TechCloud Solutions
**Client:** Innovació Tecnològica del Maresme S.L.  
**Alumne:** Guillermo Solernou  
**Data:** Novembre 2026  

---

## 1. Fase Teòrica: Píndola Formativa i Recursos Educatius
* **Enllaç al vídeo de la píndola formativa:** [https://drive.google.com/file/d/1uSn7UqMCCw1j4XHcM5KY8eOfCNIGEFog/view?usp=drivesdk]
* **Descripció del recurs:** Píndola audiovisual d'entre 5 i 10 minuts amb un mapa conceptual adjunt on s'explica de manera teòrica el concepte de DNS, la gestió de dominis, l'arquitectura jeràrquica en arbre, el funcionament de les consultes recursives i iteratives, el paper dels Root Servers i servidors autoritatius, els tipus de zones i la resolució local mitjançant mDNS.

---

## 2. Configuració de l'Entorn de Treball i Xarxa (Zorin OS)

La màquina virtual s'ha configurat amb dues interfícies de xarxa per complir amb els requisits tècnics de l'auditoria:
1. **Interfície 1 (`enp0s3`):** Configurada en mode **NAT** per proporcionar sortida a Internet.
2. **Interfície 2 (`enp0s8`):** Configurada en mode **Adaptador pont (Bridged)** per a l'entorn de xarxa local.

![Configuració de Xarxa a VirtualBox](img/01_xarxa_virtualbox.png)

### Comprovació de les interfícies de xarxa (`ip a`)
![Execució de la comanda ip a](img/02_ip_a.png)
* **Anàlisi de xarxa:** S'observa la interfície `enp0s3` amb una IP dinàmica de la xarxa NAT (`10.0.2.5/24`) i la interfície `enp0s8` (MAC `08:00:27:ce:7a:2a`) activa (`UP`) en mode pont, que a la captura encara no té adreça IPv4 assignada.

---

## 3. Fase Pràctica: Auditoria de Resolució de Noms (CLI)

### Part A. Diagnosi avançada amb `dig`

#### 1. Consulta bàsica de registre A (`dig tecnocampus.cat A`)
![Consulta dig A](img/03_dig_A.png)
* **Anàlisi tècnica:**
  * **IPs de resposta:** S'obtenen diverses adreces IPv4 associades al domini (`108.157.113.59`, `108.157.113.83`, `108.157.113.8`, `108.157.113.90`), pròpies d'una CDN de distribució de continguts.
  * **TTL (Time To Live):** El temps de vida establert és de 60 segons, fet que permet una alta dinamització i canvis ràpids de rutes.
  * **Servidor DNS resolutor:** La consulta ha estat gestionada pel resolutor local del sistema (`127.0.0.53#53`).

#### 2. Consulta de servidors de noms (`dig tecnocampus.cat NS`)
![Consulta dig NS](img/04_dig_NS.png)
* **Anàlisi tècnica:**
  * Els servidors autoritatius (*Name Servers*) del domini pertanyen a Amazon Route 53:
    * `ns-130.awsdns-16.com` (IP: `205.251.192.130`)
    * `ns-535.awsdns-02.net` (IP: `205.251.194.23`)
    * `ns-1071.awsdns-05.org` (IP: `205.251.196.47`)
    * `ns-1689.awsdns-19.co.uk` (IP: `205.251.198.153`)

#### 3. Consulta detallada SOA (`dig tecnocampus.cat SOA`)
![Consulta dig SOA](img/05_dig_SOA.png)
* **Anàlisi tècnica:**
  * **Correu de l'administrador (`rname`):** `awsdns-hostmaster.amazon.com` (on el primer punt substitueix la @).
  * **Número de sèrie (`serial`):** `1`, utilitzat per al control de versions i actualitzacions de la zona entre servidors primaris i secundaris.
  * **Temporitzadors:** *refresh* 7200 s, *retry* 900 s, *expire* 1209600 s i *minimum* 86400 s.
  * **Servidor primari (`mname`):** `ns-1071.awsdns-05.org`.

#### 4. Consulta de resolució inversa (`dig -x 18.172.213.22`)
![Consulta dig PTR](img/06_dig_PTR.png)
* **Anàlisi tècnica:**
  * Mitjançant el domini especial `in-addr.arpa`, la IP s'ha resolt de manera inversa obtenint el registre `PTR`: `server-18-172-213-22.bcn50.r.cloudfront.net`. Això confirma la pertinença de la IP a la infraestructura de CloudFront (Barcelona).

---

### Part B. Comprovació de resolució amb `nslookup` (Mode interactiu)

#### 1. Consulta autoritativa directa (`server 205.251.192.130`)
![nslookup autoritatiu](img/08_nslookup_autoritatiu.png)
* **Anàlisi tècnica:**
  * En configurar explícitament el servidor DNS d'Amazon (`205.251.192.130`) dins de l'eina `nslookup` i llançar la consulta del registre `A` per a `tecnocampus.cat`, les adreces retornades (`18.172.213.22`, etc.) provenen directament de la font autoritativa. En aquest escenari, l'avís de resposta no autoritativa desapareix completament, garantint la validesa oficial de la dada.

---

### Part C. Resolucions locals i protocol mDNS

#### 1. Prova de resolució local amb mDNS (`ping guille-virtualBox.local`)
![mDNS ping local](img/09_mdns_ping.png)

**Observació:** el nom `guille-virtualBox.local` es resol a `10.0.2.5` (la IP de la interfície NAT de la pròpia màquina), amb 6 paquets enviats i 6 rebuts, 0 % de pèrdua i temps inferiors a 0,05 ms.

#### 2. Anàlisi tècnica del protocol mDNS
* **Funcionament:** El mDNS (*Multicast DNS*) permet resoldre noms d'amfitrió dins de la xarxa local d'una manera autònoma, sense necessitat d'un servidor DNS dedicat. Els equips interroguen de forma multicast a la resta de dispositius de la subxarxa.
* **Port i servei:** Opera a través del protocol **UDP al port 5353**.
* **Avantatges:** Ofereix una integració ràpida i transparent (*Zero Configuration* o *Bonjour/Avahi*) en entorns domèstics o oficines de mides reduïdes.

---

## 4. Declaració de Fonts i Eines Consultades
* Documentació tècnica de les comandes de xarxa en entorns Linux (`man dig`, `man nslookup`).
* Manuals de referència sobre registres SOA, NS, PTR i el protocol mDNS.
* **Declaració d'ús d'IA generativa:** s'han utilitzat sistemes d'intel·ligència artificial com a suport per a l'estructuració formal i la redacció de la guia tècnica.
  * Conversa amb eina d'IA generativa (Gemini): https://share.gemini.google/G0q1gPIpN5rh

