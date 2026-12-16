# ECU 0xDF : Onduleur / moteur (DMCM-DriveMotorCtrl)

Requête `18DADFF1`, réponse `18DAF1DF`, service 22. Fournisseur ou base de diagnostic : Vitesco (RVITESPEB2).

663 PIDs répondent : 170 identifié, 10 probable fort (4-5), 11 probable moyen (3), 21 probable faible (1-2), 451 inconnu.

Colonnes : l'indice va de 1 (piste) à 5 (certain) ; la valeur brute est la dernière lecture du scan, coupée à 12 octets ; « varie » signale deux lectures différentes à quelques secondes d'écart.

## Identifiés (170)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| 0100 | 4 | `00000401` | 5/5 | Masque des DIDs supportés 0101 à 0120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0120 | 4 | `00800001` | 5/5 | Masque des DIDs supportés 0121 à 0140 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0140 | 4 | `000000E1` | 5/5 | Masque des DIDs supportés 0141 à 0160 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0160 | 4 | `00000009` | 5/5 | Masque des DIDs supportés 0161 à 0180 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0180 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 0181 à 01A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 01A0 | 4 | `40000001` | 5/5 | Masque des DIDs supportés 01A1 à 01C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 01C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 01C1 à 01E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 01E0 | 4 | `31810801` | 5/5 | Masque des DIDs supportés 01E1 à 0200 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0200 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 0201 à 0220 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0220 | 4 | `00000081` | 5/5 | Masque des DIDs supportés 0221 à 0240 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0240 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 0241 à 0260 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0260 | 4 | `00200001` | 5/5 | Masque des DIDs supportés 0261 à 0280 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0280 | 4 | `00000803` | 5/5 | Masque des DIDs supportés 0281 à 02A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 02A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 02A1 à 02C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 02C0 | 4 | `00002001` | 5/5 | Masque des DIDs supportés 02C1 à 02E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 02E0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 02E1 à 0300 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0300 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 0301 à 0320 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0320 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 0321 à 0340 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0340 | 4 | `00000801` | 5/5 | Masque des DIDs supportés 0341 à 0360 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0360 | 4 | `0000000D` | 5/5 | Masque des DIDs supportés 0361 à 0380 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0380 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 0381 à 03A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 03A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 03A1 à 03C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 03C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 03C1 à 03E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 03E0 | 4 | `00000801` | 5/5 | Masque des DIDs supportés 03E1 à 0400 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0400 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 0401 à 0420 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0420 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 0421 à 0440 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 0440 | 4 | `0A000000` | 5/5 | Masque des DIDs supportés 0441 à 0460 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1000 | 4 | `7FC00001` | 5/5 | Masque des DIDs supportés 1001 à 1020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1020 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1021 à 1040 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1040 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1041 à 1060 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1060 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1061 à 1080 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1080 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1081 à 10A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 10A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 10A1 à 10C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 10C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 10C1 à 10E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 10E0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 10E1 à 1100 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1100 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1101 à 1120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1120 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1121 à 1140 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1140 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1141 à 1160 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1160 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1161 à 1180 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1180 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1181 à 11A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 11A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 11A1 à 11C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 11C0 | 4 | `01080001` | 5/5 | Masque des DIDs supportés 11C1 à 11E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 11E0 | 4 | `00001001` | 5/5 | Masque des DIDs supportés 11E1 à 1200 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1200 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 1201 à 1220 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 1220 | 4 | `00000000` | 5/5 | Masque des DIDs supportés 1221 à 1240 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2000 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 2001 à 2020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2020 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 2021 à 2040 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2040 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 2041 à 2060 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2060 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 2061 à 2080 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2080 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 2081 à 20A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 20A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 20A1 à 20C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 20C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 20C1 à 20E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 20E0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 20E1 à 2100 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2100 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 2101 à 2120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2120 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 2121 à 2140 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2140 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 2141 à 2160 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 2160 | 4 | `00000000` | 5/5 | Masque des DIDs supportés 2161 à 2180 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3000 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3001 à 3020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3020 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3021 à 3040 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3040 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3041 à 3060 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3060 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3061 à 3080 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3080 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3081 à 30A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 30A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 30A1 à 30C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 30C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 30C1 à 30E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 30E0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 30E1 à 3100 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3100 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3101 à 3120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3120 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3121 à 3140 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3140 | 4 | `00100001` | 5/5 | Masque des DIDs supportés 3141 à 3160 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3160 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3161 à 3180 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3180 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 3181 à 31A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 31A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 31A1 à 31C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 31C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 31C1 à 31E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 31E0 | 4 | `00000000` | 5/5 | Masque des DIDs supportés 31E1 à 3200 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 3480 | 4 | `80000000` | 5/5 | Masque des DIDs supportés 3481 à 34A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4000 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4001 à 4020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4020 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4021 à 4040 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4040 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4041 à 4060 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4060 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4061 à 4080 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4080 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4081 à 40A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 40A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 40A1 à 40C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 40C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 40C1 à 40E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 40E0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 40E1 à 4100 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4100 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4101 à 4120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4120 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4121 à 4140 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4140 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4141 à 4160 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4160 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4161 à 4180 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4180 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 4181 à 41A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 41A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 41A1 à 41C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 41C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 41C1 à 41E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 41E0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 41E1 à 4200 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 4200 | 4 | `00000000` | 5/5 | Masque des DIDs supportés 4201 à 4220 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 5000 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 5001 à 5020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 5020 | 4 | `00000000` | 5/5 | Masque des DIDs supportés 5021 à 5040 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 6000 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 6001 à 6020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 6020 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 6021 à 6040 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 6040 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 6041 à 6060 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 6060 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 6061 à 6080 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 6080 | 4 | `00000000` | 5/5 | Masque des DIDs supportés 6081 à 60A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 7000 | 4 | `5FFFEFFF` | 5/5 | Masque des DIDs supportés 7001 à 7020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 7020 | 4 | `FFFCF7FF` | 5/5 | Masque des DIDs supportés 7021 à 7040 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 7040 | 4 | `FF807FFF` | 5/5 | Masque des DIDs supportés 7041 à 7060 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 7060 | 4 | `FF90FDFF` | 5/5 | Masque des DIDs supportés 7061 à 7080 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 7080 | 4 | `FFFFFF10` | 5/5 | Masque des DIDs supportés 7081 à 70A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 7100 | 4 | `00018000` | 5/5 | Masque des DIDs supportés 7101 à 7120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8000 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 8001 à 8020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8020 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 8021 à 8040 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8040 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 8041 à 8060 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8060 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 8061 à 8080 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8080 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 8081 à 80A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 80A0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 80A1 à 80C0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 80C0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 80C1 à 80E0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 80E0 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 80E1 à 8100 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8100 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 8101 à 8120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8120 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 8121 à 8140 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8140 | 4 | `00000001` | 5/5 | Masque des DIDs supportés 8141 à 8160 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| 8160 | 4 | `00000000` | 5/5 | Masque des DIDs supportés 8161 à 8180 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| A0E0 | 4 | `0000F001` | 5/5 | Masque des DIDs supportés A0E1 à A100 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| A100 | 4 | `00000000` | 5/5 | Masque des DIDs supportés A101 à A120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| E000 | 4 | `0F000800` | 5/5 | Masque des DIDs supportés E001 à E020 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| E100 | 4 | `FFFFFFFF` | 5/5 | Masque des DIDs supportés E101 à E120 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| E120 | 4 | `FFFFFFFF` | 5/5 | Masque des DIDs supportés E121 à E140 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| E140 | 4 | `FFFFFFFF` | 5/5 | Masque des DIDs supportés E141 à E160 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| E160 | 4 | `FFFFFFFF` | 5/5 | Masque des DIDs supportés E161 à E180 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| E180 | 4 | `FFFFFC00` | 5/5 | Masque des DIDs supportés E181 à E1A0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| EB00 | 4 | `00000000` | 5/5 | Masque des DIDs supportés EB01 à EB20 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| EBE0 | 4 | `000000FE` | 5/5 | Masque des DIDs supportés EBE1 à EC00 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |
| F180 | 32 | `015669746573636F426F6F74…` | 5/5 | bootSoftwareIdentification | .VitescoBoot-FS_REH00_0L0_725 | DID normalisé ISO 14229 |
| F182 | 10 | `014684FFFFFFFF904206` | 5/5 | applicationDataIdentification | .F......B. | DID normalisé ISO 14229 |
| F186 | 1 | `01` | 5/5 | activeDiagnosticSession | 01 | DID normalisé ISO 14229 |
| F187 | 10 | `32393141353138303152` | 5/5 | vehicleManufacturerSparePartNumber (référence pièce) | 291A51801R | DID normalisé ISO 14229 |
| F188 | 10 | `32393144373135393852` | 5/5 | vehicleManufacturerECUSoftwareNumber | 291D71598R | DID normalisé ISO 14229 |
| F18A | 10 | `5669746573636F5F4553` | 5/5 | systemSupplierIdentifier (fournisseur) | Vitesco_ES | DID normalisé ISO 14229 |
| F18C | 20 | `(masqué : numéro de série)` | 5/5 | ECUSerialNumber | (masqué) | DID normalisé ISO 14229 |
| F18E | 10 | `20202020202020202020` | 5/5 | vehicleManufacturerKitAssemblyPartNumber |  | DID normalisé ISO 14229 |
| F190 | 17 | `(masqué : VIN)` | 5/5 | VIN | (masqué) | DID normalisé ISO 14229 |
| F191 | 10 | `32393141353330313952` | 5/5 | vehicleManufacturerECUHardwareNumber | 291A53019R | DID normalisé ISO 14229 |
| F194 | 10 | `45303031202020202020` | 5/5 | systemSupplierECUSoftwareNumber | E001 | DID normalisé ISO 14229 |
| F195 | 32 | `373530302020202020202020…` | 5/5 | systemSupplierECUSoftwareVersionNumber | 7500 | DID normalisé ISO 14229 |
| F196 | 10 | `484D4C47543534363252` | 5/5 | exhaustRegulationOrTypeApprovalNumber | HMLGT5462R | DID normalisé ISO 14229 |
| F197 | 32 | `444D434D2D44726976654D6F…` | 5/5 | systemNameOrEngineType | DMCM-DriveMotorCtrl | DID normalisé ISO 14229 |
| F400 | 4 | `C0080013` | 4/5 | PID OBD $00 : PIDs supportés 01-20 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F401 | 4 | `00070000` | 4/5 | PID OBD $01 : État des moniteurs depuis effacement des DTC |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F402 | 2 | `0000` | 4/5 | PID OBD $02 : DTC ayant figé la trame |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F40D | 1 | `00` | 5/5 | PID OBD $0D : Vitesse véhicule (km/h) | 0 km/h | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F41C | 1 | `06` | 4/5 | PID OBD $1C : Norme OBD du véhicule |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F41F | 2 | `0000` | 4/5 | PID OBD $1F : Temps depuis le démarrage (s) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F420 | 4 | `80018001` | 4/5 | PID OBD $20 : PIDs supportés 21-40 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F421 | 2 | `0000` | 4/5 | PID OBD $21 : Distance parcourue MIL allumé (km) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F430 | 1 | `4F` | 4/5 | PID OBD $30 : Cycles de chauffe depuis effacement DTC |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F431 | 2 | `0A79` | 4/5 | PID OBD $31 : Distance depuis effacement des DTC (km) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F440 | 4 | `C0CC0001` | 4/5 | PID OBD $40 : PIDs supportés 41-60 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F441 | 4 | `00070000` | 4/5 | PID OBD $41 : État des moniteurs, cycle en cours |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F442 | 2 | `3435` | 5/5 | PID OBD $42 : Tension du calculateur (V, raw/1000) | 13.365 V | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs ; varie entre deux lectures |
| F449 | 1 | `25` | 4/5 | PID OBD $49 : Position pédale d'accélérateur D (%, raw/2.55) | 14.5 % | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F44A | 1 | `00` | 4/5 | PID OBD $4A : Position pédale d'accélérateur E (%, raw/2.55) | 0.0 % | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F44D | 2 | `0000` | 4/5 | PID OBD $4D : Temps moteur tournant MIL allumé (min) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F44E | 2 | `122A` | 4/5 | PID OBD $4E : Temps depuis effacement des DTC (min) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F460 | 4 | `00000001` | 4/5 | PID OBD $60 : PIDs supportés 61-80 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F480 | 4 | `00008001` | 4/5 | PID OBD $80 : PIDs supportés 81-A0 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F491 | 5 | `0000000000` | 4/5 | PID OBD $91 : PID $91 (J1979DA, non décodé) |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F4A0 | 4 | `04000001` | 4/5 | PID OBD $A0 : PIDs supportés A1-C0 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F4A6 | 4 | `0000C8A3` | 5/5 | PID OBD $A6 : Odomètre (km, raw/10) | 5136.3 km | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F4C0 | 4 | `00000000` | 4/5 | PID OBD $C0 : PIDs supportés C1-E0 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F800 | 4 | `54420400` | 4/5 | InfoType OBD $00 : InfoTypes supportés |  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F802 | 18 | `(masqué : VIN)` | 4/5 | InfoType OBD $02 : VIN | (masqué) | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F804 | 81 | `013239314437313539385200…` | 4/5 | InfoType OBD $04 : Identifiants de calibration (CALID) | 291D71598R......???????????????????????????????????????????????????????????????? | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F806 | 21 | `01FFD771E400000000000000…` | 4/5 | InfoType OBD $06 : Numéros de vérification de calibration (CVN) |  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F80A | 21 | `01444D434D2D44726976654D…` | 4/5 | InfoType OBD $0A : Nom du calculateur | DMCM-DriveMotorCtrl  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F80F | 18 | `0100000000000000484D4C47…` | 4/5 | InfoType OBD $0F : Numéro d'homologation |  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| FD80 | 4 | `111C0813` | 5/5 | Masque des DIDs supportés FD81 à FDA0 |  | Vérifié : les 135 masques de ce calculateur annoncent exactement les DIDs qui ont répondu |

