# AA3 · Desplegament d'un servidor Linux DNS amb BIND9

**Mòdul:** MP 0227 · Serveis de xarxa · 2n SMX · RA2
**Alumne:** Guillermo Solernou
**Domini assignat:** `serveis23.test` (XX = 23)
**Xarxa del laboratori:** `192.168.2.0/24` (2n A, C = 2)

> Totes les captures d'aquesta memòria són pròpies i provenen de les màquines del laboratori (servidor `nsl` i client Zorin `guille-VirtualBox`). Al final hi ha un apartat d'**estat de la pràctica** que indica què s'ha comprovat i què ha quedat pendent o amb errors.

## Dades del laboratori

| Element | Valor |
|---|---|
| Servidor DNS | Ubuntu Server, hostname `nsl`, FQDN `nsl.serveis23.test`, IP `192.168.2.23/24` |
| Interfície del servidor | `enp0s3` (pont) |
| Passarel·la | `192.168.2.254` |
| Client | Zorin OS (`guille-VirtualBox`), IP `192.168.2.2/24`, DNS `192.168.2.23` |
| Secundari autoritzat (company) | `192.168.2.24` |
| Reenviador condicional `escolapia.cat` | `81.88.57.102` |
| Zones | `serveis23.test` (directa), `2.168.192.in-addr.arpa` (inversa), `waytoit.test` (secundària) |

---

## Bloc 1. Preparació del servidor i xarxa (Captura 1)

### 1.1 Adaptador de xarxa en mode Pont

L'adaptador 1 de la VM `SERVER` està en mode **Adaptador pont** sobre la targeta física de l'amfitrió, de manera que la VM queda al mateix segment que el client i que el servidor del company.

![Adaptador pont a VirtualBox](captures/01_virtualbox_adaptador_pont.png)

*Conclusió:* la VM està connectada al segment del laboratori en mode pont, tal com demana la pràctica.

### 1.2 Nom del servidor (`/etc/hosts`)

S'ha assignat el nom curt `nsl` i s'ha afegit la línia `127.0.1.1 nsl.serveis23.test nsl` al fitxer `/etc/hosts` perquè el FQDN resolgui localment.

![/etc/hosts amb el FQDN](captures/02_etc_hosts_fqdn.png)

*Conclusió:* el servidor té definit el nom complet `nsl.serveis23.test`. (A les captures posteriors el prompt ja mostra `vboxuser@nsl`.)

### 1.3 IP estàtica amb Netplan

S'ha editat `/etc/netplan/00-installer-config.yaml` amb IP estàtica `192.168.2.23/24`, ruta per defecte per `192.168.2.254` i, en aquesta fase inicial, DNS `8.8.8.8`.

![Netplan amb IP estàtica](captures/03_netplan_ip_estatica_inicial.png)

Comandes: `sudo netplan generate` i `sudo netplan try`. La configuració s'accepta (`Configuration accepted.`).

![netplan generate i try](captures/04_netplan_generate_try_inicial.png)

### 1.4 Comprovació de ruta i connectivitat

`ip route` mostra la ruta per defecte per `192.168.2.254` i la xarxa `192.168.2.0/24` amb origen `192.168.2.23`. El `ping 8.8.8.8` rep 4 respostes amb 0 % de pèrdua.

![ip route](captures/10_ip_route.png)

![ping a 8.8.8.8](captures/05_ping_8888.png)

*Conclusió:* el servidor té IP, ruta i sortida a Internet verificables abans d'instal·lar BIND.

---

## Bloc 2. Instal·lació de BIND9 i canvi de DNS del servidor (Captura 1)

### 2.1 Instal·lació

Comanda: `sudo apt install bind9 bind9-utils dnsutils`. Els paquets ja estaven a l'última versió (`1:9.20.24-1ubuntu0.5`).

![Instal·lació de BIND9](captures/06_instalacio_bind9.png)

### 2.2 Servei en marxa

Es valida la configuració amb `sudo named-checkconf` (sense errors), es reinicia i es consulta l'estat: `named.service` apareix com **active (running)**, amb `all zones loaded` i `running` al registre.

![named-checkconf, restart i status](captures/07_named_checkconf_restart_status.png)

