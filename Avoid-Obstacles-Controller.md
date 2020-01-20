The IR sensors allow us to measure the distance to obstacles in the environment, but we need to compute the points in the world to which these distances correspond.
The strategy for obstacle avoidance that we will use is as follows:
1. Transform the IR distances to points in the world using transformation matrix.
2. Compute a vector to each point from the robot, _u0,u1,…,u4_.
3. Weigh each vector according to their importance, _α0u0,α1u1,…,α4u4_. 
4. Sum the weighted vectors to form a single vector, _u=α0u0+…+α4u4_.
5. Use this vector to compute a heading and steer the robot to this angle.
This strategy will steer the robot in a direction with the most free space (i.e., it is a direction away from obstacles).

![avoid obstacles](https://github.com/CatUnderTheLeaf/alexa-robocar/blob/master/pics/avoid_obstacles.png)
