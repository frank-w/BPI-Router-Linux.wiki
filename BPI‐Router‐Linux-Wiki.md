Welcome to the BPI-Router-Linux wiki!

# Hardware compatibility

| type            | vendor-code | board | kernel / branch | state | driver / comments / needed patches |
|-----------------| ----------- | ----- | --------------  | ----  | ---------------------------------- |
| NVME            |             |       | --------------  | :white_check_mark: / :x: / :warning: |                 |
| SATA | JMB-585 | | `6.8_dango2` `6.9_main` | :white_check_mark: |m.2 to 5xSATA `CONFIG_SATA_AHCI=m` `lspci: 0002:01:00.0 SATA controller: JMicron Technology Corp. JMB58x AHCI SATA controller` `dd performance: (10 GB, 9.8 GiB) copied, 25.292 s, 415 MB/s`|
| SATA | ASM1064 | | `6.9_main` |:white_check_mark: | miniPCIeX to 4xSATA `CONFIG_SATA_AHCI=m` `lspci: 0001:01:00.0 SATA controller: ASMedia Technology Inc. ASM1064 Serial ATA Controller (rev 02)` `dd performance: (10 GB, 9.8 GiB) copied, 25.6138 s, 409 MB/s from 1pcs WDS240G2G0A-00JH30` |
|-----------------| ----------- | ----- | --------------  | ----  | ---------------------------------- |
| Wifi-card       |             |       | --------------  |       |                                    |
|WIFI | QCNFA 765 | BPI-R4 |`6.8_dango2` `6.9_main` | :white_check_mark: | `ieee80211ac=1` `CONFIG_ATH11K=m` |
|-----------------| ----------- | ----- | --------------  | ----  | ---------------------------------- |
| SFP             | OEM : SFP-2.5G-T | BPI-R3 | 6.9+ | :warning: | needs phy patches and fix for 2G5 mode |
| SFP H!Fibre 1G  | OEM : GLC-SX-MMD | BPI-R3 | 6.6+ | :white_check_mark: | no quirk needed |
| SFP+ H!Fibre 10G  | CISCO-FINISAR : FTLX8571D3BCL-C2 | BPI-R4 | 6.9-main | :white_check_mark: | requires basic BPI-R4 patches of course |
| SFP+| SM XICOM XC-SFP+-SR | BPI-R4 | `6.8_dango2` `6.9_main` | :white_check_mark: | performance will be tested soon |
| SFP+| SM SinoVoip 10G-BX20 | BPI-R4 | `6.8_dango2` `6.9_main` | :white_check_mark: | performance will be tested soon |
| SFP+| MM Go-Fibereasy 10G SFP+ AOC | BPI-R4 | `6.8_dango2` `6.9_main` |:white_check_mark: | performance will be tested soon |
