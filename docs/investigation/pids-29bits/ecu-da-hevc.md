# ECU 0xDA : Superviseur VE (HEVC / PCM-PowertrainCtrl)

Requête `18DADAF1`, réponse `18DAF1DA`, service 22. Fournisseur ou base de diagnostic : Bosch (RBOSCHEVC3).

1040 PIDs répondent : 40 identifié, 14 probable fort (4-5), 27 probable moyen (3), 31 probable faible (1-2), 928 inconnu.

Colonnes : l'indice va de 1 (piste) à 5 (certain) ; la valeur brute est la dernière lecture du scan, coupée à 12 octets ; « varie » signale deux lectures différentes à quelques secondes d'écart.

## Identifiés (40)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| F182 | 10 | `015F81FFFFFFFF110526` | 5/5 | applicationDataIdentification | ._.......& | DID normalisé ISO 14229 |
| F187 | 10 | `32333744343039373652` | 5/5 | vehicleManufacturerSparePartNumber (référence pièce) | 237D40976R | DID normalisé ISO 14229 |
| F188 | 10 | `32333744353232383852` | 5/5 | vehicleManufacturerECUSoftwareNumber | 237D52288R | DID normalisé ISO 14229 |
| F18A | 10 | `424F5343482020202020` | 5/5 | systemSupplierIdentifier (fournisseur) | BOSCH | DID normalisé ISO 14229 |
| F18C | 20 | `(masqué : numéro de série)` | 5/5 | ECUSerialNumber | (masqué) | DID normalisé ISO 14229 |
| F18E | 10 | `20202020202020202020` | 5/5 | vehicleManufacturerKitAssemblyPartNumber |  | DID normalisé ISO 14229 |
| F190 | 17 | `(masqué : VIN)` | 5/5 | VIN | (masqué) | DID normalisé ISO 14229 |
| F191 | 10 | `32333744343039373552` | 5/5 | vehicleManufacturerECUHardwareNumber | 237D40975R | DID normalisé ISO 14229 |
| F194 | 10 | `41323131202020202020` | 5/5 | systemSupplierECUSoftwareNumber | A211 | DID normalisé ISO 14229 |
| F195 | 32 | `393831312020202020202020…` | 5/5 | systemSupplierECUSoftwareVersionNumber | 9811 | DID normalisé ISO 14229 |
| F196 | 10 | `484D4C47543730323852` | 5/5 | exhaustRegulationOrTypeApprovalNumber | HMLGT7028R | DID normalisé ISO 14229 |
| F197 | 32 | `4850434D2D48796272696450…` | 5/5 | systemNameOrEngineType | HPCM-HybridPtCtrl............... | DID normalisé ISO 14229 |
| F400 | 4 | `00000001` | 4/5 | PID OBD $00 : PIDs supportés 01-20 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F403 | 2 | `0000` | 4/5 | PID OBD $03 : État du système carburant |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F40D | 1 | `00` | 5/5 | PID OBD $0D : Vitesse véhicule (km/h) | 0 km/h | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F41F | 2 | `0000` | 4/5 | PID OBD $1F : Temps depuis le démarrage (s) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F420 | 4 | `00000001` | 4/5 | PID OBD $20 : PIDs supportés 21-40 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F440 | 4 | `00008001` | 4/5 | PID OBD $40 : PIDs supportés 41-60 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F442 | 2 | `33E0` | 5/5 | PID OBD $42 : Tension du calculateur (V, raw/1000) | 13.28 V | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F446 | 1 | `36` | 5/5 | PID OBD $46 : Température d'air ambiant (°C, raw-40) | 14 °C | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F449 | 1 | `25` | 4/5 | PID OBD $49 : Position pédale d'accélérateur D (%, raw/2.55) | 14.5 % | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F44A | 1 | `25` | 4/5 | PID OBD $4A : Position pédale d'accélérateur E (%, raw/2.55) | 14.5 % | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F451 | 1 | `08` | 4/5 | PID OBD $51 : Type d'énergie (8 = électrique) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F45B | 1 | `99` | 5/5 | PID OBD $5B : Charge restante batterie hybride/VE (%, raw/2.55) | 60.0 % | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F460 | 4 | `00000001` | 4/5 | PID OBD $60 : PIDs supportés 61-80 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F461 | 1 | `7D` | 4/5 | PID OBD $61 : Couple demandé par le conducteur (%, raw-125) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F465 | 2 | `1800` | 4/5 | PID OBD $65 : Entrées/sorties auxiliaires |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F480 | 4 | `00000040` | 4/5 | PID OBD $80 : PIDs supportés 81-A0 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F49A | 6 | `0E0059600000` | 5/5 | PID OBD $9A : Données système hybride/VE (tension HT = octets 3-4 / 64) | tension HT = 357.5 V | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F4A0 | 4 | `00000000` | 4/5 | PID OBD $A0 : PIDs supportés A1-C0 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F4A4 | 4 | `01000000` | 4/5 | PID OBD $A4 : Rapport de transmission engagé |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F4A6 | 4 | `0000C8A3` | 5/5 | PID OBD $A6 : Odomètre (km, raw/10) | 5136.3 km | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F4C0 | 4 | `00000000` | 4/5 | PID OBD $C0 : PIDs supportés C1-E0 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F4E0 | 4 | `00000000` | 4/5 | PID OBD $E0 : PIDs supportés E1-FF |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F802 | 17 | `(masqué : VIN)` | 4/5 | InfoType OBD $02 : VIN | (masqué) | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F804 | 144 | `323337443332323930520000…` | 4/5 | InfoType OBD $04 : Identifiants de calibration (CALID) | 237D32290R......???????????????????????????????????????????????????????????????????????????????????????????????????????????????????????????????? | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F806 | 36 | `CFB94A540000000000000000…` | 4/5 | InfoType OBD $06 : Numéros de vérification de calibration (CVN) |  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F80A | 20 | `50434D002D506F7765727472…` | 4/5 | InfoType OBD $0A : Nom du calculateur | PCM.-PowertrainCtrl | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F80F | 17 | `00000000000000484D4C4754…` | 4/5 | InfoType OBD $0F : Numéro d'homologation |  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F810 | 1 | `01` | 4/5 | InfoType OBD $10 : Identification du protocole |  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |

