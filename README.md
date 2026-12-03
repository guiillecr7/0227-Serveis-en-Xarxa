# 0227 Serveis en Xarxa

**Alumne:** Guillermo Solernou Sánchez
**Curs i grup:** 2SMXA
**Matèria:** 0227 – Serveis en Xarxa

## Presentació del repositori

Aquest repositori recull les tasques i evidències de la matèria **0227 Serveis en Xarxa**. Està organitzat per resultats d'aprenentatge (RA) i unitats didàctiques (UD). Dins de cada unitat hi ha una carpeta per a cada tasca, amb els documents, configuracions, codi i captures d'evidència de l'entrega.

El repositori s'actualitza després de cada entrega, de manera que serveix com a punt de control del progrés al llarg del curs.

## Estructura

```
0227-Serveis-en-Xarxa/
├── README.md
├── RA01/
│   ├── UD0_Ubuntu_Server/
│   │   └── Tasca_Ubuntu_Server/
│   ├── UD1_Repas_TCP_IP/
│   │   ├── AA1_Xarxes_TCP_IP/
│   │   └── Repas_Xarxes_TCP_IP/
│   └── UD2_Serveis_DHCP/
│       ├── AA1_Teoria_DHCP/
│       └── AA2_Servidor_DHCP/
├── RA02/
│   └── UD3_Serveis_de_Nom_DNS/
│       ├── AA1_Teoria_ServeiNoms/
│       └── AA2_Comandes_Basiques_DNS/
└── IA/
    └── (converses amb IA que afecten el repositori en general)
```

Les captures d'evidència de cada tasca es guarden en una subcarpeta `Imatges` dins de la carpeta de la tasca.

---

## RA01

### UD0 – Instal·lació d'Ubuntu Server

| Tasca | Estat | Carpeta |
|---|---|---|
| Instal·lació i configuració d'Ubuntu Server 24.04 LTS (VirtualBox, Netplan, instantània i OVA) | Lliurada | [Tasca_Ubuntu_Server](RA01/UD0_Ubuntu_Server/Tasca_Ubuntu_Server/) |

### UD1 – Repàs de xarxes TCP/IP

| Tasca | Estat | Carpeta |
|---|---|---|
| AA1 – Xarxes TCP/IP | Pendent | [AA1_Xarxes_TCP_IP](RA01/UD1_Repas_TCP_IP/AA1_Xarxes_TCP_IP/) |
| Repàs de xarxes TCP/IP | Pendent | [Repas_Xarxes_TCP_IP](RA01/UD1_Repas_TCP_IP/Repas_Xarxes_TCP_IP/) |

### UD2 – Serveis DHCP

| Tasca | Estat | Carpeta |
|---|---|---|
| AA1 – Teoria DHCP | Pendent | [AA1_Teoria_DHCP](RA01/UD2_Serveis_DHCP/AA1_Teoria_DHCP/) |
| AA2 – Servidor DHCP (configuració) | Pendent | [AA2_Servidor_DHCP](RA01/UD2_Serveis_DHCP/AA2_Servidor_DHCP/) |

## RA02

### UD3 – Serveis de noms (DNS)

| Tasca | Estat | Carpeta |
|---|---|---|
| AA1 – Teoria del servei de noms | Pendent | [AA1_Teoria_ServeiNoms](RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_ServeiNoms/) |
| AA2 – Comandes bàsiques DNS | En curs | [AA2_Comandes_Basiques_DNS](https://github.com/guiillecr7/0227-Serveis-en-Xarxa/tree/main/RA02/UD3_Serveis_de_Nom_DNS/AA2_Comandes_Basiques_DNS) |

> Estats possibles: **Pendent**, **En curs**, **Lliurada**.

---

## Ús de la intel·ligència artificial

He fet servir **Claude** per organitzar el repositori i preparar documentació, i **ChatGPT** per revisar aquest apartat i preparar exemples de la pràctica de BIND9.

### Converses del repositori

| Eina | Per a què l'he fet servir | Conversa completa |
|---|---|---|
| Claude | Definir l'estructura per RA i UD i preparar el README principal. | Pendent d'adjuntar a `IA/`. |
| ChatGPT | Revisar com declaro l'ús de la IA i comprovar els enllaços a les converses. | Pendent d'adjuntar a `IA/`. |

### Converses per activitat

| Activitat | Eina | Per a què l'he fet servir | Conversa completa |
|---|---|---|---|
| [Instal·lació d'Ubuntu Server](RA01/UD0_Ubuntu_Server/Tasca_Ubuntu_Server/) | Claude | Preparar el README de l'activitat a partir del PDF de l'entrega i extreure'n les captures. | Pendent d'adjuntar a la carpeta de l'activitat. |
| Pràctica de BIND9 | ChatGPT | Generar exemples de comandes, sortides de terminal i captures simulades per veure com documentar les comprovacions. Les evidències de l'entrega han de provenir de l'execució a les màquines virtuals. | Pendent d'adjuntar a la carpeta de l'activitat. |

Quan una comanda vingui d'una eina d'IA o d'una font externa, a la pràctica cal indicar d'on surt, què comprova i quin resultat s'ha obtingut en executar-la. Per exemple, `named-checkzone` comprova el fitxer de zona abans de recarregar BIND9. Una consulta `dig` de tipus SOA a cada servidor permet comparar els números de sèrie i comprovar si el secundari ha rebut l'actualització.
