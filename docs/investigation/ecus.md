# Inventaire des calculateurs (ECUs)

Véhicule : Renault 5 E-Tech 2026, finition techno, batterie 52 kWh (autonomie confort), plateforme AmpR Small, architecture électronique SWEET400.

État au 16/12/2026, révisé après recoupement avec le tri des PIDs 29 bits et la liste d'adresses 11 bits. Ce fichier est tenu à jour au fil de l'investigation. Le journal est dans [journal.md](journal.md).

## Sources

| Sigle | Source | Ce qu'elle apporte |
|---|---|---|
| CS | Scan ECU CarScanner 2.2.64 (iOS) et son log ELM, 16/12/2026 | Liste interne de 105 adresses testées (37 en 29 bits, 68 en 11 bits), identification (`22 F18x`/`F19x`), DTC |
| P29 | Pelican PID Detector, scan 29 bits complet, 16/12/2026 | `3E 00` sur les 256 adresses `18DAxxF1`, puis `21 00-FF` et `22 0000-FFFF` sur chaque ECU qui répond |
| P11 | Pelican PID Detector, scan de test 11 bits, 16/12/2026 | `22 F180-F1A0` sur les 13 ECUs 11 bits connus |
| DDT | Table d'adressage Renault de ddt4all et pyren (`dnat`/`snat`) | Correspondance adresse fonctionnelle Renault, identifiants CAN, sigle Renault |

Les numéros de série des calculateurs et le VIN sont volontairement absents de ce fichier : ils identifient la voiture.

## Indice de confiance sur la fonction

| Indice | Signification |
|---|---|
| 5 | Le calculateur se nomme lui-même (nom OBD ou `F197`/`F011`/`F80A`) et tout concorde |
| 4 | Fournisseur, logiciel et table DDT concordent, sans nom explicite |
| 3 | Deux indices concordants, mais une autre lecture reste possible |
| 2 | Hypothèse appuyée sur un seul indice |
| 1 | Inconnu |

## Ce que les scans établissent

- Le bus 29 bits porte exactement 8 calculateurs de diagnostic. P29 a testé les 256 adresses cibles avec la source `F1` : seules `2D`, `98`, `D4`, `DA`, `DB`, `DC`, `DD`, `DF` répondent. CS trouve les mêmes 8.
- L'adresse cible 29 bits est l'adresse fonctionnelle Renault (la table DDT donne par exemple `D2` pour `18DAD2F1`).
- Trois calculateurs répondent à l'OBD-II légal (requête fonctionnelle `18DB33F1`) : `DA`, `DB`, `DD`.
- Le bus 11 bits porte au moins 13 calculateurs. CS en a testé 68 paires, 13 répondent. Les adresses restant à tester sont dans `adresses-11-bits.md` (autre fil de travail).
- Aucun calculateur n'accepte le service `21` : `7F 21 11` partout en 11 bits, 256 refus sur chaque ECU 29 bits. Tout passe par l'UDS `22`.
- Les 13 calculateurs 11 bits refusent la session KWP `10 C0` (`7F 10 12`) et le service `17` (`7F 17 11`). Ces deux requêtes n'ont pas été envoyées aux calculateurs 29 bits.
- Les scans ont été faits voiture branchée en AC, charge terminée à la limite de 60 %, à l'arrêt.
- La colonne « DIDs lisibles » compte les DIDs qui renvoient une réponse positive, y compris celles que l'adaptateur a tronquées (réponses longues à relire). Le fichier `results.ecumap` de Pelican en omet 90 : il annonce 2671 DIDs, le journal brut en montre 2761.
- `F1A0` est la version de diagnostic Renault (VDIAG), que CarScanner affiche « Diag. ver. » ou « ECU Idents ».
- `F011` donne un nom réseau de la forme `R` + fournisseur + fonction + génération (`RBOSCHEVC3`, `RVITESPEB2`). Il n'a été lu qu'en 29 bits. C'est le meilleur indice de fonction et il manque encore pour les 13 ECUs 11 bits.

## Vue d'ensemble

### Bus 29 bits (requête `18DAxxF1`, réponse `18DAF1xx`)

