# 23331｜白灰四旋翼无人机

使用 Blender 5.0.0 打开 **无人机.blend**。在大纲视图选择 **Drone_Root**，进入「物体属性 → 自定义属性」。逐项修改参数后恢复默认，再试下一项。控制器直接驱动原生部件，无需安装插件。

## 文件清单

| 文件 | 用途 |
|---|---|
| 无人机.blend | 原生工程；单独下载的 fixed.blend 为同版文件 |
| README.md | 工程、参数和对象索引 |
| RIGHTS.md | 作品来源与授权范围 |
| verifier-task.md | 可独立执行的编辑任务与判定标准 |
| check_gt.py | Blender 后台验证脚本 |
| screenshots/01-main.png | 整机全景 |
| screenshots/02-detail.png | 关键结构近景 |
| screenshots/03-top.png | 顶视布局与桨轴分布 |
| screenshots/04-side.png | 侧向装配关系 |
| screenshots/05-edit.png | explode=1 的分解形态，与第一张装配态对照 |

单独下载的截图省略序号前缀。设定日期：2026-12-23 CST（中国标准时间）。模型、参数及程序材质为本单制作；取值按产品相对比例设定。五个视角对应同一工程。对象和约束统计以 Blender Python 对当前场景的回读为准。

## 原生结构与操作

前置双目、俯仰云台、铰接机臂、前臂落地脚、后机身固定脚、双叶桨与可分离电机座。白灰外壳，深色防滑脚垫，灰色摄影棚。

- arm_length 0.8–1.3（默认 1）：四个 GF_FoldPivot 到对应电机轴心的 XY 距离倍率，形态键随伸缩改变，前脚与电机座同动，后脚固定在机身。
- fold_preview 0–1：局部铰接演示，前臂各向后偏转最多 0.42 rad，后臂各沿斜置铰轴向下转最多 0.32 rad。使用时其余参数保持默认，静止桨。并非完整运输收纳状态。
- gimbal_pitch −1.2–0.6 rad、prop_angle −3.14–3.14 rad、explode 0–1，均默认 0。
- CamMain 全景、CamTop 俯视、CamDetail 双目与云台、CamSide 侧面、CamExplode 爆炸布局（设 explode=1）。

主体、按键与接口分区：BodyShell；电源键 GF_PowerButton、灯环 GF_PowerRing、电池按键 Iter_BatteryButton；充电口 ChargePort、数据口 Iter_UsbPort。分件可独立选中。静物工程，时间线无动画动作，无骨骼、仿真或 Geometry Nodes。保留物体层级、修改器、驱动器和旋转限制约束。金属和塑料使用 Principled BSDF 节点材质，无需另行下载贴图。材质节点组 **Status | LED response** 将 led_power 乘以 0.36，输出至状态灯的自发光强度。led_power 调节 GF_PowerRing；取 0、1、2 时，状态灯组的输出分别为 0、0.36、0.72。

场景预设 CYCLES，768 × 432，100%，48 采样。切换至分解机位时请手动设置 explode=1。恢复 explode=0 并切回 CamMain 即可复原，地面随状态自动切换。分解态仅用于结构展示。

## 根对象参数

| 属性 | 默认值 | 范围 | 单位 |
|---|---:|---|---|
| explode | 0 | 0 至 1 | 进度（无量纲） |
| arm_length | 1 | 0.8 至 1.3 | 倍率（无量纲） |
| prop_angle | 0 | -3.14 至 3.14 | 弧度 |
| gimbal_pitch | 0 | -1.2 至 0.6 | 弧度 |
| fold_preview | 0 | 0 至 1 | 进度（无量纲） |
| led_power | 1 | 0 至 2 | 倍率（无量纲） |

## 验证

在文件所在目录运行：

    blender -b 无人机.blend --python check_gt.py

若使用单独下载的工程，将命令中的文件名替换为 fixed.blend。成功时应看到 PASS objects、PASS parameters、PASS packed-resources，进程退出码 0。脚本检查关键对象、限转约束、脚底与地面、臂长变化和复位、桨轴对应、灯光材质输入及未打包外链，运行后不保存。任一 FAIL、缺资源、发现穿模或意外悬空均须复核。自动检查只覆盖指定样点，其余参数请按 verifier-task.md 和上表逐项操作并检查。

## 对象清单

