# ECU 0x98 : HVAC2, second calculateur thermique

Requête `18DA98F1`, réponse `18DAF198`, service 22. Fournisseur ou base de diagnostic : Denso probable (RDENSHVAC2).

82 PIDs répondent : 15 identifié, 8 probable fort (4-5), 1 probable moyen (3), 15 probable faible (1-2), 43 inconnu.

Colonnes : l'indice va de 1 (piste) à 5 (certain) ; la valeur brute est la dernière lecture du scan, coupée à 12 octets ; « varie » signale deux lectures différentes à quelques secondes d'écart.

## Identifiés (15)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| DF06 | 32 | `080000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x06xx | 1 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DF30 | 32 | `FFFFFF97FF00000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x30xx | 37 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFDF | 32 | `020000000000800000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xDFxx | 9 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFEE | 32 | `000000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xEExx | 1 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFF0 | 32 | `000060000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xF0xx | 5 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFF1 | 32 | `000000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xF1xx | 11 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DFFD | 32 | `800000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0xFDxx | 1 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| F187 | 10 | `32383532353930393152` | 5/5 | vehicleManufacturerSparePartNumber (référence pièce) | 285259091R | DID normalisé ISO 14229 |
| F188 | 10 | `30303030303030303030` | 5/5 | vehicleManufacturerECUSoftwareNumber | 0000000000 | DID normalisé ISO 14229 |
| F18A | 10 | `41343237202020202020` | 5/5 | systemSupplierIdentifier (fournisseur) | A427 | DID normalisé ISO 14229 |
| F18C | 20 | `(masqué : numéro de série)` | 5/5 | ECUSerialNumber | (masqué) | DID normalisé ISO 14229 |
| F190 | 17 | `(masqué : VIN)` | 5/5 | VIN | (masqué) | DID normalisé ISO 14229 |
| F191 | 10 | `3238354A393439393252` | 5/5 | vehicleManufacturerECUHardwareNumber | 285J94992R | DID normalisé ISO 14229 |
| F194 | 32 | `323735333135383933522020…` | 5/5 | systemSupplierECUSoftwareNumber | 275315893R | DID normalisé ISO 14229 |
| F195 | 32 | `383120202020202020202020…` | 5/5 | systemSupplierECUSoftwareVersionNumber | 81 | DID normalisé ISO 14229 |

