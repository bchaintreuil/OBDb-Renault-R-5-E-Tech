# ECU 0x2D : ABS / ESC (frein)

Requête `18DA2DF1`, réponse `18DAF12D`, service 22. Fournisseur ou base de diagnostic : Continental MK C2 (RCONTIEBA2).

204 PIDs répondent : 10 identifié, 141 probable fort (4-5), 10 probable moyen (3), 3 probable faible (1-2), 40 inconnu.

Colonnes : l'indice va de 1 (piste) à 5 (certain) ; la valeur brute est la dernière lecture du scan, coupée à 12 octets ; « varie » signale deux lectures différentes à quelques secondes d'écart.

## Identifiés (10)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| F182 | 10 | `34373636303937303152` | 5/5 | applicationDataIdentification | 476609701R | DID normalisé ISO 14229 |
| F186 | 1 | `01` | 5/5 | activeDiagnosticSession | 01 | DID normalisé ISO 14229 |
| F187 | 10 | `34373636303937303152` | 5/5 | vehicleManufacturerSparePartNumber (référence pièce) | 476609701R | DID normalisé ISO 14229 |
| F188 | 10 | `34373636303937303152` | 5/5 | vehicleManufacturerECUSoftwareNumber | 476609701R | DID normalisé ISO 14229 |
| F18A | 10 | `43415320202020202020` | 5/5 | systemSupplierIdentifier (fournisseur) | CAS | DID normalisé ISO 14229 |
| F18C | 20 | `(masqué : numéro de série)` | 5/5 | ECUSerialNumber | (masqué) | DID normalisé ISO 14229 |
| F190 | 17 | `(masqué : VIN)` | 5/5 | VIN | (masqué) | DID normalisé ISO 14229 |
| F191 | 10 | `3238354A393532373452` | 5/5 | vehicleManufacturerECUHardwareNumber | 285J95274R | DID normalisé ISO 14229 |
| F194 | 10 | `4D4B4332452020202020` | 5/5 | systemSupplierECUSoftwareNumber | MKC2E | DID normalisé ISO 14229 |
| F195 | 32 | `4E4332434730303232363120…` | 5/5 | systemSupplierECUSoftwareVersionNumber | NC2CG002261  -  MLC7015 | DID normalisé ISO 14229 |

## Signification probable (154)

