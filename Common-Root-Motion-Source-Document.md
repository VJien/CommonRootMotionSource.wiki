

## 前言

Common Root Motion Source Plugin(RMS) 是基于Character Movement Component中Root Motion Source的扩展插件，目的是方便在各种游戏业务逻辑中使用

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

目标点是可以更改的，最终一定会移动到目标点，被阻挡会有挤压现象

无法选择Additive模式



#### ApplyRootMotionSource_JumpForce

通过配置Distance和Height做模拟跳跃，可选择Additive或者Override模式



#### ApplyRootMotionSource_JumpForce_V2

确定了目标点和最高点的跳跃版本

无法选择Additive模式

















### Task



