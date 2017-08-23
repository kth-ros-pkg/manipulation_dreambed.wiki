## General guidelines
Any new method that is going to be integrated into the dreambed needs to inherit from one or more of the following abstract class definitions:

* [ArmPlanner](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L125)
* [ArmController](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L146)
* [GraspPlanner](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L170)
* [GraspController](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L188)



All the abstract classes presented above follow a general set of guidelines for portfolio methods, by inheriting from the class [PortfolioMethod](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L10), that contains the following abstract methods:

```python
getName(self)
getParameters(self, role, paramPrefix)
getConditionals(self, role, paramPrefix)
getForbiddenConfigurations(self, role, paramPrefix)
initialize(self)
allocateResources(self, roles=None)
releaseResources(self, roles=None)
destroy(self)
getRoles(self)
hasResourceConflict(self, activeRoles)
supportsBatchProcessing(self, roleSequence)
executeBatch(self, context, batchInput, parameters, getWorldStateFn)
```


## Examples

The [kmr_dream_portfolio] ROS package can serve as a good example on how to integrate new methods into the dreambed. In the file ```src/kmr_dream_portfolio/kth/hfts_grasping.py```, we can find implementations of:

* An ArmPlanner, called [BiRRTMotionPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L86)
* A GrasPlanner, called [HFTSGraspPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L164)
* A combination of GraspPlanner, GraspController, ArmPlanner, and ArmController, called [IntegratedHFTSPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L235)