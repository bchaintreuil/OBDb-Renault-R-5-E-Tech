# ECU 0xDD : Chargeur embarqué + DC/DC (BCCM-B+ChargerCtrl)

Requête `18DADDF1`, réponse `18DAF1DD`, service 22. Fournisseur ou base de diagnostic : EVTECH (RZJEVDCDC2).

133 PIDs répondent : 30 identifié, 9 probable fort (4-5), 12 probable moyen (3), 31 probable faible (1-2), 51 inconnu.

Colonnes : l'indice va de 1 (piste) à 5 (certain) ; la valeur brute est la dernière lecture du scan, coupée à 12 octets ; « varie » signale deux lectures différentes à quelques secondes d'écart.

## Identifiés (30)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| 3002 | 2 | `0DF6` | 5/5 | Tension HT (V) | raw/10 = 357.4 V | 357 V, comme le BMS ; varie entre deux lectures ; 344 à 345 V le 19/12/2026, comme la tension du Mode 01 |
| 3004 | 2 | `348D` | 5/5 | Tension de sortie DC/DC 12 V (V) | raw/1000 = 13.453 V | 13,45 V ; varie entre deux lectures ; 15,00 V en charge et 13,45 V sinon, comme la tension vue par l'adaptateur (19/12/2026) |
| 3032 | 2 | `0DF3` | 5/5 | Tension HT, 2e mesure (V) | raw/10 = 357.1 V | 357 V, comme le BMS ; varie entre deux lectures ; 344 à 345 V le 19/12/2026, comme la tension du Mode 01 |
| 5000 | 2 | `0900` | 5/5 | Tension secteur AC (V) | raw/10 = 230.4 V | 230,5 V, varie de 0,1 V entre deux lectures ; le propriétaire confirme que la voiture était branchée en AC ; varie entre deux lectures ; 222,0 V en charge, 0,7 V dès l'arrêt de la charge même câble branché (19/12/2026) |
| 5002 | 2 | `0900` | 5/5 | Tension secteur AC, 2e mesure (V) | raw/10 = 230.4 V | 230,6 V, voiture branchée en AC (confirmé) ; varie entre deux lectures ; 222,0 V en charge, 0,7 V dès l'arrêt de la charge même câble branché (19/12/2026) |
| 5008 | 2 | `0DED` | 5/5 | Tension HT vue par le chargeur (V) | raw/10 = 356.5 V | 356,5 V, comme le BMS ; 344 à 345 V le 19/12/2026, comme la tension du Mode 01 |
| 5024 | 2 | `01F4` | 5/5 | Fréquence secteur (Hz) | raw/10 = 50.0 Hz | 50,0 Hz, voiture branchée en AC (confirmé) ; 50,0 en charge, 0 sinon (19/12/2026) |
| 5036 | 2 | `0DEF` | 5/5 | Tension HT vue par le chargeur, 2e mesure (V) | raw/10 = 356.7 V | 356,7 V, comme le BMS ; 344 à 345 V le 19/12/2026, comme la tension du Mode 01 |
| DF01 | 32 | `000000000000000001800000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x01xx | 2 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DF03 | 32 | `C00000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x03xx | 2 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DF30 | 32 | `FF00F700F800FE0000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x30xx | 27 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DF50 | 32 | `FFF0FFFFFFC0FF0000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x50xx | 52 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFDF | 32 | `500000000000800000008000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xDFxx | 10 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFEC | 32 | `500000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xECxx | 6 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFEE | 32 | `200000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xEExx | 3 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFF0 | 32 | `0000F0000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xF0xx | 11 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFF1 | 32 | `000040004000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xF1xx | 17 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFFD | 32 | `700000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xFDxx | 3 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| F182 | 10 | `30303030303030303030` | 5/5 | applicationDataIdentification | 0000000000 | DID normalisé ISO 14229 |
| F187 | 10 | `32393630353432393052` | 5/5 | vehicleManufacturerSparePartNumber (référence pièce) | 296054290R | DID normalisé ISO 14229 |
| F188 | 10 | `32393645323735303252` | 5/5 | vehicleManufacturerECUSoftwareNumber | 296E27502R | DID normalisé ISO 14229 |
| F18A | 10 | `45565445434820202020` | 5/5 | systemSupplierIdentifier (fournisseur) | EVTECH | DID normalisé ISO 14229 |
| F18C | 20 | `(masqué : numéro de série)` | 5/5 | ECUSerialNumber | (masqué) | DID normalisé ISO 14229 |
| F18E | 10 | `3F3F3F3F3F3F3F3F3F3F` | 5/5 | vehicleManufacturerKitAssemblyPartNumber | ?????????? | DID normalisé ISO 14229 |
| F190 | 17 | `(masqué : VIN)` | 5/5 | VIN | (masqué) | DID normalisé ISO 14229 |
| F191 | 10 | `32393630353232313252` | 5/5 | vehicleManufacturerECUHardwareNumber | 296052212R | DID normalisé ISO 14229 |
| F194 | 10 | `44323030202020202020` | 5/5 | systemSupplierECUSoftwareNumber | D200 | DID normalisé ISO 14229 |
| F195 | 32 | `333037372020202020202020…` | 5/5 | systemSupplierECUSoftwareVersionNumber | 3077 | DID normalisé ISO 14229 |
| F196 | 10 | `484D4C47545858585858` | 5/5 | exhaustRegulationOrTypeApprovalNumber | HMLGTXXXXX | DID normalisé ISO 14229 |
| F197 | 32 | `323936303534323930520000…` | 5/5 | systemNameOrEngineType | 296054290R...................... | DID normalisé ISO 14229 |