## Signification probable (42)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| 015A | 4 | `FF830DB4` | 4/5 | Temps absolu depuis la 1re mise sous tension (min) | raw-0xFF800000 = 200116 min | Même DID sur le HEVC ; écart de 206 min = temps écoulé entre les deux scans |
| 015B | 4 | `80B73680` | 4/5 | Temps absolu depuis la 1re mise sous tension (s) | raw-0x80000000 = 12007040 s | Même DID sur le HEVC ; écart de 12 436 s = temps écoulé entre les deux scans |
| F010 | 16 | `000000000000000000000000…` | 4/5 | Fingerprint (empreinte de programmation) | ................ | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F011 | 10 | `52564954455350454232` | 4/5 | IndexSrvData (nom de la base diag du calculateur) | RVITESPEB2 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F012 | 10 | `32393144373135393852` | 4/5 | Numéro de logiciel constructeur (Ref C) | 291D71598R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F0D0 | 3 | `001410` | 4/5 | Kilométrage véhicule (km) | raw = 5136 km | 5136 km = odomètre |
| F0D1 | 1 | `00` | 4/5 | Nombre de cycles (compteur lié aux défauts) | 00 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A0 | 1 | `20` | 4/5 | diagnosticVersion (version de diagnostic) | 20 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A1 | 10 | `32393141353138303152` | 4/5 | Référence pièce (variante Nissan) | 291A51801R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A2 | 10 | `20202020202020202020` | 4/5 | Référence du fichier de configuration |  | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| 0129 | 2 | `053C` | 3/5 | Tension réseau 12 V (V) | raw/100 = 13.4 V | 13,4 V ; même DID sur le HEVC ; varie entre deux lectures |
| 0159 | 2 | `053E` | 3/5 | Tension réseau 12 V, 2e mesure (V) | raw/100 = 13.42 V | 13,4 V ; même DID sur le HEVC ; varie entre deux lectures |
| 7091 | 2 | `0DE5` | 3/5 | Tension HT côté onduleur (V) | raw/10 = 355.7 V | 355,7 V pour 356,5 à 357,2 V au BMS |
| F000 | 4 | `0001E000` | 3/5 | DIDs supported in range [$F001 - $F020] | 0001E000 | Même DID nommé dans CanZE (EVC-HCM-VCM) |
| F013 | 10 | `20202020202020202020` | 3/5 | Secondary Operational Reference |  | Même DID nommé dans CanZE (ABS-VDC) |
| F0A5 | 1 | `00` | 3/5 | FOTA cancel counter | 00 | Même DID nommé dans CanZE (LBC2) |
| F0D3 | 3 | `030DE8` | 3/5 | Display_Temperature | 030DE8 | Même DID nommé dans CanZE (MIU) |
| F816 | 17 | `010000000000000000000000…` | 3/5 | InfoType OBD $16 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F880 | 4 | `00080400` | 3/5 | InfoType OBD $80 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F88D | 16 | `000000000000000000000000…` | 3/5 | InfoType OBD $8D (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| F896 | 8 | `0000000000000000` | 3/5 | InfoType OBD $96 (compteurs d'usage SAE J1979-2, non décodé) |  | Plage F8xx = miroir des InfoTypes OBD |
| 7092 | 2 | `0DD7` | 2/5 | Tension HT, 2e mesure (V) | raw/10 = 354.3 V | 354,3 V, proche de 7091 |
| E166 | 2 | `358F` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 13.711 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve ; varie entre deux lectures |
| E16E | 2 | `358A` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 13.706 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve ; varie entre deux lectures |
| FD21 | 2 | `174B` | 2/5 | SOC utilisateur (%) | raw/100 = 59.63 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve ; varie entre deux lectures |
| FD45 | 2 | `056F` | 2/5 | Tension réseau 12 V (V) | raw/100 = 13.91 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve ; varie entre deux lectures |
| FD55 | 2 | `358D` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 13.709 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| FD76 | 2 | `056F` | 2/5 | Tension réseau 12 V (V) | raw/100 = 13.91 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| FD7F | 2 | `359E` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 13.726 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| FDA1 | 2 | `359E` | 2/5 | Tension réseau 12 V (V) | raw/1000 = 13.726 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve ; varie entre deux lectures |
| FDA3 | 2 | `056F` | 2/5 | Tension réseau 12 V (V) | raw/100 = 13.91 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 1009 | 1 | `37` | 1/5 | Température (°C) | raw-40 = 15 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 7006 | 1 | `3E` | 1/5 | Température (°C) | raw-40 = 22 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 7010 | 1 | `3A` | 1/5 | Température (°C) | raw-40 = 18 °C | 18 °C, plage des températures relevées |
| 7011 | 1 | `3A` | 1/5 | Température (°C) | raw-40 = 18 °C | 18 °C |
| 7079 | 1 | `45` | 1/5 | Température électronique (°C) | raw-40 = 29 °C | Groupe 7079 à 7083 entre 27 et 29 °C |
| 707A | 1 | `44` | 1/5 | Température électronique (°C) | raw-40 = 28 °C | Groupe 7079 à 7083 |
| 707E | 1 | `43` | 1/5 | Température électronique (°C) | raw-40 = 27 °C | Groupe 7079 à 7083 |
| 707F | 1 | `43` | 1/5 | Température électronique (°C) | raw-40 = 27 °C | Groupe 7079 à 7083 |
| 7082 | 1 | `43` | 1/5 | Température électronique (°C) | raw-40 = 27 °C | Groupe 7079 à 7083 |
| 7083 | 1 | `43` | 1/5 | Température électronique (°C) | raw-40 = 27 °C | Groupe 7079 à 7083 |
| 7085 | 1 | `3E` | 1/5 | Température (°C) | raw-40 = 22 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |

## Inconnus (451)

| DID | Oct. | Valeur brute | Remarque |
|---|---|---|---|
| 0116 | 2 | `0000` | tout à zéro |
| 017D | 4 | `F84831F0` |  |
| 01A2 | 4 | `FF800001` |  |
| 01E3 | 10 | `00000000000000000000` | tout à zéro |
| 01E4 | 40 | `800000008000000080000000…` | table ou structure de 40 octets |
| 01E8 | 1 | `01` |  |
| 01E9 | 1 | `00` | tout à zéro |
| 01F0 | 2 | `0000` | tout à zéro |
| 01F5 | 2 | `0000` | tout à zéro |
| 0239 | 1 | `00` | tout à zéro |
| 026B | 1 | `00` | tout à zéro |
| 0295 | 1 | `01` |  |
| 029F | 1 | `00` | tout à zéro |
| 02D3 | 1 | `03` |  |
| 0355 | 1 | `00` | tout à zéro |
| 037D | 1 | `00` | tout à zéro |
| 037E | 1 | `01` |  |
| 03F5 | 1 | `01` |  |
| 0445 | 1 | `00` | tout à zéro |
| 0447 | 1 | `00` | tout à zéro |
| 1002 | 1 | `01` |  |
| 1003 | 1 | `00` | tout à zéro |
| 1004 | 1 | `00` | tout à zéro |
| 1005 | 1 | `00` | tout à zéro |
| 1006 | 1 | `00` | tout à zéro |
| 1007 | 1 | `00` | tout à zéro |
| 1008 | 1 | `03` |  |
| 100A | 1 | `01` |  |
| 11C8 | 2 | `0000` | tout à zéro |
| 11CD | 1 | `00` | tout à zéro |
| 11F4 | 1 | `00` | tout à zéro |
| 314C | 2 | `0000` | tout à zéro |
| 3481 | 2 | `0FFF` |  |
| 7002 | 1 | `00` | tout à zéro |
| 7004 | 2 | `0000` | tout à zéro |
| 7005 | 2 | `0200` |  |
| 7007 | 2 | `0000` | tout à zéro |
| 7008 | 1 | `87` |  |
| 7009 | 2 | `0000` | tout à zéro |
| 700A | 1 | `00` | tout à zéro |
| 700B | 1 | `00` | tout à zéro |
| 700C | 1 | `00` | tout à zéro |
| 700D | 1 | `00` | tout à zéro |
| 700E | 1 | `00` | tout à zéro |
| 700F | 1 | `00` | tout à zéro |
| 7012 | 1 | `00` | tout à zéro |
| 7013 | 2 | `0164` |  |
| 7015 | 1 | `00` | tout à zéro |
| 7016 | 1 | `00` | tout à zéro |
| 7017 | 1 | `00` | tout à zéro |
| 7018 | 1 | `00` | tout à zéro |
| 7019 | 1 | `03` |  |
| 701A | 1 | `05` |  |
| 701B | 1 | `03` |  |
| 701C | 1 | `00` | tout à zéro |
| 701D | 1 | `01` |  |
| 701E | 2 | `0000` | tout à zéro |
| 701F | 2 | `0000` | tout à zéro |
| 7021 | 1 | `00` | tout à zéro |
| 7022 | 1 | `03` |  |
| 7023 | 1 | `05` |  |
| 7024 | 1 | `00` | tout à zéro |
| 7025 | 1 | `00` | tout à zéro |
| 7026 | 1 | `00` | tout à zéro |
| 7027 | 1 | `01` |  |
| 7028 | 1 | `01` |  |
| 7029 | 1 | `00` | tout à zéro |
| 702A | 2 | `2C73` | varie entre deux lectures |
| 702B | 2 | `0038` |  |
| 702C | 1 | `00` | tout à zéro |
| 702D | 2 | `0C9C` | varie entre deux lectures |
| 702E | 2 | `2C74` | varie entre deux lectures |
| 7031 | 2 | `0000` | tout à zéro |
| 7032 | 2 | `0726` |  |
| 7033 | 2 | `05FA` |  |
| 7034 | 2 | `2E90` | varie entre deux lectures |
| 7036 | 2 | `08F1` |  |
| 7037 | 2 | `001A` |  |
| 7038 | 4 | `FFFFFFEA` | varie entre deux lectures |
| 7039 | 4 | `FFFFFFEE` | varie entre deux lectures |
| 703A | 2 | `005D` | varie entre deux lectures |
| 703B | 2 | `0060` | varie entre deux lectures |
| 703C | 4 | `00000006` | varie entre deux lectures |
| 703D | 4 | `FFFFFFCE` | varie entre deux lectures |
| 703E | 4 | `FFFFFFDC` | varie entre deux lectures |
| 703F | 4 | `00000000` | tout à zéro |
| 7041 | 2 | `0B25` |  |
| 7042 | 4 | `00002AF8` |  |
| 7043 | 4 | `00000561` |  |
| 7044 | 2 | `0B25` |  |
| 7045 | 2 | `0AC5` |  |
| 7046 | 4 | `0000000B` | varie entre deux lectures |
| 7047 | 4 | `00000020` |  |
| 7048 | 2 | `006A` |  |
| 7049 | 4 | `FFFFFFC0` | varie entre deux lectures |
| 7052 | 2 | `0000` | tout à zéro |
| 7053 | 2 | `0000` | tout à zéro |
| 7054 | 4 | `00000007` | varie entre deux lectures |
| 7055 | 2 | `FFC7` |  |
| 7056 | 2 | `005E` |  |
| 7057 | 2 | `0086` | varie entre deux lectures |
| 7058 | 1 | `08` |  |
| 7059 | 1 | `00` | tout à zéro |
| 705A | 1 | `00` | tout à zéro |
| 705B | 1 | `00` | tout à zéro |
| 705C | 1 | `00` | tout à zéro |
| 705D | 1 | `00` | tout à zéro |
| 705E | 1 | `00` | tout à zéro |
| 705F | 1 | `00` | tout à zéro |
| 7061 | 1 | `00` | tout à zéro |
| 7062 | 1 | `00` | tout à zéro |
| 7063 | 1 | `00` | tout à zéro |
| 7064 | 1 | `00` | tout à zéro |
| 7065 | 2 | `0000` | tout à zéro |
| 7066 | 2 | `0000` | tout à zéro |
| 7067 | 2 | `0000` | tout à zéro |
| 7068 | 2 | `0000` | tout à zéro |
| 7069 | 2 | `0000` | tout à zéro |
| 706C | 2 | `001B` |  |
| 7071 | 2 | `0016` |  |
| 7072 | 4 | `00000000` | tout à zéro |
| 7073 | 1 | `00` | tout à zéro |
| 7074 | 1 | `01` |  |
| 7075 | 1 | `02` |  |
| 7076 | 1 | `11` |  |
| 7078 | 2 | `03E8` |  |
| 707B | 1 | `28` |  |
| 707C | 1 | `28` |  |
| 707D | 1 | `28` |  |
| 7081 | 1 | `28` |  |
| 7084 | 1 | `28` |  |
| 7086 | 5 | `07D000003C` |  |
| 7087 | 4 | `FFFFFFCC` | varie entre deux lectures |
| 7088 | 4 | `FFFFFFF0` | varie entre deux lectures |
| 7089 | 4 | `FFFFFFEA` | varie entre deux lectures |
| 708A | 2 | `0000` | tout à zéro |
| 708B | 2 | `0000` | tout à zéro |
| 708C | 2 | `FFF3` |  |
| 708D | 2 | `03DE` |  |
| 708E | 2 | `0000` | tout à zéro |
| 708F | 1 | `05` |  |
| 7090 | 1 | `20` |  |
| 7093 | 2 | `03DE` |  |
| 7094 | 1 | `00` | tout à zéro |
| 7095 | 2 | `0C8F` | varie entre deux lectures |
| 7096 | 4 | `00000000` | tout à zéro |
| 7097 | 4 | `000003E8` |  |
| 7098 | 2 | `07C3` |  |
| 709C | 1 | `00` | tout à zéro |
| 70AA | 2 | `0000` | tout à zéro |
| 70AB | 2 | `0000` | tout à zéro |
| 7110 | 1 | `00` | tout à zéro |
| 7111 | 1 | `00` | tout à zéro |
| A0F1 | 280 | `FFFFFFFFFFFFFFFFFFFFFFFF…` | tout à 0xFF |
| A0F2 | 280 | `FFFFFFFFFFFFFFFFFFFFFFFF…` | tout à 0xFF |
| A0F3 | 280 | `FFFFFFFFFFFFFFFFFFFFFFFF…` | tout à 0xFF |
| A0F4 | 280 | `FFFFFFFFFFFFFFFFFFFFFFFF…` | tout à 0xFF |
| E005 | 2 | `0000` | tout à zéro |
| E006 | 2 | `0000` | tout à zéro |
| E007 | 2 | `0000` | tout à zéro |
| E008 | 2 | `0000` | tout à zéro |
| E015 | 36 | `000000000000000000000000…` | table ou structure de 36 octets |
| E021 | 1 | `00` | tout à zéro |
| E022 | 1 | `02` |  |
| E023 | 1 | `00` | tout à zéro |
| E024 | 2 | `FFAE` |  |
| E025 | 2 | `0601` | varie entre deux lectures |
| E026 | 2 | `0000` | tout à zéro |
| E027 | 2 | `070D` |  |
| E028 | 2 | `070D` | varie entre deux lectures |
| E029 | 2 | `070F` | varie entre deux lectures |
| E02A | 2 | `07BD` | varie entre deux lectures |
| E02B | 2 | `FF34` | varie entre deux lectures |
| E02C | 2 | `0000` | tout à zéro |
| E02D | 2 | `0710` | varie entre deux lectures |
| E02E | 2 | `070C` |  |
| E02F | 2 | `456C` |  |
| E030 | 2 | `8020` |  |
| E031 | 2 | `8030` |  |
| E032 | 2 | `8030` |  |
| E033 | 2 | `0000` | tout à zéro |
| E034 | 2 | `0000` | tout à zéro |
| E035 | 2 | `1208` |  |
| E036 | 2 | `9BC0` | varie entre deux lectures |
| E037 | 2 | `91F0` | varie entre deux lectures |
| E038 | 2 | `91D0` | varie entre deux lectures |
| E039 | 2 | `49E0` |  |
| E03A | 2 | `0AEC` |  |
| E03B | 2 | `5470` | varie entre deux lectures |
| E070 | 1 | `00` | tout à zéro |
| E073 | 4 | `00010000` |  |
| E101 | 1 | `01` |  |
| E102 | 4 | `3A8633C0` | varie entre deux lectures |
| E103 | 4 | `3ED02761` | varie entre deux lectures |
| E104 | 4 | `80000000` |  |
| E105 | 4 | `403F5636` | varie entre deux lectures, ASCII « @?V6 » |
| E106 | 4 | `BD45C446` | varie entre deux lectures |
| E107 | 4 | `3FFFF314` | varie entre deux lectures |
| E108 | 4 | `3FD3C589` | varie entre deux lectures |
| E109 | 4 | `3FE726C6` | varie entre deux lectures |
| E10A | 4 | `3F675CEC` | varie entre deux lectures |
| E10B | 2 | `0000` | tout à zéro |
| E10C | 2 | `0000` | tout à zéro |
| E10D | 2 | `0000` | tout à zéro |
| E10E | 2 | `0000` | tout à zéro |
| E10F | 2 | `0000` | tout à zéro |
| E110 | 2 | `0000` | tout à zéro |
| E111 | 2 | `0000` | tout à zéro |
| E112 | 2 | `0000` | tout à zéro |
| E113 | 2 | `0000` | tout à zéro |
| E114 | 2 | `0000` | tout à zéro |
| E115 | 2 | `0000` | tout à zéro |
| E116 | 2 | `2C98` | varie entre deux lectures |
| E117 | 2 | `7FAD` | varie entre deux lectures |
| E118 | 2 | `7FE3` | varie entre deux lectures |
| E119 | 2 | `7FE3` | varie entre deux lectures |
| E11A | 4 | `BD9711F1` | varie entre deux lectures |
| E11B | 2 | `1E97` | varie entre deux lectures |
| E11C | 4 | `4700269E` | varie entre deux lectures |
| E11D | 4 | `470038DA` | varie entre deux lectures |
| E11E | 4 | `47002AD5` | varie entre deux lectures |
| E11F | 2 | `142B` |  |
| E121 | 2 | `1428` |  |
| E122 | 2 | `2341` |  |
| E123 | 2 | `0710` |  |
| E124 | 2 | `070D` | varie entre deux lectures |
| E125 | 4 | `00000000` | tout à zéro |
| E126 | 4 | `00000001` |  |
| E127 | 1 | `00` | tout à zéro |
| E128 | 1 | `01` |  |
| E129 | 1 | `00` | tout à zéro |
| E12A | 1 | `01` |  |
| E12B | 1 | `00` | tout à zéro |
| E12C | 1 | `01` |  |
| E12D | 1 | `01` |  |
| E12E | 1 | `01` |  |
| E12F | 1 | `01` |  |
| E130 | 1 | `01` |  |
| E131 | 1 | `00` | tout à zéro |
| E132 | 1 | `01` |  |
| E133 | 1 | `01` |  |
| E134 | 4 | `3DA4F4D6` | varie entre deux lectures |
| E135 | 4 | `3DB0CC99` | varie entre deux lectures |
| E136 | 4 | `43B251F3` | varie entre deux lectures |
| E137 | 4 | `43B25061` | varie entre deux lectures |
| E138 | 4 | `41EA87AD` | varie entre deux lectures |
| E139 | 4 | `4218F838` |  |
| E13A | 4 | `421A0918` | varie entre deux lectures |
| E13B | 4 | `4053BD3C` | varie entre deux lectures |
| E13C | 2 | `26D8` |  |
| E13D | 2 | `0000` | tout à zéro |
| E13E | 2 | `0000` | tout à zéro |
| E13F | 2 | `070B` | varie entre deux lectures |
| E141 | 2 | `06C0` | varie entre deux lectures |
| E142 | 2 | `07AB` | varie entre deux lectures |
| E143 | 2 | `0000` | tout à zéro |
| E144 | 2 | `0000` | tout à zéro |
| E145 | 2 | `2C98` |  |
| E146 | 4 | `3E0078CD` | varie entre deux lectures |
| E147 | 4 | `3EFA00FA` | varie entre deux lectures |
| E148 | 4 | `3ECB20CB` | varie entre deux lectures |
| E149 | 4 | `3EBB80BB` | varie entre deux lectures |
| E14A | 4 | `00000000` | tout à zéro |
| E14B | 1 | `01` |  |
| E14C | 4 | `BD8328F7` | varie entre deux lectures |
| E14D | 4 | `3FB2A655` | varie entre deux lectures |
| E14E | 4 | `3FB31624` | varie entre deux lectures |
| E14F | 4 | `3FB2747B` | varie entre deux lectures |
| E150 | 1 | `00` | tout à zéro |
| E151 | 2 | `C310` | varie entre deux lectures |
| E152 | 2 | `C2D0` | varie entre deux lectures |
| E153 | 2 | `BFB0` |  |
| E154 | 2 | `404F` |  |
| E155 | 2 | `BFC7` |  |
| E156 | 2 | `4038` |  |
| E157 | 2 | `BF2C` |  |
| E158 | 2 | `40D3` |  |
| E159 | 2 | `BF3F` |  |
| E15A | 2 | `40C0` |  |
| E15B | 2 | `BED6` |  |
| E15C | 2 | `4129` |  |
| E15D | 2 | `8083` |  |
| E15E | 2 | `7F7C` |  |
| E15F | 2 | `8204` |  |
| E161 | 2 | `7DFB` |  |
| E162 | 2 | `8024` | varie entre deux lectures |
| E163 | 2 | `8039` | varie entre deux lectures |
| E164 | 2 | `802A` | varie entre deux lectures |
| E165 | 4 | `00010001` |  |
| E167 | 2 | `8D20` | varie entre deux lectures |
| E168 | 2 | `8CC0` | varie entre deux lectures |
| E169 | 2 | `C320` | varie entre deux lectures |
| E16A | 2 | `C2B0` |  |
| E16B | 2 | `8F90` | varie entre deux lectures |
| E16C | 2 | `D700` | varie entre deux lectures |
| E16D | 2 | `0000` | tout à zéro |
| E16F | 4 | `0000FFFF` |  |
| E170 | 4 | `0D372DC2` | varie entre deux lectures |
| E171 | 4 | `1428FAFB` | varie entre deux lectures |
| E172 | 1 | `01` |  |
| E173 | 1 | `01` |  |
| E174 | 1 | `00` | tout à zéro |
| E175 | 1 | `44` |  |
| E176 | 1 | `44` |  |
| E177 | 2 | `896E` | varie entre deux lectures |
| E178 | 2 | `8980` | varie entre deux lectures |
| E179 | 2 | `896D` | varie entre deux lectures |
| E17A | 2 | `000B` |  |
| E17B | 1 | `01` |  |
| E17C | 2 | `0000` | tout à zéro |
| E17D | 4 | `070C070F` | varie entre deux lectures |
| E17E | 2 | `0000` | tout à zéro |
| E17F | 2 | `0000` | tout à zéro |
| E181 | 8 | `3DBBEF143DB0CC99` |  |
| E182 | 4 | `070B07AC` | varie entre deux lectures |
| E183 | 4 | `4A000000` | varie entre deux lectures |
| E184 | 1 | `00` | tout à zéro |
| E185 | 4 | `BDA7C2BF` | varie entre deux lectures |
| E186 | 4 | `3FC47A36` | varie entre deux lectures |
| E187 | 4 | `3F67E136` | varie entre deux lectures |
| E188 | 4 | `142A1428` | varie entre deux lectures |
| E189 | 4 | `00000000` | tout à zéro |
| E18A | 4 | `71717171` |  |
| E18B | 4 | `71717171` |  |
| E18C | 4 | `00000000` | tout à zéro |
| E18D | 4 | `00000000` | tout à zéro |
| E18E | 4 | `00000000` | tout à zéro |
| E18F | 4 | `00000000` | tout à zéro |
| E190 | 4 | `00000000` | tout à zéro |
| E191 | 4 | `00000000` | tout à zéro |
| E192 | 4 | `00000000` | tout à zéro |
| E193 | 4 | `41DE6366` | varie entre deux lectures |
| E194 | 4 | `00000000` | tout à zéro |
| E195 | 4 | `00000000` | tout à zéro |
| E196 | 8 | `000000003DB0CC99` |  |
| EBF9 | 2 | `0000` | tout à zéro |
| EBFA | 1 | `04` |  |
| EBFB | 4 | `00000000` | tout à zéro |
| EBFC | 4 | `00000000` | tout à zéro |
| EBFD | 4 | `00000163` | varie entre deux lectures |
| EBFE | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| EBFF | 1 | `01` |  |
| F040 | 4 | `00000001` |  |
| F060 | 4 | `40000800` |  |
| F062 | 1 | `FF` | tout à 0xFF |
| F075 | 20 | `494E562D4543484F20202020…` | ASCII « INV-ECHO » |
| F0AB | 6 | `000000000000` | tout à zéro |
| FD01 | 256 | `(masqué : bloc opaque)` | table ou structure de 256 octets |
| FD02 | 256 | `(masqué : bloc opaque)` | table ou structure de 256 octets |
| FD06 | 2 | `2710` |  |
| FD07 | 2 | `000B` |  |
| FD08 | 2 | `0009` |  |
| FD09 | 2 | `0008` |  |
| FD0A | 20 | `323931413531383031523239…` | ASCII « 291A51801R291A51801R » |
| FD0D | 1 | `00` | tout à zéro |
| FD0E | 2 | `0000` | tout à zéro |
| FD0F | 2 | `0000` | tout à zéro |
| FD10 | 2 | `9280` |  |
| FD16 | 2 | `8020` |  |
| FD17 | 2 | `8060` | varie entre deux lectures |
| FD18 | 2 | `8040` | varie entre deux lectures |
| FD19 | 2 | `5430` | varie entre deux lectures |
| FD1A | 2 | `49E0` |  |
| FD1C | 2 | `9B80` | varie entre deux lectures |
| FD1E | 2 | `0000` | tout à zéro |
| FD1F | 2 | `0000` | tout à zéro |
| FD22 | 2 | `0000` | tout à zéro |
| FD23 | 2 | `0000` | tout à zéro |
| FD24 | 2 | `0000` | tout à zéro |
| FD25 | 2 | `0000` | tout à zéro |
| FD26 | 2 | `0000` | tout à zéro |
| FD27 | 2 | `0000` | tout à zéro |
| FD28 | 2 | `0000` | tout à zéro |
| FD29 | 1 | `00` | tout à zéro |
| FD2A | 2 | `0000` | tout à zéro |
| FD2B | 2 | `0000` | tout à zéro |
| FD2C | 1 | `00` | tout à zéro |
| FD2D | 1 | `00` | tout à zéro |
| FD2E | 2 | `0000` | tout à zéro |
| FD2F | 2 | `0000` | tout à zéro |
| FD30 | 2 | `0000` | tout à zéro |
| FD31 | 1 | `03` |  |
| FD32 | 1 | `01` |  |
| FD33 | 2 | `8020` |  |
| FD34 | 2 | `8030` | varie entre deux lectures |
| FD35 | 2 | `8030` | varie entre deux lectures |
| FD3A | 1 | `00` | tout à zéro |
| FD3D | 1 | `00` | tout à zéro |
| FD40 | 2 | `0000` | varie entre deux lectures, tout à zéro |
| FD43 | 1 | `01` |  |
| FD47 | 2 | `0000` | tout à zéro |
| FD4A | 1 | `00` | tout à zéro |
| FD4D | 1 | `00` | tout à zéro |
| FD51 | 1 | `00` | tout à zéro |
| FD52 | 1 | `00` | tout à zéro |
| FD58 | 2 | `4563` |  |
| FD5F | 2 | `0000` | tout à zéro |
| FD60 | 2 | `0000` | tout à zéro |
| FD61 | 2 | `0000` | tout à zéro |
| FD65 | 2 | `0001` |  |
| FD66 | 1 | `00` | tout à zéro |
| FD67 | 52 | `000000000000000000000000…` | tout à zéro |
| FD68 | 3 | `000000…` | réponse tronquée, à relire, tout à zéro |
| FD69 | 10 | `71717171717171717171` | table ou structure de 10 octets |
| FD6A | 2 | `000C` | varie entre deux lectures |
| FD6B | 2 | `FFF5` | varie entre deux lectures |
| FD6C | 2 | `0001` |  |
| FD6D | 2 | `0680` | varie entre deux lectures |
| FD6E | 2 | `0680` | varie entre deux lectures |
| FD6F | 2 | `0000` | tout à zéro |
| FD70 | 2 | `06FA` | varie entre deux lectures |
| FD71 | 2 | `8000` |  |
| FD73 | 2 | `2600` |  |
| FD74 | 2 | `06F7` |  |
| FD77 | 2 | `0633` |  |
| FD78 | 1 | `00` | tout à zéro |
| FD79 | 4 | `00000000` | tout à zéro |
| FD7A | 4 | `0000F2FF` |  |
| FD7B | 4 | `71717171` |  |
| FD7C | 4 | `71717171` |  |
| FD7D | 4 | `71710000` |  |
| FD7E | 2 | `0000` | tout à zéro |
| FD81 | 4 | `00001B22` |  |
| FD82 | 4 | `82C20000` |  |
| FD83 | 4 | `00000000` | tout à zéro |
| FD88 | 2 | `0633` |  |
| FD8A | 1 | `02` |  |
| FD8C | 2 | `0000` | varie entre deux lectures, tout à zéro |
| FD8D | 2 | `06F9` | varie entre deux lectures |
| FD8E | 1 | `00` | tout à zéro |
| FD8F | 4 | `00000000` | tout à zéro |
| FD90 | 2 | `0000` | tout à zéro |
| FD91 | 2 | `0000` | tout à zéro |
| FD92 | 1 | `00` | tout à zéro |
| FD94 | 2 | `034C` |  |
| FD95 | 1 | `01` |  |
| FD96 | 2 | `0705` |  |
| FD97 | 2 | `0705` |  |
| FDA0 | 2 | `0000` | tout à zéro |
| FDA2 | 2 | `06FE` | varie entre deux lectures |
| FDA4 | 2 | `079A` |  |
| FDA5 | 2 | `0000` | tout à zéro |
| FDA6 | 2 | `2C7B` | varie entre deux lectures |
| FDA7 | 2 | `0AEC` |  |
| FDF3 | 2 | `1208` |  |
| FDF4 | 2 | `FF8B` | varie entre deux lectures |
| FDF5 | 2 | `0000` | tout à zéro |
| FDF6 | 2 | `0788` | varie entre deux lectures |
| FDF7 | 1 | `01` |  |
| FDF8 | 2 | `0000` | tout à zéro |
| FDF9 | 2 | `0000` | tout à zéro |
