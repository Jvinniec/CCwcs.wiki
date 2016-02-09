This is a static method for converting coordinates from Galactic (Longitude,Latitude) to Celestial J2000 (RA,Dec).
###Syntax
```C++
WcsHandler::Galactic2Celestial(double* x_coord, double* y_coord)
```
Inputs:
* x_coord = Galactic Longitude in degrees
* y_coord = Galactic Latitude in degrees

Outputs:
* x_coord = RA position in degrees
* y_coord = Declination position in degrees

###Example
Here is an example of converting the coordinates of the Crab nebula from degrees of Galactic (Longitude,Latitude) to (RA,Dec):

```C++
#include <iostream>
#include "WcsHandler.h"

int main() {
   // Setup a Galactic Longitude, Latitude variable representing 
   // the position of the Crab nebula in degrees
   double x_coord(184.558), y_coord(-5.78419) ;
   std::cout << "Current (G-lon,G-lat) = (" << x_coord << "," << y_coord << ")" << std::endl;

   // Now convert this position from Galactic Longitude,
   // Latitude to RA,Dec.
   WcsHandler::Celestial2Galactic(&x_coord, &y_coord) ;
   std::cout << "Current (RA,Dec) = (" << x_coord << "," << y_coord << ")" << std::endl;

   return 0 ;
}
```
Output:
```
Current (G-lon,G-lat) = (184.558,-5.78419)
Current (RA,Dec) = (83.6333,22.0145)
```
Note that this method essentially overwrites the current values of the `x_coord` and `y_coord` variables with the new J2000 (RA,Dec) values. 