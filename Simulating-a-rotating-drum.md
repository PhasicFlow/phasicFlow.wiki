## Problem definition

## Setting up the case 
### Creating particles

Open the `particlesDict` file in settings folder. Two dictionaries, `positionParticles` and `setFields` position particles and set the field values for the particles. 
In `positionParticles` dictionary, the positioning `method` is `positionOrdered`, which position particles in order in the space defined by `box`. `box` space is defined by two corner points `min` and `max`. In `positionOrderedInfo` dictionary, `numPoints` defines number of particles; `diameter`, the distance between two adjacent particles, and `axisOrder` defines the axis order for filling the space by particles. 

<div align="center"> 
in <b>settings/particlesDict</b> file
</div>

```C++
positionParticles
{
    method positionOrdered;     // ordered positioning
    maxNumberOfParticles 40000; // maximum number of particles in the simulation
    mortonSorting Yes;          // perform initial sorting based on morton code?   

    box  // box for positioning particles 
    {
        min (-0.08 -0.08 0.015);    // lower corner point of the box 
        max ( 0.08  0.08 0.098);    // upper corner point of the box 
    }

    positionOrderedInfo
    {
        diameter 0.004; 	// minimum space between centers of particles
        numPoints 30000; 	// number of particles in the simulation 
        axisOrder (z y x);     // axis order for filling the space with particles
    }
}
```
In `setFields` dictionary, `defaultValue` dictionary defines the initial value for particle fields (here, `velocity`, `acceleration`, `rotVelocity`, and `shapeName`). Note that `shapeName` field should be consistent with the name of shape that you later set for shapes (here one shape with name `sphere1`).

<div align="center"> 
in <b>settings/particlesDict</b> file
</div>

```C++
setFields
{
    defaultValue 
    {
        velocity 	realx3 	(0 0 0); // linear velocity (m/s)
        acceleration 	realx3 	(0 0 0); // linear acceleration (m/s2)
        rotVelocity 	realx3 	(0 0 0); // rotational velocity (rad/s)
        shapeName 	word	sphere1; // name of the particle shape 
    }
    selectors
    {}
}
```

Enter the following command in the terminal to create the particles and store them in the `0` folder.

`> particlesPhasicFlow`
 
## running the case 

## post processing 