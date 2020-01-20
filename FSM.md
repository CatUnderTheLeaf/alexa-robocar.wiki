The supervisor `supervisors/supervisor.py` has a built-in state machine to support switching between different controllers (or states, where a state simply corresponds to one of the controllers being executed). In order to switch between different controllers (or states), the supervisor has to define the switching conditions. These conditions are checked to see if they are true or false. The idea is to start of in some state (which runs a certain controller), check if a particular condition is fulfilled, and if so, switch to a new controller.

The controllers and the switching conditions are initialized in the `__init__` method of the supervisor.
```
self.add_controller(self.hold)
self.add_controller(self.gtg, \
                   (self.at_goal, self.hold), \
                   (self.at_obstacle, self.blending))
self.add_controller(self.blending, \
                   (self.at_goal, self.hold), \
                   (self.obstacle_cleared, self.gtg), \
                   (self.unsafe, self.avoidobstacles))
self.add_controller(self.avoidobstacles, \
                   (self.at_goal, self.hold), \
                   (self.safe, self.blending))
```
![FSM states and transitions](https://github.com/CatUnderTheLeaf/alexa-robocar/blob/master/pics/FSM_blending_states.png)
Controllers:
* **Hold** - just makes the robot stop (it returns _(0,0)_ as linear and angular velocities)
* **GoToGoal**
* **AvoidObstacles**
* **Blending**

Switching conditions:
* `at_obstacle` checks to see if any of front sensors (all but the three IR sensors in the back of the robot) detect an obstacle at a distance less than a certain limiting distance. Return `true `if this is the case, `false `otherwise.
* `at_goal` checks to see if the robot is within some small distance of the goal location (e.g. `self.robot.wheels.base_length/2`).
* `obstacle_cleared` checks to see if all of the front sensors report distances greater than some fixed distance. Remember, that this distance has to be larger than the distance used by `at_obstacle`, to avoid Zeno behavior.
* `unsafe`, that checks to see if any of the front sensors detect an obstacle closer than a critical distance (this distance should be smaller than `at_obstacle` critical distance).
* `safe`, that checks if the the minimal distance is larger than the critical distance.
