# ECU 0xDC : BMS secondaire, mesure d'isolement (LBC2)

Requête `18DADCF1`, réponse `18DAF1DC`, service 22. Fournisseur ou base de diagnostic : RE2CADBMS3.

93 PIDs répondent : 56 identifié, 6 probable fort (4-5), 7 probable moyen (3), 1 probable faible (1-2), 23 inconnu.

Colonnes : l'indice va de 1 (piste) à 5 (certain) ; la valeur brute est la dernière lecture du scan, coupée à 12 octets ; « varie » signale deux lectures différentes à quelques secondes d'écart.

## Identifiés (56)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| 9000 | 4 | `00380780` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9007 | 2 | `0F89` | 4/5 | Maximum cell voltage (Wxx_avg_high_voltage) | raw x 0.000976563 = 3.8838 V | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9008 | 1 | `51` | 4/5 | Number of Maximum Cell Voltage (Wxx_id_avg_high_voltage) | raw = 81 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9009 | 2 | `0F7D` | 4/5 | Minimum cell voltage (Wxx_avg_low_voltage) | raw x 0.000976563 = 3.8721 V | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 900A | 1 | `00` | 4/5 | Number of Minimum Cell Voltage (Wxx_id_avg_low_voltage) | raw = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9013 | 2 | `0390` | 4/5 | Minimum Temperature (Wxx_avg_low_temp) | (raw - 640) x 0.0625 = 17 °C | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9014 | 2 | `03B0` | 4/5 | Maximum Temperature (Wxx_avg_high_temp) | (raw - 640) x 0.0625 = 19 °C | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9015 | 2 | `08DD` | 4/5 | Isolation Impedance (Wxx_hv_isol_imped_rcy) | raw x 200 = 453800 Ohm | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9120 | 4 | `00000200` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9129 | 2 | `0000` | 4/5 | Slaves Failure Status (Wxx_slv_fail_nr).16 ; Slaves Failure Status (Wxx_slv_fail_nr).15 ; Slaves Failure Status (Wxx_slv_fail_nr).14 (+13 signaux) |  | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 91A0 | 4 | `81000000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 91B8 | 2 | `04B0` | 4/5 | Board temperature (Wxx_raw_cpu_temp) | (raw - 640) x 0.0625 = 35 °C | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 91BF | 2 | `0419` | 4/5 | ADC 5V reference / P5VPREF_DIAG (Wxx_raw_5v_ref_diag) | raw x 0.00195312 [bits 4-15] = 2.0488 V | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 91E0 | 4 | `7C000000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 91FA | 2 | `0079` | 4/5 | Raw IRDD Um (Rm voltage)measurement (Wxx_raw_hv_iso_Um_mes) | raw x 0.001 = 0.121 V | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique ; varie entre deux lectures |
| 91FB | 2 | `0074` | 4/5 | IRDD Um (Rm voltage) Measurement (Wxx_hv_iso_Um_mes) | raw x 0.001 = 0.116 V | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique ; varie entre deux lectures |
| 91FC | 2 | `3383` | 4/5 | Low Voltage Supply (SUB CPU) (Wxx_raw_14v_mes) | raw x 0.000976563 = 12.8779 V | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique ; varie entre deux lectures |
| 91FD | 1 | `00` | 4/5 | VBATP2_CMD - Bypass request (Wbx_lv_sply_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 91FE | 1 | `00` | 4/5 | VBATP2_CMD - Bypass value (Wbx_lv_sply_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9200 | 4 | `80004FFE` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9201 | 1 | `00` | 4/5 | S1_CMD - Bypass request (Wbx_hv_iso_switch_main_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9202 | 1 | `00` | 4/5 | S1_CMD - Bypass value (Wbx_hv_iso_switch_main_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9203 | 1 | `00` | 4/5 | S2_CMD - Bypass request (Wbx_hv_iso_switch_diag_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9204 | 1 | `00` | 4/5 | S2_CMD - Bypass value (Wbx_hv_iso_switch_diag_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9205 | 1 | `00` | 4/5 | P0VP_IRDD(0/60V)IRDD Bypass request (Wbx_hv_iso_supply_ctl_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9206 | 1 | `00` | 4/5 | P0VP_IRDD - 0 or 60V IRDD Bypass value (Wbx_hv_iso_supply_ctl_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9207 | 1 | `00` | 4/5 | P60VP_IRDD - PWM Bypass request (Wbx_hv_iso_supply_ena_byp_req) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9208 | 1 | `00` | 4/5 | P60VP_IRDD - PWM Bypass value (Wbx_hv_iso_supply_ena_byp_val) | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9209 | 2 | `0000` | 4/5 | Spare SCPU ANA input (Hot Spot Temp) (Wxx_raw_hspt_temp) | (raw - 40) [bits 0-7] = -40 °C | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 920A | 2 | `0FD0` | 4/5 | IRDD_MEA (with P5VP_REF2 as ADC reference) | raw x 0.001 = 4.048 V | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique ; varie entre deux lectures |
| 9220 | 4 | `01DE0000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9240 | 4 | `FE000000` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9259 | 1 | `01` | 4/5 | BMS mode | raw = 1 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 925A | 1 | `09` | 4/5 | Index of thermistor with maximal temperature value (Wxx_id_avg_high_temp) | raw = 9 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 925B | 1 | `03` | 4/5 | Index of thermistor with minimal temperature value (Wxx_id_avg_low_temp) | raw = 3 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 925C | 1 | `01` | 4/5 | Relay status | raw [bits 6-7] = 1 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 925D | 2 | `0000` | 4/5 | ASIC internal failure identifier(Wxx_assp1_tron_id).16 ; ASIC internal failure identifier(Wxx_assp1_tron_id).15 ; ASIC internal failure identifier(Wxx_assp1_tron_id).14 (+13 signaux) |  | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 925E | 2 | `(masqué : numéro de série)` | 4/5 | CPU2 reset context(Wxx_rst_chk_sum_id).15 ; CPU2 reset context(Wxx_rst_chk_sum_id).14 ; CPU2 reset context(Wxx_rst_chk_sum_id).13 (+13 signaux) | (masqué) | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9260 | 4 | `00000006` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9261 | 3 | `030D67` | 4/5 | Abs time since first ignition | raw = 200039 ' | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9262 | 4 | `8007D68F` | 4/5 | Kilométrage véhicule (km) | (raw-0x80000000)/100 = 5136.79 km | CanZE Zoe Ph2 LBC2 « Vehicle distance totalizer » ; il faut retirer 0x80000000 pour retrouver 5136,79 km |
| 9280 | 4 | `0000000E` | 4/5 | Masque des DIDs supportés (hérité, n'annonce pas exactement les DIDs qui répondent) |  | CanZE Zoe Ph2 |
| 9281 | 1 | `00` | 4/5 | Sleep condition force | raw [bits 7-7] = 0 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| 9282 | 31 | `(masqué : numéro de série)` | 4/5 | PCB traceability.01 ; PCB traceability.02 ; PCB traceability.03 (+28 signaux) | (masqué) | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| F182 | 2 | `7680` | 5/5 | applicationDataIdentification | 7680 | DID normalisé ISO 14229 |
| F187 | 10 | `32393341303831353452` | 5/5 | vehicleManufacturerSparePartNumber (référence pièce) | 293A08154R | DID normalisé ISO 14229 |
| F188 | 10 | `32393338363834323852` | 5/5 | vehicleManufacturerECUSoftwareNumber | 293868428R | DID normalisé ISO 14229 |
| F18A | 10 | `45324341442020202020` | 5/5 | systemSupplierIdentifier (fournisseur) | E2CAD | DID normalisé ISO 14229 |
| F18C | 20 | `(masqué : numéro de série)` | 5/5 | ECUSerialNumber | (masqué) | DID normalisé ISO 14229 |
| F191 | 10 | `32393341303434353052` | 5/5 | vehicleManufacturerECUHardwareNumber | 293A04450R | DID normalisé ISO 14229 |
| F194 | 10 | `434C3031202020202020` | 5/5 | systemSupplierECUSoftwareNumber | CL01 | DID normalisé ISO 14229 |
| F195 | 32 | `393031302020202020202020…` | 5/5 | systemSupplierECUSoftwareVersionNumber | 9010 | DID normalisé ISO 14229 |
| F196 | 10 | `484D4C47543835353452` | 5/5 | exhaustRegulationOrTypeApprovalNumber | HMLGT8554R | DID normalisé ISO 14229 |
| F197 | 32 | `303132333435363738393031…` | 5/5 | systemNameOrEngineType | 01234567890123456789012345678901 | DID normalisé ISO 14229 |
| FD00 | 256 | `(masqué : bloc opaque)` | 4/5 | Supplier reserved | raw [bits 0-15] = 28743 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |
| FD01 | 256 | `(masqué : bloc opaque)` | 4/5 | Supplier reserved1 | raw [bits 0-15] = 7986 | CanZE Zoe Ph2 (LBC2), même logiciel BMS, longueur identique |

## Signification probable (14)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| F010 | 16 | `4026E0FE2426B8A9402E0000…` | 4/5 | Fingerprint (empreinte de programmation) | @&..$&..@...%.h. | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F011 | 10 | `524532434144424D5333` | 4/5 | IndexSrvData (nom de la base diag du calculateur) | RE2CADBMS3 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F012 | 10 | `32393338363834323852` | 4/5 | Numéro de logiciel constructeur (Ref C) | 293868428R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A0 | 1 | `06` | 4/5 | diagnosticVersion (version de diagnostic) | 06 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A1 | 10 | `32393341303831353452` | 4/5 | Référence pièce (variante Nissan) | 293A08154R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A2 | 10 | `30303030303030303030` | 4/5 | Référence du fichier de configuration | 0000000000 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F000 | 4 | `00070000` | 3/5 | DIDs supported in range [$F001 - $F020] | 00070000 | Même DID nommé dans CanZE (EVC-HCM-VCM) |
| F0A0 | 2 | `0039` | 3/5 | FOTA Status | 0039 | Même DID nommé dans CanZE (LBC2) |
| F0A5 | 1 | `00` | 3/5 | FOTA cancel counter | 00 | Même DID nommé dans CanZE (LBC2) |
| F100 | 4 | `00060000` | 3/5 | DIDs supported in range [$F101 - $F120] | 00060000 | Même DID nommé dans CanZE (LBC2) |
| F111 | 10 | `34323039303137353030` | 3/5 | VehicleManufacturerECUHardwareNumber_DAI | 4209017500 | Même DID nommé dans CanZE (ABS-VDC) |
| F120 | 4 | `00000002` | 3/5 | DIDs supported in range [$F121 - $F140] | 00000002 | Même DID nommé dans CanZE (EVC-HCM-VCM) |
| F121 | 20 | `202020202020202020203432…` | 3/5 | VehicleManufacturerECUSoftwareNumber_DAI | 4209027400 | Même DID nommé dans CanZE (ABS-VDC) |
| 920B | 4 | `0000CB20` | 1/5 | Énergie nominale du pack (Wh) ? | raw = 52000 | 52000, comme les 52 kWh du pack |

## Inconnus (23)

| DID | Oct. | Valeur brute | Remarque |
|---|---|---|---|
| 920E | 2 | `0280` |  |
| 921F | 1 | `03` |  |
| 9231 | 1 | `01` |  |
| 9232 | 1 | `00` | tout à zéro |
| 9233 | 1 | `00` | tout à zéro |
| 9234 | 1 | `01` |  |
| 9236 | 2 | `0000` | tout à zéro |
| 9237 | 2 | `8000` |  |
| 9238 | 2 | `8000` |  |
| 925F | 1 | `00` | tout à zéro |
| 9283 | 4 | `009D6017` |  |
| EF10 | 1 | `00` | tout à zéro |
| EF11 | 1 | `00` | tout à zéro |
| EF12 | 1 | `00` | tout à zéro |
| EF13 | 1 | `00` | tout à zéro |
| EF15 | 1 | `00` | tout à zéro |
| EF16 | 6 | `FFFFFFFFFFFF` | tout à 0xFF |
| EF17 | 6 | `FFFFFFFFFFFF` | tout à 0xFF |
| EF18 | 6 | `FFFFFFFFFFFF` | tout à 0xFF |
| EF19 | 6 | `FFFFFFFFFFFF` | tout à 0xFF |
| EF20 | 6 | `7047FF9A757B` |  |
| F062 | 1 | `FF` | tout à 0xFF |
| F112 | 10 | `20202020202020202020` | table ou structure de 10 octets |
