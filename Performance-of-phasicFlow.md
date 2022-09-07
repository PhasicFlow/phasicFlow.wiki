# Benchmark
The benchmark for performance test is the simulation of a drum rotating at 12 rpm. Since particles are moving in this drum and some part of the drum is empty, so this benchmark can resemble most of the typical granular flows. The number of particles varied between 100K and 11M. The time step for integration was 0.00001 s, so each second of simulation took 100K iteration to complete. 

# Results

### Scalability with respect to number of particles (CPU and GPU)
![](https://github.com/hamidrezanorouzi/phasicFlow/blob/media/media/numParticles.png)
### Scalability with respect to number of CPU cores 
![](https://github.com/hamidrezanorouzi/phasicFlow/blob/media/media/numCores.png)
### Execution time vs problem size 
![](https://github.com/hamidrezanorouzi/phasicFlow/blob/media/media/perParticle.png)