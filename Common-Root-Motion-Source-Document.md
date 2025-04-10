

## Introduction

The Common Root Motion Source Plugin (RMS) is an extension based on the Root Motion Source in UE4's Character Movement Component, designed to simplify the application of root motion in various gameplay scenarios.

> Unlike RootMotionSource Tasks in GAS (Gameplay Ability System), this RMS version has broader application scenarios and richer functionalities.



## Usage Patterns

There are two main usage scenarios:

1. **Direct API calls** without event listeners:

![image-20250409180108663](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250409180108663.png)

*Returns an integer ID representing the RMS instance.*



***

2. **Asynchronous nodes** with completion/failure event listeners: 

![image-20250409180945056](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250409180945056.png)

1. *Usage aligns with UE's standard asynchronous nodes.*

## API Details

### Common Parameters

- **InstanceName**: Unique identifier for RMS operations.
- **ApplyMode**: Behavior when multiple RMS instances coexist (Replace/Override by priority).
- **Priority**: Used with ApplyMode to determine execution order.
- **RotationSetting**: Controls rotation during RMS execution.
- **FinishSetting**: Velocity configuration post-task completion.
- **MovementMode**: Movement state transitions during RMS lifecycle.
- **AccumulateMode**: Choose between Additive (combine effects) or Override (exclusive effect).

### Core Functions

#### ApplyRootMotionSource_MoveToForce

![image-20250410160952613](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410160952613.png)

- Point-to-point movement with `PathOffsetCurve` for world-space trajectory adjustments.



#### ApplyRootMotionSource_DynamicMoveToForce

![image-20250410161246089](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410161246089.png)

- Supports dynamic target updates with obstacle handling.





#### ApplyRootMotionSource_JumpForce

![image-20250410161301438](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410161301438.png)

- Simulates jumps using distance/height parameters.

#### ApplyRootMotionSource_JumpForce_V2

![image-20250410161641583](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410161641583.png)

**V2 version** adds apex control





#### ApplyRootMotionSource_MoveToForce_Parabola

![image-20250410161815877](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410161815877.png)

Uses Z-axis curve to define trajectory shape:

![image-20250410162025404](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162025404.png)

