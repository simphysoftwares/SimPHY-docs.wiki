To create joints open the joint toolbar and then select any joint you want to attach with body. We have Rope, Pulley, Spring, Hinge, Weld, Distance Joint.

![Creating Joints](https://github.com/simphysoftwares/SimPHY-docs/blob/main/Getting%20started/creating%20joints%20demo.gif)

1. To create constraint motion of any body i.e. to allow limited degree of freedom, Simphy uses many kinds of Joints like Distance joint, thread joint, pulley joint, hinge etc. which can be accessed in the Joint toolbar. 
2. Anchor points can be between two bodies or between background wall and any one body. If one end of the joint does not lie on the body then it gets clamped or hooked at the background wall. 
3. You can edit properties of Joints like size, color, opacity, damping in the property tab of any Joint as shown below. Real situations can be created by including damping.

![joints and properties](https://github.com/simphysoftwares/SimPHY-docs/blob/main/Joints/5-%20Joints%20n%20property.png)

**Rope Joint:** It is an inextensible and unbreakable joint between any two bodies. Just select the icon in the Joint toolbar and click and drag the mouse to create a rope joint. Rope Joint gets slacked when its compression.


**Distance Joint:** Just like Rope Joint except it keeps distance constant whether compressed or elongated, i.e. this joint doesn't slack.

**Spring Joint:** The spring acts like a piece of elastic that tries to pull the two anchor points together to the exact same position.
 See the below gif to understand end points of Joints and difference between Rope and Distance Joint.   

![joints demo](https://github.com/simphysoftwares/SimPHY-docs/blob/main/Joints/6-%20Distance%20joint%20rope%20spring%20.gif)