| DID | Oct. | Valeur brute | Indice | Signification | Décodage et valeur lue | Source ou raison |
|---|---|---|---|---|---|---|
| 4B06 | 4 | `0007D65F` | 5/5 | Internal odometer (odomètre interne) | raw [bits 4-31] x 10 m = 5136.31 km | CanZE Zoe Ph2 (ABS-VDC) ; 5136,31 km, identique au BMS (22925F) |
| 0100 | 2 | `8017` | 4/5 | Steering Wheel Angle ; Steering angle | (raw - 32767) x 0.1 = 2.4 ° | OBDb Nissan-Qashqai, CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B00 | 2 | `0000` | 4/5 | WheelSpeed FL ; Front left wheel speed | raw x 0.01 = 0 km/h | OBDb Nissan-Ariya, CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B01 | 2 | `0000` | 4/5 | WheelSpeed FR ; Front right wheel speed | raw x 0.01 = 0 km/h | OBDb Nissan-Ariya, CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B02 | 2 | `0000` | 4/5 | WheelSpeed RL ; Rear left wheel speed | raw x 0.01 = 0 km/h | OBDb Nissan-Ariya, CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B03 | 2 | `0000` | 4/5 | WheelSpeed RR ; Rear right wheel speed | raw x 0.01 = 0 km/h | OBDb Nissan-Ariya, CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B04 | 2 | `0000` | 4/5 | Vehicle speed | raw x 0.01 = 0 km/h | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B07 | 1 | `7B` | 4/5 | Longitudinal acceleration | (raw - 127) x 0.1 = -0.4 m/s² | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B0B | 1 | `7B` | 4/5 | Lateral acceleration | (raw - 127) x 0.02 = -0.08 g | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B0D | 1 | `00` | 4/5 | Activation switch state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B0E | 1 | `00` | 4/5 | Braking pressure ; Main brake cylinder pressure | raw = 0 Bar | OBDb Nissan-Qashqai, CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B11 | 1 | `00` | 4/5 | Brake Pedal Position | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B12 | 2 | `0000` | 4/5 | Hydraulic valves and pump.outlet EV RR ; Hydraulic valves and pump.inlet EV RR ; Hydraulic valves and pump.outlet EV RL (+10 signaux) |  | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B14 | 1 | `00` | 4/5 | Hazard lights activation state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B15 | 1 | `00` | 4/5 | Brake lights activation state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B1A | 1 | `05` | 4/5 | Vehicle Status | raw = 5 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B20 | 1 | `00` | 4/5 | AEB Ped function inhibtion state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B23 | 1 | `44` | 4/5 | Vehicule_Hybridation_level | raw = 68 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B24 | 2 | `07FF` | 4/5 | Real Tires Circumference | raw = 2047 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B26 | 1 | `03` | 4/5 | GearBox Type.GearBoxType | raw = 3 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B27 | 1 | `04` | 4/5 | Parking Brake Type | raw = 4 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B2A | 1 | `00` | 4/5 | MULTIEXP function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B2B | 1 | `00` | 4/5 | HBA function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B2C | 1 | `00` | 4/5 | EBP function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B30 | 1 | `00` | 4/5 | AEBS function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B31 | 1 | `00` | 4/5 | HSA function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B33 | 1 | `00` | 4/5 | Calibration variant | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B34 | 1 | `00` | 4/5 | Filling status | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B35 | 8 | `AECB6C06826C2D24` | 4/5 | Function status.EBD function.failure status ; Function status.EBD function.activation status ; Function status.ABS function.failure status (+57 signaux) |  | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B36 | 1 | `7D` | 4/5 | Steering wheel angle offset | (raw - 127) x 0.2 = -0.4 ° | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B37 | 1 | `00` | 4/5 | Lateral acceleration offset | (raw - 127) x 0.01 = -1.27 g | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B38 | 1 | `62` | 4/5 | Longitudinal acceleration offset | (raw - 127) x 0.0981 = -2.8449 m/s² | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B3C | 1 | `01` | 4/5 | ESC Orientation | raw = 1 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B3E | 1 | `00` | 4/5 | ASR function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B3F | 1 | `01` | 4/5 | AEB Type | raw = 1 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B40 | 1 | `00` | 4/5 | AYC function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B42 | 2 | `7FFD` | 4/5 | Steering Wheel Speed | (raw - 32767) x 0.1 = -0.2 °/s | CanZE Zoe Ph2 (ABS-VDC), longueur identique ; varie entre deux lectures |
| 4B43 | 1 | `00` | 4/5 | BLA function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B45 | 1 | `00` | 4/5 | Integrated sensors gateway activation deactivation | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B49 | 1 | `00` | 4/5 | HLA function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B52 | 1 | `00` | 4/5 | GCC function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B54 | 1 | `00` | 4/5 | SSF function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B57 | 1 | `00` | 4/5 | Roller Bench Mode function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B5C | 1 | `AA` | 4/5 | OBD function inhibition state | raw = 170 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B5E | 1 | `AA` | 4/5 | BCR function inhibition state | raw = 170 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4B61 | 1 | `AA` | 4/5 | DTV Function | raw = 170 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BA0 | 88 | `000000000000750088005000…` | 4/5 | ECU Activities.GeneralData.Calibration file reference ; ECU Activities.GeneralData.ECU ON time ; ECU Activities.GeneralData.IgnitionCyclesDuration.C1 (+32 signaux) |  | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BA1 | 28 | `001100000030000000870017…` | 4/5 | ECU Activities.ActivationCounters.EBD Activations ; ECU Activities.ActivationCounters.ABS ActivationsByDeceleration.C1 ; ECU Activities.ActivationCounters.ABS ActivationsByDeceleration.C2 (+11 signaux) |  | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BA3 | 233 | `0000001B000011F700016AE8…` | 4/5 | ECU Activities.PhysicalData.AxDurationbyLongitudinalAcceleraion.C1 ; ECU Activities.PhysicalData.AxDurationbyLongitudinalAcceleraion.C2 ; ECU Activities.PhysicalData.AxDurationbyLongitudinalAcceleraion.C3 (+91 signaux) |  | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BBA | 1 | `00` | 4/5 | Malfunction flags inhibition in development | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BBB | 1 | `03` | 4/5 | Signed Wheel Speed Sensors Configuration | raw = 3 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BBD | 1 | `00` | 4/5 | Ax monitoring inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BD5 | 1 | `AA` | 4/5 | AEBS evolved diagnostic activation deactivation | raw = 170 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BD6 | 8 | `2904FFFFFFFF1194` | 4/5 | AEBS Braking Levels.MaxPedThreshold.ADAS ; AEBS Braking Levels.MaxCityThreshold.ADAS ; AEBS Braking Levels.MaxStrongThreshold.ADAS (+1 signaux) | raw [bits 0-15] = 10500 N·m | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BD9 | 1 | `01` | 4/5 | SWA parameter configuration | raw = 1 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BDB | 1 | `AA` | 4/5 | ConfigModeSSF2 | raw = 170 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BF0 | 1 | `00` | 4/5 | TPMS Indirect function inhibition state | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BFE | 1 | `FF` | 4/5 | TPMS KmForAutomaticCalibDemand | raw x 50 = 12750 km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4BFF | 1 | `FF` | 4/5 | TPMS DaysForAutomaticCalibDemand | raw x 2 = 510 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C00 | 1 | `FF` | 4/5 | TPMS WarningIndicatorPunctureFrontLeft | raw = 255 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C01 | 1 | `FF` | 4/5 | TPMS WarningIndicatorPunctureFrontRight | raw = 255 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C02 | 1 | `FF` | 4/5 | TPMS WarningIndicatorPunctureRearLeft | raw = 255 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C03 | 1 | `FF` | 4/5 | TPMS WarningIndicatorPunctureRearRight | raw = 255 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C04 | 1 | `FF` | 4/5 | TPMS WarningIndicatorDiffusionFrontLeft | raw = 255 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C05 | 1 | `FF` | 4/5 | TPMS WarningIndicatorDiffusionFrontRight | raw = 255 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C06 | 1 | `FF` | 4/5 | TPMS WarningIndicatorDiffusionRearLeft | raw = 255 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C07 | 1 | `F3` | 4/5 | TPMS WarningIndicatorDiffusionRearRight | raw = 243 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C08 | 2 | `026F` | 4/5 | TPMS CalibrationKmHistory0 | raw x 5 = 3115 Km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C09 | 2 | `0075` | 4/5 | TPMS CalibrationKmHistory1 | raw x 5 = 585 Km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C0A | 2 | `0014` | 4/5 | TPMS CalibrationKmHistory2 | raw x 5 = 100 Km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C0B | 2 | `0000` | 4/5 | TPMS CalibrationKmHistory3 | raw x 5 = 0 Km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C0C | 2 | `FFFF` | 4/5 | TPMS WarningKmHistory0 | raw x 5 = 327675 km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C0D | 2 | `FFFF` | 4/5 | TPMS WarningKmHistory1 | raw x 5 = 327675 km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C0E | 2 | `FFFF` | 4/5 | TPMS WarningKmHistory2 | raw x 5 = 327675 km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C0F | 2 | `FFFF` | 4/5 | TPMS WarningKmHistory3 | raw x 5 = 327675 km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C10 | 1 | `08` | 4/5 | TPMS CalibrationTemperatureHistory0 | (raw - 6) x 5 [bits 4-7] = 10 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C11 | 1 | `0B` | 4/5 | TPMS CalibrationTemperatureHistory1 | (raw - 6) x 5 [bits 4-7] = 25 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C12 | 1 | `0A` | 4/5 | TPMS CalibrationTemperatureHistory2 | (raw - 6) x 5 [bits 4-7] = 20 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C13 | 1 | `0B` | 4/5 | TPMS CalibrationTemperatureHistory3 | (raw - 6) x 5 [bits 4-7] = 25 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C14 | 1 | `0F` | 4/5 | TPMS WarningTemperatureHistory0 | (raw - 6) x 5 [bits 4-7] = 45 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C15 | 1 | `0F` | 4/5 | TPMS WarningTemperatureHistory1 | (raw - 6) x 5 [bits 4-7] = 45 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C16 | 1 | `0F` | 4/5 | TPMS WarningTemperatureHistory2 | (raw - 6) x 5 [bits 4-7] = 45 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C17 | 1 | `0F` | 4/5 | TPMS WarningTemperatureHistory3 | (raw - 6) x 5 [bits 4-7] = 45 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C18 | 2 | `0034` | 4/5 | TPMS DaysSince1stIgnitionAtCalibrationHistory0 | raw x 2 [bits 4-15] = 104 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C19 | 2 | `0021` | 4/5 | TPMS DaysSince1stIgnitionAtCalibrationHistory1 | raw x 2 [bits 4-15] = 66 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C1A | 2 | `001F` | 4/5 | TPMS DaysSince1stIgnitionAtCalibrationHistory2 | raw x 2 [bits 4-15] = 62 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C1C | 2 | `0FFF` | 4/5 | TPMS DaysSince1stIgnitionAtWarningHistory0 | raw x 2 [bits 4-15] = 8190 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C1D | 2 | `0FFF` | 4/5 | TPMS DaysSince1stIgnitionAtWarningHistory1 | raw x 2 [bits 4-15] = 8190 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C1E | 2 | `0FFF` | 4/5 | TPMS DaysSince1stIgnitionAtWarningHistory2 | raw x 2 [bits 4-15] = 8190 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C1F | 2 | `0FFF` | 4/5 | TPMS DaysSince1stIgnitionAtWarningHistory3 | raw x 2 [bits 4-15] = 8190 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C20 | 1 | `10` | 4/5 | TPMS TimeFromLastCalibration | raw x 2 = 32 d | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C21 | 2 | `07E4` | 4/5 | TPMS KmFromLastCalibration | raw = 2020 km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C22 | 2 | `02FF` | 4/5 | TPMS CalibStatusRollRadius.7 ; TPMS CalibStatusRollRadius.6 ; TPMS CalibStatusRollRadius.5 (+4 signaux) | raw [bits 2-3] = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C23 | 2 | `0355` | 4/5 | TPMS CalibStatusRollSpectrum_FL.8 ; TPMS CalibStatusRollSpectrum_FL.7 ; TPMS CalibStatusRollSpectrum_FL.6 (+5 signaux) | raw [bits 0-1] = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C24 | 2 | `035A` | 4/5 | TPMS CalibStatusRollSpectrum_FR.8 ; TPMS CalibStatusRollSpectrum_FR.7 ; TPMS CalibStatusRollSpectrum_FR.6 (+5 signaux) | raw [bits 0-1] = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C25 | 2 | `0355` | 4/5 | TPMS CalibStatusRollSpectrum_RL.8 ; TPMS CalibStatusRollSpectrum_RL.7 ; TPMS CalibStatusRollSpectrum_RL.6 (+5 signaux) | raw [bits 0-1] = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C26 | 2 | `0355` | 4/5 | TPMS CalibStatusRollSpectrum_RR.8 ; TPMS CalibStatusRollSpectrum_RR.7 ; TPMS CalibStatusRollSpectrum_RR.6 (+5 signaux) | raw [bits 0-1] = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C2C | 1 | `64` | 4/5 | TPMS WSAModuleOntime | raw x 2.55 = 255 % | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C2D | 1 | `58` | 4/5 | TPMS WRAModuleOntime | raw = 88 % | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C2E | 1 | `00` | 4/5 | TPMS AutomaticAlertByKm | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4C2F | 1 | `00` | 4/5 | TPMS AutomaticAlertByDays | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D01 | 2 | `5014` | 4/5 | EPB.VehicleConfiguration ; EPB.VehicleConfiguration.AutoApplyInhibitionMode ; EPB.VehicleConfiguration.StopAndStartMode (+4 signaux) | raw = 20500 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D02 | 1 | `FF` | 4/5 | EPB.Studies_CAN_Frames | raw = 255 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D03 | 1 | `00` | 4/5 | EPB.FactoryMode | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D05 | 27 | `343736363039373031522020…` | 4/5 | EPB.Software_Name |  | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D06 | 1 | `00` | 4/5 | EPB.ActuatorBatteryVoltageRR | raw x 0.1 = 0 V | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D07 | 1 | `00` | 4/5 | EPB.ActuatorBatteryVoltageRL | raw x 0.1 = 0 V | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D08 | 1 | `00` | 4/5 | EPB.ActuatorCurrentnominalValueRR | raw x 0.2 = 0 A | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D09 | 1 | `00` | 4/5 | EPB.ActuatorCurrentnominalValueRL | raw x 0.2 = 0 A | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D0A | 1 | `00` | 4/5 | EPB.VehicleForwardSlope | raw = 0 %g | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D0E | 1 | `00` | 4/5 | EPB.SwitchState | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D0F | 1 | `00` | 4/5 | EPB.FailureLevel | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D10 | 1 | `01` | 4/5 | EPB.DynamicBrakingCounter | raw = 1 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D11 | 1 | `02` | 4/5 | EPB_BrakeStatusLeft | raw = 2 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D12 | 1 | `02` | 4/5 | EPB_BrakeStatusRight | raw = 2 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D14 | 2 | `00F5` | 4/5 | EPB.Highest BrakeDiscTemperature | raw = 245 °C | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D15 | 3 | `000000` | 4/5 | EPB.MileageAtHighestBrakeDiscTemperature | raw = 0 km | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D16 | 3 | `000080` | 4/5 | EPB.ManualApplyCounter | raw = 128 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D17 | 3 | `00025D` | 4/5 | EPB.ApplyCounterLess5 | raw = 605 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D18 | 3 | `000035` | 4/5 | EPB.ApplyCounterLess10 | raw = 53 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D19 | 3 | `000015` | 4/5 | EPB.ApplyCounterLess20 | raw = 21 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D1A | 3 | `000000` | 4/5 | EPB.ApplyCounterLess25 | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D1B | 3 | `000000` | 4/5 | EPB.ApplyCounterMore25 | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D1C | 3 | `00FFFF` | 4/5 | EPB.ReclampCounterOnWheelTop | raw = 65535 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D1D | 3 | `00FFFF` | 4/5 | EPB.ReclampCounterHTR | raw = 65535 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D1E | 2 | `0000` | 4/5 | EPB.VehicleSpeedRef | raw = 0 kph | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D1F | 1 | `01` | 4/5 | EPB.ParkingBrakeBindingStatusDisplay | raw = 1 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D20 | 1 | `00` | 4/5 | EPB.ParkingBrakeMalfunctionDisplay | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D21 | 1 | `00` | 4/5 | EPB.NotImmobilizedVehicleWarning | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D22 | 1 | `00` | 4/5 | EPB.NotTightenedWarning | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D23 | 1 | `00` | 4/5 | EPBTightenRequestUnavailable | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D24 | 1 | `00` | 4/5 | EPB.BrakePedalRequestDisplay | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D25 | 1 | `00` | 4/5 | EPB.DynamicBrakingDisplay | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D26 | 1 | `00` | 4/5 | EPB.TakeOffInhibitionWarning | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D27 | 1 | `01` | 4/5 | EPB.LED_State | raw = 1 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| 4D28 | 1 | `00` | 4/5 | EPB.MalfunctionDisplay | raw = 0 | CanZE Zoe Ph2 (ABS-VDC), longueur identique |
| F011 | 10 | `52434F4E544945424132` | 4/5 | IndexSrvData (nom de la base diag du calculateur) | RCONTIEBA2 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F012 | 10 | `34373835353133393156` | 4/5 | Numéro de logiciel constructeur (Ref C) | 478551391V | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A0 | 1 | `07` | 4/5 | diagnosticVersion (version de diagnostic) | 07 | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A1 | 10 | `34373636303937303152` | 4/5 | Référence pièce (variante Nissan) | 476609701R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| F1A2 | 10 | `34373835373831383052` | 4/5 | Référence du fichier de configuration | 478578180R | DID d'identification commun aux calculateurs Renault (nom CanZE Zoe Ph2) |
| 4B3A | 20 | `2D2D2D2D2D2D2D2D2D2D2D2D…` | 3/5 | Steering Wheel Angle Traceability.Serial Number ; Steering Wheel Angle Traceability.Year ; Steering Wheel Angle Traceability.Month (+3 signaux) | raw [bits 0-31] = 7.57935e+08 | CanZE Zoe Ph2 ; longueur différente (20 octets pour 16) |
| 4BA2 | 78 | `000000230000000000090000…` | 3/5 | ECU Activities.ActivationTimers.EBD duration ; ECU Activities.ActivationTimers.ABSdurationbypressure level.C1.K1 ; ECU Activities.ActivationTimers.ABSdurationbypressure level.C1.K2 (+38 signaux) |  | CanZE Zoe Ph2 ; longueur différente (78 octets pour 77) |
| 4C1B | 2 | `0FFF` | 3/5 | TPMS-DaysSince1stIgn.AtCalib.History3 | raw [bits 0-7] = 15 | CanZE Zoe Ph2 ; longueur différente (2 octets pour 1) |
| 4D0B | 2 | `2EE0` | 3/5 | EPB.BrakeForceEstimated ValueRight | raw x 0.1 [bits 0-7] = 4.6 kN | CanZE Zoe Ph2 ; longueur différente (2 octets pour 1) |
| 4D0C | 2 | `2EE0` | 3/5 | EPB.BrakeForceEstimated ValueLeft | raw x 0.1 [bits 0-7] = 4.6 kN | CanZE Zoe Ph2 ; longueur différente (2 octets pour 1) |
| 4D13 | 4 | `000C000C` | 3/5 | EPB_BrakeDiscTemperature | raw [bits 0-15] = 12 °C | CanZE Zoe Ph2 ; longueur différente (4 octets pour 2) |
| 4D29 | 3 | `0002C2` | 3/5 | EPB.RequestBrakeControl | raw [bits 0-7] = 0 | CanZE Zoe Ph2 ; longueur différente (3 octets pour 1) |
| F0A0 | 1 | `00` | 3/5 | FOTA Status | 00 | Même DID nommé dans CanZE (LBC2) |
| F0A1 | 10 | `00440000000000000000` | 3/5 | FOTA_Resume flag and Address | .D........ | Même DID nommé dans CanZE (S-GW3) |
| F0A5 | 1 | `00` | 3/5 | FOTA cancel counter | 00 | Même DID nommé dans CanZE (LBC2) |
| 012F | 1 | `99` | 2/5 | Supply voltage (tension d'alimentation) | formule Zoe raw x 0.1 = 15.3 V | CanZE Zoe Ph2 (ABS-VDC), longueur identique, mais 15,3 V dépasse le 12 V lu ailleurs (12,9 à 14,8 V) : échelle douteuse |
| 4B0C | 2 | `03A8` | 2/5 | Yaw speed (vitesse de lacet) | formule Zoe (raw - 32767) x 0.2 = -6366.2 °/s | CanZE Zoe Ph2 (ABS-VDC), longueur identique, mais la formule Zoe donne une valeur impossible à l'arrêt : échelle ou décalage différents sur la R5 |
| 4D04 | 6 | `FF8C02072608` | 2/5 | EPB.PBC_version |  | CanZE Zoe Ph2 ; longueur différente (6 octets pour 27) |

## Inconnus (40)

| DID | Oct. | Valeur brute | Remarque |
|---|---|---|---|
| 4A05 | 1 | `00` | tout à zéro |
| 4A06 | 1 | `01` |  |
| 4A07 | 1 | `00` | tout à zéro |
| 4A08 | 1 | `01` |  |
| 4A09 | 2 | `0005` |  |
| 4A0A | 3 | `000000` | tout à zéro |
| 4B1F | 1 | `AA` |  |
| 4B22 | 1 | `00` | tout à zéro |
| 4B44 | 1 | `00` | tout à zéro |
| 4B56 | 1 | `00` | tout à zéro |
| 4B58 | 1 | `00` | tout à zéro |
| 4B59 | 1 | `00` | tout à zéro |
| 4B62 | 1 | `00` | tout à zéro |
| 4B63 | 1 | `AA` |  |
| 4B66 | 1 | `CC` |  |
| 4B6B | 1 | `00` | tout à zéro |
| 4B6C | 1 | `AA` |  |
| 4B6E | 1 | `00` | tout à zéro |
| 4BA4 | 37 | `01BC0087000011F700016AE8…` | table ou structure de 37 octets |
| 4BA5 | 34 | `000000000000000000000000…` | tout à zéro |
| 4BA6 | 24 | `000000000000000300000000…` | table ou structure de 24 octets |
| 4BA7 | 40 | `000389000000000013000000…` | table ou structure de 40 octets |
| 4BAA | 18 | `003A73003A73000000018011…` | table ou structure de 18 octets |
| 4BAC | 12 | `000000000000000000000000` | tout à zéro |
| 4BB1 | 1 | `AA` |  |
| 4BB2 | 1 | `AA` |  |
| 4D36 | 1 | `01` |  |
| 4D37 | 1 | `01` |  |
| 4D38 | 1 | `01` |  |
| 4D3F | 1 | `00` | tout à zéro |
| F062 | 1 | `FF` | tout à 0xFF |
| F080 | 40 | `343738353738313830520000…` | table ou structure de 40 octets |
| F0A8 | 28 | `(masqué : numéro de série)` | table ou structure de 28 octets |
| F0A9 | 1 | `01` |  |
| F0AA | 6 | `FFFF00000000` |  |
| F0AB | 6 | `03E500000000` |  |
| F0B0 | 40 | `343738353738313830520000…` | table ou structure de 40 octets |
| FD01 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
| FD02 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
| FD04 | 256 | `(masqué : bloc opaque)` | bloc opaque (signature ou certificat ?) |
