Welcome to the pyN-body wiki!

Numerical Nbody simulations use models of gravity to approximate the dynamics of objects. In this simulation, we represent objects (whether they are planets, comets, stars, or galaxies) as single points. How these planets move relative to each other within the frame of view is dependent on how much mass they have and where they are relative to the other particles. In this simulation, we forsake units and use the non-relativistic inverse square law to calculate acceleration:

    Xdiff = nam.Xposition - self.Xposition #find the difference in the X positions
    Ydiff = nam.Yposition - self.Yposition #find the difference in the Y positions
    Zdiff = nam.Zposition - self.Zposition
    preradius = (Xdiff)**2 + (Ydiff)**2 + (Zdiff)**2
    radius = math.sqrt(preradius)  #find the radial distance to other particle
    if radius > .7:
        self.totalaccel = nam.mass/preradius

In other words, the acceleration felt by a particle due to the mass of another particle (nam) is equal (proportional) to nam.mass/(radius^2).