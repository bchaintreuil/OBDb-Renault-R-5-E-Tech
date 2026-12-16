# ECU 0xD4 : Passerelle sécurisée (S-GW)

Requête `18DAD4F1`, réponse `18DAF1D4`, service 22. Fournisseur ou base de diagnostic : Bosch (RBOSCSGW02).

118 PIDs répondent : 15 identifié, 10 probable fort (4-5), 2 probable moyen (3), 2 probable faible (1-2), 89 inconnu.

Colonnes : l'indice va de 1 (piste) à 5 (certain) ; la valeur brute est la dernière lecture du scan, coupée à 12 octets ; « varie » signale deux lectures différentes à quelques secondes d'écart.

## Identifiés (15)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| DF01 | 32 | `800060000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x01xx | 3 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DF06 | 32 | `000000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x06xx | 2 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DF07 | 32 | `420000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x07xx | 2 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DF08 | 32 | `7C0000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x08xx | 5 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| DF09 | 32 | `700000000000000000000000…` | 5/5 | Bitmap des DIDs lisibles du bloc 0x09xx | 3 DIDs annoncés | Vérifié : la bitmap annonce exactement les DIDs qui ont répondu au scan |
| F182 | 9 | `013837333352000000` | 5/5 | applicationDataIdentification | .8733R... | DID normalisé ISO 14229 |
| F187 | 10 | `3238345A313038353752` | 5/5 | vehicleManufacturerSparePartNumber (référence pièce) | 284Z10857R | DID normalisé ISO 14229 |
| F188 | 10 | `3238345A313038353752` | 5/5 | vehicleManufacturerECUSoftwareNumber | 284Z10857R | DID normalisé ISO 14229 |
| F18A | 4 | `42343038` | 5/5 | systemSupplierIdentifier (fournisseur) | B408 | DID normalisé ISO 14229 |
| F18C | 3 | `(masqué : numéro de série)` | 5/5 | ECUSerialNumber | (masqué) | DID normalisé ISO 14229 ; réponse tronquée, à relire |
| F18E | 10 | `31313131313131313131` | 5/5 | vehicleManufacturerKitAssemblyPartNumber | 1111111111 | DID normalisé ISO 14229 |
| F190 | 17 | `(masqué : VIN)` | 5/5 | VIN | (masqué) | DID normalisé ISO 14229 |
| F191 | 10 | `3238354A393437383452` | 5/5 | vehicleManufacturerECUHardwareNumber | 285J94784R | DID normalisé ISO 14229 |
| F194 | 3 | `313237…` | 5/5 | systemSupplierECUSoftwareNumber | 313237<TRUNC> | DID normalisé ISO 14229 ; réponse tronquée, à relire |
| F195 | 3 | `533933…` | 5/5 | systemSupplierECUSoftwareVersionNumber | 533933<TRUNC> | DID normalisé ISO 14229 ; réponse tronquée, à relire |