## Signification probable (52)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| 3010 | 2 | `3431` | 4/5 | Tension 12 V (V) | raw/1000 = 13.361 V | 13,4 V ; varie entre deux lectures ; suit 223004 avec 0,1 à 0,3 V de moins (19/12/2026) |
| 3023 | 2 | `3365` | 4/5 | Tension 12 V (V) | raw/1000 = 13.157 V | 13,2 V ; suit 223004 avec 0,1 à 0,3 V de moins (19/12/2026) |
| 5032 | 2 | `00A0` | 4/5 | Courant AC maximal autorisé (A) | raw/10 = 16.0 A | 16,0 A, valeur usuelle d'une prise ou borne monophasée ; 16,0 A en charge sur une prise de 16 A, 0 débranché, 16,7 A câble branché en attente (19/12/2026) |
| F010 | 16 | `000000030102343239305254…` | 4/5 | Fingerprint (empreinte de programmation) | ......4290RT2613 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F011 | 10 | `525A4A45564443444332` | 4/5 | IndexSrvData (nom de la base diag du calculateur) | RZJEVDCDC2 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F012 | 10 | `32393645323735303252` | 4/5 | Numéro de logiciel constructeur (Ref C) | 296E27502R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A0 | 1 | `11` | 4/5 | diagnosticVersion (version de diagnostic) | 11 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A1 | 10 | `32393630353432393052` | 4/5 | Référence pièce (variante Nissan) | 296054290R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A2 | 10 | `32393630353432393052` | 4/5 | Référence du fichier de configuration | 296054290R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| 3005 | 2 | `010A` | 3/5 | Courant de sortie DC/DC 12 V (A) | raw/10 = 26.6 A | 26,5 A ; varie entre deux lectures ; 15 à 35 A le 19/12/2026, non recoupé |
| 5001 | 2 | `0084` | 3/5 | État du chargeur | 131 en charge, 133 arrêté ou débranché, 134 branché en attente, 132 transition | Relevés Car Scanner du 19/12/2026 : suit l'arrêt, le débranchement, le rebranchement et la reprise annoncés |
| 5009 | 2 | `0038` | 3/5 | Courant de sortie haute tension du chargeur (A) | raw/100 | Relevés Car Scanner du 19/12/2026 : 9,75 A quand la batterie reçoit 8,8 à 9,2 A ; 0,04 hors charge |
| 5011 | 2 | `762F` | 3/5 | Puissance de charge (W) | raw-30000 | Relevés Car Scanner du 19/12/2026 : 3 550 W pour 3,4 kW au tableau de bord ; 0 hors charge |
| 5015 | 1 | `01` | 3/5 | Charge en cours | 1 en charge, 0 sinon | Relevés Car Scanner du 19/12/2026 : suit l'arrêt et la reprise annoncés |
| 5020 | 1 | `01` | 3/5 | Charge en cours | 1 en charge, 0 sinon | Relevés Car Scanner du 19/12/2026 : suit l'arrêt et la reprise annoncés |
| F013 | 10 | `3F3F3F3F3F3F3F3F3F3F` | 3/5 | Secondary Operational Reference | ?????????? | Même DID nommé dans CanZE (ABS-VDC) |
| F0A0 | 1 | `00` | 3/5 | FOTA Status | 00 | Même DID nommé dans CanZE (LBC2) |
| F0A1 | 10 | `00440000000000000000` | 3/5 | FOTA_Resume flag and Address | .D........ | Même DID nommé dans CanZE (S-GW3) |
| F0A5 | 1 | `00` | 3/5 | FOTA cancel counter | 00 | Même DID nommé dans CanZE (LBC2) |
| F111 | 10 | `30303030303030303030` | 3/5 | VehicleManufacturerECUHardwareNumber_DAI | 0000000000 | Même DID nommé dans CanZE (ABS-VDC) |
| F121 | 20 | `303030303030303030303030…` | 3/5 | VehicleManufacturerECUSoftwareNumber_DAI | 00000000000000000000 | Même DID nommé dans CanZE (ABS-VDC) |
| 3015 | 2 | `010E` | 2/5 | État lié à la charge | 250 en charge, 270 sinon | Relevés Car Scanner du 19/12/2026 : suit l'arrêt et la reprise annoncés |
| 3020 | 1 | `34` | 2/5 | État lié à la charge | 132 en charge, 92 puis 52 à l'arrêt, 0 au rebranchement | Relevés Car Scanner du 19/12/2026 : l'ancienne piste « température » est écartée |
| 3021 | 1 | `74` | 2/5 | État lié à la charge | 133 en charge, 116 à l'arrêt, 100 au rebranchement | Relevés Car Scanner du 19/12/2026 : suit 223020 |
| 5005 | 2 | `802F` | 2/5 | Grandeur qui suit la charge | raw-32768 | Relevés Car Scanner du 19/12/2026 : 796 et 802 en charge, 0 sinon ; échelle inconnue |
| 5006 | 2 | `803E` | 2/5 | Grandeur qui suit la charge | raw-32768 | Relevés Car Scanner du 19/12/2026 : 796 et 802 en charge, 0 sinon ; échelle inconnue |
| 500B | 1 | `05` | 2/5 | État lié à la charge | 5 en charge, 3 sinon | Relevés Car Scanner du 19/12/2026 : suit l'arrêt et la reprise annoncés |
| 5017 | 2 | `01F4` | 2/5 | Fréquence nominale du secteur (Hz) | raw/10 = 50.0 Hz | 50,0 Hz, voiture branchée en AC (confirmé) ; valeur fixe, peut aussi être une consigne ; constant à 500 le 19/12/2026, y compris débranché : valeur nominale, pas une mesure |
| 5029 | 2 | `0809` | 2/5 | État lié à la charge | 2 206 en charge, 2 046 sinon | Relevés Car Scanner du 19/12/2026 : suit l'arrêt et la reprise annoncés |
| 5030 | 1 | `01` | 2/5 | État lié à la charge | 1 en charge, 4 sinon | Relevés Car Scanner du 19/12/2026 : suit l'arrêt et la reprise annoncés |
| EC01 | 32 | `000000000000000000800000…` | 2/5 | Bitmap de DIDs du bloc 0x01xx, autre attribut (écriture, contrôle d'E/S ?) | 1 bits à 1 | Même structure que DFxx |
| EC03 | 32 | `C00000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0x03xx, autre attribut (écriture, contrôle d'E/S ?) | 2 bits à 1 | Même structure que DFxx |
| ECDF | 32 | `500000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xDFxx, autre attribut (écriture, contrôle d'E/S ?) | 4 bits à 1 | Même structure que DFxx |
| ECF0 | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xF0xx, autre attribut (écriture, contrôle d'E/S ?) | 2 bits à 1 | Même structure que DFxx |
| ECF1 | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xF1xx, autre attribut (écriture, contrôle d'E/S ?) | 2 bits à 1 | Même structure que DFxx |
| ECFD | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xFDxx, autre attribut (écriture, contrôle d'E/S ?) | 0 bits à 1 | Même structure que DFxx |
| EE02 | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0x02xx, autre attribut (écriture, contrôle d'E/S ?) | 2 bits à 1 | Même structure que DFxx |
| EEDF | 32 | `200000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xDFxx, autre attribut (écriture, contrôle d'E/S ?) | 1 bits à 1 | Même structure que DFxx |
| EEFF | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xFFxx, autre attribut (écriture, contrôle d'E/S ?) | 0 bits à 1 | Même structure que DFxx |
| 3007 | 1 | `06` | 1/5 | État réinitialisé au branchement | 6, 3, 1, 1 en temps normal | Relevés Car Scanner du 19/12/2026 : passent par d'autres valeurs pendant 13 s au rebranchement du câble |
| 3022 | 2 | `030F` | 1/5 | Température DC/DC (°C) | raw/10-40 = 38.3 °C | 38 °C, proche de 3024 (raw-40 = 37 °C) ; varie entre deux lectures |
| 3024 | 1 | `4D` | 1/5 | Température DC/DC (°C) | raw-40 = 37 °C | 37 °C |
| 3030 | 1 | `03` | 1/5 | État réinitialisé au branchement | 6, 3, 1, 1 en temps normal | Relevés Car Scanner du 19/12/2026 : passent par d'autres valeurs pendant 13 s au rebranchement du câble |
| 3033 | 1 | `01` | 1/5 | État réinitialisé au branchement | 6, 3, 1, 1 en temps normal | Relevés Car Scanner du 19/12/2026 : passent par d'autres valeurs pendant 13 s au rebranchement du câble |
| 3034 | 1 | `01` | 1/5 | État réinitialisé au branchement | 6, 3, 1, 1 en temps normal | Relevés Car Scanner du 19/12/2026 : passent par d'autres valeurs pendant 13 s au rebranchement du câble |
| 5003 | 2 | `003A` | 1/5 | Grandeur qui suit la charge | raw | Relevés Car Scanner du 19/12/2026 : 56, 75, 7 100 et 7 530 en charge, proche de 0 sinon (22500A flotte) ; échelle inconnue |
| 5004 | 2 | `004D` | 1/5 | Grandeur qui suit la charge | raw | Relevés Car Scanner du 19/12/2026 : 56, 75, 7 100 et 7 530 en charge, proche de 0 sinon (22500A flotte) ; échelle inconnue |
| 500A | 2 | `1E42` | 1/5 | Grandeur qui suit la charge | raw | Relevés Car Scanner du 19/12/2026 : 56, 75, 7 100 et 7 530 en charge, proche de 0 sinon (22500A flotte) ; échelle inconnue |
| 5010 | 2 | `1CCF` | 1/5 | Grandeur qui suit la charge | raw | Relevés Car Scanner du 19/12/2026 : 56, 75, 7 100 et 7 530 en charge, proche de 0 sinon (22500A flotte) ; échelle inconnue |
| 5021 | 2 | `0308` | 1/5 | Température chargeur (°C) | raw/10-40 = 37.6 °C | 37 à 43 °C sur 5021 à 5023 ; varie entre deux lectures |
| 5022 | 2 | `0309` | 1/5 | Température chargeur (°C) | raw/10-40 = 37.7 °C | 37 à 43 °C sur 5021 à 5023 |
| 5023 | 2 | `0343` | 1/5 | Température chargeur (°C) | raw/10-40 = 43.5 °C | 37 à 43 °C sur 5021 à 5023 ; varie entre deux lectures |

## Inconnus (51)

| DID | Oct. | Valeur brute | Remarque |
|---|---|---|---|
| 0147 | 68 | `FF0400000400141004001410…` | table ou structure de 68 octets |
| 0148 | 1 | `00` | tout à zéro |
| 0300 | 1 | `FF` | tout à 0xFF |
| 0301 | 1 | `00` | tout à zéro |
| 3000 | 2 | `0000` | tout à zéro |
| 3001 | 2 | `02EB` |  |
| 3003 | 2 | `0088` |  |
| 3006 | 2 | `0E43` | constant à 3 650 le 19/12/2026 alors que le courant du convertisseur varie du simple au double : pas sa puissance de sortie |
| 3011 | 2 | `3446` | constant à 13 380 le 19/12/2026 alors que le réseau passe de 13,45 à 15,0 V : pas la tension du réseau 12 V |
| 3012 | 2 | `01E5` | varie entre deux lectures |
| 3013 | 2 | `00B0` | varie entre deux lectures |
| 3016 | 1 | `01` |  |
| 3017 | 1 | `00` | tout à zéro |
| 3031 | 1 | `73` |  |
| 3035 | 2 | `0A3C` | varie entre deux lectures |
| 3036 | 2 | `0315` | varie entre deux lectures |
| 5007 | 2 | `8007` |  |
| 5012 | 2 | `7530` |  |
| 5013 | 1 | `01` |  |
| 5014 | 1 | `00` | tout à zéro |
| 5016 | 1 | `00` | tout à zéro |
| 5018 | 2 | `0000` | tout à zéro |
| 5019 | 1 | `01` |  |
| 501A | 1 | `01` |  |
| 501B | 1 | `01` |  |
| 501C | 1 | `01` |  |
| 501D | 1 | `02` |  |
| 501E | 1 | `00` | tout à zéro |
| 501F | 1 | `28` |  |
| 5025 | 1 | `E6` |  |
| 5026 | 2 | `B972` | varie entre deux lectures |
| 5027 | 2 | `0000` | tout à zéro |
| 5028 | 2 | `0000` | tout à zéro |
| 5031 | 2 | `0000` | tout à zéro |
| 5033 | 1 | `00` | tout à zéro |
| 5034 | 1 | `00` | tout à zéro |
| 5035 | 1 | `0D` |  |
| 5037 | 2 | `0076` |  |
| 5070 | 5 | `335231354D` | ASCII « 3R15M » |
| 5071 | 5 | `334231304F` | ASCII « 3B10O » |
| 5072 | 5 | `325231364C` | ASCII « 2R16L » |
| 5073 | 5 | `3242313047` | ASCII « 2B10G » |
| 5074 | 5 | `3152313949` | ASCII « 1R19I » |
| 5075 | 5 | `3142313341` | ASCII « 1B13A » |
| F062 | 1 | `FF` | tout à 0xFF |
| F0A2 | 1 | `01` |  |
| F0AA | 6 | `03E600000000` |  |
| F0AB | 6 | `03E600000000` |  |
| FD01 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
| FD02 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
| FD03 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
