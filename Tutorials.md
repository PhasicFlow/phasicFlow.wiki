# phasicFlow Tutorials

This directory contains various tutorial examples to help you learn how to use phasicFlow for different particle simulation scenarios. Each tutorial provides a complete working example with configuration files and instructions.


## 1. Sphere DEM Simulations (`sphereGranFlow`)

The most comprehensive collection of tutorials using spherical particles for DEM simulations:

- [Rotating Drum (Small)](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/rotatingDrumSmall) - Simple rotating drum simulation with 30,000 spherical particles (4 mm diameter)
- [Rotating Drum (Medium)](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/rotatingDrumMedium) - Medium-sized rotating drum simulation
- [Rotating Drum with Baffles](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/RotatingDrumWithBaffles) - Rotating drum with internal baffles and binary particle mixture
- [Rotating Drum with Periodic Boundaries](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/drum-PeriodicBoundary) - Simulates an "infinite length" drum using periodic boundaries
- [V-blender](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/V-blender) - V-shaped blender simulation for particle mixing
- [Tote Blender](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/toteBlender) - Double pedestal tote blender simulation with 24,000 particles
- [Binary System of Particles](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/binarySystemOfParticles) - Demonstrates particle segregation in a rotating drum with two particle sizes
- [Screw Conveyor](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/screwConveyor) - Simulates particle transport using a screw conveyor
- [Conveyor Belt](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/conveyorBelt) - Simulates particles on a moving conveyor belt
- [Rotary Air Lock Valve](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/RotaryAirLockValve) - Simulates a rotary air lock valve with particle insertion
- [Layered Silo Filling](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/layeredSiloFilling) - Demonstrates filling a silo with layers of particles
- [Homogenization Silo (Periodic Boundaries)](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/sphereGranFlow/homogenizationSilo-PeriodicBoundary) - Simulates homogenization in a silo with periodic boundaries

## 2. Course-grained (Grain) DEM Simulations (`grainGranFlow`)

Tutorials for simulations with non-spherical (grain-shaped) particles:

- [Rotating Drum](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/grainGranFlow/rotatingDrum) - Demonstrates non-spherical grain particles in a rotating drum

## 3. Geometry Iteration (`iterateGeometry`)

Tutorials focused on geometry handling and visualization:

- [Inclined Screw Conveyor](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/iterateGeometry/inclinedScrewConveyor) - Visualizes the geometry of an inclined screw conveyor without particles

## 4. Post-processing (`postprocessPhasicFlow`)

Tutorials focused on post-processing and analysis:

- [Segregation Analysis](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/postprocessPhasicFlow/segregation) - Demonstrates how to analyze particle segregation in simulation results
- [Lacey Mixing Index Analysis](https://github.com/PhasicFlow/phasicFlow/blob/main/tutorials/postprocessPhasicFlow/LaceyMixingIndex) - Setup a case and calculates the Lacey Mixing Index (LMI) in a rotating drum filled with two types of particles during the simulaiton.

