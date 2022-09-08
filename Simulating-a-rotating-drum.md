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
 
### Creating geometry

<div align="center"> 
in <b>settings/geometryDict</b> file
</div>

```C++
motionModel rotatingAxisMotion; 
.
.
.
rotatingAxisMotionInfo
{
    rotAxis 
    {
        p1 (0.0 0.0 0.0);	// first point for the axis of rotation 
        p2 (0.0 0.0 1.0);	// second point for the axis of rotation
        omega 1.214; 		// rotation speed (rad/s)
    }
}
```
<div align="center"> 
in <b>settings/geometryDict</b> file
</div>

```C++
surfaces
{
    cylinder
    {
        type cylinderWall;  // type of the wall
        p1 (0.0 0.0 0.0);   // begin point of cylinder axis
        p2 (0.0 0.0 0.1);   // end point of cylinder axis
        radius1 0.12;       // radius at p1
        radius2 0.12;       // radius at p2
        resolution 24;      // number of divisions
        material prop1;     // material name of this wall
        motion rotAxis;     // motion component name 
    }
    wall1
    {
        type planeWall;         // type of the wall
        p1 (-0.12 -0.12 0.0);   // first point of the wall
        p2 ( 0.12 -0.12 0.0);   // second point
        p3 ( 0.12  0.12 0.0);   // third point
        p4 (-0.12  0.12 0.0);   // fourth point 
        material prop1;         // material name of the wall  
        motion rotAxis;         // motion component name 
    }
    wall2
    {
        type planeWall;
        p1 (-0.12 -0.12 0.1);
        p2 ( 0.12 -0.12 0.1);
        p3 ( 0.12  0.12 0.1);
        p4 (-0.12  0.12 0.1);
        material prop1;
        motion rotAxis;
    }
}
```

## running the case 

## post processing 