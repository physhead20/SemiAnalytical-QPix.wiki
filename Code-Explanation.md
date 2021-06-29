## Global Detector Variables

In this section of the code we define the size of the detector (in cm), the size of the pixels (in cm) and the plane which will define the pixel plane (currently this is the y-z plane) 

```c++
// #################################
// ### Global Detector Variables ###
// #################################
//
// These variables define properties of the detector I am simulating
double xDimension = 350.; // (cm)
double yDimension = 600.; // (cm)
double zDimension = 600.; // (cm)

// ### Define the size of pixels (in cm) ###
double PixelPitch = 4.0; // (cm)

// ### Compute the number of pixels in each direction ####
int nZPixels = zDimension/PixelPitch;
int nYPixels = yDimension/PixelPitch;
int nXPixels = xDimension/PixelPitch;


// ### Define the Pixel Plane Orientation ###
TVector3 planeNormalYZ(1, 0, 0);
// ##################################
```


## CSV Files for SemiAnalytic Parametrization

We encode parameters for a DUNE like geometry in a series of CSV files which get read into the code as `TGraph`'s. These come from the figures [in this paper](https://arxiv.org/pdf/2010.00324.pdf) and are loaded into the code as follows:

```c++
// ###################################################################
// ### Loading TGraph's from csv files for On-Axis parametrization ###
// ###################################################################
TGraph *grN1NGamma_OnAxis = new TGraph("CSV_Files/DUNE_N1_over_NGamma_OnAxis.csv", "%lg %lg", ",");
TGraph *grZeta_OnAxis = new TGraph("CSV_Files/DUNE_Eta_OnAxis.csv", "%lg %lg", ",");
TGraph *grMu_OnAxis = new TGraph("CSV_Files/DUNE_mu_OnAxis.csv", "%lg %lg", ",");
TGraph *grN2N1_OnAxis = new TGraph("CSV_Files/DUNE_N2N1_OnAxis.csv", "%lg %lg", ",");
TGraph *grKappa_OnAxis = new TGraph("CSV_Files/DUNE_kappa_OnAxis_v2.csv", "%lg %lg", ",");

// ####################################################################
// ### Loading TGraph's from csv files for Off-Axis parametrization ###
// ####################################################################
TGraph *grN1NGamma_OffAxis = new TGraph("CSV_Files/DUNE_N1_over_NGamma_OffAxis.csv", "%lg %lg", ",");
TGraph *grZeta_OffAxis = new TGraph("CSV_Files/DUNE_Eta_OffAxis.csv", "%lg %lg", ",");
TGraph *grMu_OffAxis = new TGraph("CSV_Files/DUNE_mu_OffAxis.csv", "%lg %lg", ",");
TGraph *grN2N1_OffAxis = new TGraph("CSV_Files/DUNE_N2N1_OffAxis.csv", "%lg %lg", ",");
TGraph *grKappa_OffAxis = new TGraph("CSV_Files/DUNE_kappa_OffAxis_v2.csv", "%lg %lg", ",");


// ################################################################################################################
// ### Loading Gaisser-Hillas Functions for the modification of G4 predicition to the pure geometric prediction ###
// ################################################################################################################
TGraph *grGaisser_Hillas_00_10 = new TGraph("CSV_Files/DUNE_0_10degree.csv", "%lg %lg", ",");
TGraph *grGaisser_Hillas_10_20 = new TGraph("CSV_Files/DUNE_10_20degree.csv", "%lg %lg", ",");
TGraph *grGaisser_Hillas_20_30 = new TGraph("CSV_Files/DUNE_20_30degree.csv", "%lg %lg", ",");
TGraph *grGaisser_Hillas_30_40 = new TGraph("CSV_Files/DUNE_30_40degree.csv", "%lg %lg", ",");
TGraph *grGaisser_Hillas_40_50 = new TGraph("CSV_Files/DUNE_40_50degree.csv", "%lg %lg", ",");
TGraph *grGaisser_Hillas_50_60 = new TGraph("CSV_Files/DUNE_50_60degree.csv", "%lg %lg", ",");
TGraph *grGaisser_Hillas_60_70 = new TGraph("CSV_Files/DUNE_60_70degree.csv", "%lg %lg", ",");
TGraph *grGaisser_Hillas_70_80 = new TGraph("CSV_Files/DUNE_70_80degree.csv", "%lg %lg", ",");
TGraph *grGaisser_Hillas_80_90 = new TGraph("CSV_Files/DUNE_80_90degree.csv", "%lg %lg", ",");
```
The CSV files are included in the repository under the folder name `CSV_Files`