| Adr. | Nom CarScanner | Fonction retenue | Fournisseur | Nom réseau `F011` | DIDs lisibles | Confiance |
|---|---|---|---|---|---|---|
| `2D` | Unité de commande ABS | Freinage intégré ABS/ESC et assistance (Continental MK C2) | Continental (`CAS`) | `RCONTIEBA2` | 204 | 5 |
| `98` | HVAC 2 | Second calculateur thermique (HVAC2) : pompe à chaleur ou gestion thermique batterie | `A427` (Denso probable) | `RDENSHVAC2` | 82 | 3 |
| `D4` | S-GW4 | Passerelle sécurisée (Secure Gateway) | Bosch (`B408`) | `RBOSCSGW02` | 118 | 5 |
| `DA` | EVC-HCM-VCM | Superviseur véhicule électrique (HEVC), calculateur groupe motopropulseur | Bosch | `RBOSCHEVC3` | 1040 | 5 |
| `DB` | LBC (HEV) | BMS batterie de traction, calculateur d'énergie | `e2cad` | `RE2CADBMS3` | 428 | 5 |
| `DC` | LBC2 | BMS secondaire (LBC2) : mesure d'isolement, même boîtier que `DB` | `E2CAD` | `RE2CADBMS3` | 93 | 4 |
| `DD` | Superviseur-DCDC | Chargeur embarqué et convertisseur DC/DC | `EVTECH` | `RZJEVDCDC2` | 133 | 4 |
| `DF` | INV-ME | Onduleur du moteur de traction (PEB) | Vitesco | `RVITESPEB2` | 663 | 5 |

### Bus 11 bits

