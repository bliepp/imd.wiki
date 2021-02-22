* Binaries get prefixed with `fabio_`
* Introduction of a compile parameter `slm` which changes the way the laser is specified. It is tailored towards the needs of a simulation of selective laser melting
  * Laser intensity is not given by the fluence but by the overall laser power
  * Laser is now in continuous mode
  * Laser spot size is defined by the full-width half-maximum (FWHM)

### Laser definition
* `laser_fwhm` > spot size (diameter) of the laser [Angstrom]
* `laser_power` > power and therefore implicitly defined intensity of the laser [eV per timestep? eV per 10.18 fs? 1.574e-5 W?]
* `laser_reflectivity` > approximation of the material reflectivity as a laser constant [0 to 1]
* `laser_start_position` > where the laser starts (laser in z direction), a 2D float vector [Angstrom]
* `laser_velocity` > the component-wise velocity of the laser, a 2D float vector [Angstrom per timestep? Angstrom per 10.18 fs? 0.982 e4 m/s?]