Al registre apareix l'avís `managed-keys-zone: Unable to fetch DNSKEY set '.': timed out`, que correspon a la primera arrencada (3 de desembre). A l'arrencada del 10 de desembre (captura 23) les claus ja consten com a `trusted`.

### 2.3 DNS del servidor apuntant a si mateix

Un cop BIND funciona, s'edita el mateix fitxer Netplan i es canvia `nameservers` per `192.168.2.23`, mantenint la IP estàtica i la ruta.

![Netplan amb el DNS propi](captures/08_netplan_dns_propi.png)

![netplan try amb el DNS propi](captures/09_netplan_try_dns_propi.png)

*Conclusió:* el servidor utilitza el seu propi BIND com a resolutor.

---

## Bloc 3. Zones directa i inversa (Captura 2)

### 3.1 Fitxer de zona directa

Fitxer `/etc/bind/zones/db.serveis23.test` amb SOA, NS, registres A (`nsl`, `gw`, `client`) i l'àlies `server` (CNAME → `nsl.serveis23.test.`).

En una primera versió, el registre `client` encara tenia el marcador literal `Y`, cosa que és un error (vegeu el bloc 7):

![Zona directa amb el marcador Y sense substituir](captures/11_zona_directa_amb_marcador_Y.png)

Versió corregida, amb `client IN A 192.168.2.2`:

![Zona directa corregida](captures/13_zona_directa_corregida.png)

### 3.2 Fitxer de zona inversa

Fitxer `/etc/bind/zones/db.192.168.2` amb els PTR `23 → nsl`, `254 → gw` i `2 → client`.

![Fitxer de zona inversa](captures/15_zona_inversa_fitxer.png)

### 3.3 Validació amb `named-checkzone`

El primer intent sobre la zona inversa va fallar per `file not found` (vegeu bloc 7). Un cop creat el fitxer, les dues zones es validen amb `OK`:

![named-checkzone de les dues zones](captures/14_checkzone_directa_inversa_ok.png)

### 3.4 Consultes de comprovació

Des del servidor, després de reiniciar BIND:

- `dig @192.168.2.23 nsl.serveis23.test A` → `NOERROR`, `192.168.2.23`, flags `aa`.
- `dig @192.168.2.23 client.serveis23.test A` → `NOERROR`, `192.168.2.2`.

![dig nsl i client](captures/16_dig_nsl_i_client.png)

- `dig @192.168.2.23 server.serveis23.test A` → resol el CNAME cap a `nsl.serveis23.test.` i després l'A `192.168.2.23`.

