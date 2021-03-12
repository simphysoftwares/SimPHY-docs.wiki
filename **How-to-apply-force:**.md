

Sometimes built in tools are not enough to simulate motion, for example to simulate harmonic oscillator with damping or to simulate forces oscillation, where we need external sinusoidal variable force. This can be achieved by applying a variable force on the body.


* If you want to apply **constant force** on a body click on the Force vector icon in the visualization toolbar. Then you can apply any Force vector on the body by dragging the mouse from the point of application on the body (tail of F) to the head of F where the mouse ends it. See the gif to get it right.

![constant force](https://user-images.githubusercontent.com/80441425/110942427-cf6b9c80-835f-11eb-8899-5f06ace63117.gif)

* If you need to apply **variable force** then it can be done by right clicking on body node in simulation tree panel, or on body itself to show pop up menu, then select apply force at a point in menu

![variable force](https://user-images.githubusercontent.com/80441425/110942475-dbeff500-835f-11eb-9460-a26ffd1c664b.png)

![variable force](https://user-images.githubusercontent.com/80441425/110942504-e6aa8a00-835f-11eb-90aa-930711ae1370.png)
       

It will open the force editor/controller where we can set the force as a function of x, y, t, Vx, Vy etc.

![input function](https://user-images.githubusercontent.com/80441425/110942554-f2964c00-835f-11eb-91f2-80fb7fe32cf6.png)


Set the value of force (it can be a number or expression) and point it at the body in local coordinates (where (0,0) corresponds to Center of mass) and then click apply to add force to the simulation.
 
2.   Point of application of force

               It can be set with respect to Centre of mass of the body. Origin is assumed at the CoM and XY axis along the original inclination of the body. Then we write the X and Y components i.e. position vector wrt CoM in force editor to apply force at that position from CoM.

We can apply three types of forces on the body. They are
Fixed local point and direction: The direction and point of application of force on the body remains fixed irrespective of motion at any instant.
Rotates with body at fixed point: Point of application of force is fixed on the body but the direction of force varies as per the rotation i.e velocity of point of application at any instant.
Wrapped as thread on body: To provide tangential force in which point of application rotates with body in circular kind of trajectory.
See the below Gif to see how these three kinds of forces actually work.


3.    How to apply torque on body 
Just like force torque can be applied on body by right clicking on body node in simulation tree panel, or on body itself to show pop up menu, then select apply torque. Torque can be given a variable function just as force.

4.   Expression Syntax for force/torque:


Each component of force can be set as a valid mathematical expression with following allowed operators and variables,
Operators: plus minus(+ -), product (*), division(/), power (^)
Variables: e, pi, instantaneous time (t), speed(v), velocity components (v_x, v_y), coordinates (x, y) of the body on which force is applied.
Functions: All trigonometric and inverse functions like sin, cos etc and algebraic functions such as sqrt, exp etc 
Variables are automatically updated to their instantaneous values before applying force in every step.
Example:
Force given to block is sin(x)i+ej. The corresponding motion can be analyzed or predicted as below. Look at the variation of force with x.

Similarly, in order to simulate harmonic oscillation along the x axis with force constant k and damping coefficient b on the body, set force's x component as k*x-b*v_x and forces's y component as 0. F= (k*x-b*v_x)i (also make sure either gravity is zero or object is placed on smooth platform)
5.     Remove Force/Torque
To remove force/torque right click on force node in simulation panel and click remove to remove force from simulation. 
Note that you can remove all forces and torques on the body by clicking Reset>>Reset forces/torque  in the body context menu opened by right clicking on the body.     


6.     Field Forces
Once the World is created there are a number of things you may want to configure.  The most common configurable item is gravity.  The default gravity is 9.8 m/s2 pointing in the negative y direction. 
To change gravity right click simulation node in simulation tree view to open popup menu shown, or you can click Edit World in Windows tab       
      
Edit/Add new Field and click apply for changes to take effect. 
SimPhy supports setting up of various fields other than gravity. To set up fields, edit world settings. The fields and their effect are as follows


Gravity: The default gravity is 9.8 m/s2 pointing in the negative y direction. You can set the Gravity Scale  or Gravity factor (with default value 1) of individual objects to experience different gravity and behave differently in the Property Panel. 
The gravitational force on an object is calculated as Force = mass x gravity x Gravity Scale
Electrostatic field: Electrostatic field (in N/C) added to the world, applies force on an object if and only if it has non zero charge and it is inside the bounds of the field. 
The electrostatic force on an object is calculated as Force = charge x electrostatic field
Magnetic field: Magnetic field (in Wb/m2 perpendicular to the plane) added to the world, apply force on an object if and only if it has non zero charge and it is moving. 
The magnetic lorentz force on an object is calculated as Force = charge x speed x magnetic field  
and is perpendicular to the velocity
Buoyancy and drag: Buoyancy can be added to a region representing hypothetical liquid in that region. The density and viscosity of liquid can be changed while adding/editing field. 
The buoyancy force on an object is calculated as 
Force = [area submerged] X [density of liquid] X [gravity] -[viscosity]*[speed]
Additional correction for lift is also taken into account based on the geometry of the object.
Air Drag: Air drag can be simulated using Buoyancy field with small values of density (e.g. 0.001) and small value of viscosity (e.g 0.001).           
Note:
Electric and magnetic forces will be experienced by bodies having non zero charge. For how to add change to body, have a look at property panel
Fields like buoyancy have some default hard coded settings for drag coefficient etc.
All Fields are measured in the SI System of units.       
        