场景共 269 个对象、176 个物体修改器、4 条物体约束。约束对象：GF_FoldPivot0（LIMIT_ROTATION）、GF_FoldPivot1（LIMIT_ROTATION）、GF_FoldPivot2（LIMIT_ROTATION）、GF_FoldPivot3（LIMIT_ROTATION）。下表含默认不参与渲染的辅助件与可编辑备件。末列记录对象自身在默认态的渲染隐藏开关。

| 对象名 | 类型 | 父对象 | 活动材质 | 隐藏 |
|---|---|---|---|---|
| Arm0 | MESH | GF_FoldPivot0 | Arm | 否 |
| Arm1 | MESH | GF_FoldPivot1 | Arm | 否 |
| Arm2 | MESH | GF_FoldPivot2 | Arm | 否 |
| Arm3 | MESH | GF_FoldPivot3 | Arm | 否 |
| Backdrop | MESH | — | R2Plain23331Backdrop | 是 |
| BatteryDoor | MESH | Drone_Root | Arm | 否 |
| Blade carrier Prop0 | MESH | Prop0 | Dark | 否 |
| Blade carrier Prop1 | MESH | Prop1 | Dark | 否 |
| Blade carrier Prop2 | MESH | Prop2 | Dark | 否 |
| Blade carrier Prop3 | MESH | Prop3 | Dark | 否 |
| BodyShell | MESH | Drone_Root | Body | 否 |
| CamDetail | CAMERA | — | — | 否 |
| CamExplode | CAMERA | — | — | 否 |
| CamHousing | MESH | Drone_Root | Dark | 是 |
| CamMain | CAMERA | — | — | 否 |
| CamRear | CAMERA | — | — | 否 |
| CamSide | CAMERA | — | — | 否 |
| CamTop | CAMERA | — | — | 否 |
| ChargePort | MESH | Drone_Root | Dark | 否 |
| Drone_Root | EMPTY | — | — | 否 |
| Fill | LIGHT | — | — | 否 |
| Foot-1 | MESH | Drone_Root | Arm | 是 |
| Foot1 | MESH | Drone_Root | Arm | 是 |
| GF_ChinFin-1_0 | MESH | Drone_Root | Dark | 否 |
| GF_ChinFin-1_1 | MESH | Drone_Root | Dark | 否 |
| GF_ChinFin-1_2 | MESH | Drone_Root | Dark | 否 |
| GF_ChinFin-1_3 | MESH | Drone_Root | Dark | 否 |
| GF_ChinFin1_0 | MESH | Drone_Root | Dark | 否 |
| GF_ChinFin1_1 | MESH | Drone_Root | Dark | 否 |
| GF_ChinFin1_2 | MESH | Drone_Root | Dark | 否 |
| GF_ChinFin1_3 | MESH | Drone_Root | Dark | 否 |
| GF_ChinGrillePanel-1 | MESH | Drone_Root | GPT_VentDark | 否 |
| GF_ChinGrillePanel1 | MESH | Drone_Root | GPT_VentDark | 否 |
| GF_FoldPivot0 | EMPTY | Drone_Root | — | 否 |
| GF_FoldPivot1 | EMPTY | Drone_Root | — | 否 |
| GF_FoldPivot2 | EMPTY | Drone_Root | — | 否 |
| GF_FoldPivot3 | EMPTY | Drone_Root | — | 否 |
| GF_FoldStop0 | MESH | Drone_Root | Arm | 否 |
| GF_FoldStop1 | MESH | Drone_Root | Arm | 否 |
| GF_FoldStop2 | MESH | Drone_Root | Arm | 否 |
| GF_FoldStop3 | MESH | Drone_Root | Arm | 否 |
| GF_FootF-1 | MESH | Rotor carriage 1 | GPT_Rubber | 否 |
| GF_FootF1 | MESH | Rotor carriage 0 | GPT_Rubber | 否 |
| GF_FootR-1 | MESH | Drone_Root | GPT_Rubber | 否 |
| GF_FootR1 | MESH | Drone_Root | GPT_Rubber | 否 |
| GF_GimbalCavity | MESH | Drone_Root | Iter_GimbalGrey | 否 |
| GF_GimbalFork-1 | MESH | Drone_Root | Iter_GimbalGrey | 否 |
| GF_GimbalFork1 | MESH | Drone_Root | Iter_GimbalGrey | 否 |
| GF_GimbalYaw | MESH | Drone_Root | Iter_GimbalGrey | 否 |
| GF_HingeKnuckleB0 | MESH | Drone_Root | Arm | 否 |
| GF_HingeKnuckleB1 | MESH | Drone_Root | Arm | 否 |
| GF_HingeKnuckleB2 | MESH | Drone_Root | Arm | 否 |
| GF_HingeKnuckleB3 | MESH | Drone_Root | Arm | 否 |
| GF_HingeKnuckleT0 | MESH | Drone_Root | Arm | 否 |
| GF_HingeKnuckleT1 | MESH | Drone_Root | Arm | 否 |
| GF_HingeKnuckleT2 | MESH | Drone_Root | Arm | 否 |
| GF_HingeKnuckleT3 | MESH | Drone_Root | Arm | 否 |
| GF_HingeLug0 | MESH | Drone_Root | Arm | 否 |
| GF_HingeLug1 | MESH | Drone_Root | Arm | 否 |
| GF_HingeLug2 | MESH | Drone_Root | Arm | 否 |
| GF_HingeLug3 | MESH | Drone_Root | Arm | 否 |
| GF_HingePin0 | MESH | Drone_Root | R2Silver | 否 |
| GF_HingePin1 | MESH | Drone_Root | R2Silver | 否 |
| GF_HingePin2 | MESH | Drone_Root | R2Silver | 否 |
| GF_HingePin3 | MESH | Drone_Root | R2Silver | 否 |
| GF_HingePinCapB0 | MESH | Drone_Root | Arm | 否 |
| GF_HingePinCapB1 | MESH | Drone_Root | Arm | 否 |
| GF_HingePinCapB2 | MESH | Drone_Root | Arm | 否 |
| GF_HingePinCapB3 | MESH | Drone_Root | Arm | 否 |
| GF_HingePinCapT0 | MESH | Drone_Root | Arm | 否 |
| GF_HingePinCapT1 | MESH | Drone_Root | Arm | 否 |
| GF_HingePinCapT2 | MESH | Drone_Root | Arm | 否 |
| GF_HingePinCapT3 | MESH | Drone_Root | Arm | 否 |
| GF_LegF-1 | MESH | Rotor carriage 1 | GF_LegGrey | 否 |
| GF_LegF1 | MESH | Rotor carriage 0 | GF_LegGrey | 否 |
| GF_LegR-1 | MESH | Drone_Root | GF_LegGrey | 否 |
| GF_LegR1 | MESH | Drone_Root | GF_LegGrey | 否 |
| GF_LensGlass | MESH | GimbalBall | Lens | 否 |
| GF_LensPupil | MESH | GimbalBall | Dark | 否 |
| GF_MotorBase0 | MESH | Rotor carriage 0 | Arm | 否 |
| GF_MotorBase1 | MESH | Rotor carriage 1 | Arm | 否 |
| GF_MotorBase2 | MESH | Rotor carriage 2 | Arm | 否 |
| GF_MotorBase3 | MESH | Rotor carriage 3 | Arm | 否 |
| GF_MotorGroove0 | MESH | Rotor carriage 0 | Dark | 否 |
| GF_MotorGroove1 | MESH | Rotor carriage 1 | Dark | 否 |
| GF_MotorGroove2 | MESH | Rotor carriage 2 | Dark | 否 |
| GF_MotorGroove3 | MESH | Rotor carriage 3 | Dark | 否 |
| GF_PowerButton | MESH | Drone_Root | Iter_Seam | 否 |
| GF_PowerRing | MESH | Drone_Root | Status &#124; Power | 否 |
| GF_PropClamp0 | MESH | Prop0 | Iter_GimbalGrey | 否 |
| GF_PropClamp1 | MESH | Prop1 | Iter_GimbalGrey | 否 |
| GF_PropClamp2 | MESH | Prop2 | Iter_GimbalGrey | 否 |
| GF_PropClamp3 | MESH | Prop3 | Iter_GimbalGrey | 否 |
| GF_PropScrew0_0 | MESH | Prop0 | R2Silver | 否 |
| GF_PropScrew0_1 | MESH | Prop0 | R2Silver | 否 |
| GF_PropScrew1_0 | MESH | Prop1 | R2Silver | 否 |
| GF_PropScrew1_1 | MESH | Prop1 | R2Silver | 否 |
| GF_PropScrew2_0 | MESH | Prop2 | R2Silver | 否 |
| GF_PropScrew2_1 | MESH | Prop2 | R2Silver | 否 |
| GF_PropScrew3_0 | MESH | Prop3 | R2Silver | 否 |
| GF_PropScrew3_1 | MESH | Prop3 | R2Silver | 否 |
| GF_SensorBezel-1 | MESH | Drone_Root | Iter_Seam | 否 |
| GF_SensorBezel1 | MESH | Drone_Root | Iter_Seam | 否 |
| GF_SensorCutter-1 | MESH | Drone_Root | Dark | 是 |
| GF_SensorCutter1 | MESH | Drone_Root | Dark | 是 |
| GF_SensorLens-1 | MESH | Drone_Root | Lens | 否 |
| GF_SensorLens1 | MESH | Drone_Root | Lens | 否 |
| GF_SensorPupil-1 | MESH | Drone_Root | Dark | 否 |
| GF_SensorPupil1 | MESH | Drone_Root | Dark | 否 |
| GF_SocketBack-1 | MESH | Drone_Root | GF_Socket | 否 |
| GF_SocketBack1 | MESH | Drone_Root | GF_Socket | 否 |
| GF_SoleF-1 | MESH | Rotor carriage 1 | GPT_Rubber | 否 |
| GF_SoleF1 | MESH | Rotor carriage 0 | GPT_Rubber | 否 |
| GF_SoleR-1 | MESH | Drone_Root | GPT_Rubber | 否 |
| GF_SoleR1 | MESH | Drone_Root | GPT_Rubber | 否 |
| GF_TopShell | MESH | Drone_Root | Iter_TopShell | 否 |
| GPTFix_Rim | LIGHT | — | — | 是 |
| GPT_ArmStripe-1_0 | MESH | GF_FoldPivot1 | Iter_Seam | 否 |
| GPT_ArmStripe-1_1 | MESH | GF_FoldPivot1 | Iter_Seam | 否 |
| GPT_ArmStripe-1_2 | MESH | GF_FoldPivot1 | Iter_Seam | 否 |
| GPT_ArmStripe1_0 | MESH | GF_FoldPivot0 | Iter_Seam | 否 |
| GPT_ArmStripe1_1 | MESH | GF_FoldPivot0 | Iter_Seam | 否 |
| GPT_ArmStripe1_2 | MESH | GF_FoldPivot0 | Iter_Seam | 否 |
| GPT_BatterySeam | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_LensBezel | MESH | GimbalBall | Dark | 否 |
| GPT_LensGlassRect | MESH | GimbalBall | Lens | 否 |
| GPT_PartingSeam-1 | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_PartingSeam1 | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_SideLine-1_0 | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_SideLine-1_1 | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_SideLine1_0 | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_SideLine1_1 | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_SideVent-1 | MESH | Drone_Root | GPT_VentDark | 否 |
| GPT_SideVent1 | MESH | Drone_Root | GPT_VentDark | 否 |
| GPT_Sun | LIGHT | — | — | 否 |
| GPT_TopSeam-1 | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_TopSeam1 | MESH | Drone_Root | Iter_Seam | 否 |
| GPT_TopVent0 | MESH | GF_TopShell | GPT_VentDark | 否 |
| GPT_TopVent1 | MESH | GF_TopShell | GPT_VentDark | 否 |
| GPT_TopVent2 | MESH | GF_TopShell | GPT_VentDark | 否 |
| GPT_TopVent3 | MESH | GF_TopShell | GPT_VentDark | 否 |
| GimbalArm-1 | MESH | Drone_Root | Arm | 是 |
| GimbalArm1 | MESH | Drone_Root | Arm | 是 |
| GimbalBall | MESH | Drone_Root | Iter_GimbalGrey | 否 |
| GimbalLens | MESH | GimbalBall | Lens | 否 |
| GimbalRing | MESH | GimbalBall | R2Silver | 否 |
| Ground | MESH | — | R2Plain23331Ground | 否 |
| Iter_BatteryButton | MESH | Drone_Root | Iter_Seam | 否 |
| Iter_BatteryPanel | MESH | Drone_Root | Iter_TopShell | 否 |
| Iter_CamBody | MESH | GimbalBall | Iter_GimbalGrey | 否 |
| Iter_CamFace | MESH | GimbalBall | Dark | 否 |
| Iter_FootF-1 | MESH | Drone_Root | Iter_GimbalGrey | 是 |
| Iter_FootF1 | MESH | Drone_Root | Iter_GimbalGrey | 是 |
| Iter_FootR-1 | MESH | Drone_Root | Iter_GimbalGrey | 是 |
| Iter_FootR1 | MESH | Drone_Root | Iter_GimbalGrey | 是 |
| Iter_GimbalBarrel | MESH | GimbalBall | Iter_GimbalGrey | 否 |
| Iter_GimbalFork-1 | MESH | Drone_Root | Iter_GimbalGrey | 是 |
| Iter_GimbalFork1 | MESH | Drone_Root | Iter_GimbalGrey | 是 |
| Iter_GimbalMount | MESH | Drone_Root | Iter_GimbalGrey | 是 |
| Iter_GimbalPivot-1 | MESH | GimbalBall | Iter_GimbalGrey | 否 |
| Iter_GimbalPivot1 | MESH | GimbalBall | Iter_GimbalGrey | 否 |
| Iter_GimbalPivotCap-1 | MESH | GimbalBall | Dark | 否 |
| Iter_GimbalPivotCap1 | MESH | GimbalBall | Dark | 否 |
| Iter_GimbalYaw | MESH | Drone_Root | Iter_GimbalGrey | 是 |
| Iter_LegF-1 | MESH | Drone_Root | Arm | 是 |
| Iter_LegF1 | MESH | Drone_Root | Arm | 是 |
| Iter_LegR-1 | MESH | Drone_Root | Arm | 是 |
| Iter_LegR1 | MESH | Drone_Root | Arm | 是 |
| Iter_MotorBase0 | MESH | Drone_Root | Arm | 是 |
| Iter_MotorBase1 | MESH | Drone_Root | Arm | 是 |
| Iter_MotorBase2 | MESH | Drone_Root | Arm | 是 |
| Iter_MotorBase3 | MESH | Drone_Root | Arm | 是 |
| Iter_MotorGroove0 | MESH | Drone_Root | Iter_Seam | 是 |
| Iter_MotorGroove1 | MESH | Drone_Root | Iter_Seam | 是 |
| Iter_MotorGroove2 | MESH | Drone_Root | Iter_Seam | 是 |
| Iter_MotorGroove3 | MESH | Drone_Root | Iter_Seam | 是 |
| Iter_RearSensor-1 | MESH | Drone_Root | Dark | 否 |
| Iter_RearSensor1 | MESH | Drone_Root | Dark | 否 |
| Iter_SensorRing-1 | MESH | Drone_Root | R2Silver | 是 |
| Iter_SensorRing1 | MESH | Drone_Root | R2Silver | 是 |
| Iter_SidePort-1 | MESH | Drone_Root | Iter_Seam | 否 |
| Iter_SidePort1 | MESH | Drone_Root | Iter_Seam | 否 |
| Iter_UsbPort | MESH | Drone_Root | Dark | 否 |
| Iter_Vent-1_0 | MESH | Drone_Root | Dark | 否 |
| Iter_Vent-1_1 | MESH | Drone_Root | Dark | 否 |
| Iter_Vent-1_2 | MESH | Drone_Root | Dark | 否 |
| Iter_Vent-1_3 | MESH | Drone_Root | Dark | 否 |
| Iter_Vent1_0 | MESH | Drone_Root | Dark | 否 |
| Iter_Vent1_1 | MESH | Drone_Root | Dark | 否 |
| Iter_Vent1_2 | MESH | Drone_Root | Dark | 否 |
| Iter_Vent1_3 | MESH | Drone_Root | Dark | 否 |
| Key | LIGHT | — | — | 否 |
| LegF-1 | MESH | Drone_Root | Arm | 是 |
| LegF1 | MESH | Drone_Root | Arm | 是 |
| LegR-1 | MESH | Drone_Root | Arm | 是 |
| LegR1 | MESH | Drone_Root | Arm | 是 |
| Motor0 | MESH | Rotor carriage 0 | R2Silver | 否 |
| Motor1 | MESH | Rotor carriage 1 | R2Silver | 否 |
| Motor2 | MESH | Rotor carriage 2 | R2Silver | 否 |
| Motor3 | MESH | Rotor carriage 3 | R2Silver | 否 |
| MotorCap0 | MESH | Rotor carriage 0 | Iter_GimbalGrey | 否 |
| MotorCap1 | MESH | Rotor carriage 1 | Iter_GimbalGrey | 否 |
| MotorCap2 | MESH | Rotor carriage 2 | Iter_GimbalGrey | 否 |
| MotorCap3 | MESH | Rotor carriage 3 | Iter_GimbalGrey | 否 |
| Opt85_Rim | LIGHT | — | — | 是 |
| Prop0 | MESH | Rotor carriage 0 | Prop | 否 |
| Prop1 | MESH | Rotor carriage 1 | Prop | 否 |
| Prop2 | MESH | Rotor carriage 2 | Prop | 否 |
| Prop3 | MESH | Rotor carriage 3 | Prop | 否 |
| R2_ArmSeam-1 | MESH | — | R2Dark | 是 |
| R2_ArmSeam1 | MESH | — | R2Dark | 是 |
| R2_Canopy | MESH | — | Body | 是 |
| R2_HubScrewMotor0 | MESH | — | R2Silver | 是 |
| R2_HubScrewMotor1 | MESH | — | R2Silver | 是 |
| R2_HubScrewMotor2 | MESH | — | R2Silver | 是 |
| R2_HubScrewMotor3 | MESH | — | R2Silver | 是 |
| R2_LED-1 | MESH | Drone_Root | R2LED-1 | 否 |
| R2_LED1 | MESH | Drone_Root | R2LED1 | 否 |
| R2_MotorRingMotor0_0 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor0_1 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor0_2 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor1_0 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor1_1 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor1_2 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor2_0 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor2_1 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor2_2 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor3_0 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor3_1 | MESH | — | R2Grey | 是 |
| R2_MotorRingMotor3_2 | MESH | — | R2Grey | 是 |
| R2_Nose | MESH | — | Body | 是 |
| R2_PropHubMotor0 | MESH | — | R2Dark | 是 |
| R2_PropHubMotor1 | MESH | — | R2Dark | 是 |
| R2_PropHubMotor2 | MESH | — | R2Dark | 是 |
| R2_PropHubMotor3 | MESH | — | R2Dark | 是 |
| R2_TopButton | MESH | — | R2Grey | 是 |
| R2_VentSide-1 | MESH | — | R2Dark | 是 |
| R2_VentSide1 | MESH | — | R2Dark | 是 |
| R2_VentSlit-1_0 | MESH | — | R2Grey | 是 |
| R2_VentSlit-1_1 | MESH | — | R2Grey | 是 |
| R2_VentSlit-1_2 | MESH | — | R2Grey | 是 |
| R2_VentSlit-1_3 | MESH | — | R2Grey | 是 |
| R2_VentSlit1_0 | MESH | — | R2Grey | 是 |
| R2_VentSlit1_1 | MESH | — | R2Grey | 是 |
| R2_VentSlit1_2 | MESH | — | R2Grey | 是 |
| R2_VentSlit1_3 | MESH | — | R2Grey | 是 |
| Rim | LIGHT | — | — | 否 |
| Rotor carriage 0 | EMPTY | GF_FoldPivot0 | — | 否 |
| Rotor carriage 1 | EMPTY | GF_FoldPivot1 | — | 否 |
| Rotor carriage 2 | EMPTY | GF_FoldPivot2 | — | 否 |
| Rotor carriage 3 | EMPTY | GF_FoldPivot3 | — | 否 |
| Rotor coupling shaft 0 | MESH | Motor0 | R2Silver | 否 |
| Rotor coupling shaft 1 | MESH | Motor1 | R2Silver | 否 |
| Rotor coupling shaft 2 | MESH | Motor2 | R2Silver | 否 |
| Rotor coupling shaft 3 | MESH | Motor3 | R2Silver | 否 |
| Sensor-1 | MESH | Drone_Root | Dark | 是 |
| Sensor1 | MESH | Drone_Root | Dark | 是 |
| SensorLens-1 | MESH | Drone_Root | Lens | 是 |
| SensorLens1 | MESH | Drone_Root | Lens | 是 |
| Shoulder joint -1 | CURVE | GF_TopShell | Iter_Seam | 否 |
| Shoulder joint 1 | CURVE | GF_TopShell | Iter_Seam | 否 |
| Softbox · optics | LIGHT | — | — | 否 |
| TopShell | MESH | Drone_Root | Body | 是 |
| Vent0 | MESH | Drone_Root | Dark | 是 |
| Vent1 | MESH | Drone_Root | Dark | 是 |
| Vent2 | MESH | Drone_Root | Dark | 是 |
| Vent3 | MESH | Drone_Root | Dark | 是 |
| Vent4 | MESH | Drone_Root | Dark | 是 |
| Vent5 | MESH | Drone_Root | Dark | 是 |
