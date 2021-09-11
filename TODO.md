## TODO

- [X] Initialise problem, read in parameters
	- [X] Store star parameters as class
		- [X] Wind, orbital positions etc.
- [X] Orbital solver, can be dragged in piecemeal and linked to class 
	system
	- In the end I just rewrote it!
	- Uses class based system for parameter storage instead of a series of globals
- [ ] Refinement code, can be added without much change
- [ ] System initialisation
  - [ ] Map pressure and density
  - [ ] No changes to scalars, all should be 0.0 at initialisation
- [ ] Remap winds
	- [ ] Remap colours, needs more thorough testing
- [ ] Add back dust code, won't do much until cooling except destruction
- [ ] Cooling code
  - [ ] Convert Julian's exact cooling code to use new cooling code class system