We have two vectors:
- `u_gtg` is a vector pointing to the goal from the robot, 
- and `u_ao` is a vector pointing from the robot to a point in space away from obstacles.
These two vectors need to be combined (blended) in some way into the vector _u_, which should be a vector that points the robot both away from obstacles and towards the goal. 

The combination of the two vectors into _u_ should result in the robot driving to a goal without colliding with any obstacles in the way. Each vector should be weighted according to their importance, and then we linearly combine the two vectors into a single vector, `u_ao_gtg`. For example,

_α=0.75_

_u=α*u_gtg+(1−α)*u_ao_

In this example, the go-to-goal behavior is stronger than the avoid-obstacle behavior, but that may not be the best strategy. α needs to be carefully tuned (or a different weighted linear combination needs to be designed) to get the best balance between go-to-goal and avoid-obstacles.