Welcome to the pyN-body wiki! My name is Devin and I'll be your guide.

    Numerical Nbody simulations use models of gravity to approximate the dynamics of objects. In this simulation, we represent objects (whether they are planets, comets, stars, or galaxies) as single points. How these planets move relative to each other within the frame of view is dependent on how much mass they have and where they are relative to the other particles. In this simulation, we forsake units and use the non-relativistic (newtonian) inverse square law to calculate acceleration:

    Xdiff = nam.Xposition - self.Xposition #find the difference in the X positions
    Ydiff = nam.Yposition - self.Yposition #find the difference in the Y positions
    Zdiff = nam.Zposition - self.Zposition
    preradius = (Xdiff)**2 + (Ydiff)**2 + (Zdiff)**2
    radius = math.sqrt(preradius)  #find the radial distance to other particle
    if radius > .7:
        self.totalaccel = nam.mass/preradius

In other words, the acceleration felt by a particle due to the mass of another particle (nam) is equal (proportional) to nam.mass/(radius^2). Note that a psudo-softening radius of .7 is used to prevent objects from being flung far from the simulation. The X,Y,Z components of the acceleration are found using the following lines:

    self.Xacceleration +=  self.totalaccel*Xdiff/(radius) # Calculate acceleration in x-direction
    self.Yacceleration +=  self.totalaccel*Ydiff/(radius) # Calculate acceleration in y-direction
    self.Zacceleration +=  self.totalaccel*Zdiff/(radius) # Calculate acceleration in z-direction

The positions of the objects are determined by numerical integration (marginally better than numerical differentiation):

        self.Xposition = self.Xposition + Xvelo*dtime + (dtime**2)*(Xac)/2 #Xf = Xi + Vt + .5at^2
        self.Yposition = self.Yposition + Yvelo*dtime + (dtime**2)*(Yac)/2
        self.Zposition = self.Zposition + Zvelo*dtime + (dtime**2)*(Zac)/2