| Requête | Réponse | Adr. Renault | Nom CarScanner | Fonction retenue | Sigle DDT | Fournisseur | Confiance |
|---|---|---|---|---|---|---|---|
| `70C` | `700` | `25` | Chassis | Module de dynamique châssis | IDM-CDM | `A701` | 2 |
| `723` | `735` | `2B` | Intelligent brake assist | Radar avant (régulateur adaptatif, freinage d'urgence) | FRRAD | Bosch | 3 |
| `73F` | `761` | `81` | Vehicle stability control | Bruiteur piétons (AVAS) | VSP | `U2F` | 2 |
| `742` | `762` | `04` | Active steering (DAST3) | Direction assistée électrique | EPS | NSK | 5 |
| `743` | `763` | `51` | Dashboard/Instrument cluster | Combiné d'instruments | TDB | Visteon | 5 |
| `744` | `764` | `29` | Heater & air conditioning | Climatisation (calculateur et façade) | HVAC | BHTC | 5 |
| `745` | `765` | `26` | BCM | Calculateur habitacle | UCH/BCM | Continental | 5 |
| `74D` | `76D` | `27` | IPDM | Boîtier de distribution et commutation de puissance 12 V | USM/UPC | `D807` | 3 |
| `74E` | `76E` | `0E` | Sonar | Aide au stationnement à ultrasons | UPA | Valeo | 5 |
| `752` | `772` | `2C` | SRS/Airbags | Airbags et prétensionneurs | Airbag-SRS | `255414` | 5 |
| `799` | `7B9` | `C0` | Hands free | Accès et démarrage mains libres | HFM | Continental | 4 |
| `7CA` | `7DA` | `77` | Inter-vehicle communication module | Boîtier télématique (IVC, eCall, services connectés) | TCU/DCM | Valeo | 4 |
| `7DC` | `7DD` | `62` | Side magic bumper | Caméra frontale d'aides à la conduite | FCAM | ZF | 3 |

Le nom CarScanner vient de sa liste interne par adresse, souvent héritée de Nissan. Il est faux ou trompeur pour `73F`, `7DC`, `723`, `742` et `7CA`.

## Fiches détaillées, bus 29 bits

Sauf mention contraire, les valeurs viennent de P29 et sont recoupées par CS.

### `2D` Freinage (Continental MK C2)

| Champ | DID | Valeur |
|---|---|---|
| Nom réseau | `F011` | `RCONTIEBA2` |
| Fournisseur | `F18A` | `CAS` (Continental Automotive Systems) |
| Référence pièce | `F187` | `476609701R` |
| Référence logiciel | `F188` | `476609701R` |
| Référence matériel | `F191` | `285J95274R` |
| Version logiciel | `F194` | `MKC2E` |
| Version | `F195` | `NC2CG002261 - MLC7015` |
| Calibration | `F012` / `F1A2` | `478551391V` / `478578180R` |
| VDIAG | `F1A0` | `07` |

« MKC2 » est le système de freinage découplé de Continental (ABS, ESC et amplificateur électrique dans un seul bloc). « EBA » correspond à l'entrée « E-ACT-EBA » de la liste CarScanner. DIDs concentrés en `4Axx` à `4Dxx`. Intérêt pour le projet : vitesses de roue, pression de freinage, répartition freinage régénératif et friction.

### `98` HVAC 2

| Champ | DID | Valeur |
|---|---|---|
| Nom réseau | `F011` | `RDENSHVAC2` |
| Fournisseur | `F18A` | `A427` |
| Référence pièce | `F187` | `285259091R` |
| Référence matériel | `F191` | `285J94992R` |
| Version logiciel | `F194` | `275315893R` |
| Version | `F195` | `81` |
| Calibration | `F012` | `285259091R` |
| VDIAG | `F1A0` | `04` |

« DENS » désigne probablement Denso. La voiture a déjà un calculateur de climatisation en 11 bits (`744`, BHTC). Celui-ci est donc un second calculateur thermique. Hypothèse : pilotage de la pompe à chaleur et du circuit de refroidissement batterie. Le tri des PIDs le désigne simplement « Climatisation (Denso) » : son rôle exact reste ouvert. À confirmer par les DIDs `30xx` (37 lisibles) et par un essai chauffage ou préconditionnement. Les blocs `FE00` à `FE0A` contiennent des tables de configuration. DTC mémorisé `U1D22`.

### `D4` Passerelle sécurisée

| Champ | DID | Valeur |
|---|---|---|
| Nom réseau | `F011` | `RBOSCSGW02` |
| Fournisseur | `F18A` | `B408` (Bosch d'après le nom réseau) |
| Référence pièce | `F187` | `284Z10857R` |
| Référence logiciel | `F188` | `284Z10857R` |
| Référence matériel | `F191` | `285J94784R` |
| Version logiciel (CS) | `F194` | `1270KE0442` |
| Calibration | `F012` | `284Z38733R` |
| VDIAG | `F1A0` | `0C` |

La passerelle sépare la prise OBD des réseaux internes et filtre le diagnostic. La lecture `22` passe sans authentification, ce qui suffit au projet. 118 DIDs répondent, dont 66 réponses longues tronquées à relire. Peu de mesures attendues, surtout de l'identification et de la configuration réseau. `C001` donne le kilométrage.

### `DA` Superviseur véhicule électrique (HEVC)

| Champ | DID | Valeur |
|---|---|---|
| Nom OBD-II | `09 0A` | `PCM -PowertrainCtrl` |
| Nom système | `F197` | `HPCM-HybridPtCtrl` |
| Nom réseau | `F011` / `F075` | `RBOSCHEVC3` / `HEVC` |
| Fournisseur | `F18A` | `BOSCH` |
| Référence pièce | `F187` | `237D40976R` |
| Référence logiciel | `F188` | `237D52288R` |
| Référence matériel | `F191` | `237D40975R` |
| Version logiciel | `F194` / `F195` | `A211` / `9811` |
| Calibration | `F012` / `F804` | `237D32290R` |
| CVN | `F806` | `CFB94A54` |
| Homologation | `F196` | `HMLGT7028R` |
| VDIAG | `F1A0` | `21` |

C'est l'équivalent de l'EVC de la Zoe : le chef d'orchestre de la traction, de la charge et de la gestion d'énergie. Avec 1040 DIDs lisibles (`01xx` à `04xx`, `30xx`, `31xx`, `50xx`, `E1xx`), c'est la première cible pour ABRP : puissance, couple, vitesse, autonomie estimée, état de charge affiché, consignes de charge. Le dépôt OBDb n'a que 3 commandes pour ce calculateur (`2003`, `20FE`, `21CC`) et aucune ne répond sur cette voiture. Les noms de DIDs de l'EVC de la Zoe ne se transposent pas : mêmes numéros, autres longueurs.

### `DB` BMS batterie de traction

| Champ | DID | Valeur |
|---|---|---|
| Nom OBD-II | `09 0A` / `F80A` | `BECM-B+EnergyCtrl` |
| Nom réseau | `F011` | `RE2CADBMS3` |
| Fournisseur | `F18A` | `e2cad` |
| Référence pièce | `F187` | `293A00375R` |
| Référence logiciel | `F188` | `293867558R` |
| Référence matériel | `F191` | `293A03395R` |
| Version logiciel | `F194` / `F195` | `CL01` / `9130` |
| CVN | `F806` | `C9108A56` |
| Homologation | `F196` | `HMLGT8554R` |
| VDIAG | `F1A0` | `06` |

C'est le calculateur déjà couvert par le dépôt (150 commandes `22 9xxx`). 428 DIDs lisibles, surtout `90xx`, `91xx`, `92xx`, de la même famille que le LBC de la Zoe Ph2. Le pack 52 kWh compte 92 cellules en série : le BMS expose 96 emplacements de tension (`9021` à `9083`), les quatre derniers lisent 0 V. Le fournisseur `e2cad` n'est pas identifié. DTC présent lors du scan : `P1B20`.

### `DC` Seconde entité BMS

| Champ | DID | Valeur |
|---|---|---|
| Nom réseau | `F011` | `RE2CADBMS3` |
| Fournisseur | `F18A` | `E2CAD` |
| Référence pièce | `F187` | `293A08154R` |
| Référence logiciel | `F188` | `293868428R` |
| Référence matériel | `F191` | `293A04450R` |
| Version logiciel | `F194` / `F195` | `CL01` / `9010` |
| Homologation | `F196` | `HMLGT8554R` |
| VDIAG | `F1A0` | `06` |

Même numéro de série que `DB` : c'est le même boîtier physique vu sous une seconde adresse, avec un logiciel distinct. Le tri des PIDs le rapproche du LBC2 de la Zoe Ph2 (61 DIDs de même longueur dans CanZE), avec notamment l'impédance d'isolement haute tension en `9015`. Reste à vérifier DID par DID lesquels doublonnent `DB`.

### `DD` Chargeur et DC/DC

| Champ | DID | Valeur |
|---|---|---|
| Nom OBD-II | `09 0A` | `BCCM-B+ChargerCtrl` |
| Nom réseau | `F011` | `RZJEVDCDC2` |
| Fournisseur | `F18A` | `EVTECH` |
| Référence pièce | `F187` / `F197` | `296054290R` |
| Référence logiciel | `F188` | `296E27502R` |
| Référence matériel | `F191` | `296052212R` |
| Version logiciel | `F194` / `F195` | `D200` / `3077` |
| VDIAG | `F1A0` | `11` |

Le nom OBD parle de chargeur, le nom réseau et CarScanner de DC/DC : le boîtier regroupe très probablement le chargeur embarqué AC et le convertisseur 400 V vers 12 V. 133 DIDs, surtout `30xx` et `50xx`. Intérêt : puissance et courant de charge AC, tension et courant du réseau 12 V. Le scan a été fait voiture branchée : `5000` lit la tension secteur (230,5 V) et le DC/DC débitait. Il reste à le relire charge AC en cours, puis en charge DC.

### `DF` Onduleur de traction

| Champ | DID | Valeur |
|---|---|---|
| Nom système | `F197` / `F80A` | `DMCM-DriveMotorCtrl` |
| Nom réseau | `F011` / `F075` | `RVITESPEB2` / `INV-ECHO` |
| Fournisseur | `F18A` | `Vitesco_ES` |
| Chargeur d'amorçage | `F180` | `VitescoBoot-FS_REH00_0L0_725` |
| Référence pièce | `F187` | `291A51801R` |
| Référence logiciel | `F188` | `291D71598R` |
| Référence matériel | `F191` | `291A53019R` |
| Version logiciel | `F194` / `F195` | `E001` / `7500` |
| Homologation | `F196` | `HMLGT5462R` |
| VDIAG | `F1A0` | `20` |

PEB signifie Power Electronics Box. 663 DIDs lisibles (`70xx`, `E1xx`, `FDxx`). Intérêt : régime et couple moteur, courants de phase, températures moteur et onduleur, tension du bus haute tension.

## Fiches détaillées, bus 11 bits

Valeurs lues par P11 et CS, identiques dans les deux.

| ECU | Réf. pièce `F187` | Réf. logiciel `F188` | Réf. matériel `F191` | Fournisseur `F18A` | Logiciel `F194` | Version `F195` | VDIAG |
|---|---|---|---|---|---|---|---|
| `70C` | `285T35415R` | `285T35415R` | `285J95694R` | `A701` | `CDB1411071` | `5000` | `44` |
| `723` | `284470820R` | `285479683R` | `285J96712R` | `BOSCH` | `SW3.4` | `SW410_SW3.4_SERIES` | `60` |
| `73F` | `285N70366R` | `285R72665R` | `285J90296R` | `U2F` | `RE60VS_ST400_P03_02` | `Dec 6 2024 13:17:47` | `08` |
| `742` | `488107381R` | `285042242R` | `285007121R` | `NSKCEPS231` | `RN_SWEET400_D_040` | `REA3A00MR024Y08A` | `21` |
| `743` | `248099127R` | `248B34985R` | `285J94146R` | `Visteon` | `4.33.32.4181` | `2606` | `3C` |
| `744` | `285258982R` | `275313375R` | `285J95047R` | `BHTC` | `SW 17.13V3 Fota` | `2523700` | `14` |
| `745` | `284B21329R` | `284B38580R` | `284B26951R` | `CONTINENTAL AUTOMOTIVE` | `143312` | `09B4` | `95` |
| `74D` | `284B76050R` | `284M10143R` | `285J91374R` | `D807` | `S904` | `v19.07.03_rev27672` | `64` |
| `74E` | `284L04153R` | `284S99645R` | `285J94509R` | `VALEO` | `SW_04.06.01` | `UPA_SNP_SWEET400_REG_LL_021` | `09` |
| `752` | `285557552R` | `285A41416R` | `285J94908R` | `255414` | `S3021PHP68` | `P68` | `04` |
| `799` | `285E21393R` | `285J76316R` | `285E21161R` | `CONTINENTA` | `142A327B30` | `7B30` | `0B` |
| `7CA` | `2591A3544R` | `282774091R` | `282A77851R` | `VALEO` | `SW22.04.45` | `22445.1009.02` | `34` |
| `7DC` | `284625188R` | `284A69314R` | `285J90186R` | `ZF` | `MB06.02.01` | `OF000.0.0.22.06.17.7.4` | `06` |

Notes par calculateur :

- `70C` : le sigle DDT (IDM-CDM) et les DTC en `C1Bxx` pointent vers le châssis, mais rien ne dit ce qu'il pilote. À éclaircir avec `F011` et ses DIDs.
- `723` : « Intelligent brake assist » est le nom Nissan du freinage d'urgence par radar. Bosch et le sigle FRRAD vont dans le même sens.
- `73F` : CarScanner annonce un contrôle de stabilité, alors que l'ESC est dans le bloc de freinage `2D`. La table DDT donne VSP (bruiteur piétons) pour cette paire. Le « VS » du logiciel `RE60VS` va dans ce sens, sans plus.
- `742` : `NSKCEPS` se lit NSK, column EPS. C'est une direction assistée classique, pas une direction active.
- `745` : `F18A` complet : « CONTINENTAL AUTOMOTIVE SWEET400 Renault HighLine 433MHz ». Le BCM intègre donc le récepteur radio 433 MHz (clé, pression des pneus probable). DTC présents : `C17A0`, `U2181`, `U1C05`.
- `74D` : la table DDT donne USM/UPC pour cette paire. Sur une électrique, ce boîtier commute les alimentations 12 V. DTC mémorisé `B122D`.
- `74E` : `UPA` se lit Ultrasonic Park Assist.
- `7CA` : « IVC » est le nom Renault du boîtier télématique. Il répond d'abord `7F 22 78` (réponse en attente), d'où le délai de 125 ms nécessaire dans Pelican.
- `7DC` : ZF fournit des caméras frontales à base Mobileye, et le préfixe de référence `28462` semble être celui des caméras de pare-brise Renault (à vérifier). « Side magic bumper » ne correspond à rien sur cette voiture.
- `743` : seul calculateur 11 bits présent dans le dépôt OBDb, avec des signaux hérités de modèles thermiques (huile, carburant, régime).

## Calculateurs attendus et non trouvés

Aucun de ces équipements n'a encore de calculateur identifié. Ils sont soit intégrés à un calculateur de la liste, soit sur une adresse non testée, soit hors d'atteinte derrière la passerelle :

- Système multimédia OpenR Link (`747`/`767` testé par CarScanner, muet).
- Modem CPL de charge rapide CCS et charge bidirectionnelle.
- Caméra de recul, caméra de surveillance du conducteur, radars d'angle arrière.
- Sélecteur de marche au volant, commodos.
- Frein de parking électrique (probablement intégré au bloc `2D`).
- Surveillance de pression des pneus (probablement intégrée au BCM `745`).

## Adresses testées sans réponse

29 bits : toutes les adresses `00` à `FF` hors les 8 listées (P29, source `F1`). CarScanner teste aussi quelques cibles avec les sources `F2` et `F3` (`14`, `23`, `24`, `28`, `5D`, `69`, `6C`, `71`, `72`, `73`, `A2`, `AB`, `D6`, `D7`, `EE`), toutes muettes.

11 bits (CS, requêtes `10 C0` puis `10 81`) : `6FA`, `701`, `704`, `707`, `709`, `70A`, `70E`, `710`, `713`, `718`, `71A`, `73D`, `740`, `746`, `747`, `748`, `749`, `74B`, `74C`, `74F`, `753`, `754`, `755`, `758`, `759`, `75B`, `75C`, `75D`, `781`, `782`, `784`, `78E`, `790`, `792`, `795`, `796`, `797`, `798`, `79B`, `79C`, `79D`, `7A1`, `7A4`, `7B0`, `7B7`, `7C3`, `7D4`, `7D9`, `7E0`, `7E1`, `7E3`, `7E4`, `7E5`, `7E6`, `7E7`.

Une absence de réponse ne vaut que pour l'adresse de réponse écoutée et pour l'état du véhicule au moment du scan : branchée en AC, charge terminée, à l'arrêt.
