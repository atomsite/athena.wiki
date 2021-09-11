# Documentation

## Classes

### `Star`

Main class containing all information about a star and it's wind, other classes rely on a pair of objects with this class existing, the WR and OB star objects.

### `DustDefaults`

Short class, more like a struct, that is used to hold initial dust parameters, namely the initial and minimum values for the grain radius and initial dust-to-gas mass ratio. Also contains a boolean value to determine if dust is enabled or not.

### `Cooling`

Class storing a cooling curve, currently under development, but will contain the cooling curve in the form of a pair of vectors, with transforms already applied.

### `WindCollisionRegion`
Class to store the properties of the wind collision region, namely 

#### Func `updatePositions()`
Class function to update positions and distance of WCR stagnation point, namely position in simulation, and distances to each star, as well as the stars separation, as this is important to the evolution of the wind collision region.

## Functions

### `OrbitCalc(t)`

This function calculates the orbit of the simulation, both stars orbit about a common barycenter at (0,0,0) in the simulation.