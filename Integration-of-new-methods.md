## General guidelines 
Any new method that is going to be integrated into the dreambed needs to comply with the general guidelines defined in the file ```src/manipulation_dreambed/MethodTypes.py``` for [General portfolio methods](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L10).

Also, every method will need to satisfy one or more of the following abstract class definitions, depending on its purpose:

* [Arm planners](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L125)
* [Arm controllers](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L146)
* [Grasp planners](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L170)
* [Grasp controllers](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L188)

## Examples

The [kmr_dream_portfolio] ROS package is representative of the guidelines discussed above. In the file ```src/kmr_dream_portfolio/kth/hfts_grasping.py```, we can find implementations of:

* An ArmPlanner, called [BiRRTMotionPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L86)
* A GrasPlanner, called [HFTSGraspPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L164)
* A combination of GraspPlanner, GraspController, ArmPlanner, and ArmController, called [IntegratedHFTSPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L235)