![dig de l'àlies server](captures/17_dig_server_cname.png)

- `dig @192.168.2.23 -x 192.168.2.2` → PTR `client.serveis23.test.`

![dig -x del client](captures/18_dig_ptr_client.png)

*Conclusió:* la zona directa (incloent-hi l'àlies) i la inversa responen amb dades pròpies i de manera autoritativa (`aa`).

---

## Bloc 4. Zones declarades, secundària i transferències (Captura 3)

### 4.1 Declaracions a `named.conf.local`

![named.conf.local](captures/21_named_conf_local.png)

Contingut observat:

- `serveis23.test` i `2.168.192.in-addr.arpa`: `type primary`, `allow-transfer { 192.168.2.24; }` (només el secundari del company, no `any`) i `notify yes`.
- `waytoit.test`: `type secondary`, còpia a `/var/cache/bind/db.waytoit.test`, `primaries { 192.168.2.254; }`.
- `escolapia.cat`: `type forward` amb `forwarders { 81.88.57.102; 8.8.8.8; }`.

### 4.2 Validació des del client

Des del client Zorin també es valida la configuració (`named-checkconf`) i la zona directa, que carrega amb sèrie `2026121001`:

![named-checkconf i named-checkzone al client](captures/22_client_checkconf_checkzone.png)

### 4.3 Estat de la zona secundària `waytoit.test`

Després de reiniciar BIND (10/12/2026), el registre mostra que les zones pròpies carreguen (`zone 2.168.192.in-addr.arpa/IN: loaded serial 2026120401`, `zone serveis23.test/IN: loaded serial 202612031`, `all zones loaded`), però la secundària **no s'ha pogut descarregar**: `zone waytoit.test/IN: refresh: failure trying primary 192.168.2.254#53`.

![Estat de BIND i error de refresh de waytoit.test](captures/23_status_bind9_waytoit_refresh_failure.png)

La consulta des del client confirma que el servidor no té dades de la zona (`SERVFAIL`):

![dig waytoit.test SOA des del client](captures/24_client_dig_waytoit_servfail.png)

*Conclusió:* la declaració de la zona secundària és correcta quant a sintaxi, però la transferència no s'ha completat. La IP indicada com a primari (`192.168.2.254`) és la de la passarel·la; cal confirmar amb el docent la IP real del primari de `waytoit.test`, que el primari autoritzi la IP `192.168.2.23` a `allow-transfer` i que hi hagi connectivitat per TCP/53.

### 4.4 Connectivitat amb el servidor del company

Des del client es comprova la connectivitat amb el servidor del company (`192.168.2.24`) amb `ping` (0 % de pèrdua) i es consulta el SOA de la seva zona `serveis24.test`, que respon `NOERROR` amb flag `aa`.

![ping i dig al servidor del company](captures/25_ping_i_dig_servidor_company.png)

*Conclusió:* hi ha connectivitat entre els dos servidors del laboratori i el servidor del company és autoritatiu per a la seva zona. En aquesta captura **no** es demostra encara que el servidor `192.168.2.24` hagi descarregat la meva zona `serveis23.test` (vegeu estat de la pràctica).

---

## Bloc 5. Reenviador condicional per a `escolapia.cat`

La zona de reenviament està declarada a `named.conf.local` (captura 21), apuntant a `81.88.57.102`. No s'ha obtingut una captura de la consulta `dig @192.168.2.23 escolapia.cat NS` ni de `nslookup`, de manera que la comprovació queda **pendent** (vegeu estat de la pràctica).

---

## Bloc 6. Configuració del client i proves (Captura 4)

El client Zorin utilitza `192.168.2.23` com a únic servidor DNS (`resolvectl status`: Current DNS Server `192.168.2.23`, enllaç `enp0s3`). La consulta a la zona pròpia funciona:

![Client: resolvectl status i dig nsl](captures/19_client_resolvectl_dig_nsl.png)

*Conclusió:* el client consulta el servidor del laboratori i resol noms de la zona pròpia amb resposta autoritativa (`aa`).

La consulta a un domini extern (`dig @192.168.2.23 google.com A`) retorna **`SERVFAIL`**:

![Client: dig google.com amb SERVFAIL](captures/20_client_dig_google_servfail.png)

*Conclusió:* el reenviador absolut encara no resol dominis externs des del client; vegeu la diagnosi al bloc 7.

---

## Bloc 7. Validació i diagnosi d'errors

| # | Símptoma | Captura | Causa | Solució / estat |
|---|---|---|---|---|
| 1 | El fitxer de zona directa tenia `client IN A 192.168.2.Y`. | [11](captures/11_zona_directa_amb_marcador_Y.png) | El marcador `Y` de la guia no s'havia substituït per l'últim octet del client. | Corregit a `192.168.2.2` ([captura 13](captures/13_zona_directa_corregida.png)); `named-checkzone` passa a `OK`. |
| 2 | `named-checkzone 2.168.192.in-addr.arpa ...` retorna `file not found` i `not loaded due to errors`. | [12](captures/12_checkzone_inversa_file_not_found.png) | El fitxer `/etc/bind/zones/db.192.168.2` encara no existia (o la ruta no coincidia amb la directiva `file`). | Creat el fitxer amb els PTR ([captura 15](captures/15_zona_inversa_fitxer.png)); la validació dóna `OK` ([captura 14](captures/14_checkzone_directa_inversa_ok.png)). |
| 3 | `dig @192.168.2.23 google.com A` des del client retorna `SERVFAIL` (sense `aa`, `ANSWER: 0`). | [20](captures/20_client_dig_google_servfail.png) | Pendent de determinar. El servidor sí té sortida a Internet (ping a 8.8.8.8 correcte, captura 05). | **Pendent.** Cal revisar `named.conf.options` (`forwarders`, `forward only`), provar `dig @8.8.8.8 google.com A` des del servidor i consultar `journalctl -u bind9 -n 50 --no-pager`. |
| 4 | La zona `waytoit.test` no es descarrega: `refresh: failure trying primary 192.168.2.254#53`; el client rep `SERVFAIL`. | [23](captures/23_status_bind9_waytoit_refresh_failure.png), [24](captures/24_client_dig_waytoit_servfail.png) | La IP configurada com a primari és la de la passarel·la, no la d'un servidor de `waytoit.test`. | **Pendent.** Obtenir la IP real del primari, comprovar `dig @IP_PRIMARI waytoit.test SOA +norecurse` (UDP i `+tcp`) i confirmar que el primari autoritza la IP `192.168.2.23`. |

Eines de diagnosi utilitzades: `named-checkconf`, `named-checkzone`, `systemctl status bind9`, `dig` (consultes directes al servidor) i `resolvectl status`.

---

## Bloc 8. Estat de la pràctica

| Apartat | Estat | Evidència |
|---|---|---|
| Nom, FQDN, IP estàtica i ruta | ✅ Fet | Captures 01–05, 10 |
| Instal·lació i servei BIND9 | ✅ Fet | Captures 06, 07 |
| DNS del servidor apuntant a si mateix | ✅ Fet | Captures 08, 09 |
| Zona directa (SOA, NS, A, CNAME) | ✅ Fet | Captures 13, 14, 16, 17 |
| Zona inversa (PTR) | ✅ Fet (consulta PTR del client i del servidor/gateway pendent d'ampliar) | Captures 14, 15, 18 |
| Declaració de zones, `allow-transfer` només al company | ✅ Fet | Captura 21 |
| Reenviador absolut (`google.com`) | ❌ `SERVFAIL`, pendent | Captura 20 |
| Zona secundària `waytoit.test` | ❌ Declarada, però no es descarrega | Captures 23, 24 |
| Transferència de `serveis23.test` al secundari del company | ⏳ Autoritzada a la configuració; falta la prova des de `192.168.2.24` | Captures 21, 25 |
| Reenviador condicional `escolapia.cat` | ⏳ Declarat; falta la consulta de comprovació | Captura 21 |
| Client: zona pròpia | ✅ Fet | Captura 19 |
| Client: inversa, domini extern i `escolapia.cat` | ⏳ Pendent (extern amb `SERVFAIL`) | Captura 20 |

**Proves que falten per completar l'evidència** (cal fer-les als equips del laboratori i afegir-ne les captures):

```bash
# Servidor: identitat i reenviador absolut (Captura 1)
hostname -f
sudo cat /etc/bind/named.conf.options
dig @127.0.0.1 google.com A

# Zones (Captura 2)
dig @192.168.2.23 -x 192.168.2.23
dig @192.168.2.23 serveis23.test SOA +norecurse

# Transferència al company (Captura 3): executar des del client o del servidor
dig @192.168.2.24 serveis23.test SOA +norecurse
dig @192.168.2.24 serveis23.test NS +norecurse

# Secundària waytoit.test (Captura 3), amb la IP real del primari
sudo rndc refresh waytoit.test
dig @127.0.0.1 waytoit.test SOA +norecurse

# Reenviador condicional (Bloc 5) i client (Captura 4)
dig @192.168.2.23 escolapia.cat NS
dig @192.168.2.23 -x 192.168.2.23
```

---

## Fonts consultades

- Guia de la pràctica *04_DNS_Bind_Linux.md* del repositori del mòdul (`martizamoramerino/0227_ServeisEnXarxa`) i presentació UD3.AA3 «Servidor Linux DNS BIND».
- Guies del mateix repositori: serveis de noms, referència de comandes DNS i guia d'incidències DNS i BIND9.
- Pàgines del manual de `named`, `named-checkconf`, `named-checkzone`, `dig` i Netplan.

## Declaració d'ús d'IA

He utilitzat **Claude (Anthropic)** per organitzar les captures de pantalla pròpies en l'estructura que demana la pràctica i per redactar el text d'explicació i les conclusions d'aquesta memòria. Les configuracions, les proves i les captures s'han fet als equips del laboratori. L'estat de la pràctica (apartat 8) reflecteix només el que es pot comprovar amb les captures aportades.

*(Si has fet servir IA en altres parts, per exemple per resoldre errors de configuració, afegeix-ho aquí.)*