## Signification probable (24)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| DFEC | 32 | `000000000000000000000000…` | 4/5 | Bitmap des DIDs du bloc 0xECxx | 1 annoncés, 3 ont répondu | Même structure que les bitmaps DFxx vérifiées ; écart avec le scan |
| DFED | 32 | `000000000000000000000000…` | 4/5 | Bitmap des DIDs du bloc 0xEDxx | 1 annoncés, 3 ont répondu | Même structure que les bitmaps DFxx vérifiées ; écart avec le scan |
| F011 | 10 | `5244454E534856414332` | 4/5 | IndexSrvData (nom de la base diag du calculateur) | RDENSHVAC2 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F012 | 10 | `32383532353930393152` | 4/5 | Numéro de logiciel constructeur (Ref C) | 285259091R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F0D1 | 1 | `00` | 4/5 | Nombre de cycles (compteur lié aux défauts) | 00 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A0 | 1 | `04` | 4/5 | diagnosticVersion (version de diagnostic) | 04 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A1 | 10 | `30303030303030303030` | 4/5 | Référence pièce (variante Nissan) | 0000000000 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A2 | 10 | `30303030303030303030` | 4/5 | Référence du fichier de configuration | 0000000000 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F0D0 | 3 | `8F5C28` | 3/5 | Mileage | 8F5C28 | Même DID nommé dans CanZE (AAU) |
| ECDF | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xDFxx, autre attribut (écriture, contrôle d'E/S ?) | 3 bits à 1 | Même structure que DFxx |
| ECF0 | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xF0xx, autre attribut (écriture, contrôle d'E/S ?) | 1 bits à 1 | Même structure que DFxx |
| ECF1 | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xF1xx, autre attribut (écriture, contrôle d'E/S ?) | 1 bits à 1 | Même structure que DFxx |
| ED06 | 32 | `080000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0x06xx, autre attribut (écriture, contrôle d'E/S ?) | 1 bits à 1 | Même structure que DFxx |
| ED30 | 32 | `F817F4913100000000000000…` | 2/5 | Bitmap de DIDs du bloc 0x30xx, autre attribut (écriture, contrôle d'E/S ?) | 20 bits à 1 | Même structure que DFxx |
| EDDF | 32 | `020000000000800000000000…` | 2/5 | Bitmap de DIDs du bloc 0xDFxx, autre attribut (écriture, contrôle d'E/S ?) | 2 bits à 1 | Même structure que DFxx |
| EEDF | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0xDFxx, autre attribut (écriture, contrôle d'E/S ?) | 1 bits à 1 | Même structure que DFxx |
| FE08 | 129 | `(masqué : VIN)` | 2/5 | Enregistrement de 129 octets contenant le VIN | (masqué) | VIN lisible dans la trame |
| FE09 | 129 | `0013090001000007D65F6400…` | 2/5 | Enregistrement de 129 octets contenant le kilométrage (octets 8 à 11, /100) | 0x0007D65F = 5136,31 km | Même valeur que le BMS 22925F |
| 3006 | 1 | `32` | 1/5 | Température (°C) | raw-40 = 10 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 3008 | 1 | `3A` | 1/5 | Température (°C) | raw-40 = 18 °C | 16 à 18 °C sur 3008, 3009, 300A et 301B, plage des températures relevées |
| 3009 | 1 | `39` | 1/5 | Température (°C) | raw-40 = 17 °C | 16 à 18 °C sur 3008, 3009, 300A et 301B, plage des températures relevées |
| 300A | 1 | `38` | 1/5 | Température (°C) | raw-40 = 16 °C | 16 à 18 °C sur 3008, 3009, 300A et 301B, plage des températures relevées |
| 301B | 1 | `39` | 1/5 | Température (°C) | raw-40 = 17 °C | 16 à 18 °C sur 3008, 3009, 300A et 301B, plage des températures relevées |
| 3026 | 1 | `3C` | 1/5 | Température (°C) | raw-40 = 20 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |

## Inconnus (43)

| DID | Oct. | Valeur brute | Remarque |
|---|---|---|---|
| 0604 | 1 | `00` | tout à zéro |
| 3000 | 1 | `08` |  |
| 3001 | 1 | `00` | tout à zéro |
| 3002 | 1 | `00` | tout à zéro |
| 3003 | 1 | `00` | tout à zéro |
| 3004 | 1 | `00` | tout à zéro |
| 3005 | 1 | `49` |  |
| 3007 | 1 | `45` |  |
| 300B | 1 | `00` | tout à zéro |
| 300C | 1 | `00` | tout à zéro |
| 300D | 1 | `C5` |  |
| 300E | 1 | `54` |  |
| 300F | 1 | `92` |  |
| 3010 | 1 | `72` |  |
| 3011 | 1 | `00` | tout à zéro |
| 3012 | 1 | `01` |  |
| 3013 | 1 | `00` | tout à zéro |
| 3014 | 1 | `01` |  |
| 3015 | 1 | `00` | tout à zéro |
| 3016 | 1 | `01` |  |
| 3017 | 1 | `00` | tout à zéro |
| 3018 | 1 | `01` |  |
| 301D | 1 | `00` | tout à zéro |
| 301E | 1 | `FF` | tout à 0xFF |
| 301F | 1 | `01` |  |
| 3020 | 1 | `01` |  |
| 3021 | 1 | `00` | tout à zéro |
| 3022 | 1 | `00` | tout à zéro |
| 3023 | 1 | `25` |  |
| 3024 | 1 | `04` |  |
| 3025 | 1 | `00` | tout à zéro |
| 3027 | 2 | `0000` | tout à zéro |
| F062 | 1 | `FF` | tout à 0xFF |
| FD00 | 3 | `8EF6A0…` | réponse tronquée, à relire |
| FE00 | 129 | `0002000082000D00080E08B3…` | table ou structure de 129 octets |
| FE01 | 129 | `000401000000000000000000…` | table ou structure de 129 octets |
| FE02 | 129 | `000602000000000000000000…` | table ou structure de 129 octets |
| FE03 | 129 | `000803000000000000000000…` | table ou structure de 129 octets |
| FE04 | 129 | `000A04000000000000000000…` | table ou structure de 129 octets |
| FE05 | 129 | `000C05006AC0074400518007…` | table ou structure de 129 octets |
| FE06 | 3 | `000D06…` | réponse tronquée, à relire |
| FE07 | 129 | `000F07000101010100000000…` | table ou structure de 129 octets |
| FE0A | 129 | `00150A0001013382000D0008…` | table ou structure de 129 octets |