## Signification probable (72)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| 015A | 4 | `FF830CE6` | 4/5 | Temps absolu depuis la 1re mise sous tension (min) | raw-0xFF800000 = 199910 min | Même DID sur l'onduleur avec 206 min de plus, soit l'écart entre les deux scans ; cohérent avec DADB 229261 |
| 015B | 4 | `80B705ED` | 4/5 | Temps absolu depuis la 1re mise sous tension (s) | raw-0x80000000 = 11994605 s | S'incrémente de 1 par seconde entre deux lectures ; même DID sur l'onduleur avec l'écart de temps attendu ; varie entre deux lectures |
| 3063 | 40 | `00030C7B0003095A000303BB…` | 4/5 | Historique des 10 dernières charges : heure de début (min, temps absolu) | 10 x 4 octets : [199803, 199002, 197563, 196123, 194756]… | Suite de temps absolus décroissants ; fin - début = durée lue en 3064 |
| 3064 | 20 | `000B009D000D00C1005F0027…` | 4/5 | Historique des 10 dernières charges : durée (min) | 10 x 2 octets : [11, 157, 13, 193, 95, 39, 37, 31, 295, 19] | Égal à 3070 - 3063 pour chaque entrée vérifiée |
| 306E | 40 | `8000141080001410800013E3…` | 4/5 | Historique des 10 dernières charges : kilométrage (km) | 10 x 4 octets, raw-0x80000000 : [5136, 5136, 5091, 5091, 4950]… | Première entrée 5136 km = odomètre actuel |
| 3070 | 40 | `00030C86000309F7000303C8…` | 4/5 | Historique des 10 dernières charges : heure de fin (min, temps absolu) | 10 x 4 octets : [199814, 199159, 197576, 196316, 194851]… | Fin - début = durée lue en 3064 (11 et 157 min pour les deux dernières) |
| F010 | 16 | `202020202020202020202020…` | 4/5 | Fingerprint (empreinte de programmation) |  | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F011 | 10 | `52424F53434845564333` | 4/5 | IndexSrvData (nom de la base diag du calculateur) | RBOSCHEVC3 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F012 | 10 | `32333744333232393052` | 4/5 | Numéro de logiciel constructeur (Ref C) | 237D32290R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F0D0 | 3 | `001410` | 4/5 | Kilométrage véhicule (km) | raw = 5136 km | 5136 km = odomètre (BMS 22925F : 5136,31 km). OBDb/Renault nomme ce DID « distance à l'apparition du défaut » |
| F0D1 | 1 | `00` | 4/5 | Nombre de cycles (compteur lié aux défauts) | 00 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A0 | 1 | `21` | 4/5 | diagnosticVersion (version de diagnostic) | 21 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A1 | 10 | `32333744343039373652` | 4/5 | Référence pièce (variante Nissan) | 237D40976R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A2 | 10 | `32333744333231303152` | 4/5 | Référence du fichier de configuration | 237D32101R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| 0129 | 2 | `0530` | 3/5 | Tension réseau 12 V (V) | raw/100 = 13.28 V | 13,28 V, identique au PID OBD F442 (13,28 V) ; même DID sur l'onduleur |
| 0159 | 2 | `0530` | 3/5 | Tension réseau 12 V, 2e mesure (V) | raw/100 = 13.28 V | Même valeur que 0129 ; même DID sur l'onduleur |
| 02C1 | 2 | `0DFD` | 3/5 | Tension HT batterie (V) | raw/10 = 358.1 V | 358,1 V pour 356,5 à 358,7 V lus sur le BMS pendant le scan |
| 3065 | 10 | `3B2B3B272F5F4A0E2121` | 3/5 | Historique des 10 dernières charges : SOC au début (%) | 10 x 1 octet : [59, 43, 59, 39, 47, 95, 74, 14, 33, 33] | Valeurs 14 à 95, inférieures à celles de 306D pour la même charge |
| 306B | 20 | `000400040004000400160004…` | 3/5 | Historique des 10 dernières charges : puissance maximale (kW) | 10 x 2 octets : [4, 4, 4, 4, 22, 4, 105, 106, 0, 0] | 4 et 22 kW en AC, 105 et 106 kW sur deux charges, soit le maximum DC annoncé de la voiture (100 kW) |
| 306C | 20 | `000400040004000400160004…` | 3/5 | Historique des 10 dernières charges : puissance moyenne (kW) | 10 x 2 octets : [4, 4, 4, 4, 22, 4, 29, 92, 0, 0] | Égale à 306B en AC, inférieure sur les deux charges rapides (29 et 92 kW pour 105 et 106 kW) |
| 306D | 10 | `3C3C3C3C4F64624F1721` | 3/5 | Historique des 10 dernières charges : SOC à la fin (%) | 10 x 1 octet : [60, 60, 60, 60, 79, 100, 98, 79, 23, 33] | Valeurs 60, 79, 98, 100 ; les 4 dernières charges s'arrêtent à 60 % |
| 5003 | 40 | `00030C2B00030BD80003095A…` | 3/5 | Historique (10 entrées) : temps absolu (min), évènement de charge ou de préconditionnement | 10 x 4 octets : [199723, 199640, 199002, 198915]… | Valeurs proches du temps absolu courant |
| 5004 | 40 | `00030C2B0000000000000000…` | 3/5 | Historique (10 entrées) : temps absolu (min) | 10 x 4 octets : [199723, 0, 0, 0]… | Première entrée identique à 5003 |
| 502E | 1 | `3C` | 3/5 | Consigne de SOC de fin de charge (%) | raw = 60 % | 60 = limite de charge réglée par le propriétaire (confirmé), et SOC de fin des 4 dernières charges |
| F013 | 10 | `20202020202020202020` | 3/5 | Secondary Operational Reference |  | Même DID nommé dans CanZE (ABS-VDC) |
| F0A5 | 1 | `00` | 3/5 | FOTA cancel counter | 00 | Même DID nommé dans CanZE (LBC2) |
| F0D3 | 3 | `030D16` | 3/5 | Display_Temperature | 030D16 | Même DID nommé dans CanZE (MIU) |
| F4B2 | 1 | `FF` | 3/5 | PID OBD $B2 (SAE J1979DA, contenu non décodé) |  | Plage F4xx = miroir des PIDs OBD ; PID absent de ma table de référence |
| F4B3 | 19 | `010000000000000000000000…` | 3/5 | PID OBD $B3 (SAE J1979DA, contenu non décodé) |  | Plage F4xx = miroir des PIDs OBD ; PID absent de ma table de référence |
| F4BE | 10 | `01FAFAFFFFFFFFFFFFFF` | 3/5 | PID OBD $BE (SAE J1979DA, contenu non décodé) |  | Plage F4xx = miroir des PIDs OBD ; PID absent de ma table de référence |
| F816 | 32 | `000002160000021600000000…` | 3/5 | InfoType OBD $16 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F817 | 16 | `000007D70000C89900000000…` | 3/5 | InfoType $17 : distances récente et cumulée (0,1 km) | [2007, 51353] → cumul 5135.3 km | Cumul 5135,3 km pour un odomètre à 5136,3 km |
| F819 | 24 | `000069630008A6C600002C62…` | 3/5 | InfoType OBD $19 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F81C | 24 | `000000000000000000000000…` | 3/5 | InfoType OBD $1C (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F81D | 32 | `00000000FFFFFFFF00001ED1…` | 3/5 | InfoType OBD $1D (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F88B | 8 | `0000000000000114` | 3/5 | InfoType OBD $8B (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F896 | 8 | `0000021600000216` | 3/5 | InfoType OBD $96 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F8A2 | 8 | `3F3F3F3F3F3F3F3F` | 3/5 | InfoType OBD $A2 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F8A5 | 1 | `08` | 3/5 | InfoType OBD $A5 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F8A6 | 2 | `0686` | 3/5 | InfoType OBD $A6 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F8A7 | 2 | `0004` | 3/5 | InfoType OBD $A7 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| 012B | 2 | `0541` | 2/5 | Tension réseau 12 V (V) | raw/100 = 13.45 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 012D | 2 | `0541` | 2/5 | Tension réseau 12 V (V) | raw/100 = 13.45 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 012E | 2 | `0540` | 2/5 | Tension réseau 12 V (V) | raw/100 = 13.44 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 0138 | 2 | `0541` | 2/5 | Tension réseau 12 V (V) | raw/100 = 13.45 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 015D | 2 | `051F` | 2/5 | Tension réseau 12 V (V) | raw/100 = 13.11 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 0196 | 2 | `3953` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 14.675 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 01D3 | 40 | `FF801411FF801411FF8013E4…` | 2/5 | Table de kilométrages (km) | 10 x 4 octets, raw-0xFF800000 : [5137, 5137, 5092, 5092]… | 5137 pour un odomètre à 5136,3 km |
| 02BE | 2 | `0185` | 2/5 | Tension cellule mini (V) | raw/100 = 3.89 V | 3,88 V ; BMS : mini 3,878 V ; varie entre deux lectures |
| 02BF | 2 | `0186` | 2/5 | Tension cellule maxi (V) | raw/100 = 3.9 V | 3,90 V ; BMS : maxi 3,889 V |
| 3061 | 4 | `80000411` | 2/5 | Énergie chargée cumulée (kWh) ? | raw-0x80000000 = 1041 | 1041 pour 1043,6 kWh lus sur le BMS (229243) |
| 3068 | 10 | `373A393A37494C3E4344` | 2/5 | Historique des 10 dernières charges : température (°C), début ou batterie | 10 x 1 octet, raw-40 : [15, 18, 17, 18, 15, 33, 36, 22, 27, 28] | Plage 15 à 36 °C après retrait de 40 |
| 3069 | 10 | `383A353B2E3D3B4C2828` | 2/5 | Historique des 10 dernières charges : température (°C), fin ou prise | 10 x 1 octet, raw-40 : [16, 18, 13, 19, 6, 21, 19, 36, 0, 0] | Plage 6 à 36 °C ; 0x28 (0 °C) sur les entrées vides |
| E179 | 2 | `38DF` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 14.559 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| E17C | 2 | `38EC` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 14.572 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| E17E | 2 | `38E5` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 14.565 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve ; varie entre deux lectures |
| F4B7 | 7 | `37373938FF3B00` | 2/5 | PID OBD $B7 : températures (°C) ? | raw-40 par octet : [15, 15, 17, 16, 19, -40] | Octets 0x37 à 0x3B, soit 15 à 19 °C |
| 01B9 | 1 | `3C` | 1/5 | Température (°C) | raw-40 = 20 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 0324 | 1 | `35` | 1/5 | Température (°C) | raw-40 = 13 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 304C | 1 | `38` | 1/5 | Température (°C) | raw-40 = 16 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 306A | 10 | `28282828282828282828` | 1/5 | Historique des 10 dernières charges : température (°C), autre capteur | 10 x 1 octet, raw-40 : [0, 0, 0, 0, 0, 0, 0, 0, 0, 0] | Tout à 0x28, valeur de repos des tables voisines |
| 3093 | 1 | `38` | 1/5 | Température (°C) | raw-40 = 16 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 30B3 | 1 | `39` | 1/5 | Température (°C) | raw-40 = 17 °C | Groupe 30B3 à 30B6, 15 à 18 °C |
| 30B4 | 1 | `37` | 1/5 | Température (°C) | raw-40 = 15 °C | Groupe 30B3 à 30B6, 15 à 18 °C |
| 30B6 | 1 | `3A` | 1/5 | Température (°C) | raw-40 = 18 °C | Groupe 30B3 à 30B6, 15 à 18 °C |
| 30D3 | 2 | `005C` | 1/5 | Nombre de cellules en série ? | raw = 92 | 92, soit le nombre de cellules vues par le BMS |
| 3145 | 1 | `3A` | 1/5 | Température (°C) | raw-40 = 18 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 501E | 1 | `38` | 1/5 | Température (°C) | raw-40 = 16 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 501F | 1 | `38` | 1/5 | Température (°C) | raw-40 = 16 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 5025 | 1 | `39` | 1/5 | Température (°C) | raw-40 = 17 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 5026 | 1 | `39` | 1/5 | Température (°C) | raw-40 = 17 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 5027 | 1 | `39` | 1/5 | Température (°C) | raw-40 = 17 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |

## Inconnus (928)

| DID | Oct. | Valeur brute | Remarque |
|---|---|---|---|
| 0106 | 1 | `00` | tout à zéro |
| 0107 | 1 | `0F` |  |
| 0108 | 1 | `0F` |  |
| 0116 | 2 | `0100` |  |
| 0117 | 1 | `00` | tout à zéro |
| 0118 | 4 | `C0001674` |  |
| 0119 | 4 | `C0026F82` |  |
| 011A | 4 | `C0001632` |  |
| 011B | 4 | `C001137D` |  |
| 011C | 4 | `C00034B2` |  |
| 011D | 4 | `C0045364` |  |
| 012A | 1 | `00` | tout à zéro |
| 012C | 1 | `01` |  |
| 012F | 1 | `04` |  |
| 0130 | 2 | `04B0` |  |
| 0131 | 1 | `00` | tout à zéro |
| 0132 | 1 | `00` | tout à zéro |
| 0133 | 1 | `FE` |  |
| 0134 | 1 | `02` |  |
| 0137 | 1 | `03` |  |
| 013C | 1 | `13` |  |
| 013E | 2 | `03F8` |  |
| 013F | 1 | `01` |  |
| 0153 | 1 | `00` | tout à zéro |
| 0154 | 1 | `00` | tout à zéro |
| 0155 | 2 | `0000` | tout à zéro |
| 0158 | 1 | `03` |  |
| 015C | 2 | `0B91` |  |
| 015E | 2 | `0CC4` |  |
| 015F | 2 | `0CC4` |  |
| 016F | 4 | `FFFDB914` |  |
| 0170 | 1 | `00` | tout à zéro |
| 0174 | 2 | `74A8` |  |
| 0178 | 1 | `00` | tout à zéro |
| 0179 | 1 | `00` | tout à zéro |
| 017A | 1 | `00` | tout à zéro |
| 017B | 1 | `00` | tout à zéro |
| 017C | 1 | `00` | tout à zéro |
| 017D | 4 | `F84831F2` |  |
| 017E | 1 | `0A` |  |
| 0181 | 1 | `01` |  |
| 0182 | 1 | `00` | tout à zéro |
| 0183 | 1 | `00` | tout à zéro |
| 0184 | 1 | `00` | tout à zéro |
| 0185 | 1 | `00` | tout à zéro |
| 0186 | 1 | `06` |  |
| 0187 | 1 | `00` | tout à zéro |
| 0189 | 2 | `0094` |  |
| 018A | 4 | `FF800000` |  |
| 018B | 1 | `00` | tout à zéro |
| 018C | 2 | `0000` | tout à zéro |
| 018D | 2 | `002A` |  |
| 018E | 2 | `FFFF` | tout à 0xFF |
| 018F | 1 | `07` |  |
| 0190 | 1 | `00` | tout à zéro |
| 0191 | 1 | `01` |  |
| 0192 | 1 | `01` |  |
| 0193 | 1 | `00` | tout à zéro |
| 0194 | 1 | `00` | tout à zéro |
| 0195 | 1 | `02` |  |
| 0197 | 2 | `2800` |  |
| 0198 | 2 | `8000` |  |
| 0199 | 2 | `8000` |  |
| 019A | 2 | `0FA0` |  |
| 019B | 2 | `0000` | tout à zéro |
| 019C | 2 | `2800` |  |
| 019D | 2 | `7FFF` | varie entre deux lectures |
| 019E | 2 | `0000` | tout à zéro |
| 019F | 2 | `2800` | varie entre deux lectures |
| 01A1 | 2 | `1220` |  |
| 01A2 | 4 | `FF800001` |  |
| 01A3 | 1 | `1C` |  |
| 01A4 | 1 | `01` |  |
| 01A5 | 1 | `66` |  |
| 01A6 | 1 | `00` | tout à zéro |
| 01A7 | 1 | `00` | tout à zéro |
| 01A8 | 1 | `00` | tout à zéro |
| 01A9 | 1 | `00` | tout à zéro |
| 01AA | 1 | `00` | tout à zéro |
| 01AB | 1 | `00` | tout à zéro |
| 01AC | 1 | `00` | tout à zéro |
| 01AD | 1 | `00` | tout à zéro |
| 01AE | 1 | `00` | tout à zéro |
| 01AF | 1 | `00` | tout à zéro |
| 01B0 | 1 | `00` | tout à zéro |
| 01B1 | 1 | `00` | tout à zéro |
| 01B2 | 1 | `00` | tout à zéro |
| 01B3 | 1 | `00` | tout à zéro |
| 01B4 | 1 | `00` | tout à zéro |
| 01B5 | 1 | `00` | tout à zéro |
| 01B6 | 1 | `00` | tout à zéro |
| 01B7 | 2 | `0000` | tout à zéro |
| 01B8 | 2 | `0000` | tout à zéro |
| 01BA | 1 | `00` | tout à zéro |
| 01BE | 2 | `0400` |  |
| 01BF | 2 | `8000` |  |
| 01C2 | 1 | `00` | tout à zéro |
| 01C3 | 1 | `01` |  |
| 01C4 | 4 | `8017D100` |  |
| 01C5 | 20 | `3A993A993A983A9B3A993A98…` | table ou structure de 20 octets |
| 01C6 | 120 | `FFF6D840FFF6D840FFF6D840…` | table ou structure de 120 octets |
| 01C7 | 40 | `FFF6D840FFF6D841FFF6D840…` | table ou structure de 40 octets |
| 01C8 | 2 | `1A61` |  |
| 01C9 | 120 | `000000000000000000000000…` | tout à zéro |
| 01CA | 20 | `13EC13EC13EC13EC13EC13EC…` | table ou structure de 20 octets |
| 01CB | 60 | `13EC13EC13EC13EC13EC13EC…` | table ou structure de 60 octets |
| 01CC | 20 | `13EC13EC13EC13EC13EC13EC…` | table ou structure de 20 octets |
| 01CD | 60 | `13EC13EC13EC13EC13EC13EC…` | table ou structure de 60 octets |
| 01CE | 20 | `13EC139813EC1302138B13D9…` | table ou structure de 20 octets |
| 01CF | 60 | `13EC13EC13EC13EC13EC13EC…` | table ou structure de 60 octets |
| 01D0 | 20 | `13EC14A513EC15A315F11419…` | table ou structure de 20 octets |
| 01D1 | 60 | `13EC13EC13EC13EC13EC13EC…` | table ou structure de 60 octets |
| 01D2 | 120 | `FFFF0001FFFF0001FFFF0001…` | table ou structure de 120 octets |
| 01D4 | 120 | `FF800000FF800000FF800000…` | table ou structure de 120 octets |
| 01D5 | 10 | `976E966578F2BC235455` | table ou structure de 10 octets |
| 01D6 | 30 | `000000000000000000000000…` | tout à zéro |
| 01D7 | 10 | `9A9A9A9ACAFEF9C93A54` | table ou structure de 10 octets |
| 01D8 | 30 | `000000000000000000000000…` | tout à zéro |
| 01D9 | 40 | `FF8CDC33FF8CDC33FF8CDC33…` | table ou structure de 40 octets |
| 01DA | 120 | `FF8CCBD1FF8CCBD1FF8CCBD1…` | table ou structure de 120 octets |
| 01DB | 40 | `FFFFC8A5FFFFC8A5FFFFC6E3…` | table ou structure de 40 octets |
| 01DC | 120 | `FFFF0001FFFF0001FFFF0001…` | table ou structure de 120 octets |
| 01DD | 2 | `8000` |  |
| 01DE | 2 | `8000` |  |
| 01E3 | 10 | `00000000000000000000` | tout à zéro |
| 01E4 | 40 | `800005008000050080000500…` | table ou structure de 40 octets |
| 01E5 | 4 | `80051400` |  |
| 01E6 | 4 | `80817580` |  |
| 01E7 | 10 | `00000000000000000000` | tout à zéro |
| 01E8 | 1 | `01` |  |
| 01E9 | 1 | `00` | tout à zéro |
| 01EA | 2 | `6338` |  |
| 01EB | 2 | `02D8` | varie entre deux lectures |
| 01EC | 2 | `016D` |  |
| 01ED | 2 | `5DC0` |  |
| 01EE | 1 | `00` | tout à zéro |
| 01EF | 1 | `03` |  |
| 01F0 | 2 | `0000` | tout à zéro |
| 01F3 | 1 | `00` | tout à zéro |
| 01F5 | 2 | `0000` | tout à zéro |
| 01FA | 1 | `00` | tout à zéro |
| 01FB | 1 | `00` | tout à zéro |
| 0204 | 1 | `03` |  |
| 0205 | 1 | `00` | tout à zéro |
| 020C | 1 | `00` | tout à zéro |
| 020D | 1 | `03` |  |
| 020F | 1 | `02` |  |
| 0210 | 1 | `00` | tout à zéro |
| 0215 | 1 | `03` |  |
| 0217 | 1 | `00` | tout à zéro |
| 0219 | 1 | `00` | tout à zéro |
| 021B | 1 | `00` | tout à zéro |
| 021C | 2 | `0000` | tout à zéro |
| 021D | 2 | `0000` | tout à zéro |
| 0223 | 1 | `00` | tout à zéro |
| 0239 | 1 | `00` | tout à zéro |
| 023B | 1 | `01` |  |
| 023E | 2 | `0000` | tout à zéro |
| 023F | 2 | `0000` | tout à zéro |
| 0241 | 2 | `0000` | tout à zéro |
| 0242 | 2 | `0000` | tout à zéro |
| 0243 | 2 | `0000` | tout à zéro |
| 0244 | 2 | `0000` | tout à zéro |
| 0245 | 2 | `0000` | tout à zéro |
| 0246 | 2 | `0000` | tout à zéro |
| 0247 | 2 | `0000` | tout à zéro |
| 0249 | 2 | `0000` | tout à zéro |
| 024A | 2 | `0000` | tout à zéro |
| 0256 | 1 | `55` |  |
| 0257 | 4 | `00000000` | tout à zéro |
| 0258 | 2 | `4650` |  |
| 0259 | 1 | `41` |  |
| 025D | 4 | `4E76D700` |  |
| 025E | 2 | `0000` | tout à zéro |
| 025F | 1 | `01` |  |
| 0261 | 1 | `19` |  |
| 0262 | 4 | `FFFFFFFF` | tout à 0xFF |
| 0264 | 1 | `02` |  |
| 0265 | 1 | `01` |  |
| 0266 | 1 | `00` | tout à zéro |
| 0267 | 2 | `0000` | tout à zéro |
| 0269 | 4 | `3FFFF540` |  |
| 026A | 1 | `01` |  |
| 026B | 1 | `00` | tout à zéro |
| 026C | 2 | `4E20` |  |
| 026D | 1 | `01` |  |
| 026E | 2 | `0000` | tout à zéro |
| 026F | 2 | `9A92` |  |
| 0270 | 2 | `0000` | tout à zéro |
| 0271 | 1 | `01` |  |
| 0272 | 1 | `03` |  |
| 0273 | 1 | `00` | tout à zéro |
| 0274 | 1 | `00` | tout à zéro |
| 0275 | 1 | `00` | tout à zéro |
| 0276 | 1 | `00` | tout à zéro |
| 0277 | 1 | `00` | tout à zéro |
| 0278 | 1 | `00` | tout à zéro |
| 0279 | 1 | `00` | tout à zéro |
| 027A | 2 | `0000` | tout à zéro |
| 0283 | 2 | `0000` | tout à zéro |
| 0284 | 1 | `00` | tout à zéro |
| 0285 | 2 | `0000` | tout à zéro |
| 0286 | 2 | `0000` | tout à zéro |
| 0287 | 2 | `0000` | tout à zéro |
| 0288 | 2 | `0000` | tout à zéro |
| 0289 | 2 | `0000` | tout à zéro |
| 028A | 2 | `0000` | tout à zéro |
| 028B | 2 | `0000` | tout à zéro |
| 028C | 2 | `0000` | tout à zéro |
| 028D | 2 | `0000` | tout à zéro |
| 0291 | 1 | `00` | tout à zéro |
| 0292 | 1 | `64` |  |
| 0293 | 1 | `64` |  |
| 0295 | 1 | `01` |  |
| 0296 | 1 | `01` |  |
| 0299 | 1 | `00` | tout à zéro |
| 029D | 2 | `02D7` |  |
| 029E | 2 | `02D7` |  |
| 029F | 1 | `00` | tout à zéro |
| 02A1 | 2 | `4E20` |  |
| 02A2 | 2 | `0000` | tout à zéro |
| 02A3 | 2 | `0000` | tout à zéro |
| 02A6 | 1 | `02` |  |
| 02A7 | 1 | `00` | tout à zéro |
| 02A8 | 1 | `00` | tout à zéro |
| 02A9 | 1 | `00` | tout à zéro |
| 02AA | 1 | `00` | tout à zéro |
| 02B8 | 2 | `0000` | tout à zéro |
| 02BD | 2 | `47BA` |  |
| 02C2 | 1 | `00` | tout à zéro |
| 02C3 | 1 | `01` |  |
| 02C4 | 1 | `06` |  |
| 02C5 | 1 | `01` |  |
| 02C6 | 1 | `00` | tout à zéro |
| 02C7 | 1 | `64` |  |
| 02C8 | 1 | `64` |  |
| 02CA | 1 | `00` | tout à zéro |
| 02CC | 1 | `01` |  |
| 02CD | 1 | `00` | tout à zéro |
| 02CE | 1 | `FE` |  |
| 02CF | 1 | `00` | tout à zéro |
| 02D2 | 1 | `00` | tout à zéro |
| 02D3 | 1 | `03` |  |
| 02D4 | 1 | `01` |  |
| 02D5 | 1 | `00` | tout à zéro |
| 0317 | 1 | `01` |  |
| 0318 | 1 | `01` |  |
| 0319 | 1 | `01` |  |
| 031A | 1 | `03` |  |
| 031E | 1 | `00` | tout à zéro |
| 0323 | 2 | `1F72` |  |
| 0325 | 1 | `00` | tout à zéro |
| 0326 | 2 | `0054` |  |
| 0327 | 2 | `0000` | tout à zéro |
| 0328 | 1 | `01` |  |
| 0329 | 1 | `01` |  |
| 032A | 2 | `0000` | tout à zéro |
| 032B | 2 | `0000` | tout à zéro |
| 032C | 1 | `00` | tout à zéro |
| 032D | 1 | `00` | tout à zéro |
| 032E | 1 | `00` | tout à zéro |
| 032F | 1 | `11` |  |
| 0330 | 1 | `10` |  |
| 0331 | 2 | `0000` | tout à zéro |
| 0332 | 1 | `00` | tout à zéro |
| 0333 | 2 | `0000` | tout à zéro |
| 0334 | 2 | `0000` | tout à zéro |
| 0335 | 2 | `0000` | tout à zéro |
| 0336 | 1 | `00` | tout à zéro |
| 0337 | 1 | `00` | tout à zéro |
| 0338 | 1 | `03` |  |
| 0339 | 2 | `B1E0` |  |
| 033A | 2 | `0000` | tout à zéro |
| 033B | 1 | `00` | tout à zéro |
| 033C | 1 | `00` | tout à zéro |
| 033D | 2 | `0000` | tout à zéro |
| 033E | 1 | `00` | tout à zéro |
| 033F | 1 | `00` | tout à zéro |
| 0341 | 1 | `00` | tout à zéro |
| 0342 | 1 | `00` | tout à zéro |
| 0343 | 1 | `01` |  |
| 0344 | 1 | `00` | tout à zéro |
| 0345 | 1 | `01` |  |
| 0346 | 1 | `00` | tout à zéro |
| 0347 | 1 | `00` | tout à zéro |
| 0348 | 2 | `0000` | tout à zéro |
| 0349 | 1 | `00` | tout à zéro |
| 034C | 1 | `00` | tout à zéro |
| 034D | 1 | `00` | tout à zéro |
| 034F | 1 | `00` | tout à zéro |
| 0355 | 1 | `00` | tout à zéro |
| 0356 | 1 | `00` | tout à zéro |
| 0357 | 1 | `00` | tout à zéro |
| 0358 | 2 | `0000` | tout à zéro |
| 0359 | 4 | `000000E4` |  |
| 035A | 20 | `800000008000000080000000…` | table ou structure de 20 octets |
| 035B | 4 | `80040000` |  |
| 035C | 6 | `000120234302` |  |
| 035F | 1 | `00` | tout à zéro |
| 0361 | 1 | `00` | tout à zéro |
| 0362 | 2 | `0000` | tout à zéro |
| 0363 | 2 | `0000` | tout à zéro |
| 0364 | 2 | `0000` | tout à zéro |
| 0365 | 2 | `0000` | tout à zéro |
| 0366 | 2 | `0000` | tout à zéro |
| 0367 | 2 | `0000` | tout à zéro |
| 0368 | 2 | `0000` | tout à zéro |
| 0369 | 2 | `0000` | tout à zéro |
| 036A | 2 | `0000` | tout à zéro |
| 036B | 2 | `0000` | tout à zéro |
| 036C | 2 | `0000` | tout à zéro |
| 036D | 2 | `0000` | tout à zéro |
| 036E | 2 | `0000` | tout à zéro |
| 036F | 2 | `0000` | tout à zéro |
| 0370 | 2 | `0000` | tout à zéro |
| 0371 | 2 | `0000` | tout à zéro |
| 0372 | 2 | `0000` | tout à zéro |
| 0373 | 2 | `0000` | tout à zéro |
| 0374 | 2 | `0000` | tout à zéro |
| 0375 | 2 | `0000` | tout à zéro |
| 0376 | 2 | `0000` | tout à zéro |
| 0377 | 2 | `0000` | tout à zéro |
| 0378 | 2 | `0000` | tout à zéro |
| 0379 | 2 | `0000` | tout à zéro |
| 037A | 2 | `0000` | tout à zéro |
| 0381 | 1 | `00` | tout à zéro |
| 0382 | 2 | `0000` | tout à zéro |
| 0383 | 2 | `0000` | tout à zéro |
| 0384 | 1 | `06` |  |
| 0385 | 2 | `0000` | tout à zéro |
| 0386 | 1 | `00` | tout à zéro |
| 0387 | 1 | `02` |  |
| 0388 | 1 | `00` | tout à zéro |
| 0389 | 1 | `00` | tout à zéro |
| 038B | 4 | `00000000` | tout à zéro |
| 038C | 4 | `00000000` | tout à zéro |
| 038D | 4 | `00000000` | tout à zéro |
| 038E | 2 | `03EC` |  |
| 038F | 2 | `0064` |  |
| 0390 | 2 | `0000` | tout à zéro |
| 0391 | 2 | `0040` |  |
| 0392 | 1 | `00` | tout à zéro |
| 0393 | 2 | `001D` |  |
| 0394 | 2 | `07D0` |  |
| 0395 | 2 | `0000` | tout à zéro |
| 0396 | 2 | `FFFF` | tout à 0xFF |
| 0397 | 4 | `00000000` | tout à zéro |
| 039C | 1 | `00` | tout à zéro |
| 039E | 1 | `01` |  |
| 039F | 2 | `0350` |  |
| 03A1 | 2 | `0000` | tout à zéro |
| 03A2 | 2 | `0000` | tout à zéro |
| 03A3 | 2 | `0000` | tout à zéro |
| 03A5 | 2 | `0000` | tout à zéro |
| 03D3 | 1 | `01` |  |
| 03D5 | 1 | `00` | tout à zéro |
| 03DB | 2 | `8006` |  |
| 03DC | 42 | `000002B9000005B300000000…` | table ou structure de 42 octets |
| 03DD | 42 | `000000BA0000016C00000000…` | table ou structure de 42 octets |
| 03DE | 84 | `80000000800039D880000000…` | table ou structure de 84 octets |
| 03DF | 84 | `800000008000134980000000…` | table ou structure de 84 octets |
| 03E1 | 1 | `00` | tout à zéro |
| 03E2 | 1 | `00` | tout à zéro |
| 03E3 | 1 | `00` | tout à zéro |
| 03E4 | 1 | `00` | tout à zéro |
| 03E5 | 1 | `00` | tout à zéro |
| 03E6 | 1 | `00` | tout à zéro |
| 03E7 | 1 | `00` | tout à zéro |
| 03E8 | 1 | `00` | tout à zéro |
| 03E9 | 1 | `00` | tout à zéro |
| 03EA | 1 | `00` | tout à zéro |
| 03EB | 1 | `00` | tout à zéro |
| 03EC | 1 | `00` | tout à zéro |
| 03ED | 1 | `00` | tout à zéro |
| 03EE | 1 | `00` | tout à zéro |
| 03EF | 1 | `00` | tout à zéro |
| 03F0 | 1 | `00` | tout à zéro |
| 03F1 | 1 | `00` | tout à zéro |
| 03F2 | 1 | `00` | tout à zéro |
| 03F3 | 1 | `00` | tout à zéro |
| 03F4 | 2 | `0000` | tout à zéro |
| 03F5 | 1 | `01` |  |
| 03F6 | 1 | `00` | tout à zéro |
| 03F7 | 1 | `01` |  |
| 03F8 | 1 | `00` | tout à zéro |
| 03F9 | 1 | `00` | tout à zéro |
| 03FA | 1 | `00` | tout à zéro |
| 03FB | 1 | `00` | tout à zéro |
| 03FC | 1 | `00` | tout à zéro |
| 03FD | 1 | `00` | tout à zéro |
| 03FE | 1 | `00` | tout à zéro |
| 03FF | 1 | `00` | tout à zéro |
| 0401 | 1 | `0A` |  |
| 0402 | 1 | `00` | tout à zéro |
| 0403 | 1 | `00` | tout à zéro |
| 0404 | 1 | `00` | tout à zéro |
| 0405 | 1 | `00` | tout à zéro |
| 0406 | 1 | `00` | tout à zéro |
| 0407 | 1 | `00` | tout à zéro |
| 0408 | 1 | `00` | tout à zéro |
| 0409 | 46 | `000000000000000000000000…` | table ou structure de 46 octets |
| 040A | 1 | `00` | tout à zéro |
| 040B | 1 | `03` |  |
| 040C | 24 | `800000008000000080000000…` | table ou structure de 24 octets |
| 040D | 8 | `AC521B0000000000` |  |
| 040E | 1 | `06` |  |
| 040F | 1 | `00` | tout à zéro |
| 0410 | 1 | `00` | tout à zéro |
| 0419 | 28 | `800000008000000080003B6E…` | table ou structure de 28 octets |
| 041B | 8 | `3F3F3F3F3F3F3F3F` |  |
| 041C | 2 | `0000` | tout à zéro |
| 0430 | 4 | `801FE3D7` |  |
| 0431 | 2 | `0000` | tout à zéro |
| 0432 | 4 | `8003EFC5` |  |
| 0433 | 4 | `00000F70` |  |
| 0434 | 4 | `80000000` |  |
| 0435 | 4 | `00000000` | tout à zéro |
| 0436 | 4 | `80000000` |  |
| 0437 | 4 | `00000000` | tout à zéro |
| 0438 | 4 | `80000000` |  |
| 0439 | 4 | `00000000` | tout à zéro |
| 043B | 4 | `FF800001` |  |
| 043C | 4 | `00000000` | tout à zéro |
| 043D | 4 | `FFFC2F70` |  |
| 043E | 4 | `00000000` | tout à zéro |
| 043F | 4 | `FFFC2F70` |  |
| 0441 | 2 | `0000` | tout à zéro |
| 0442 | 1 | `01` |  |
| 0445 | 1 | `00` | tout à zéro |
| 0447 | 1 | `00` | tout à zéro |
| 045F | 2 | `0240` |  |
| 1086 | 1 | `00` | tout à zéro |
| 1087 | 2 | `FFFF` | tout à 0xFF |
| 10D4 | 2 | `0DAC` |  |
| 1153 | 2 | `124F` | varie entre deux lectures |
| 11C8 | 2 | `0000` | tout à zéro |
| 11CD | 1 | `00` | tout à zéro |
| 11F4 | 1 | `00` | tout à zéro |
| 123F | 1 | `00` | tout à zéro |
| 1243 | 4 | `80001CC5` |  |
| 1244 | 4 | `80000000` |  |
| 1245 | 4 | `80000000` |  |
| 1246 | 4 | `80000000` |  |
| 3006 | 1 | `00` | tout à zéro |
| 3007 | 1 | `00` | tout à zéro |
| 3011 | 1 | `80` |  |
| 3031 | 1 | `00` | tout à zéro |
| 303B | 1 | `01` |  |
| 303C | 1 | `00` | tout à zéro |
| 3041 | 1 | `00` | tout à zéro |
| 3042 | 2 | `00C2` |  |
| 3043 | 1 | `01` |  |
| 3044 | 1 | `00` | tout à zéro |
| 3045 | 1 | `00` | tout à zéro |
| 3046 | 1 | `01` |  |
| 3047 | 1 | `00` | tout à zéro |
| 3048 | 2 | `0000` | tout à zéro |
| 3049 | 2 | `0000` | tout à zéro |
| 304A | 1 | `00` | tout à zéro |
| 304B | 1 | `01` |  |
| 304D | 1 | `01` |  |
| 304E | 2 | `00E8` |  |
| 304F | 1 | `00` | tout à zéro |
| 3050 | 1 | `01` |  |
| 3051 | 1 | `00` | tout à zéro |
| 3052 | 1 | `01` |  |
| 3053 | 1 | `03` |  |
| 3054 | 1 | `07` |  |
| 3055 | 1 | `1A` |  |
| 3056 | 1 | `05` |  |
| 3057 | 1 | `03` |  |
| 3058 | 1 | `01` |  |
| 3059 | 1 | `00` | tout à zéro |
| 305A | 1 | `01` |  |
| 305B | 1 | `00` | tout à zéro |
| 305C | 1 | `01` |  |
| 305D | 1 | `01` |  |
| 305E | 1 | `03` |  |
| 305F | 2 | `0023` |  |
| 3066 | 2 | `0000` | tout à zéro |
| 306F | 10 | `00000000000000000000` | tout à zéro |
| 3071 | 1 | `0F` |  |
| 3072 | 1 | `F2` |  |
| 3073 | 1 | `00` | tout à zéro |
| 3074 | 1 | `7F` |  |
| 3075 | 2 | `AAA9` |  |
| 3076 | 1 | `01` |  |
| 3077 | 1 | `00` | tout à zéro |
| 3078 | 1 | `00` | tout à zéro |
| 3079 | 1 | `00` | tout à zéro |
| 307A | 1 | `00` | tout à zéro |
| 307B | 1 | `00` | tout à zéro |
| 307C | 1 | `00` | tout à zéro |
| 307D | 1 | `00` | tout à zéro |
| 307E | 1 | `00` | tout à zéro |
| 307F | 1 | `00` | tout à zéro |
| 3081 | 1 | `00` | tout à zéro |
| 3082 | 1 | `00` | tout à zéro |
| 3083 | 1 | `01` |  |
| 3084 | 1 | `00` | tout à zéro |
| 3085 | 1 | `00` | tout à zéro |
| 3086 | 1 | `00` | tout à zéro |
| 3087 | 1 | `01` |  |
| 3088 | 1 | `00` | tout à zéro |
| 3089 | 1 | `01` |  |
| 308A | 1 | `00` | tout à zéro |
| 308B | 1 | `00` | tout à zéro |
| 308C | 1 | `23` |  |
| 308D | 10 | `01010101010101080302` | table ou structure de 10 octets |
| 308E | 1 | `00` | tout à zéro |
| 308F | 2 | `0000` | tout à zéro |
| 3091 | 1 | `01` |  |
| 3092 | 1 | `01` |  |
| 3094 | 1 | `00` | tout à zéro |
| 3095 | 1 | `00` | tout à zéro |
| 3096 | 1 | `00` | tout à zéro |
| 3097 | 1 | `01` |  |
| 3098 | 1 | `01` |  |
| 3099 | 1 | `00` | tout à zéro |
| 309A | 2 | `0000` | tout à zéro |
| 309B | 1 | `00` | tout à zéro |
| 309C | 1 | `01` |  |
| 309D | 1 | `12` |  |
| 309E | 1 | `00` | tout à zéro |
| 309F | 1 | `01` |  |
| 30A2 | 1 | `02` |  |
| 30A3 | 1 | `04` |  |
| 30A4 | 1 | `01` |  |
| 30A5 | 2 | `002C` |  |
| 30AE | 1 | `00` | tout à zéro |
| 30AF | 4 | `00000064` |  |
| 30B0 | 4 | `FFFFFF9C` |  |
| 30B1 | 4 | `00000064` |  |
| 30B2 | 1 | `27` |  |
| 30B5 | 1 | `03` |  |
| 30B7 | 2 | `0000` | tout à zéro |
| 30B8 | 1 | `01` |  |
| 30B9 | 1 | `01` |  |
| 30BA | 1 | `41` |  |
| 30BB | 2 | `0000` | tout à zéro |
| 30BC | 1 | `23` |  |
| 30BD | 16 | `800003E48000065580000674…` | table ou structure de 16 octets |
| 30BE | 1 | `01` |  |
| 30C4 | 10 | `01010101010102020000` | table ou structure de 10 octets |
| 30C7 | 2 | `0000` | tout à zéro |
| 30C8 | 2 | `0000` | tout à zéro |
| 30CB | 1 | `01` |  |
| 30CC | 1 | `01` |  |
| 30CE | 2 | `0000` | tout à zéro |
| 30CF | 2 | `000A` |  |
| 30D0 | 2 | `000A` |  |
| 30D1 | 1 | `00` | tout à zéro |
| 30D4 | 2 | `0000` | tout à zéro |
| 30D5 | 1 | `00` | tout à zéro |
| 30D6 | 1 | `00` | tout à zéro |
| 30DA | 2 | `0000` | tout à zéro |
| 30DC | 2 | `FFF6` | varie entre deux lectures |
| 30DF | 4 | `801FE647` |  |
| 30E1 | 1 | `01` |  |
| 30E2 | 4 | `801FE648` |  |
| 30E3 | 1 | `00` | tout à zéro |
| 30E4 | 1 | `00` | tout à zéro |
| 30E5 | 1 | `00` | tout à zéro |
| 30EE | 1 | `23` |  |
| 30EF | 1 | `01` |  |
| 30F0 | 1 | `00` | tout à zéro |
| 30F1 | 1 | `01` |  |
| 30F2 | 20 | `000000000000000000000000…` | tout à zéro |
| 30F3 | 80 | `000000000000000000000000…` | tout à zéro |
| 30F4 | 20 | `000000000000000000000000…` | tout à zéro |
| 30F5 | 20 | `000000000000000000000000…` | tout à zéro |
| 30F6 | 20 | `030000000000000000000000…` | table ou structure de 20 octets |
| 30F7 | 20 | `000000000000000000000000…` | tout à zéro |
| 30FB | 40 | `000000000000000000000000…` | tout à zéro |
| 30FC | 20 | `000000000000000000000000…` | tout à zéro |
| 30FD | 20 | `000000000000000000000000…` | tout à zéro |
| 30FE | 20 | `000000000000000000000000…` | tout à zéro |
| 30FF | 20 | `010000000000000000000000…` | table ou structure de 20 octets |
| 3101 | 20 | `010000000000000000000000…` | table ou structure de 20 octets |
| 3102 | 20 | `000000000000000000000000…` | tout à zéro |
| 3103 | 20 | `040000000000000000000000…` | table ou structure de 20 octets |
| 3104 | 20 | `040000000000000000000000…` | table ou structure de 20 octets |
| 3105 | 20 | `000000000000000000000000…` | tout à zéro |
| 3106 | 20 | `060000000000000000000000…` | table ou structure de 20 octets |
| 3107 | 20 | `0A0000000000000000000000…` | table ou structure de 20 octets |
| 3108 | 40 | `07EA00000000000000000000…` | table ou structure de 40 octets |
| 3109 | 20 | `050000000000000000000000…` | table ou structure de 20 octets |
| 310A | 40 | `027401900190019001900190…` | table ou structure de 40 octets |
| 310B | 40 | `000000000000000000000000…` | tout à zéro |
| 310C | 40 | `000000000000000000000000…` | tout à zéro |
| 310D | 40 | `000000000000000000000000…` | tout à zéro |
| 310E | 40 | `0C8000000000000000000000…` | table ou structure de 40 octets |
| 310F | 40 | `101800000000000000000000…` | table ou structure de 40 octets |
| 3110 | 40 | `000000000000000000000000…` | tout à zéro |
| 3111 | 40 | `027401900190019001900190…` | table ou structure de 40 octets |
| 3112 | 40 | `076700000000000000000000…` | table ou structure de 40 octets |
| 3113 | 40 | `008600000000000000000000…` | table ou structure de 40 octets |
| 3114 | 40 | `034602580258025802580258…` | table ou structure de 40 octets |
| 3115 | 20 | `090000000000000000000000…` | table ou structure de 20 octets |
| 3116 | 40 | `0E2100000000000000000000…` | table ou structure de 40 octets |
| 3117 | 40 | `0E1900000000000000000000…` | table ou structure de 40 octets |
| 3118 | 40 | `1A9000000000000000000000…` | table ou structure de 40 octets |
| 3119 | 40 | `FFFB00000000000000000000…` | table ou structure de 40 octets |
| 311A | 40 | `1A1200000000000000000000…` | table ou structure de 40 octets |
| 311B | 40 | `1A7D00000000000000000000…` | table ou structure de 40 octets |
| 311C | 40 | `1A1200000000000000000000…` | table ou structure de 40 octets |
| 311D | 20 | `330000000000000000000000…` | table ou structure de 20 octets |
| 311E | 40 | `000000000000000000000000…` | tout à zéro |
| 311F | 40 | `000000000000000000000000…` | tout à zéro |
| 3121 | 80 | `800002788000000080000000…` | table ou structure de 80 octets |
| 3122 | 40 | `000000000000000000000000…` | tout à zéro |
| 3123 | 40 | `000000000000000000000000…` | tout à zéro |
| 3124 | 40 | `000000000000000000000000…` | tout à zéro |
| 3125 | 160 | `800000008000000080000000…` | table ou structure de 160 octets |
| 3126 | 20 | `030000000000000000000000…` | table ou structure de 20 octets |
| 3127 | 40 | `000000000000000000000000…` | tout à zéro |
| 3128 | 40 | `000000000000000000000000…` | tout à zéro |
| 3129 | 40 | `000000000000000000000000…` | tout à zéro |
| 312A | 80 | `000000000000000000000000…` | tout à zéro |
| 312B | 160 | `800000008000000080000000…` | table ou structure de 160 octets |
| 312C | 160 | `800000008000000080000000…` | table ou structure de 160 octets |
| 312D | 80 | `019001900190019001900190…` | table ou structure de 80 octets |
| 312E | 80 | `000000000000000000000000…` | tout à zéro |
| 312F | 80 | `019001900190019001900190…` | table ou structure de 80 octets |
| 3130 | 80 | `000000000000000000000000…` | tout à zéro |
| 3131 | 80 | `000000000000000000000000…` | tout à zéro |
| 3132 | 80 | `025802580258025802580258…` | table ou structure de 80 octets |
| 3133 | 40 | `000000000000000000000000…` | tout à zéro |
| 3134 | 80 | `000000000000000000000000…` | tout à zéro |
| 3135 | 80 | `000000000000000000000000…` | tout à zéro |
| 3136 | 80 | `000000000000000000000000…` | tout à zéro |
| 3137 | 80 | `000000000000000000000000…` | tout à zéro |
| 3138 | 80 | `000000000000000000000000…` | tout à zéro |
| 3139 | 80 | `000000000000000000000000…` | tout à zéro |
| 313A | 80 | `000000000000000000000000…` | tout à zéro |
| 313B | 80 | `000000000000000000000000…` | tout à zéro |
| 313C | 40 | `000000000000000000000000…` | tout à zéro |
| 313D | 80 | `000000000000000000000000…` | tout à zéro |
| 313E | 80 | `000000000000000000000000…` | tout à zéro |
| 313F | 160 | `800000008000000080000000…` | table ou structure de 160 octets |
| 3141 | 1 | `00` | tout à zéro |
| 3142 | 2 | `0000` | tout à zéro |
| 3144 | 1 | `00` | tout à zéro |
| 3146 | 3 | `800000…` | réponse tronquée, à relire |
| 3147 | 80 | `800000008000000080000000…` | table ou structure de 80 octets |
| 3148 | 80 | `80017C798000000080000000…` | table ou structure de 80 octets |
| 314A | 1 | `14` |  |
| 314B | 2 | `0000` | tout à zéro |
| 314D | 80 | `000017700000000000000000…` | table ou structure de 80 octets |
| 314E | 1 | `03` |  |
| 314F | 1 | `00` | tout à zéro |
| 3150 | 4 | `0000017B` |  |
| 3151 | 2 | `008D` |  |
| 3152 | 1 | `64` |  |
| 3153 | 1 | `63` |  |
| 3154 | 2 | `0000` | tout à zéro |
| 3155 | 4 | `000825F0` |  |
| 3156 | 2 | `0063` |  |
| 3157 | 1 | `01` |  |
| 3158 | 1 | `01` |  |
| 3159 | 1 | `01` |  |
| 315A | 1 | `00` | tout à zéro |
| 315B | 1 | `00` | tout à zéro |
| 315C | 1 | `00` | tout à zéro |
| 315D | 1 | `01` |  |
| 315E | 1 | `00` | tout à zéro |
| 315F | 1 | `00` | tout à zéro |
| 3161 | 1 | `00` | tout à zéro |
| 3162 | 1 | `00` | tout à zéro |
| 3163 | 1 | `00` | tout à zéro |
| 3164 | 1 | `00` | tout à zéro |
| 3165 | 1 | `00` | tout à zéro |
| 3166 | 1 | `00` | tout à zéro |
| 3167 | 1 | `00` | tout à zéro |
| 3168 | 1 | `00` | tout à zéro |
| 3169 | 1 | `00` | tout à zéro |
| 316A | 1 | `00` | tout à zéro |
| 316B | 1 | `01` |  |
| 316C | 1 | `01` |  |
| 316D | 1 | `00` | tout à zéro |
| 316F | 1 | `20` |  |
| 3170 | 1 | `01` |  |
| 3171 | 4 | `00000000` | tout à zéro |
| 3172 | 4 | `00000000` | tout à zéro |
| 3173 | 4 | `00000037` |  |
| 3174 | 4 | `00000037` |  |
| 3177 | 1 | `00` | tout à zéro |
| 3178 | 1 | `00` | tout à zéro |
| 3179 | 80 | `000000000000000000000000…` | tout à zéro |
| 317A | 10 | `00000000000000000000` | tout à zéro |
| 317B | 10 | `00000000000000000000` | tout à zéro |
| 317C | 10 | `00000000000000000000` | tout à zéro |
| 317D | 10 | `00000000000000000000` | tout à zéro |
| 317E | 10 | `0FA00FA00FA00FA00FA0` | table ou structure de 10 octets |
| 317F | 10 | `0FA00FA00FA00FA00FA0` | table ou structure de 10 octets |
| 3181 | 10 | `0FA00FA00FA00FA00FA0` | table ou structure de 10 octets |
| 3182 | 20 | `000000000000000000000000…` | tout à zéro |
| 3183 | 5 | `0000000000` | tout à zéro |
| 3184 | 5 | `0000000000` | tout à zéro |
| 3185 | 1 | `02` |  |
| 3186 | 1 | `14` |  |
| 318A | 4 | `801FE9A1` |  |
| 318B | 4 | `801FEB18` |  |
| 3190 | 2 | `0000` | tout à zéro |
| 3191 | 2 | `0000` | tout à zéro |
| 3192 | 2 | `0000` | tout à zéro |
| 3193 | 4 | `00000000` | tout à zéro |
| 3194 | 4 | `00000000` | tout à zéro |
| 3195 | 2 | `0000` | tout à zéro |
| 3196 | 4 | `00000000` | tout à zéro |
| 3197 | 1 | `00` | tout à zéro |
| 3198 | 1 | `01` |  |
| 3199 | 1 | `00` | tout à zéro |
| 319A | 1 | `00` | tout à zéro |
| 319B | 1 | `00` | tout à zéro |
| 319C | 1 | `00` | tout à zéro |
| 319D | 1 | `00` | tout à zéro |
| 319E | 1 | `00` | tout à zéro |
| 319F | 1 | `00` | tout à zéro |
| 31A1 | 1 | `00` | tout à zéro |
| 31A2 | 4 | `80040000` |  |
| 31A3 | 4 | `80000000` |  |
| 31A4 | 4 | `80040000` |  |
| 31A5 | 4 | `00000000` | tout à zéro |
| 31A7 | 1 | `01` |  |
| 31A8 | 20 | `040000000000000000000000…` | table ou structure de 20 octets |
| 31A9 | 20 | `140000000000000000000000…` | table ou structure de 20 octets |
| 31AA | 5 | `0000000000` | tout à zéro |
| 31AB | 10 | `00000000000000000000` | tout à zéro |
| 31B3 | 2 | `0000` | tout à zéro |
| 31C2 | 1 | `00` | tout à zéro |
| 31C4 | 1 | `00` | tout à zéro |
| 31CB | 1 | `D0` |  |
| 31CE | 2 | `03E8` |  |
| 31D0 | 1 | `00` | tout à zéro |
| 31D2 | 1 | `01` |  |
| 31D3 | 4 | `8B424A10` |  |
| 31D4 | 4 | `9C70E700` |  |
| 31D5 | 4 | `8777CBE8` |  |
| 31D6 | 4 | `8026F4A8` |  |
| 31D7 | 2 | `0000` | tout à zéro |
| 31D8 | 2 | `024D` |  |
| 31D9 | 4 | `80000114` |  |
| 31E9 | 4 | `80000000` |  |
| 31EA | 4 | `0000039B` |  |
| 31EB | 4 | `00000000` | tout à zéro |
| 31EC | 1 | `00` | tout à zéro |
| 31ED | 2 | `0000` | tout à zéro |
| 31F9 | 2 | `0000` | tout à zéro |
| 3236 | 1 | `03` |  |
| 3481 | 2 | `07FF` |  |
| 5001 | 2 | `0000` | tout à zéro |
| 5002 | 10 | `01010101010101010101` | table ou structure de 10 octets |
| 5005 | 20 | `0001000400040004000B0004…` | table ou structure de 20 octets |
| 5006 | 20 | `001D00320011003900190021…` | table ou structure de 20 octets |
| 5007 | 20 | `0007000700070007000B0007…` | table ou structure de 20 octets |
| 5008 | 10 | `00000000000000000101` | table ou structure de 10 octets |
| 5009 | 20 | `00000090000500B3005C0014…` | table ou structure de 20 octets |
| 500A | 20 | `000100000000000000000000…` | table ou structure de 20 octets |
| 500B | 1 | `00` | tout à zéro |
| 500C | 1 | `00` | tout à zéro |
| 500D | 1 | `00` | tout à zéro |
| 500E | 1 | `00` | tout à zéro |
| 500F | 1 | `00` | tout à zéro |
| 5010 | 1 | `00` | tout à zéro |
| 5011 | 1 | `00` | tout à zéro |
| 5013 | 1 | `00` | tout à zéro |
| 5014 | 1 | `00` | tout à zéro |
| 5015 | 1 | `00` | tout à zéro |
| 5016 | 1 | `00` | tout à zéro |
| 5017 | 1 | `00` | tout à zéro |
| 5018 | 1 | `00` | tout à zéro |
| 5019 | 1 | `00` | tout à zéro |
| 501A | 1 | `00` | tout à zéro |
| 501B | 1 | `01` |  |
| 501D | 1 | `00` | tout à zéro |
| 5021 | 2 | `5AA0` |  |
| 5022 | 2 | `019C` |  |
| 5023 | 2 | `4E20` |  |
| 5024 | 2 | `0000` | tout à zéro |
| 5028 | 2 | `0000` | tout à zéro |
| 5029 | 2 | `0000` | tout à zéro |
| 502A | 2 | `0000` | tout à zéro |
| 502B | 2 | `0000` | tout à zéro |
| 502C | 2 | `0007` |  |
| 502D | 2 | `004A` |  |
| 5038 | 1 | `01` |  |
| 506F | 1 | `01` |  |
| 7028 | 1 | `01` |  |
| 7029 | 1 | `00` | tout à zéro |
| A147 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| A148 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| A149 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| A14A | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| A152 | 3 | `000001…` | réponse tronquée, à relire |
| A159 | 3 | `590001…` | réponse tronquée, à relire |
| A163 | 3 | `630003…` | réponse tronquée, à relire |
| A165 | 3 | `650001…` | réponse tronquée, à relire |
| A167 | 3 | `670001…` | réponse tronquée, à relire |
| A168 | 3 | `680001…` | réponse tronquée, à relire |
| A16A | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| A16B | 3 | `6B0001…` | réponse tronquée, à relire |
| E107 | 4 | `0000001F` |  |
| E108 | 2 | `0A14` |  |
| E109 | 2 | `2710` |  |
| E10A | 2 | `0298` |  |
| E10B | 1 | `00` | tout à zéro |
| E10D | 2 | `0DAB` |  |
| E10E | 2 | `0000` | tout à zéro |
| E10F | 2 | `0010` |  |
| E110 | 1 | `00` | tout à zéro |
| E111 | 2 | `0E10` |  |
| E112 | 1 | `03` |  |
| E113 | 1 | `01` |  |
| E114 | 1 | `02` |  |
| E115 | 1 | `01` |  |
| E116 | 1 | `02` |  |
| E117 | 1 | `01` |  |
| E118 | 1 | `01` |  |
| E119 | 1 | `02` |  |
| E11A | 1 | `01` |  |
| E11B | 2 | `0FD5` | varie entre deux lectures |
| E11D | 2 | `0000` | tout à zéro |
| E11E | 2 | `2710` |  |
| E11F | 2 | `2710` |  |
| E125 | 2 | `0CF3` |  |
| E126 | 2 | `170A` |  |
| E127 | 2 | `1084` |  |
| E12B | 2 | `17F5` |  |
| E12C | 2 | `0DA1` |  |
| E12D | 2 | `1261` |  |
| E131 | 2 | `14FE` |  |
| E132 | 2 | `1E89` |  |
| E133 | 2 | `0B96` |  |
| E137 | 3 | `100000…` | réponse tronquée, à relire |
| E138 | 1 | `05` |  |
| E139 | 2 | `0000` | tout à zéro |
| E13A | 1 | `01` |  |
| E13B | 4 | `001232B8` | varie entre deux lectures |
| E13C | 4 | `0009693D` |  |
| E13D | 2 | `5897` |  |
| E13E | 2 | `5897` |  |
| E13F | 2 | `5879` | varie entre deux lectures |
| E140 | 2 | `5897` | varie entre deux lectures |
| E141 | 4 | `00004E20` |  |
| E142 | 2 | `3056` | varie entre deux lectures |
| E143 | 2 | `5867` |  |
| E144 | 2 | `5867` | varie entre deux lectures |
| E145 | 2 | `2E24` | varie entre deux lectures |
| E146 | 2 | `2000` |  |
| E147 | 2 | `2710` |  |
| E148 | 2 | `0000` | tout à zéro |
| E149 | 2 | `2710` |  |
| E14A | 1 | `00` | tout à zéro |
| E14B | 2 | `0000` | tout à zéro |
| E14C | 2 | `0000` | tout à zéro |
| E14D | 1 | `01` |  |
| E14E | 2 | `0000` | tout à zéro |
| E14F | 2 | `0000` | tout à zéro |
| E150 | 1 | `01` |  |
| E151 | 2 | `0000` | tout à zéro |
| E152 | 2 | `0000` | tout à zéro |
| E153 | 2 | `0000` | tout à zéro |
| E154 | 2 | `0000` | tout à zéro |
| E155 | 2 | `0000` | tout à zéro |
| E156 | 2 | `0000` | tout à zéro |
| E157 | 2 | `251B` |  |
| E158 | 2 | `0000` | tout à zéro |
| E159 | 2 | `0000` | tout à zéro |
| E15A | 4 | `00000000` | tout à zéro |
| E15B | 2 | `0000` | tout à zéro |
| E15C | 2 | `0000` | tout à zéro |
| E15D | 2 | `0000` | tout à zéro |
| E15E | 1 | `01` |  |
| E15F | 1 | `01` |  |
| E160 | 1 | `01` |  |
| E161 | 1 | `01` |  |
| E162 | 1 | `00` | tout à zéro |
| E163 | 1 | `00` | tout à zéro |
| E164 | 1 | `00` | tout à zéro |
| E166 | 1 | `00` | tout à zéro |
| E168 | 1 | `00` | tout à zéro |
| E169 | 1 | `00` | tout à zéro |
| E16A | 1 | `01` |  |
| E16B | 1 | `01` |  |
| E16C | 1 | `00` | tout à zéro |
| E16D | 2 | `0000` | tout à zéro |
| E16E | 2 | `2710` |  |
| E16F | 1 | `00` | tout à zéro |
| E170 | 1 | `00` | tout à zéro |
| E171 | 2 | `0000` | tout à zéro |
| E172 | 2 | `0000` | tout à zéro |
| E173 | 2 | `0000` | tout à zéro |
| E174 | 2 | `0000` | tout à zéro |
| E175 | 2 | `0000` | tout à zéro |
| E176 | 2 | `27C6` |  |
| E177 | 1 | `01` |  |
| E178 | 1 | `00` | tout à zéro |
| E17A | 2 | `1D1D` | varie entre deux lectures |
| E17B | 2 | `1D30` | varie entre deux lectures |
| E17D | 2 | `1D2A` | varie entre deux lectures |
| E180 | 2 | `0000` | tout à zéro |
| E181 | 1 | `01` |  |
| E182 | 1 | `00` | tout à zéro |
| E183 | 2 | `0000` | tout à zéro |
| E184 | 1 | `00` | tout à zéro |
| E185 | 2 | `4050` | varie entre deux lectures |
| E186 | 2 | `0000` | tout à zéro |
| E187 | 2 | `0A6F` | varie entre deux lectures |
| E18C | 36 | `000000000000000000000000…` | tout à zéro |
| E18D | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| E18E | 192 | `000000000000000000000000…` | tout à zéro |
| E18F | 104 | `000000000000000000000000…` | tout à zéro |
| E190 | 36 | `000000000000000000000000…` | tout à zéro |
| E191 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| E192 | 192 | `000000000000000000000000…` | tout à zéro |
| E193 | 104 | `000000000000000000000000…` | tout à zéro |
| F054 | 6 | `000000000000` | tout à zéro |
| F062 | 1 | `FF` | tout à 0xFF |
| F075 | 20 | `484556432020202020202020…` | ASCII « HEVC » |
| F080 | 75 | `32333744333231303152002A…` | table ou structure de 75 octets |
| F0AA | 6 | `FFFF00000000` |  |
| F0AB | 6 | `03E700000000` |  |
| FD00 | 3 | `673952…` | réponse tronquée, à relire |
| FD01 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
| FD02 | 3 | `52B7BE…` | réponse tronquée, à relire |
| FD03 | 3 | `83CFE7…` | réponse tronquée, à relire |
| FD04 | 3 | `95EBD1…` | réponse tronquée, à relire |
