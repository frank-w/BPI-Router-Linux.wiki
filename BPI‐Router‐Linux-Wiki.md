Welcome to the BPI-Router-Linux wiki!

# Hardware compatibility

| type            | vendor-code | board | kernel / branch | state | driver / comments / needed patches |
|-----------------| ----------- | ----- | --------------  | ----  | ---------------------------------- |
| NVME            |             |       | --------------  | :white_check_mark: / :x: / :warning: |                 |
|-----------------| ----------- | ----- | --------------  | ----  | ---------------------------------- |
| Wifi-card       |             |       | --------------  |       |                                    |
|-----------------| ----------- | ----- | --------------  | ----  | ---------------------------------- |
| SFP             | OEM : SFP-2.5G-T | BPI-R3 | 6.9+ | :warning: | needs phy patches and fix for 2G5 mode |
| SFP H!Fibre 1G  | OEM : GLC-SX-MMD | BPI-R3 | 6.6+ | :white_check_mark: | no quirk needed |
| SFP+ H!Fibre 10G  | CISCO-FINISAR : FTLX8571D3BCL-C2 | BPI-R4 | 6.9-main | :white_check_mark: | requires basic BPI-R4 patches of course |