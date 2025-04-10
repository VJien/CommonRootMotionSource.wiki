


## 前言

Common Root Motion Source Plugin(RMS) 是基于Character Movement Component中Root Motion Source的扩展插件，目的是方便在各种游戏业务逻辑中使用

> 不同于GAS中的RootMotionSource Task， RMS版本的应用范围更广，同时功能更多

<!-- more -->



## 使用方式

使用场景大致分为2种，一种是直接执行事件同时不需要监听返回事件的，即直接调用API即可，如下图

![image-20250409180108663](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250409180108663.png)

返回的int变量是该次RMS运行的ID

***

另外一种方式是通过异步节点监听了完成或者失败事件的，如下

![image-20250409180945056](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250409180945056.png)

用法等同于UE其他异步节点



以下介绍所有API的使用方式

## 详细API



### 通用参数说明

- InstanceName：每一个RMS都有一个InstanceName，可以作为参数进行查询/删除等操作
- ApplyMode ：同一时间有多个RMS应用以后的规则，有替换/根据优先级等规则

- Priorty：优先级，结合ApplyMode使用
- RotationSetting：绝大多数节点都有的旋转设置，控制RMS运行过程中的旋转，GAS中的RMS没有控制旋转
- FinishSetting：Task完成以后的速度设置
- MovementMode：Task开始/结束后的MovementMode设置
- AccumulateMode：可选择Additive或者Override模式，不能选择的均为Override模式即不可能跟其他RMS叠加作用，一般情况下有此RMS的时候，使用Additive模式的RMS效果会比较不可控



### Function

#### ApplyRootMotionSource_MoveToForce

![image-20250410160952613](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410160952613.png)

点到点的移动

StartLocation与TargetLocation需要保证高度统一性，即如果都是按照Actor中心位置计算就统一按照此位置传参

- PathOffsetCurve ： 世界空间的偏移



#### ApplyRootMotionSource_DynamicMoveToForce

![image-20250410161246089](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410161246089.png)

目标点是可以更改的，最终一定会移动到目标点，被阻挡会有挤压现象





#### ApplyRootMotionSource_JumpForce

![image-20250410161301438](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410161301438.png)

通过配置Distance和Height做模拟跳跃，可选择Additive或者Override模式

不同于

#### ApplyRootMotionSource_JumpForce_V2

![image-20250410161641583](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410161641583.png)

确定了目标点和最高点的跳跃版本





#### ApplyRootMotionSource_MoveToForce_Parabola

![image-20250410161815877](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410161815877.png)

效果有点类似MoveToForce，但是多一个定义Z方向运动曲线形态的Curve数据，参考下图

![image-20250410162025404](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162025404.png)

![录制_2022_04_13_20_57_33_118](https://img.supervj.top/img%E5%BD%95%E5%88%B6_2022_04_13_20_57_33_118.gif)







#### ApplyRootMotionSource_PathMoveToForce

![image-20250410162214985](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162214985.png)

多段式的移动，近似于多个MoveToForce合并

运动路径是多段折线



#### ApplyRootMotionSource_PathMoveToForce_V2

![image-20250410162329291](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162329291.png)

只传入位置的版本， 运动路劲是曲线，可通过TangentMode和InterpMode调整曲线模式







#### ApplyRootMotionSource_ConstantForce

![image-20250410162537801](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162537801.png)

效果类似物理中的 AddForce的效果， 可以使用Additive模式，适合用来做播放动画的同时模拟物理的效果



#### ApplyRootMotionSource_RadialForce

![image-20250410162628925](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410162628925.png)



效果类似物理中的 AddRadialForce的效果， 可以使用Additive模式，适合用来做播放动画的同时模拟物理的效果





#### ApplyRootMotionSource_LinearConstraint

![image-20250410163448469](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410163448469.png)

被最多前后2个单位牵拉（具有弹性效果)

通过配置StrengthOverRange曲线数据，定义了距离与拉力的关系

> 该RMS不适合网络环境





#### ApplyRootMotionSource_SimpleAnimation

![image-20250410163528557](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410163528557.png)

根据动画的RootMotion数据进行运动

- 动画必须带有RootMotion数据
- 并不会播放动画，建议使用Task版本具有播放Montage的功能







#### ApplyRootMotionSource_AnimationWarping_OneTarget

![image-20250410163720688](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410163720688.png)

基于ApplyRootMotionSource_SimpleAnimation扩展，支持了通过计算满足最终目标点到达TargetLocation的Warping效果，效果类似UE中的MotionWarping插件效果





