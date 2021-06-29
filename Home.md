# SemiAnalytic Light Propagation for Q-Pix

## Quick Start
1. From this [Google Drive](https://drive.google.com/drive/folders/1NsOLeObQQVzcRj_RUk1A1yay0yePt2_E?usp=sharing) download the file `kaon.root` and put it in the main directory

2. Using ROOT version 6.22.08 or later run the code with the following commands:

`root -l SemiAnalytic_v03_06_25_21.C`

this will launch a ROOT session which you then type

`SemiAnalytic_v03_06_25_21 t;`

`t.Loop();`

This will have the code loop over all the events in the kaon.root file and produce as output ROOT files in the directories `SemiAnalytic-ROOTFiles/` and `SemiAnalytic-Histos/`.

To make the time ordered plots of the photon activity for each event you will run the file `DrawPlots_AllFiles.C` with the following command

`root -l DrawPlots_AllFiles.C`

This will output 200 png files per event to the directory `TimeOrderedPlots`