![录制_2022_04_13_20_57_33_118](https://img.supervj.top/img%E5%BD%95%E5%88%B6_2022_04_13_20_57_33_118.gif)







#### ApplyRootMotionSource_PathMoveToForce

![image-20250410162214985](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162214985.png)

**Multi-segment path**



#### ApplyRootMotionSource_PathMoveToForce_V2

![image-20250410162329291](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162329291.png)

**Curved path V2**







#### ApplyRootMotionSource_ConstantForce

![image-20250410162537801](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162537801.png)

The effect is similar to that of AddForce in physics, and can be used in Additive mode, which is suitable for simulating physical effects while playing animations



#### ApplyRootMotionSource_RadialForce

![image-20250410162628925](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162628925.png)



The effect is similar to that of the addialForce in physics, and can be used in Additive mode, which is suitable for simulating physical effects while playing animations





#### ApplyRootMotionSource_LinearConstraint

![image-20250410163448469](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410163448469.png)
Pulled by up to 2 units in front and behind (with elastic effect)
Defined the relationship between distance and tension by configuring the StrengthOverRange curve data

>This RMS is not suitable for network environments



#### ApplyRootMotionSource_SimpleAnimation

![image-20250410163528557](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410163528557.png)



Motion based on RootMotion data from animation

- Animation must have RootMotion data
- It does not play animations, it is recommended to use the Task version with the function of playing Montage



#### ApplyRootMotionSource_AnimationWarping_OneTarget

![image-20250410163720688](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410163720688.png)

Based on the ApplyRootMotionSource_SimpleAnimation extension, it supports the Warping effect by calculating the final target point to reach the Target Location, which is similar to the MotionWarping plugin effect in UE





#### ApplyRootMotionSource_AnimationWarping_MultiTargets

![image-20250410163912220](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410163912220.png)



The multi-target version of ApplyRootMotionSource-AnimationWarping_oneTarget, but the difference is that the Warping window needs to be configured through animation notifications, and the FName variable in Notify needs to correspond to the FName in the function's input parameters

The usage of Notify is very similar to MotionWarping's notification usage



![image-20250410164008172](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164008172.png)







### Tool

#### UpdateDynamicMoveToTarget

Update the target in ApplyRootMotionSourceD_DynamicMoveToForce based on InstanceName

#### UpdateDynamicMoveDuration

Update the duration of ApplyRootMotionSourceD_DynamicMoveToForce based on InstanceName

#### RemoveRootMotionSource

Remove RMS instance based on InstanceName

#### GetCurrentRootMotionSourceTime

Retrieve the current and total time of RMS based on InstanceName

#### IsRootMotionSourceValid

Determine if RMS is valid/exists based on InstanceName







### Task

Requires RMS component attached to Character: 

![image-20250410164719953](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164719953.png)





#### RMSTask_Move To

![image-20250410164744592](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164744592.png)

Task version of ApplyRootMotionSource-MoveToForce

- InReachedDistanceThread: Complete when the distance is less than this

#### RMSTask_MoveToActor

![image-20250410164955992](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164955992.png)

Apply the Task version of RootMotionSource-Dynamic MoveToForce, but the target is the Actor and there is no need to dynamically set the Target Location



#### RMSTask_MoveToParabolaPath

![image-20250410165030987](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410165030987.png)

Task version of ApplyRootMotionSource-MoveToForce_Parabola





#### RMSTask_JumpForce

![image-20250410165148626](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410165148626.png)

Task version of ApplyRootMotionSource_JumpForce



#### RMSTask_JumpForceV2

![image-20250410165156045](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410165156045.png)



Task version of ApplyRootMotionSource_JumpForce V2



#### RmsTask_PathMove

![image-20250410165315898](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410165315898.png)

Task version of ApplyRootMotionSource_CathMoveToForce





#### RmsTask_PathMoveV2

![image-20250410170226621](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410170226621.png)

Apply RootMotionSource_CathMoveToForceV2 Task Version



#### RMSTask_PlayMontage

![image-20250410170238023](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410170238023.png)

The Task version of the animation is quite special because it has the function of playing animations, the same applies below

The animation must be Montage, and the Sequence used by Montage must have RootMotion data

The RMS specific curves included in Montage can be edited using the Bake curve tool, as shown in the following figure

![image-20250410170356260](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410170356260.png)

Under normal circumstances, there should be the following 6 curves

![image-20250410170424481](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410170424481.png)

In addition, by default, if there is no Bake curve, running the game in the editor can automatically Bake the curve onto the Montage asset. The 'bAutoBakeAnimationCurvesInEditor' option in the RMS settings of the project can be used to turn off automatic Bake

>The Bake operation will disable the Enabling RootMotion of the Sequence file that Montage depends on and enable RootLock
>
>If this sequence is used elsewhere, please be aware

RMSTask_LayMontage plays Montage while retaining RootMotion displacement (through RootMotionSource)

Additive mode can be used, which means that the RootMotion animation can be shifted while playing it (traditional PlayMontage cannot)







#### RMSTask_AnimWarping

![image-20250410171703723](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410171703723.png)



The Task version of ApplyRootMotionSource-AnimationWarping_oneTarget will also play Montage

-  InLocalTarget:  Is the target point in the local space
-  InTargetIsFootLocation:  Whether the target point is the position of the sole of the foot, because generally querying the target point may be the position of the sole of the foot, so it is necessary to distinguish between the sole position and ActorLocation

#### RMSTask_AnimWarpingAdvanced

![image-20250410171851280](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410171851280.png)



Task version of ApplyRootMotionSource-AnimationWarping_SultiTargets

demonstrate



![image-20250410172230474](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410172230474.png)



![录制_2025_04_10_17_22_57_498](https://raw.githubusercontent.com/VJien/img/master/img%E5%BD%95%E5%88%B6_2025_04_10_17_22_57_498.gif)