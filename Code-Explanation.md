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