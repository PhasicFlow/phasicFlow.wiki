# Problem definition
In some situations, the geometry setup for a DEM simulation requires time to adjust all the surfaces at the right place, test the motion model to see if we see the desired behavior and etc. `iterateGeometry` is a solver designed for this purpose. With this solver, you only need to provide the script files that are used for geometry setup. This solver loads the geometry and iterates (perform simulation without particles) based on the values you provided in file `settings/settingsDict`. Here we are looking at geometry setup for an screw conveyor in which its screw rotates at 30 rpm. 


***

# Case setup

In PhasecFlow, you can provide the surfaces for the geometry in two ways: built-in models that produces simple surfaces like plane or cylindrical shells for you; and/or stl file which provides information for a surface composed of triangles. A combination of both can be used in a simulation. Here we use stl file reader to load surfaces into the simulation.  

```C++
// motion model: rotating object around an axis
motionModel rotatingAxisMotion;
.
.
.
// information for rotatingAxisMotion motion model 
rotatingAxisMotionInfo
{
    rotAxis 
    {
        p1 (8.352123e-02  3.080132e-01  1.795780e-01);    // first point for the axis of rotation 
        p2 (3.394805e+00  1.861538e+00  1.795780e-01);    // second point for the axis of rotation
        omega 3.1428;         // rotation speed (rad/s) => 30 rpm
    }
}
```


```C++
surfaces
{
    rod  // the main axis 
    {
        type      stlWall;    // type of the wall
        file      rod.stl;    // file name in ./stl/ folder
        material  wallMat;    // material name of this wall
        motion    rotAxis;    // motion component name 
    }

    helix
    {
        type      stlWall;    // type of the wall
        file      helix.stl;  // file name in ./stl/ folder        
        material  wallMat;    // material name of this wall
        motion    rotAxis;    // motion component name 
    }
    shell  // shell for conveyor
    {
        type      stlWall;    // type of the wall
        file      shell.stl;  // file name in ./stl/ folder        
        material  wallMat;    // material name of this wall
        motion    none;       // no motion (not moving) 
    }
    leg  // leg under the conveyor
    {
        type      stlWall;    // type of the wall
        file      leg.stl;    // file name in ./stl/ folder        
        material  wallMat;    // material name of this wall
        motion    none;       // no motion (not moving) 
    }    
    uHolder
    {
        type      stlWall;      // type of the wall
        file      uHolder.stl;  // file name in ./stl/ folder        
        material  wallMat;      // material name of this wall
        motion    none;         // no motion (not moving) 
    }    
}
```

# Running the simulation 

