The direction to the goal is calculated in the `get_heading` function, that returns a vector pointing at the goal in the robot’s reference frame. This function is called in the `execute` function to steer the robot. The `execute` function is called every time the supervisor uses the go-to-goal behavior.
```
    def get_heading_angle(self, state):
        """Get the direction from the robot to the goal as an angle."""
        
        # The goal:
        x_g, y_g = state.goal.x, state.goal.y
        
        # The robot:
        x_r, y_r, theta = state.pose

        # Where is the goal in the robot's frame of reference?
        return (math.atan2(y_g - y_r, x_g - x_r) - theta + math.pi)%(2*math.pi) - math.pi

    def get_heading(self,state):
        """ 
        Get the direction in which the controller wants to move the robot
        as a vector in the robot's frame of reference.
         """
        goal_angle = self.get_heading_angle(state)
        return numpy.array([math.cos(goal_angle),math.sin(goal_angle),1])

```