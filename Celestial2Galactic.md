This is a static method for converting coordinates from Celestial J2000 (RA,Dec) to Galactic (Longitude,Latitude).
###Syntax
```C++
WcsHandler::Celestial2Galactic(double* x_coord, double* y_coord)
```
Inputs:
* x_coord = RA position in degrees
* y_coord = Declination position in degrees

Outputs:
* x_coord = Galactic Longitude in degrees
* y_coord = Galactic Latitude in degrees

###Example
Here is an example of converting the coordinates of the Crab nebula from degrees of (RA,Dec) to Galactic (Longitude,Latitude):

```C++
#include <iostream>
#include "WcsHandler.h"

int main() {
   // Setup an Ra,Dec variable representing 
   // the position of the Crab nebula in degrees
   double x_coord(83.6333), y_coord(22.0145) ;
   std::cout << "Current (RA,Dec) = (" << x_coord << "," << y_coord << ")" << std::endl;

   // Now convert this position from RA,Dec to 
   // Galactic Longitude, Latitude
   WcsHandler::Celestial2Galactic(&x_coord, &y_coord) ;
   std::cout << "Current (G-lon,G-lat) = (" << x_coord << "," << y_coord << ")" << std::endl;

   return 0 ;
}
```
Output:
```
Current (RA,Dec) = (83.6333,22.0145)
Current (G-lon,G-lat) = (184.558,-5.78419)
```
Note that this method essentially overwrites the current values of the `x_coord` and `y_coord` variables with the new Galactic coordinates. 