#### ApplyRootMotionSource_AnimationWarping_MultiTargets

![image-20250410163912220](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410163912220.png)



多目标点版本的ApplyRootMotionSource_AnimationWarping_OneTarget，但是区别是需要通过动画通知配置Warping窗口，Notify中的FName变量需要与函数传入参数中的FName对应

Notify的用法非常类似 MotionWarping 的通知使用



![image-20250410164008172](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164008172.png)







### Tool

#### UpdateDynamicMoveToTarget

根据InstanceName更新ApplyRootMotionSource_DynamicMoveToForce中的目标

#### UpdateDynamicMoveDuration

根据InstanceName更新ApplyRootMotionSource_DynamicMoveToForce的持续时间

#### RemoveRootMotionSource

根据InstanceName移除RMS实例

#### GetCurrentRootMotionSourceTime

根据InstanceName获取RMS的当前时间和总共时间

#### IsRootMotionSourceValid

根据InstanceName判断RMS是否有效/存在







### Task

要使用Task，必须在使用的Character对象上挂在RMS组件

![image-20250410164719953](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164719953.png)

Task版本比Function版本一般会多参数 MovementMode，如下

![image-20250410164706093](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164706093.png)





#### RMSTask_Move To

![image-20250410164744592](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164744592.png)

ApplyRootMotionSource_MoveToForce的Task版本

- InReachedDistanceThread：小于此距离即完成



#### RMSTask_MoveToActor

![image-20250410164955992](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410164955992.png)

ApplyRootMotionSource_DynamicMoveToForce的Task版本，但是目标是Actor，无需动态的设置TargetLocation



#### RMSTask_MoveToParabolaPath

![image-20250410165030987](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410165030987.png)

ApplyRootMotionSource_MoveToForce_Parabola的Task版本





#### RMSTask_JumpForce

![image-20250410165148626](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410165148626.png)

ApplyRootMotionSource_JumpForce的Task版本



#### RMSTask_JumpForceV2

![image-20250410165156045](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410165156045.png)



ApplyRootMotionSource_JumpForceV2的Task版本



#### RmsTask_PathMove

![image-20250410165315898](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410165315898.png)

ApplyRootMotionSource_PathMoveToForce的Task版本





#### RmsTask_PathMoveV2

![image-20250410170226621](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410170226621.png)

ApplyRootMotionSource_PathMoveToForceV2的Task版本



#### RMSTask_PlayMontage

![image-20250410170238023](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410170238023.png)

Task版本的动画比较特殊，因为带有播放动画功能，下同

动画必须是Montage，Montage使用的Sequence必须拥有RootMotion数据

Montage包含的RMS特定的曲线，可以通过编辑器工具Bake曲线，如下图

![image-20250410170356260](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410170356260.png)

正常情况下应该有如下6条曲线

![image-20250410170424481](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410170424481.png)

另外，默认情况下，如果没有Bake曲线，在编辑器运行游戏也能自动Bake曲线到Montage资产上，通过项目设置中的RMS设置中的`bAutoBakeAnimationCurvesInEditor`可以关闭自动Bake

> Bake操作会将Montage依赖的Sequence文件的EnableRootMotion关闭，并开启RootLock
>
> 如果该Sequence有被其他地方使用请注意





RMSTask_PlayMontage 播放Montage的同时保留了RootMotion位移（通过RootMotionSource的方式)

可使用Additive模式，意味着在播放RootMotion动画的同时可以对其进行位移操作（传统PlayMontage并不可以)







#### RMSTask_AnimWarping

![image-20250410171703723](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410171703723.png)

ApplyRootMotionSource_AnimationWarping_OneTarget的Task版本，同样的会播放Montage

-  InLocalTarget: 目标点是否是本地空间的
- InTargetIsFootLocation: 目标点是否是脚底的位置，因为一般查询目标点可能会是脚底的位置，所以需要区分是脚底位置还是ActorLocation



#### RMSTask_AnimWarpingAdvanced

![image-20250410171851280](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410171851280.png)



ApplyRootMotionSource_AnimationWarping_MultiTargets的Task版本

演示



![image-20250410172230474](https://raw.githubusercontent.com/VJien/img/master/imgimage-20250410172230474.png)



![录制_2025_04_10_17_22_57_498](https://raw.githubusercontent.com/VJien/img/master/img%E5%BD%95%E5%88%B6_2025_04_10_17_22_57_498.gif)