# ECU 0xDB : BMS batterie de traction (LBC / BECM-B+EnergyCtrl)

Requête `18DADBF1`, réponse `18DAF1DB`, service 22. Fournisseur ou base de diagnostic : RE2CADBMS3.

428 PIDs répondent : 306 identifié, 6 probable fort (4-5), 16 probable moyen (3), 11 probable faible (1-2), 89 inconnu.

Colonnes : l'indice va de 1 (piste) à 5 (certain) ; la valeur brute est la dernière lecture du scan, coupée à 12 octets ; « varie » signale deux lectures différentes à quelques secondes d'écart.

## Identifiés (306)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| 9000 | 4 | `3B3EE7EE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9001 | 2 | `19D0` | 5/5 | Traction battery state of charge (CanZE : Battery SOC(Zxx_bsoc_avg) ; Real State of Charge) | (raw - 300) x 0.01 = 63.08 % | fork OBDb R5, OBDb Renault-Captur, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9002 | 2 | `1763` | 5/5 | DC battery state of charge (CanZE : Battery USOC(Wxx_usoc_avg)) | raw x 0.01 = 59.87 % | fork OBDb R5, OBDb Renault-Captur, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9003 | 2 | `2703` | 5/5 | DC battery state of health (CanZE : Battery SOH(Zxx_sohe_avg)) | raw x 0.01 = 99.87 % | fork OBDb R5, OBDb Renault-Captur, Renault-Scenic, CanZE Zoe Ph2 |
| 9005 | 2 | `0DF4` | 5/5 | Tension du pack HT (V). Le fork la nomme « Open circuit voltage » avec /100 | raw/10 = 357.2 V | CanZE Zoe Ph2 « Pack Voltage », OBDb Renault-Scenic ; 357,2 V = 92 cellules x 3,88 V. La formule du fork (/100, soit 35,72 V) est fausse d'un facteur 10 ; varie entre deux lectures |
| 9006 | 4 | `000594E0` | 5/5 | Somme des tensions cellules (V). Le fork la nomme « Average voltage of cells » avec /69632 | raw/1024 = 357.219 V | CanZE Zoe Ph2 « Sum of all Cell Voltage », OBDb Nissan-Ariya ; la formule du fork donne 5,25 V, incohérent ; varie entre deux lectures |
| 9007 | 2 | `0F8E` | 5/5 | Highest cell voltage level (CanZE : Maximum Cell Voltage(Wxx_cell_v_max)) | raw x 0.000976563 = 3.8887 V | fork OBDb R5, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9008 | 1 | `51` | 5/5 | Cell with the highest voltage (CanZE : Number of Maximum Cell Voltage(Wxx_cell_v_max_nr)) | raw = 81 | fork OBDb R5, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9009 | 2 | `0F83` | 5/5 | Lowest cell voltage level (CanZE : Minimum Cell Voltage(Wxx_cell_v_min)) | raw x 0.000976563 = 3.8779 V | fork OBDb R5, CanZE Zoe Ph2 ; varie entre deux lectures |
| 900A | 1 | `00` | 5/5 | Cell with the lowest voltage (CanZE : Number of Minimum Cell Voltage(Wxx_cell_v_min_nr)) | raw = 0 | fork OBDb R5, CanZE Zoe Ph2 |
| 900D | 4 | `0000BB87` | 4/5 | Instant Current of Battery (CAN value)(Wxx_bat_i_10ms_out) | (raw - 48000) x 0.025 = 0.175 A | CanZE Zoe Ph2 ; varie entre deux lectures |
| 900E | 2 | `211A` | 4/5 | Maximum Generated Power (After Restriction)(Wxx_rgn_pw_lngtrm) | raw x 0.01 = 84.74 kW | CanZE Zoe Ph2 |
| 900F | 2 | `44AC` | 4/5 | Maximum Available Power (After Restriction)(Wxx_dchg_pw_lngtrm) | raw x 0.01 = 175.8 kW | CanZE Zoe Ph2 |
| 9011 | 2 | `33AF` | 5/5 | Computer power supply (CanZE : Low Voltage Supply(Wxx_raw_14v_mes)) | raw x 0.000976563 = 12.9209 V | fork OBDb R5, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9012 | 2 | `0389` | 5/5 | Traction battery compartment temperature (CanZE : Average Temperature(Wxx_temp_avg) ; Mean battery compartment temp) | (raw - 640) x 0.0625 = 16.5625 °C | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9013 | 2 | `0387` | 5/5 | Traction battery minimum temperature (CanZE : Minimum Temperature(Wxx_temp_min)) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Renault-Captur, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9014 | 2 | `0397` | 5/5 | Traction battery max temperature (CanZE : Maximum Temperature(Wxx_temp_max)) | (raw - 640) x 0.0625 = 17.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9018 | 2 | `10FC` | 4/5 | Maximum Charge Power (after restriction)(Wxx_chg_pw) ; Maximum battery input power ; Maximum charge power | raw x 0.01 = 43.48 kW | OBDb Renault-Captur, CanZE Zoe Ph2 |
| 9019 | 1 | `00` | 4/5 | End Of Charge flag(Wbx_chg_end) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 901B | 25 | `(masqué : numéro de série)` | 4/5 | Battery Identification Number (BIN).25 ; Battery Identification Number (BIN).24 ; Battery Identification Number (BIN).23 (+22 signaux) | (masqué) | CanZE Zoe Ph2 |
| 901C | 20 | `(masqué : numéro de série)` | 4/5 | Traceability Identification Number (TIN).19 ; Traceability Identification Number (TIN).18 ; Traceability Identification Number (TIN).17 (+16 signaux) | (masqué) | CanZE Zoe Ph2 ; réponse plus longue que la référence |
| 901D | 8 | `(masqué : numéro de série)` | 4/5 | Functional Identification Number (FIN).01 ; Functional Identification Number (FIN).02 ; Functional Identification Number (FIN).03 (+5 signaux) | (masqué) | CanZE Zoe Ph2 |
| 9020 | 4 | `FFFFFFFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9021 | 2 | `0F83` | 5/5 | Battery cell voltage no. 1 (CanZE : Cell 1 Voltage(Wtx_cell_v[0]) ; Cell 01 V) | raw x 0.000976563 = 3.8779 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9022 | 2 | `0F83` | 5/5 | Battery cell voltage no. 2 (CanZE : Cell 2 Voltage(Wtx_cell_v[1]) ; Cell 02 V) | raw x 0.000976563 = 3.8779 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9023 | 2 | `0F82` | 5/5 | Battery cell voltage no. 3 (CanZE : Cell 3 Voltage(Wtx_cell_v[2]) ; Cell 03 V) | raw x 0.000976563 = 3.877 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9024 | 2 | `0F85` | 5/5 | Battery cell voltage no. 4 (CanZE : Cell 4 Voltage(Wtx_cell_v[3]) ; Cell 04 V) | raw x 0.000976563 = 3.8799 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9025 | 2 | `0F85` | 5/5 | Battery cell voltage no. 5 (CanZE : Cell 5 Voltage(Wtx_cell_v[4]) ; Cell 05 V) | raw x 0.000976563 = 3.8799 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9026 | 2 | `0F87` | 5/5 | Battery cell voltage no. 6 (CanZE : Cell 6 Voltage(Wtx_cell_v[5]) ; Cell 06 V) | raw x 0.000976563 = 3.8818 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9027 | 2 | `0F87` | 5/5 | Battery cell voltage no. 7 (CanZE : Cell 7 Voltage(Wtx_cell_v[6]) ; Cell 07 V) | raw x 0.000976563 = 3.8818 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9028 | 2 | `0F84` | 5/5 | Battery cell voltage no. 8 (CanZE : Cell 8 Voltage(Wtx_cell_v[7]) ; Cell 08 V) | raw x 0.000976563 = 3.8789 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9029 | 2 | `0F87` | 5/5 | Battery cell voltage no. 9 (CanZE : Cell 9 Voltage(Wtx_cell_v[8]) ; Cell 09 V) | raw x 0.000976563 = 3.8818 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 902A | 2 | `0F85` | 5/5 | Battery cell voltage no. 10 (CanZE : Cell 10 Voltage(Wtx_cell_v[9]) ; Cell 10 V) | raw x 0.000976563 = 3.8799 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 902B | 2 | `0F85` | 5/5 | Battery cell voltage no. 11 (CanZE : Cell 11 Voltage(Wtx_cell_v[10]) ; Cell 11 V) | raw x 0.000976563 = 3.8799 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 902C | 2 | `0F85` | 5/5 | Battery cell voltage no. 12 (CanZE : Cell 12 Voltage(Wtx_cell_v[11]) ; Cell 12 V) | raw x 0.000976563 = 3.8799 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 902D | 2 | `0F89` | 5/5 | Battery cell voltage no. 13 (CanZE : Cell 13 Voltage(Wtx_cell_v[12]) ; Cell 13 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 902E | 2 | `0F89` | 5/5 | Battery cell voltage no. 14 (CanZE : Cell 14 Voltage(Wtx_cell_v[13]) ; Cell 14 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 902F | 2 | `0F8A` | 5/5 | Battery cell voltage no. 15 (CanZE : Cell 15 Voltage(Wtx_cell_v[14]) ; Cell 15 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9030 | 2 | `0F88` | 5/5 | Battery cell voltage no. 16 (CanZE : Cell 16 Voltage(Wtx_cell_v[15]) ; Cell 16 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9031 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 17 (CanZE : Cell 17 Voltage(Wtx_cell_v[16]) ; Cell 17 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9032 | 2 | `0F89` | 5/5 | Battery cell voltage no. 18 (CanZE : Cell 18 Voltage(Wtx_cell_v[17]) ; Cell 18 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9033 | 2 | `0F87` | 5/5 | Battery cell voltage no. 19 (CanZE : Cell 19 Voltage(Wtx_cell_v[18]) ; Cell 19 V) | raw x 0.000976563 = 3.8818 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9034 | 2 | `0F89` | 5/5 | Battery cell voltage no. 20 (CanZE : Cell 20 Voltage(Wtx_cell_v[19]) ; Cell 20 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9035 | 2 | `0F89` | 5/5 | Battery cell voltage no. 21 (CanZE : Cell 21 Voltage(Wtx_cell_v[20]) ; Cell 21 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9036 | 2 | `0F80` | 5/5 | Battery cell voltage no. 22 (CanZE : Cell 22 Voltage(Wtx_cell_v[21]) ; Cell 22 V) | raw x 0.000976563 = 3.875 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9037 | 2 | `0F89` | 5/5 | Battery cell voltage no. 23 (CanZE : Cell 23 Voltage(Wtx_cell_v[22]) ; Cell 23 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9038 | 2 | `0F89` | 5/5 | Battery cell voltage no. 24 (CanZE : Cell 24 Voltage(Wtx_cell_v[23]) ; Cell 24 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9039 | 2 | `0F88` | 5/5 | Battery cell voltage no. 25 (CanZE : Cell 25 Voltage(Wtx_cell_v[24]) ; Cell 25 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 903A | 2 | `0F8A` | 5/5 | Battery cell voltage no. 26 (CanZE : Cell 26 Voltage(Wtx_cell_v[25]) ; Cell 26 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 903B | 2 | `0F89` | 5/5 | Battery cell voltage no. 27 (CanZE : Cell 27 Voltage(Wtx_cell_v[26]) ; Cell 27 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 903C | 2 | `0F89` | 5/5 | Battery cell voltage no. 28 (CanZE : Cell 28 Voltage(Wtx_cell_v[27]) ; Cell 28 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 903D | 2 | `0F89` | 5/5 | Battery cell voltage no. 29 (CanZE : Cell 29 Voltage(Wtx_cell_v[28]) ; Cell 29 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 903E | 2 | `0F89` | 5/5 | Battery cell voltage no. 30 (CanZE : Cell 30 Voltage(Wtx_cell_v[29]) ; Cell 30 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 903F | 2 | `0F89` | 5/5 | Battery cell voltage no. 31 (CanZE : Cell 31 Voltage(Wtx_cell_v[30]) ; Cell 31 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9040 | 4 | `FFFFFFFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9041 | 2 | `0F85` | 5/5 | Battery cell voltage no. 32 (CanZE : Cell 32 Voltage(Wtx_cell_v[31]) ; Cell 32 V) | raw x 0.000976563 = 3.8799 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9042 | 2 | `0F88` | 5/5 | Battery cell voltage no. 33 (CanZE : Cell 33 Voltage(Wtx_cell_v[32]) ; Cell 33 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9043 | 2 | `0F88` | 5/5 | Battery cell voltage no. 34 (CanZE : Cell 34 Voltage(Wtx_cell_v[33]) ; Cell 34 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9044 | 2 | `0F89` | 5/5 | Battery cell voltage no. 35 (CanZE : Cell 35 Voltage(Wtx_cell_v[34]) ; Cell 35 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9045 | 2 | `0F87` | 5/5 | Battery cell voltage no. 36 (CanZE : Cell 36 Voltage(Wtx_cell_v[35]) ; Cell 36 V) | raw x 0.000976563 = 3.8818 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9046 | 2 | `0F89` | 5/5 | Battery cell voltage no. 37 (CanZE : Cell 37 Voltage(Wtx_cell_v[36]) ; Cell 37 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9047 | 2 | `0F8C` | 5/5 | Battery cell voltage no. 38 (CanZE : Cell 38 Voltage(Wtx_cell_v[37]) ; Cell 38 V) | raw x 0.000976563 = 3.8867 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9048 | 2 | `0F89` | 5/5 | Battery cell voltage no. 39 (CanZE : Cell 39 Voltage(Wtx_cell_v[38]) ; Cell 39 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9049 | 2 | `0F89` | 5/5 | Battery cell voltage no. 40 (CanZE : Cell 40 Voltage(Wtx_cell_v[39]) ; Cell 40 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 904A | 2 | `0F89` | 5/5 | Battery cell voltage no. 41 (CanZE : Cell 41 Voltage(Wtx_cell_v[40]) ; Cell 41 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 904B | 2 | `0F8A` | 5/5 | Battery cell voltage no. 42 (CanZE : Cell 42 Voltage(Wtx_cell_v[41]) ; Cell 42 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 904C | 2 | `0F87` | 5/5 | Battery cell voltage no. 43 (CanZE : Cell 43 Voltage(Wtx_cell_v[42]) ; Cell 43 V) | raw x 0.000976563 = 3.8818 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 904D | 2 | `0F88` | 5/5 | Battery cell voltage no. 44 (CanZE : Cell 44 Voltage(Wtx_cell_v[43]) ; Cell 44 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 904E | 2 | `0F89` | 5/5 | Battery cell voltage no. 45 (CanZE : Cell 45 Voltage(Wtx_cell_v[44]) ; Cell 45 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 904F | 2 | `0F89` | 5/5 | Battery cell voltage no. 46 (CanZE : Cell 46 Voltage(Wtx_cell_v[45]) ; Cell 46 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9050 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 47 (CanZE : Cell 47 Voltage(Wtx_cell_v[46]) ; Cell 47 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9051 | 2 | `0F88` | 5/5 | Battery cell voltage no. 48 (CanZE : Cell 48 Voltage(Wtx_cell_v[47]) ; Cell 48 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9052 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 49 (CanZE : Cell 49 Voltage(Wtx_cell_v[48]) ; Cell 49 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9053 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 50 (CanZE : Cell 50 Voltage(Wtx_cell_v[49]) ; Cell 50 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9054 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 51 (CanZE : Cell 51 Voltage(Wtx_cell_v[50]) ; Cell 51 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9055 | 2 | `0F89` | 5/5 | Battery cell voltage no. 52 (CanZE : Cell 52 Voltage(Wtx_cell_v[51]) ; Cell 52 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9056 | 2 | `0F89` | 5/5 | Battery cell voltage no. 53 (CanZE : Cell 53 Voltage(Wtx_cell_v[52]) ; Cell 53 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9057 | 2 | `0F89` | 5/5 | Battery cell voltage no. 54 (CanZE : Cell 54 Voltage(Wtx_cell_v[53]) ; Cell 54 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9058 | 2 | `0F89` | 5/5 | Battery cell voltage no. 55 (CanZE : Cell 55 Voltage(Wtx_cell_v[54]) ; Cell 55 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9059 | 2 | `0F8C` | 5/5 | Battery cell voltage no. 56 (CanZE : Cell 56 Voltage(Wtx_cell_v[55]) ; Cell 56 V) | raw x 0.000976563 = 3.8867 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 905A | 2 | `0F88` | 5/5 | Battery cell voltage no. 57 (CanZE : Cell 57 Voltage(Wtx_cell_v[56]) ; Cell 57 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 905B | 2 | `0F8C` | 5/5 | Battery cell voltage no. 58 (CanZE : Cell 58 Voltage(Wtx_cell_v[57]) ; Cell 58 V) | raw x 0.000976563 = 3.8867 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 905C | 2 | `0F8A` | 5/5 | Battery cell voltage no. 59 (CanZE : Cell 59 Voltage(Wtx_cell_v[58]) ; Cell 59 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 905D | 2 | `0F88` | 5/5 | Battery cell voltage no. 60 (CanZE : Cell 60 Voltage(Wtx_cell_v[59]) ; Cell 60 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 905E | 2 | `0F8A` | 5/5 | Battery cell voltage no. 61 (CanZE : Cell 61 Voltage(Wtx_cell_v[60]) ; Cell 61 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 905F | 2 | `0F8A` | 5/5 | Battery cell voltage no. 62 (CanZE : Cell 62 Voltage(Wtx_cell_v[61]) ; Cell 62 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9060 | 4 | `FFFFFFFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9061 | 2 | `0F89` | 5/5 | Battery cell voltage no. 63 (CanZE : Cell 63 Voltage(Wtx_cell_v[62]) ; Cell 63 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9062 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 64 (CanZE : Cell 64 Voltage(Wtx_cell_v[63]) ; Cell 64 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9063 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 65 (CanZE : Cell 65 Voltage(Wtx_cell_v[64]) ; Cell 65 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9064 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 66 (CanZE : Cell 66 Voltage(Wtx_cell_v[65]) ; Cell 66 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9065 | 2 | `0F89` | 5/5 | Battery cell voltage no. 67 (CanZE : Cell 67 Voltage(Wtx_cell_v[66]) ; Cell 67 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9066 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 68 (CanZE : Cell 68 Voltage(Wtx_cell_v[67]) ; Cell 68 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9067 | 2 | `0F87` | 5/5 | Battery cell voltage no. 69 (CanZE : Cell 69 Voltage(Wtx_cell_v[68]) ; Cell 69 V) | raw x 0.000976563 = 3.8818 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9068 | 2 | `0F8C` | 5/5 | Battery cell voltage no. 70 (CanZE : Cell 70 Voltage(Wtx_cell_v[69]) ; Cell 70 V) | raw x 0.000976563 = 3.8867 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9069 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 71 (CanZE : Cell 71 Voltage(Wtx_cell_v[70]) ; Cell 71 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 906A | 2 | `0F8C` | 5/5 | Battery cell voltage no. 72 (CanZE : Cell 72 Voltage(Wtx_cell_v[71]) ; Cell 72 V) | raw x 0.000976563 = 3.8867 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 906B | 2 | `0F89` | 5/5 | Battery cell voltage no. 73 (CanZE : Cell 73 Voltage(Wtx_cell_v[72]) ; Cell 73 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 906C | 2 | `0F8C` | 5/5 | Battery cell voltage no. 74 (CanZE : Cell 74 Voltage(Wtx_cell_v[73]) ; Cell 74 V) | raw x 0.000976563 = 3.8867 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 906D | 2 | `0F88` | 5/5 | Battery cell voltage no. 75 (CanZE : Cell 75 Voltage(Wtx_cell_v[74]) ; Cell 75 V) | raw x 0.000976563 = 3.8828 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 906E | 2 | `0F8A` | 5/5 | Battery cell voltage no. 76 (CanZE : Cell 76 Voltage(Wtx_cell_v[75]) ; Cell 76 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 906F | 2 | `0F89` | 5/5 | Battery cell voltage no. 77 (CanZE : Cell 77 Voltage(Wtx_cell_v[76]) ; Cell 77 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9070 | 2 | `0F87` | 5/5 | Battery cell voltage no. 78 (CanZE : Cell 78 Voltage(Wtx_cell_v[77]) ; Cell 78 V) | raw x 0.000976563 = 3.8818 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9071 | 2 | `0F89` | 5/5 | Battery cell voltage no. 79 (CanZE : Cell 79 Voltage(Wtx_cell_v[78]) ; Cell 79 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9072 | 2 | `0F89` | 5/5 | Battery cell voltage no. 80 (CanZE : Cell 80 Voltage(Wtx_cell_v[79]) ; Cell 80 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9073 | 2 | `0F89` | 5/5 | Battery cell voltage no. 81 (CanZE : Cell 81 Voltage(Wtx_cell_v[80]) ; Cell 81 V) | raw x 0.000976563 = 3.8838 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9074 | 2 | `0F8E` | 5/5 | Battery cell voltage no. 82 (CanZE : Cell 82 Voltage(Wtx_cell_v[81]) ; Cell 82 V) | raw x 0.000976563 = 3.8887 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9075 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 83 (CanZE : Cell 83 Voltage(Wtx_cell_v[82]) ; Cell 83 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9076 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 84 (CanZE : Cell 84 Voltage(Wtx_cell_v[83]) ; Cell 84 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9077 | 2 | `0F8A` | 5/5 | Battery cell voltage no. 85 (CanZE : Cell 85 Voltage(Wtx_cell_v[84]) ; Cell 85 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9078 | 2 | `0F83` | 5/5 | Battery cell voltage no. 86 (CanZE : Cell 86 Voltage(Wtx_cell_v[85]) ; Cell 86 V) | raw x 0.000976563 = 3.8779 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9079 | 2 | `0F8C` | 5/5 | Battery cell voltage no. 87 (CanZE : Cell 87 Voltage(Wtx_cell_v[86]) ; Cell 87 V) | raw x 0.000976563 = 3.8867 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 907A | 2 | `0F8A` | 5/5 | Battery cell voltage no. 88 (CanZE : Cell 88 Voltage(Wtx_cell_v[87]) ; Cell 88 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 907B | 2 | `0F8C` | 5/5 | Battery cell voltage no. 89 (CanZE : Cell 89 Voltage(Wtx_cell_v[88]) ; Cell 89 V) | raw x 0.000976563 = 3.8867 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 907C | 2 | `0F8A` | 5/5 | Battery cell voltage no. 90 (CanZE : Cell 90 Voltage(Wtx_cell_v[89]) ; Cell 90 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 907D | 2 | `0F8A` | 5/5 | Battery cell voltage no. 91 (CanZE : Cell 91 Voltage(Wtx_cell_v[90]) ; Cell 91 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 907E | 2 | `0F8A` | 5/5 | Battery cell voltage no. 92 (CanZE : Cell 92 Voltage(Wtx_cell_v[91]) ; Cell 92 V) | raw x 0.000976563 = 3.8848 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 907F | 2 | `0000` | 5/5 | Battery cell voltage no. 93 (CanZE : Cell 93 Voltage(Wtx_cell_v[92]) ; Cell 93 V) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 |
| 9080 | 4 | `0000000E` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9081 | 2 | `0000` | 5/5 | Battery cell voltage no. 94 (CanZE : Cell 94 Voltage(Wtx_cell_v[93]) ; Cell 94 V) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 |
| 9082 | 2 | `0000` | 5/5 | Battery cell voltage no. 95 (CanZE : Cell 95 Voltage(Wtx_cell_v[94]) ; Cell 95 V) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 |
| 9083 | 2 | `0000` | 5/5 | Battery cell voltage no. 96 (CanZE : Cell 96 Voltage(Wtx_cell_v[95]) ; Cell 96 V) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 |
| 9120 | 4 | `FFFF8A00` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9130 | 2 | `33C0` | 4/5 | HV CAN current sensor supply voltage(Wxx_bat_i_can_sply_dg) | raw = 13248 V | CanZE Zoe Ph2 |
| 9131 | 2 | `0387` | 5/5 | Module temperature number 1 (CanZE : Temperature sensor n°1 value.(Wtx_temp[0]) ; Cell 1 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9132 | 2 | `0387` | 5/5 | Module temperature number 2 (CanZE : Temperature sensor n°2 value.(Wtx_temp[1]) ; Cell 2 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9133 | 2 | `0387` | 5/5 | Module temperature number 3 (CanZE : Temperature sensor n°3 value.(Wtx_temp[2]) ; Cell 3 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9134 | 2 | `0387` | 5/5 | Module temperature number 4 (CanZE : Temperature sensor n°4 value.(Wtx_temp[3]) ; Cell 4 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9135 | 2 | `0387` | 5/5 | Module temperature number 5 (CanZE : Temperature sensor n°5 value.(Wtx_temp[4]) ; Cell 5 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9136 | 2 | `0387` | 5/5 | Module temperature number 6 (CanZE : Temperature sensor n°6 value.(Wtx_temp[5]) ; Cell 6 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9137 | 2 | `0387` | 5/5 | Module temperature number 7 (CanZE : Temperature sensor n°7 value.(Wtx_temp[6]) ; Cell 7 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9138 | 2 | `0387` | 5/5 | Module temperature number 8 (CanZE : Temperature sensor n°8 value.(Wtx_temp[7]) ; Cell 8 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9139 | 2 | `0387` | 5/5 | Module temperature number 9 (CanZE : Temperature sensor n°9 value(Wtx_temp[8]) ; Cell 9 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 913A | 2 | `0397` | 5/5 | Module temperature number 10 (CanZE : Temperature sensor n°10 value[Wtx_temp[9]] ; Cell 10 Temperature) | (raw - 640) x 0.0625 = 17.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 913B | 2 | `0397` | 5/5 | Module temperature number 11 (CanZE : Temperature sensor n°11 value[Wtx_temp[10]] ; Cell 11 Temperature) | (raw - 640) x 0.0625 = 17.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 913C | 2 | `0387` | 5/5 | Module temperature number 12 (CanZE : Temperature sensor n°12 value[Wtx_temp[11]] ; Cell 12 Temperature) | (raw - 640) x 0.0625 = 16.4375 °C | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 913D | 2 | `07F0` | 4/5 | Temperature sensor n°13 value[Wtx_temp[12]] | (raw - 640) x 0.0625 = 87 °C | CanZE Zoe Ph2 |
| 913E | 2 | `07F0` | 4/5 | Temperature sensor n°14 value[Wtx_temp[13]] | (raw - 640) x 0.0625 = 87 °C | CanZE Zoe Ph2 |
| 913F | 2 | `07F0` | 4/5 | Temperature sensor n°15 value[Wtx_temp[14]] | (raw - 640) x 0.0625 = 87 °C | CanZE Zoe Ph2 |
| 9140 | 4 | `00000002` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9141 | 2 | `07F0` | 4/5 | Temperature sensor n°16 value[Wtx_temp[15]] | (raw - 640) x 0.0625 = 87 °C | CanZE Zoe Ph2 |
| 9160 | 4 | `FFF80000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9173 | 2 | `0487` | 4/5 | Cooling temperature(raw voltage) T1_MEA(Wxx_raw_temp_1_v) | raw x 0.00195312 [bits 4-15] = 2.2637 V | CanZE Zoe Ph2 ; varie entre deux lectures |
| 9174 | 2 | `0830` | 4/5 | Skin temperature(raw voltage) T2_MEA(Wxx_raw_temp_2_v) | raw x 0.00195312 [bits 4-15] = 4.0938 V | CanZE Zoe Ph2 |
| 9175 | 1 | `10` | 4/5 | Temperature sensor n°1 raw AD voltage(Wtx_raw_temp_v[0]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 9176 | 1 | `10` | 4/5 | Temperature sensor n°2 raw AD voltage(Wtx_raw_temp_v[1]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 9177 | 1 | `10` | 4/5 | Temperature sensor n°3 raw AD voltage(Wtx_raw_temp_v[2]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 9178 | 1 | `10` | 4/5 | Temperature sensor n°4 raw AD voltage(Wtx_raw_temp_v[3]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 9179 | 1 | `10` | 4/5 | Temperature sensor n°5 raw AD voltage(Wtx_raw_temp_v[4]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 917A | 1 | `10` | 4/5 | Temperature sensor n°6 raw AD voltage(Wtx_raw_temp_v[5]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 917B | 1 | `10` | 4/5 | Temperature sensor n°7 raw AD voltage(Wtx_raw_temp_v[6]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 917C | 1 | `10` | 4/5 | Temperature sensor n°8 raw AD voltage(Wtx_raw_temp_v[7]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 917D | 1 | `10` | 4/5 | Temperature sensor n°9 raw AD voltage(Wtx_raw_temp_v[8]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 917E | 1 | `0F` | 4/5 | Temperature sensor n°10 raw AD voltage(Wtx_raw_temp_v[9]) | raw x 0.0625 = 0.9375 V | CanZE Zoe Ph2 |
| 917F | 1 | `0F` | 4/5 | Temperature sensor n°11 raw AD voltage(Wtx_raw_temp_v[10]) | raw x 0.0625 = 0.9375 V | CanZE Zoe Ph2 |
| 9180 | 4 | `0000003E` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9181 | 1 | `10` | 4/5 | Temperature sensor n°12 raw AD voltage(Wtx_raw_temp_v[11]) | raw x 0.0625 = 1 V | CanZE Zoe Ph2 |
| 9182 | 1 | `00` | 4/5 | Temperature sensor n°13 raw AD voltage(Wtx_raw_temp_v[12]) | raw x 0.0625 = 0 V | CanZE Zoe Ph2 |
| 9183 | 1 | `00` | 4/5 | Temperature sensor n°14 raw AD voltage(Wtx_raw_temp_v[13]) | raw x 0.0625 = 0 V | CanZE Zoe Ph2 |
| 9184 | 1 | `00` | 4/5 | Temperature sensor n°15 raw AD voltage(Wtx_raw_temp_v[14]) | raw x 0.0625 = 0 V | CanZE Zoe Ph2 |
| 9185 | 1 | `00` | 4/5 | Temperature sensor n°16 raw AD voltage(Wtx_raw_temp_v[15]) | raw x 0.0625 = 0 V | CanZE Zoe Ph2 |
| 91A0 | 4 | `76800000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 91B7 | 2 | `04D0` | 4/5 | Board temperature (Main CPU)(Wxx_raw_cpu_temp) | (raw - 640) x 0.0625 = 37 °C | CanZE Zoe Ph2 |
| 91B9 | 2 | `199E` | 4/5 | Battery SOC min(Zxx_bsoc_min) | (raw - 300) x 0.01 = 62.58 % | CanZE Zoe Ph2 |
| 91BA | 2 | `19EC` | 4/5 | Battery SOC max(Zxx_bsoc_max) | (raw - 300) x 0.01 = 63.36 % | CanZE Zoe Ph2 |
| 91BC | 2 | `03B9` | 4/5 | Battery SOH (Available Power calculation)(Zxx_sohap) | raw x 0.1 = 95.3 % | CanZE Zoe Ph2 |
| 91BD | 2 | `03E5` | 4/5 | Battery SOH (Generated Power calculation)(Zxx_sohgp) | raw x 0.1 = 99.7 % | CanZE Zoe Ph2 |
| 91BE | 2 | `041B` | 4/5 | ADC 5V reference / P5VPREF_DIAG (MAIN CPU)(Wxx_raw_5v_ref_diag) | raw x 0.00195312 [bits 4-15] = 2.0527 V | CanZE Zoe Ph2 |
| 91C0 | 4 | `8007BDC2` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 91C1 | 3 | `030C05` | 4/5 | Pack Time Life (since 1st power-up)(Wxx_abs_time_pack) | raw = 199685 min | CanZE Zoe Ph2 |
| 91C6 | 2 | `0178` | 4/5 | DC resistance (charge direction)(Wxx_dcr_chg) | raw x 0.25 = 94 mOhm | CanZE Zoe Ph2 |
| 91C7 | 2 | `0177` | 4/5 | DC resistance (discharge direction)(Wxx_dcr_dchg) | raw x 0.25 = 93.75 mOhm | CanZE Zoe Ph2 |
| 91C8 | 3 | `007AD3` | 5/5 | DC battery capacity (CanZE : Available Energy(Wxx_avl_e)) | raw x 0.001 = 31.443 kW | fork OBDb R5, OBDb Renault-Captur, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 91CA | 1 | `00` | 4/5 | Main relay control request(Wxx_chg_rly_ctl) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91CB | 1 | `00` | 4/5 | Precharge relay control request(Wxx_pchg_rly_ctl) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91CD | 2 | `03AF` | 5/5 | Traction battery input water temperature (CanZE : Cooling temperature(Wxx_raw_temp_1)) | (raw - 640) x 0.0625 = 18.9375 °C | fork OBDb R5, CanZE Zoe Ph2 ; varie entre deux lectures |
| 91CF | 4 | `80027523` | 5/5 | Kilométrage de la batterie de traction (km) | (raw-0x80000000)/32 = 5033.09 km | fork OBDb R5, CanZE Zoe Ph2 « Battery mileage » ; 5033 km pour un odomètre à 5136 km |
| 91D0 | 1 | `01` | 4/5 | Charge relay diag feedback (RELAY1_DIAG)(Wbx_chg_rly_ctl_dg) | raw [bits 7-7] = 1 | CanZE Zoe Ph2 |
| 91D1 | 50 | `000000000000000000000005…` | 4/5 | Charge Deplating Driving history (T°Max/BSOC)(Ztx_drv_cd_mtrx).25 ; Charge Deplating Driving history (T°Max/BSOC)(Ztx_drv_cd_mtrx).24 ; Charge Deplating Driving history (T°Max/BSOC)(Ztx_drv_cd_mtrx).23 (+22 signaux) |  | CanZE Zoe Ph2 |
| 91D2 | 50 | `000000000000000000000000…` | 4/5 | Parking history (T°Max/BSOC)(Zxx_prk_mtrx).25 ; Parking history (T°Max/BSOC)(Zxx_prk_mtrx).24 ; Parking history (T°Max/BSOC)(Zxx_prk_mtrx).23 (+22 signaux) |  | CanZE Zoe Ph2 |
| 91DF | 1 | `01` | 4/5 | Precharge relay diag feedback (RELAY2_DIAG)(Wbx_rly_2_ctl_dg) | raw [bits 7-7] = 1 % | CanZE Zoe Ph2 |
| 91E0 | 4 | `83C87FE0` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 91E5 | 1 | `00` | 4/5 | VBATP1_CMD - Bypass request(Wbx_lv_sply_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91E6 | 1 | `00` | 4/5 | VBATP1_CMD - Bypass value(Wbx_lv_sply_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91E7 | 1 | `00` | 4/5 | P12VP_CURR_CMD - Bypass request(Wbx_bat_i_can_sply_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91E8 | 1 | `00` | 4/5 | P12VP_CURR_CMD - Bypass value(Wbx_bat_i_can_sply_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91E9 | 1 | `00` | 4/5 | RELAY1_CMD - Bypass request(Wbx_chg_rly_ctl_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91EA | 1 | `00` | 4/5 | RELAY1_CMD - Bypass value(Wbx_chg_rly_ctl_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91EB | 1 | `00` | 4/5 | RELAY2_CMD - Bypass request(Wbx_pchg_rly_ctl_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91EC | 1 | `00` | 4/5 | RELAY2_CMD - Bypass value(Wbx_pchg_rly_ctl_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91ED | 1 | `00` | 4/5 | RELAY3_CMD - Bypass request(Wbx_rly_3_ctl_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91EE | 1 | `00` | 4/5 | RELAY3_CMD - Bypass value(Wbx_rly_3_ctl_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 91F3 | 1 | `01` | 4/5 | Relay 3 diag feedback (RELAY3_DIAG)(Wbx_rly_3_ctl_dg) | raw [bits 7-7] = 1 | CanZE Zoe Ph2 |
| 91F6 | 1 | `00` | 5/5 | Traction battery service plug interlock (CanZE : Interlock1 raw state(Wsx_raw_intlck1)) | raw [bits 5-7] = 0 | fork OBDb R5, CanZE Zoe Ph2 |
| 91F7 | 1 | `00` | 5/5 | Traction battery interlock (CanZE : Interlock2 raw state(Wsx_raw_intlck2)) | raw [bits 5-7] = 0 | fork OBDb R5, CanZE Zoe Ph2 |
| 91F8 | 1 | `00` | 4/5 | Interlock3 raw state(Wsx_raw_intlck3) | raw [bits 5-7] = 0 | CanZE Zoe Ph2 |
| 91F9 | 1 | `01` | 4/5 | Interlock4 raw state(Wsx_raw_intlck4) | raw [bits 5-7] = 1 | CanZE Zoe Ph2 |
| 91FF | 50 | `000000000000000000000000…` | 4/5 | Charge Sustaining Driving history (T°Max/BSOC)(Ztx_drv_cs_mtrx).25 ; Charge Sustaining Driving history (T°Max/BSOC)(Ztx_drv_cs_mtrx).24 ; Charge Sustaining Driving history (T°Max/BSOC)(Ztx_drv_cs_mtrx).23 (+22 signaux) |  | CanZE Zoe Ph2 |
| 9200 | 4 | `FFE10000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9210 | 2 | `0005` | 4/5 | Overall number of complete charge(Zxx_full_chg_ctr) ; Complete charge cycles | raw = 5 | OBDb Renault-Captur, CanZE Zoe Ph2 |
| 9215 | 2 | `00D5` | 4/5 | Overall number of partial charge(Zxx_partial_chg_ctr) | raw = 213 | CanZE Zoe Ph2 |
| 9216 | 8 | `0000000000000101` | 5/5 | Traction battery overheating ; Cells, voltage too high (+2 signaux) (CanZE : Carrier to save SafetyMode1 root cause(Ztx_sfty_apv)) | raw [bits 0-7] = 0 | fork OBDb R5, OBDb Renault-Captur, Renault-Scenic, CanZE Zoe Ph2 ; réponse plus longue que la référence |
| 9217 | 1 | `00` | 4/5 | Relay 3 control (RELAY3_CMD)(Wbx_rly_3_ctl) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 9218 | 1 | `00` | 4/5 | Relay 4 control (RELAY4_CMD)(Wbx_rly_4_ctl) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 9219 | 1 | `01` | 4/5 | Relay 4 diag feedback (RELAY4_DG)(Wbx_rly_4_ctl_dg) | raw [bits 7-7] = 1 | CanZE Zoe Ph2 |
| 921A | 1 | `00` | 4/5 | RELAY4_CMD - Bypass request(Wbx_rly_4_ctl_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 921B | 1 | `00` | 4/5 | RELAY4_CMD - Bypass value(Wbx_rly_4_ctl_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 921C | 2 | `00A0` | 4/5 | Skin temperature (T2_MEA)(Wxx_temp_2) | (raw - 640) x 0.0625 = -30 °C | CanZE Zoe Ph2 |
| 921D | 1 | `00` | 4/5 | CAN current sensor failure indicator(Wbx_raw_bat_i_CAN_fail) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 921E | 1 | `00` | 4/5 | CAN current sensor failure information(Wsx_raw_bat_i_CAN_errinf) | raw = 0 | CanZE Zoe Ph2 |
| 9220 | 4 | `03801FFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9221 | 2 | `0000` | 5/5 | Bus bar voltage no. 1 (CanZE : Raw busbar voltage 0(Wtx_raw_busbar_v[0])) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 |
| 9222 | 2 | `0004` | 5/5 | Bus bar voltage no. 2 (CanZE : Raw busbar voltage 1(Wtx_raw_busbar_v[1])) | raw x 0.000976563 = 0.0039 V | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9223 | 2 | `0005` | 5/5 | Bus bar voltage no. 3 (CanZE : Raw busbar voltage 2(Wtx_raw_busbar_v[2])) | raw x 0.000976563 = 0.0049 V | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9224 | 2 | `FFFE` | 5/5 | Bus bar voltage no. 4 (CanZE : Raw busbar voltage 3(Wtx_raw_busbar_v[3])) | raw x 0.000976563 = 63.9981 V | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9225 | 2 | `0000` | 5/5 | Bus bar voltage no. 5 (CanZE : Raw busbar voltage 4(Wtx_raw_busbar_v[4])) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 |
| 9226 | 2 | `0000` | 5/5 | Bus bar voltage no. 6 (CanZE : Raw busbar voltage 5(Wtx_raw_busbar_v[5])) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 |
| 9227 | 2 | `0000` | 5/5 | Bus bar voltage no. 7 (CanZE : Raw busbar voltage 6(Wtx_raw_busbar_v[6])) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 |
| 9228 | 2 | `0000` | 5/5 | Bus bar voltage no. 8 (CanZE : Raw busbar voltage 7(Wtx_raw_busbar_v[7])) | raw x 0.000976563 = 0 V | fork OBDb R5, OBDb Nissan-Ariya, Renault-Scenic, CanZE Zoe Ph2 |
| 9229 | 2 | `0000` | 4/5 | Raw busbar voltage 8(Wtx_raw_busbar_v[8]) | raw x 0.000976563 = 0 V | CanZE Zoe Ph2 |
| 922A | 2 | `0000` | 4/5 | Raw busbar voltage 9(Wtx_raw_busbar_v[9]) | raw x 0.000976563 = 0 V | CanZE Zoe Ph2 |
| 922B | 2 | `0000` | 4/5 | Raw busbar voltage 10(Wtx_raw_busbar_v[10]) | raw x 0.000976563 = 0 V | CanZE Zoe Ph2 |
| 922C | 2 | `0000` | 4/5 | Raw busbar voltage 11(Wtx_raw_busbar_v[11]) | raw x 0.000976563 = 0 V | CanZE Zoe Ph2 |
| 9240 | 4 | `DA77DFFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9241 | 1 | `0A` | 4/5 | Index of thermistor with maximal temperature value(Wxx_temp_max_nr) | raw = 10 | CanZE Zoe Ph2 |
| 9242 | 1 | `01` | 5/5 | Module with, minimum temperature (CanZE : Index of thermistor with minimal temperature value(Wxx_temp_min_nr)) | raw = 1 | fork OBDb R5, OBDb Nissan-Ariya, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9243 | 4 | `000FEC6F` | 4/5 | Cumulated energy in charge (Zxx_kwh_chg) ; Cumulated energy in charge ; Energy charged, total | raw x 0.001 = 1043.57 | OBDb Renault-Captur, CanZE Zoe Ph2 |
| 9244 | 4 | `00000000` | 4/5 | Cumulated energy in discharge : CS mode(Zxx_kwh_dch_cs) | raw x 0.001 = 0 | CanZE Zoe Ph2 |
| 9245 | 4 | `00135429` | 5/5 | Cumulative energy when discharging (CanZE : Cumulated energy in discharge:CD mode(Zxx_kwh_dch_cd)) | raw x 0.001 = 1266.73 | fork OBDb R5, OBDb Renault-Scenic, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9246 | 4 | `00000000` | 4/5 | Cumulated energy in regen :CS mode(Zxx_kwh_rgn_cs) | raw x 0.001 = 0 | CanZE Zoe Ph2 |
| 9247 | 4 | `00051009` | 4/5 | Cumulated energy in regen : CD mode(Zxx_kwh_rgn_cd) ; Energy regenerated, total | raw x 0.001 = 331.785 | OBDb Renault-Captur, CanZE Zoe Ph2 |
| 9248 | 2 | `0019` | 4/5 | SOHEdegrad_K(Zxx_sohe_dgrd_k) | raw x 0.01 = 0.25 % | CanZE Zoe Ph2 |
| 9249 | 2 | `0019` | 4/5 | SOHEdegrad_K-1(Zxx_sohe_dgrd_km1) | raw x 0.01 = 0.25 % | CanZE Zoe Ph2 |
| 924A | 2 | `2703` | 4/5 | SOHEmodel_K(Zxx_sohe_mdl_k) | raw x 0.01 = 99.87 % | CanZE Zoe Ph2 |
| 924B | 2 | `2710` | 4/5 | SOHEmodel_K-1(Zxx_sohe_mdl_km1) | raw x 0.01 = 100 % | CanZE Zoe Ph2 |
| 924C | 2 | `2710` | 4/5 | SOHEAlgo(k)(Zxx_sohe_alg) | raw x 0.01 = 100 | CanZE Zoe Ph2 |
| 924E | 1 | `64` | 4/5 | SOHEAlpha(k)(Wxx_sohe_alpha) | raw x 0.5 = 50 | CanZE Zoe Ph2 |
| 924F | 4 | `8001A9A9` | 4/5 | Total cumulated capacity balanced(Zxx_bal_chg_tot) | (raw - -2147483648) x 0.000976562 = 4.19441e+06 Ah | CanZE Zoe Ph2 |
| 9250 | 4 | `800483D5` | 4/5 | Total balancing time(Zxx_bal_time_tot) | (raw - -2147483648) x 0.000976562 = 4.19459e+06 h | CanZE Zoe Ph2 |
| 9251 | 4 | `80011770` | 4/5 | Total cumulated capacity balanced in sleep mode(Zxx_bal_chg_tot_slp) | (raw - -2147483648) x 0.000976562 = 4.19437e+06 Ah | CanZE Zoe Ph2 |
| 9252 | 4 | `80034D12` | 4/5 | Total balancing time in sleep mode(Zxx_bal_time_tot_slp) | (raw - -2147483648) x 0.000976562 = 4.19452e+06 h | CanZE Zoe Ph2 |
| 9254 | 2 | `0F80` | 4/5 | 20ms cell minimal voltage (Wxx_cell_v_min_20ms) | raw x 0.000976563 = 3.875 V | CanZE Zoe Ph2 ; varie entre deux lectures |
| 9255 | 2 | `0F8C` | 4/5 | 20ms cell minimal voltage (Wxx_cell_v_max_20ms) | raw x 0.000976563 = 3.8867 V | CanZE Zoe Ph2 ; varie entre deux lectures |
| 9259 | 1 | `00` | 4/5 | BMS mode(Wsx_bms_mode_stt_out) | raw = 0 | CanZE Zoe Ph2 |
| 925B | 2 | `0000` | 4/5 | MCPU reset status | raw = 0 | CanZE Zoe Ph2 |
| 925C | 1 | `01` | 4/5 | Relay status | raw [bits 6-7] = 1 | CanZE Zoe Ph2 |
| 925E | 3 | `(masqué : numéro de série)` | 4/5 | Vehicle ID(Zxx_id_vhc) | (masqué) | CanZE Zoe Ph2 |
| 925F | 4 | `0007D65F` | 5/5 | Kilométrage véhicule (km) | raw/100 = 5136.31 km | CanZE Zoe Ph2 « Distance Totalizer » ; 5136,31 km = odomètre |
| 9260 | 4 | `FFFFEFFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9261 | 3 | `030D35` | 5/5 | Absolute time since first ignition (CanZE : Absolute Time of Vehicle saved) | raw = 199989 min | fork OBDb R5, CanZE Zoe Ph2 ; varie entre deux lectures |
| 9262 | 4 | `80009239` | 4/5 | Total balancing quantity | (raw - -2147483648) x 0.000976562 = 4.19434e+06 | CanZE Zoe Ph2 |
| 9263 | 4 | `800136C3` | 4/5 | Total balancing time | (raw - -2147483648) x 0.000976562 = 4.19438e+06 h | CanZE Zoe Ph2 |
| 9264 | 3 | `000000` | 4/5 | Total boost time from HEVC to BMS saved at powerlatch | raw = 0 | CanZE Zoe Ph2 |
| 9265 | 4 | `00000000` | 4/5 | Sum of KWh in CD mode at transisition start | raw x 0.001 = 0 | CanZE Zoe Ph2 |
| 9266 | 1 | `00` | 4/5 | SOHE average buffer table current index | raw [bits 2-7] = 0 | CanZE Zoe Ph2 |
| 9267 | 2 | `26F7` | 4/5 | SOHE RSA model | raw x 0.01 = 99.75 % | CanZE Zoe Ph2 |
| 9268 | 2 | `27D8` | 4/5 | Estimated SOHR for charge direction | (raw - -9900) x 0.01 = 201 % | CanZE Zoe Ph2 |
| 9269 | 2 | `27D8` | 4/5 | Estimated SOHR for discharge direction | (raw - -9900) x 0.01 = 201 % | CanZE Zoe Ph2 |
| 926A | 40 | `271027102710271027102710…` | 4/5 | SOHE average buffer table.19 ; SOHE average buffer table.18 ; SOHE average buffer table.17 (+17 signaux) |  | CanZE Zoe Ph2 |
| 926B | 3 | `000000` | 4/5 | Abstime at transistion start | raw = 0 min | CanZE Zoe Ph2 |
| 926D | 1 | `00` | 4/5 | Boolean to authorize DID writing sequence(Wbx_did_wrt_seq) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 926E | 32 | `060500000000000002200000…` | 4/5 | Delivered charge during mission(Ztx_mission_chg_n).31 ; Delivered charge during mission(Ztx_mission_chg_n).30 ; Delivered charge during mission(Ztx_mission_chg_n).29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 926F | 32 | `020100000000000E000C0000…` | 4/5 | Accumulated charge during mission(Ztx_mission_chg_p).31 ; Accumulated charge during mission(Ztx_mission_chg_p).30 ; Accumulated charge during mission(Ztx_mission_chg_p).29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9270 | 32 | `060603030303030306060606…` | 4/5 | BMS State(Ztx_mission_mode).31 ; BMS State(Ztx_mission_mode).30 ; BMS State(Ztx_mission_mode).29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9271 | 32 | `38333332333435383B2D2D2D…` | 4/5 | Initial mission temperature(Ztx_mission_temp_beg).31 ; Initial mission temperature(Ztx_mission_temp_beg).30 ; Initial mission temperature(Ztx_mission_temp_beg).29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9272 | 32 | `3A363332333435393B3B2D2D…` | 4/5 | End of mission temperature(Ztx_mission_temp_end).31 ; End of mission temperature(Ztx_mission_temp_end).30 ; End of mission temperature(Ztx_mission_temp_end).29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9273 | 32 | `363B3B3C3A3B3D272C4A4B4C…` | 4/5 | Initial mission USOC(Ztx_mission_usoc_beg).31 ; Initial mission USOC(Ztx_mission_usoc_beg).30 ; Initial mission USOC(Ztx_mission_usoc_beg).29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9274 | 32 | `30373B3B3C3B3C3C2A2D4A4B…` | 4/5 | End of mission USOC(Ztx_mission_usoc_end).31 ; End of mission USOC(Ztx_mission_usoc_end).30 ; End of mission USOC(Ztx_mission_usoc_end).29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9275 | 96 | `0308090307180307110305C5…` | 4/5 | Initial mission Absolute Pack Time.31 ; Initial mission Absolute Pack Time.30 ; Initial mission Absolute Pack Time.29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9276 | 96 | `03083F0307310307180305DE…` | 4/5 | End of mission Absolute Pack Time.31 ; End of mission Absolute Pack Time.30 ; End of mission Absolute Pack Time.29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9277 | 128 | `800271A080026F8080026F80…` | 4/5 | Initial mission Distance Pack.31 ; Initial mission Distance Pack.30 ; Initial mission Distance Pack.29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9278 | 128 | `80027480800271A080026F80…` | 4/5 | End of mission Distance Pack.31 ; End of mission Distance Pack.30 ; End of mission Distance Pack.29 (+29 signaux) |  | CanZE Zoe Ph2 |
| 9279 | 1 | `08` | 4/5 | Value of mission indice(Zxx_mission_indice) | raw = 8 | CanZE Zoe Ph2 |
| 927B | 2 | `0000` | 4/5 | MAIN ASIC internal error ID.bit15 ; MAIN ASIC internal error ID.bit14 ; MAIN ASIC internal error ID.bit13 (+13 signaux) |  | CanZE Zoe Ph2 |
| 927C | 1 | `00` | 4/5 | MAIN ASIC Communication Failure ID.bit7 ; MAIN ASIC Communication Failure ID.bit6 ; MAIN ASIC Communication Failure ID.bit5 (+5 signaux) | raw [bits 0-0] = 0 | CanZE Zoe Ph2 |
| 927D | 1 | `00` | 4/5 | MAIN ASIC OC failure ID(Wxx_assp1_oc_id).bit2 ; MAIN ASIC OC failure ID(Wxx_assp1_oc_id).bit1 ; MAIN ASIC OC failure ID(Wxx_assp1_oc_id).bit0 | raw [bits 5-5] = 0 | CanZE Zoe Ph2 |
| 927E | 1 | `00` | 4/5 | MAIN ASIC HVMUX failure ID(Wxx_assp1_itl_id).01 ; MAIN ASIC HVMUX failure ID(Wxx_assp1_itl_id).00 | raw [bits 6-6] = 0 | CanZE Zoe Ph2 |
| 927F | 1 | `00` | 4/5 | MAIN ASIC SCW failure ID(Wxx_assp1_scw_id).bit1 ; MAIN ASIC SCW failure ID(Wxx_assp1_scw_id).bit0 | raw [bits 6-6] = 0 | CanZE Zoe Ph2 |
| 9280 | 4 | `101FEBFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9281 | 1 | `00` | 4/5 | Boolean to indicate if temporisation before sleep is activated or not(Wbx_slp_tmp_cfg) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 |
| 9282 | 31 | `(masqué : numéro de série)` | 4/5 | PCB traceability.31 ; PCB traceability.30 ; PCB traceability.29 (+28 signaux) | (masqué) | CanZE Zoe Ph2 |
| 9284 | 4 | `FFFFF75E` | 5/5 | Courant de la batterie de traction (A) | -(raw signé)/1000 = 2.21 A | fork OBDb R5, OBDb Nissan-Ariya ; varie de -0,5 à +7,8 A pendant le scan, voiture à l'arrêt. Signe à confirmer en roulage et en charge ; varie entre deux lectures |
| 92A0 | 4 | `FFFFFF1C` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 92C0 | 4 | `787FFFFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9360 | 4 | `0000001C` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9780 | 4 | `FE000000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 99A0 | 4 | `02000000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| F182 | 2 | `7581` | 5/5 | applicationDataIdentification | 7581 | DID normalisé ISO 14229 |
| F187 | 10 | `32393341303033373552` | 5/5 | vehicleManufacturerSparePartNumber (référence pièce) | 293A00375R | DID normalisé ISO 14229 |
| F188 | 10 | `32393338363735353852` | 5/5 | vehicleManufacturerECUSoftwareNumber | 293867558R | DID normalisé ISO 14229 |
| F18A | 10 | `65326361642020202020` | 5/5 | systemSupplierIdentifier (fournisseur) | e2cad | DID normalisé ISO 14229 |
| F18C | 20 | `(masqué : numéro de série)` | 5/5 | ECUSerialNumber | (masqué) | DID normalisé ISO 14229 |
| F191 | 10 | `32393341303333393552` | 5/5 | vehicleManufacturerECUHardwareNumber | 293A03395R | DID normalisé ISO 14229 |
| F194 | 10 | `434C3031202020202020` | 5/5 | systemSupplierECUSoftwareNumber | CL01 | DID normalisé ISO 14229 |
| F195 | 32 | `393133302020202020202020…` | 5/5 | systemSupplierECUSoftwareVersionNumber | 9130 | DID normalisé ISO 14229 |
| F196 | 10 | `484D4C47543835353452` | 5/5 | exhaustRegulationOrTypeApprovalNumber | HMLGT8554R | DID normalisé ISO 14229 |
| F197 | 32 | `303030303030303030303030…` | 5/5 | systemNameOrEngineType | 00000000000000000000000000000000 | DID normalisé ISO 14229 |
| F400 | 4 | `00000001` | 4/5 | PID OBD $00 : PIDs supportés 01-20 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F440 | 4 | `00000021` | 4/5 | PID OBD $40 : PIDs supportés 41-60 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F45B | 1 | `96` | 5/5 | PID OBD $5B : Charge restante batterie hybride/VE (%, raw/2.55) | 58.8 % | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F480 | 4 | `00000041` | 4/5 | PID OBD $80 : PIDs supportés 81-A0 |  | Miroir UDS (22 F4xx) des PIDs SAE J1979 |
| F49A | 6 | `070059460005` | 5/5 | PID OBD $9A : Données système hybride/VE (tension HT = octets 3-4 / 64) | tension HT = 357.1 V | Miroir UDS (22 F4xx) des PIDs SAE J1979 ; valeur cohérente avec les autres calculateurs |
| F804 | 16 | `323933383637353538522020…` | 4/5 | InfoType OBD $04 : Identifiants de calibration (CALID) | 293867558R       | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F806 | 4 | `C9108A56` | 4/5 | InfoType OBD $06 : Numéros de vérification de calibration (CVN) |  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F80A | 20 | `4245434D2D422B456E657267…` | 4/5 | InfoType OBD $0A : Nom du calculateur | BECM-B+EnergyCtrl | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |
| F80F | 17 | `00000000000000484D4C4754…` | 4/5 | InfoType OBD $0F : Numéro d'homologation |  | Miroir UDS (22 F8xx) des InfoTypes SAE J1979 (service 09) |

## Signification probable (33)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| F010 | 16 | `000102030405060708090A0B…` | 4/5 | Fingerprint (empreinte de programmation) | ................ | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F011 | 10 | `524532434144424D5333` | 4/5 | IndexSrvData (nom de la base diag du calculateur) | RE2CADBMS3 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F012 | 10 | `32393338363735353852` | 4/5 | Numéro de logiciel constructeur (Ref C) | 293867558R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A0 | 1 | `06` | 4/5 | diagnosticVersion (version de diagnostic) | 06 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A1 | 10 | `32393341303033373552` | 4/5 | Référence pièce (variante Nissan) | 293A00375R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A2 | 10 | `30303030303030303030` | 4/5 | Référence du fichier de configuration | 0000000000 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| 9129 | 2 | `0000` | 3/5 | Secondary battery controller no. 12 ; Secondary battery controller no. 11 (+10 signaux) (CanZE : Slaves Failure Status(Wtx_slv_fail_nr).20 ; Slaves Failure Status(Wtx_slv_fail_nr).19 (+19 signaux)) |  | fork OBDb R5, OBDb Nissan-Ariya, Renault-Captur, CanZE Zoe Ph2 ; la longueur de réponse diffère de la référence (2 octets pour 4) |
| 912B | 12 | `000000000000000000000000` | 3/5 | Balancing switches status(Wtx_bal_chg_act).256 ; Balancing switches status(Wtx_bal_chg_act).255 ; Balancing switches status(Wtx_bal_chg_act).254 (+252 signaux) |  | CanZE Zoe Ph2 ; la longueur de réponse diffère de la référence (12 octets pour 32) |
| 912F | 4 | `00000000` | 3/5 | Temperature sensor module #12 ; Temperature sensor module #11 (+10 signaux) (CanZE : Temperature sensors in failure.20 ; Temperature sensors in failure.16 (+19 signaux)) |  | fork OBDb R5, OBDb Nissan-Ariya, Renault-Captur, CanZE Zoe Ph2 ; la longueur de réponse diffère de la référence (4 octets pour 6) |
| 91CC | 2 | `0000` | 3/5 | Bus bar no. 12 ; Bus bar no. 11 (+10 signaux) (CanZE : Busbars number in failure(Wtx_bbar_fail_nr).21 ; Busbars number in failure(Wtx_bbar_fail_nr).20 (+19 signaux)) |  | fork OBDb R5, OBDb Nissan-Ariya, CanZE Zoe Ph2 ; la longueur de réponse diffère de la référence (2 octets pour 4) |
| 9256 | 12 | `000000000000000000000000` | 3/5 | Cell, number 96 ; Cell, number 95 (+93 signaux) (CanZE : Index of cell in failure(Wtx_cell_fail_nr).256 ; Index of cell in failure(Wtx_cell_fail_nr).255 (+254 signaux)) |  | fork OBDb R5, OBDb Nissan-Ariya, Renault-Captur, CanZE Zoe Ph2 ; la longueur de réponse diffère de la référence (12 octets pour 32) |
| 927A | 12 | `000000000000000000000000` | 3/5 | State of health cell 96 ; State of health cell 95 (+94 signaux) (CanZE : cell SOHP failure table(Wtx_df_sohp_cell_fail_nr).bit255 ; cell SOHP failure table(Wtx_df_sohp_cell_fail_nr).bit254 (+254 signaux)) |  | fork OBDb R5, OBDb Nissan-Ariya, CanZE Zoe Ph2 ; la longueur de réponse diffère de la référence (12 octets pour 32) |
| 92C6 | 4 | `80030D14` | 3/5 | Temps absolu (min), variante de 9261 | raw-0x80000000 = 199956 min | 199956 pour 199989 en 9261 |
| F000 | 4 | `00070000` | 3/5 | DIDs supported in range [$F001 - $F020] | 00070000 | Même DID nommé dans CanZE (EVC-HCM-VCM) |
| F0A0 | 2 | `0000` | 3/5 | FOTA Status | 0000 | Même DID nommé dans CanZE (LBC2) |
| F0A5 | 1 | `00` | 3/5 | FOTA cancel counter | 00 | Même DID nommé dans CanZE (LBC2) |
| F100 | 4 | `00020000` | 3/5 | DIDs supported in range [$F101 - $F120] | 00020000 | Même DID nommé dans CanZE (LBC2) |
| F111 | 10 | `34323039303137343030` | 3/5 | VehicleManufacturerECUHardwareNumber_DAI | 4209017400 | Même DID nommé dans CanZE (ABS-VDC) |
| F120 | 4 | `00000002` | 3/5 | DIDs supported in range [$F121 - $F140] | 00000002 | Même DID nommé dans CanZE (EVC-HCM-VCM) |
| F121 | 20 | `343230393031373130303432…` | 3/5 | VehicleManufacturerECUSoftwareNumber_DAI | 42090171004209027300 | Même DID nommé dans CanZE (ABS-VDC) |
| F4B2 | 1 | `FF` | 3/5 | PID OBD $B2 (SAE J1979DA, contenu non décodé) |  | Plage F4xx = miroir des PIDs OBD ; PID absent de ma table de référence |
| F4BE | 3 | `01FAFA` | 3/5 | PID OBD $BE (SAE J1979DA, contenu non décodé) |  | Plage F4xx = miroir des PIDs OBD ; PID absent de ma table de référence |
| 9286 | 4 | `FFFFFAB1` | 2/5 | Courant batterie (A), variante de 9284 | -(raw signé)/1000 = 1.359 A | Même format et même ordre de grandeur que 9284 ; varie entre deux lectures |
| 92A2 | 2 | `0F97` | 2/5 | Tension cellule (V), maxi ou seuil | raw/1024 = 3.8975 V | 3,897 V, proche du maxi cellule |
| 9363 | 2 | `26FD` | 2/5 | SOH (%), variante | raw/100 = 99.81 % | 99,81 %, proche du SOH 99,87 % |
| 9293 | 192 | `000000000000000000000000…` | 1/5 | Table par cellule (96 x 2 octets) |  | 192 octets = 96 x 2 |
| 929C | 192 | `020002000200020004930492…` | 1/5 | Table par cellule (96 x 2 octets) |  | 192 octets = 96 x 2, comme le nombre maximal de cellules géré par ce BMS |
| 92A3 | 192 | `020002000200020002000200…` | 1/5 | Table par cellule (96 x 2 octets) |  | 192 octets = 96 x 2 |
| 92A4 | 192 | `50DA50DA50DA50DA50DA50DA…` | 1/5 | Table par cellule (96 x 2 octets) |  | 192 octets = 96 x 2 |
| 92B1 | 192 | `01E001E001E001E003F003F0…` | 1/5 | Table par cellule (96 x 2 octets) |  | 192 octets = 96 x 2 |
| 92B2 | 192 | `01E001E001E001E004980498…` | 1/5 | Table par cellule (96 x 2 octets) |  | 192 octets = 96 x 2 |
| 92CB | 2 | `03AC` | 1/5 | Température (°C) | raw/16-40 = 18.75 | Valeur dans la plage plausible de cette grandeur au moment du scan, sans autre preuve |
| 9364 | 2 | `277D` | 1/5 | SOH (%), variante | raw/100 = 101.09 % | 101,09 % |

## Inconnus (89)

| DID | Oct. | Valeur brute | Remarque |
|---|---|---|---|
| 9015 | 2 | `0000` | tout à zéro |
| 921F | 1 | `03` |  |
| 9237 | 2 | `82B8` |  |
| 9238 | 1 | `00` | tout à zéro |
| 9239 | 1 | `00` | tout à zéro |
| 9283 | 4 | `000000B4` | varie entre deux lectures |
| 9285 | 4 | `0000007D` |  |
| 9287 | 144 | `000000000000000000000000…` | tout à zéro |
| 9288 | 88 | `000000000000000000000000…` | tout à zéro |
| 9289 | 1 | `01` |  |
| 928B | 1 | `01` |  |
| 928D | 1 | `00` | tout à zéro |
| 928E | 1 | `00` | tout à zéro |
| 928F | 2 | `0000` | tout à zéro |
| 9290 | 2 | `0000` | tout à zéro |
| 9291 | 2 | `2EE0` |  |
| 9292 | 1 | `00` | tout à zéro |
| 9294 | 1 | `00` | tout à zéro |
| 92A8 | 40 | `000000000000000000000000…` | tout à zéro |
| 92A9 | 60 | `000000000000000000000000…` | tout à zéro |
| 92AA | 3 | `080421` |  |
| 92AB | 1 | `04` |  |
| 92AC | 2 | `00DB` |  |
| 92AD | 2 | `0001` |  |
| 92AE | 2 | `00DA` |  |
| 92AF | 1 | `01` |  |
| 92B0 | 1 | `00` | tout à zéro |
| 92B3 | 4 | `00000014` |  |
| 92B4 | 4 | `00000016` |  |
| 92B5 | 4 | `0000001D` |  |
| 92B6 | 1 | `02` |  |
| 92B7 | 1 | `01` |  |
| 92B8 | 1 | `01` |  |
| 92B9 | 1 | `01` |  |
| 92BA | 2 | `0000` | tout à zéro |
| 92BB | 2 | `2134` |  |
| 92BC | 1 | `00` | tout à zéro |
| 92BD | 2 | `2134` |  |
| 92BE | 1 | `01` |  |
| 92BF | 1 | `01` |  |
| 92C1 | 1 | `42` |  |
| 92C2 | 1 | `5F` |  |
| 92C3 | 1 | `63` |  |
| 92C4 | 1 | `00` | tout à zéro |
| 92C5 | 1 | `00` | tout à zéro |
| 92C7 | 2 | `064E` |  |
| 92C8 | 2 | `0002` |  |
| 92C9 | 2 | `02D0` |  |
| 92CA | 2 | `017A` |  |
| 92CC | 1 | `00` | tout à zéro |
| 92CD | 2 | `0158` |  |
| 92CE | 4 | `0000328B` |  |
| 92CF | 2 | `0018` |  |
| 92D0 | 4 | `0000001B` |  |
| 92D1 | 4 | `00000000` | tout à zéro |
| 92D2 | 50 | `000000000000000000000000…` | table ou structure de 50 octets |
| 92D3 | 4 | `0000001B` |  |
| 92D4 | 4 | `00000003` |  |
| 92D5 | 2 | `002F` |  |
| 92D6 | 2 | `0003` |  |
| 92DB | 1 | `00` | tout à zéro |
| 92DC | 1 | `00` | tout à zéro |
| 92DD | 1 | `00` | tout à zéro |
| 92DE | 1 | `00` | tout à zéro |
| 9362 | 2 | `0216` |  |
| 9799 | 5 | `0000000000` | tout à zéro |
| 979A | 20 | `000000000000000000000000…` | tout à zéro |
| 979B | 20 | `019001900190019001900190…` | table ou structure de 20 octets |
| 979C | 20 | `019001900190019001900190…` | table ou structure de 20 octets |
| 979D | 20 | `000000000000000000000000…` | tout à zéro |
| 979E | 20 | `000000000000000000000000…` | tout à zéro |
| 979F | 20 | `000000000000000000000000…` | tout à zéro |
| 99B9 | 1 | `00` | tout à zéro |
| EF10 | 1 | `00` | tout à zéro |
| EF11 | 1 | `00` | tout à zéro |
| EF12 | 1 | `00` | tout à zéro |
| EF13 | 1 | `00` | tout à zéro |
| EF14 | 4 | `0000103E` |  |
| EF15 | 1 | `00` | tout à zéro |
| EF16 | 6 | `FFFFFFFFFFFF` | tout à 0xFF |
| EF17 | 6 | `FFFFFFFFFFFF` | tout à 0xFF |
| EF18 | 6 | `FFFFFFFFFFFF` | tout à 0xFF |
| EF19 | 6 | `FFFFFFFFFFFF` | tout à 0xFF |
| EF20 | 6 | `10C9635FDAB3` |  |
| EFB2 | 21 | `000000000000000000000000…` | tout à zéro |
| EFB4 | 21 | `000000000000000000000000…` | tout à zéro |
| F062 | 1 | `FF` | tout à 0xFF |
| FD00 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
| FD01 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