## Signification probable (14)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| DF02 | 32 | `8000C000FC00000000000000…` | 4/5 | Bitmap des DIDs du bloc 0x02xx | 10 annoncés, 9 ont répondu | Même structure que les bitmaps DFxx vérifiées ; écart avec le scan |
| DF03 | 32 | `FF0000000000000000000000…` | 4/5 | Bitmap des DIDs du bloc 0x03xx | 10 annoncés, 0 ont répondu | Même structure que les bitmaps DFxx vérifiées ; écart avec le scan |
| DF04 | 32 | `FFFFFFFFFFFFFFFFFFFFFFFF…` | 4/5 | Bitmap des DIDs du bloc 0x04xx | 256 annoncés, 0 ont répondu | Même structure que les bitmaps DFxx vérifiées ; écart avec le scan |
| DF05 | 32 | `FFFFFFFFFFFFFFFFFFFFFFFF…` | 4/5 | Bitmap des DIDs du bloc 0x05xx | 256 annoncés, 0 ont répondu | Même structure que les bitmaps DFxx vérifiées ; écart avec le scan |
| F010 | 16 | `202020202020202020202020…` | 4/5 | Fingerprint (empreinte de programmation) |  | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F011 | 10 | `52424F53435347573032` | 4/5 | IndexSrvData (nom de la base diag du calculateur) | RBOSCSGW02 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F012 | 10 | `3238345A333837333352` | 4/5 | Numéro de logiciel constructeur (Ref C) | 284Z38733R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A0 | 1 | `0C` | 4/5 | diagnosticVersion (version de diagnostic) | 0C | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A1 | 10 | `3238345A313038353752` | 4/5 | Référence pièce (variante Nissan) | 284Z10857R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A2 | 10 | `30303030303030303030` | 4/5 | Référence du fichier de configuration | 0000000000 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| C001 | 3 | `001410` | 3/5 | Kilométrage véhicule (km) | raw = 5136 km | 5136 km = odomètre |
| F0D2 | 1 | `FF` | 3/5 | BaterryVoltage | FF | Même DID nommé dans CanZE (MIU) |
| 0112 | 3 | `001410…` | 2/5 | Kilométrage véhicule (km) en tête de réponse | 3 premiers octets = 5136 ; réponse tronquée | Début de trame égal à l'odomètre ; réponse tronquée, à relire |
| EE02 | 32 | `000000000000000000000000…` | 2/5 | Bitmap de DIDs du bloc 0x02xx, autre attribut (écriture, contrôle d'E/S ?) | 1 bits à 1 | Même structure que DFxx |

## Inconnus (89)

| DID | Oct. | Valeur brute | Remarque |
|---|---|---|---|
| 0100 | 1 | `FF` | tout à 0xFF |
| 0111 | 3 | `E36400…` | réponse tronquée, à relire |
| 0200 | 1 | `00` | tout à zéro |
| 0210 | 1 | `00` | tout à zéro |
| 0211 | 1 | `00` | tout à zéro |
| 0220 | 2 | `0000` | tout à zéro |
| 0221 | 3 | `E00000…` | réponse tronquée, à relire |
| 0222 | 3 | `E00000…` | réponse tronquée, à relire |
| 0223 | 3 | `E00000…` | réponse tronquée, à relire |
| 0224 | 3 | `E00000…` | réponse tronquée, à relire |
| 0225 | 3 | `E00000…` | réponse tronquée, à relire |
| 06FE | 4 | `00000000` | tout à zéro |
| 06FF | 1 | `1F` |  |
| 0701 | 2 | `07F0` |  |
| 0706 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 0801 | 2 | `0000` | tout à zéro |
| 0802 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 0803 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 0804 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 0805 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 0901 | 3 | `DA1D00…` | réponse tronquée, à relire |
| 0902 | 3 | `460D00…` | réponse tronquée, à relire |
| 0903 | 3 | `967600…` | réponse tronquée, à relire |
| 1111 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 1200 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 1210 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 1215 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 1220 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 1230 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 1235 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 1240 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| 1300 | 11 | `00B6D9410000C6073F017F` | table ou structure de 11 octets |
| 1310 | 3 | `0000C4…` | réponse tronquée, à relire |
| DA00 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| DA10 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| DA11 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| DA12 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| DA13 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| DA14 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| DF11 | 3 | `000040…` | réponse tronquée, à relire |
| DF12 | 3 | `800084…` | réponse tronquée, à relire |
| DF13 | 3 | `800080…` | réponse tronquée, à relire |
| DFC0 | 3 | `400000…` | réponse tronquée, à relire |
| DFDA | 3 | `8000F8…` | réponse tronquée, à relire |
| DFDF | 3 | `7FC070…` | réponse tronquée, à relire |
| DFEC | 3 | `610000…` | réponse tronquée, à relire |
| DFEE | 3 | `200000…` | réponse tronquée, à relire |
| DFF0 | 3 | `0000E0…` | réponse tronquée, à relire |
| DFF1 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| DFFD | 3 | `6000FE…` | réponse tronquée, à relire |
| EC01 | 3 | `800000…` | réponse tronquée, à relire |
| EC02 | 3 | `8000C0…` | réponse tronquée, à relire |
| EC07 | 3 | `400000…` | réponse tronquée, à relire |
| ECDF | 3 | `610000…` | réponse tronquée, à relire |
| ECF0 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| ECF1 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| EEDF | 3 | `200000…` | réponse tronquée, à relire |
| F055 | 24 | `007700581013105910861082…` | table ou structure de 24 octets |
| F056 | 31 | `0400AA64640000AA64640000…` | table ou structure de 31 octets |
| F057 | 7 | `0400000000FFFF` |  |
| F058 | 8 | `00AA00AA00AAAAAA` |  |
| F05A | 1 | `00` | tout à zéro |
| F05B | 19 | `02AABBCCDD100EAABBCCDD00…` | table ou structure de 19 octets |
| F05C | 3 | `020700…` | réponse tronquée, à relire |
| F05D | 2 | `0000` | tout à zéro |
| F05E | 3 | `07C0A8…` | réponse tronquée, à relire |
| F05F | 10 | `0202345877253458771A` | table ou structure de 10 octets |
| F060 | 3 | `160000…` | réponse tronquée, à relire |
| F0A2 | 1 | `01` |  |
| F0A6 | 1 | `00` | tout à zéro |
| F1F0 | 3 | `FF003E…` | réponse tronquée, à relire |
| F1F1 | 2 | `FF00` |  |
| F1F3 | 3 | `333733…` | réponse tronquée, à relire |
| F1F4 | 1 | `01` |  |
| F1F5 | 1 | `00` | tout à zéro |
| F1F6 | 1 | `00` | tout à zéro |
| F1F7 | 1 | `BB` |  |
| F1F9 | 1 | `00` | tout à zéro |
| F1FB | 1 | `00` | tout à zéro |
| FD01 | 3 | `4652F7…` | réponse tronquée, à relire |
| FD02 | 3 | `6EE318…` | réponse tronquée, à relire |
| FD10 | 3 | `43BAE5…` | réponse tronquée, à relire |
| FD11 | 3 | `08B2AB…` | réponse tronquée, à relire |
| FD12 | 3 | `2EF197…` | réponse tronquée, à relire |
| FD13 | 3 | `460F67…` | réponse tronquée, à relire |
| FD14 | 3 | `029171…` | réponse tronquée, à relire |
| FD15 | 3 | `8D2132…` | réponse tronquée, à relire |
| FD16 | 3 | `A7FE1D…` | réponse tronquée, à relire |
| FD20 | 3 | `43BAE5…` | réponse tronquée, à relire |
