Welcome to the RRT_obstacle_avoidance wiki!

This code implements the Rapidly-exploring Random Tree (RRT) algorithm for finding a path for an autonomous underwater robot (UAV). The RRT algorithm is a sampling-based motion planning algorithm that is used to find a path between a starting node and a goal node in a high-dimensional configuration space.

The code first sets up the environment for the UAV by creating several spheres and cylinders to represent obstacles in space. Then it defines the starting and ending nodes for the UAV, as well as some parameters for the RRT algorithm such as the step size and the maximum number of failed attempts.

The main loop of the RRT algorithm begins with the selection of a random configuration (a point in the configuration space) or the goal node. The code then finds the node in the RRT tree that is closest to the chosen configuration and moves a certain distance in the direction of the configuration to create a new point. This new point is then checked to see if it is a valid location for the UAV (i.e., not in collision with any obstacles). If it is a valid location, the new point is added to the RRT tree and connected to the closest node. If it is not a valid location, the loop continues and another random configuration is chosen. The loop ends when the goal is reached, or when the maximum number of failed attempts has been reached.

Once the RRT algorithm has found a path, the code plots the path and displays it on a graph.
