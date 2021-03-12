

Sometimes built in tools are not enough to simulate motion, for example to simulate harmonic oscillator with damping or to simulate forces oscillation, where we need external sinusoidal variable force. This can be achieved by applying a variable force on the body.


* If you want to apply **constant force** on a body click on the Force vector icon in the visualization toolbar. Then you can apply any Force vector on the body by dragging the mouse from the point of application on the body (tail of F) to the head of F where the mouse ends it. See the gif to get it right.

![constant force](https://user-images.githubusercontent.com/80441425/110942427-cf6b9c80-835f-11eb-8899-5f06ace63117.gif)

* If you need to apply **variable force** then it can be done by right clicking on body node in simulation tree panel, or on body itself to show pop up menu, then select apply force at a point in menu

![variable force](https://user-images.githubusercontent.com/80441425/110942475-dbeff500-835f-11eb-9460-a26ffd1c664b.png)

![variable force](https://user-images.githubusercontent.com/80441425/110942504-e6aa8a00-835f-11eb-90aa-930711ae1370.png)
       

It will open the force editor/controller where we can set the force as a function of x, y, t, Vx, Vy etc.

![input function](https://user-images.githubusercontent.com/80441425/110942554-f2964c00-835f-11eb-91f2-80fb7fe32cf6.png)


Set the value of force (it can be a number or expression) and point it at the body in local coordinates (where (0,0) corresponds to Center of mass) and then click apply to add force to the simulation.
 
