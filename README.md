# 基于三菱 FX2N PLC 与 MCGS 的物料自动分拣控制系统设计

一块物料沿传送带向上移动，经过前三个工位，在第四个工位被推入料槽。PLC 怎么记住该推哪一块料？传感器持续有信号时，计数器又怎样避免多算？

这套系统用 **三菱 FX2N-64MR-001** 控制一条传送带、一个下料气缸和五个推料气缸，用 **MCGS 6.2** 演示分拣过程。下面从论文中的一次分拣动画出发，对照梯形图看检测、计数和推料三个动作。

![MCGS 运行画面。物料已进入第四个料槽，4 号推料气缸指示灯点亮](images/mcgs/06-06-sorting.png)

*图 6-6　从下往上数，第四个料槽里已经有了工件。旁边的青色指示灯和绿色阀门显示 4 号气缸正在动作。*

## 从下料到分拣

| ① 初始状态 | ② 下料气缸动作 | ③ 传送带运行 |
| :--- | :--- | :--- |
| ![图 6-3 初始画面](images/mcgs/06-03-ready.png) | ![图 6-4 执行下料](images/mcgs/06-04-feeding.png) | ![图 6-5 传送带运行](images/mcgs/06-05-conveying.png) |
| 运行灯熄灭，五个料槽为空。 | 运行灯变绿，画面下方的下料气缸指示灯亮起。 | 左上角电机指示灯点亮，工件沿传送带移动。 |

论文把五类物料分别分配给五个工位。PLC 共使用 **30 路数字量输入和 9 路数字量输出**。下表列出分拣用到的信号，点击输入或输出地址可查看对应的梯形图原图。

| 工位 | 物料 | 检测方式 | 输入 | 动作标志 | 分类计数 | 推料输出 |
| :---: | --- | --- | --- | --- | --- | --- |
| 1 | 金属 | 电涡流传感器 | [X003](images/ladder/072-metal.png) | M10 | D200 | [Y001](images/ladder/162-cylinder-1.png) |
| 2 | 玻璃 | 光电传感器 1 | [X004](images/ladder/088-glass.png) | M11 | D202 | [Y002](images/ladder/171-cylinder-2.png) |
| 3 | 塑料 | 光电传感器 2 | [X005](images/ladder/104-plastic.png) | M12 | D204 | [Y003](images/ladder/180-cylinder-3.png) |
| 4 | 容性物料 | 电容传感器 | [X006](images/ladder/120-capacitive.png) | M13 | D206 | [Y004](images/ladder/189-cylinder-4.png) |
| 5 | 其他物料 | 其他类传感器 | [X007](images/ladder/136-other.png) | M14 | D208 | [Y005](images/ladder/198-cylinder-5.png) |

## 读懂 4 号工位的梯形图

### 第 120 步　记录一次检测

自动运行时，电容传感器输入 `X006` 从关变为开。PLC 用 `SET M13` 记下这次推料请求，同时执行 `ADDP D206 K1 D206`，把第四类物料的计数加一。只要信号持续为开，后续扫描就不会为同一次触发重复计数。

![第 120 步。X006 上升沿置位 M13，D206 加一，X013 到位后复位 M13](images/ladder/120-capacitive.png)

### 第 189 步　推出物料并等待到位

看上方的自动分支。即使工件已经离开传感器，`M13` 仍保持接通。在自动运行、未急停且气缸尚未到位时，`Y004` 驱动 4 号气缸。推出到位后，`X013` 切断输出，同时触发上图的 `RST M13`，本次推料请求随之清除。

![第 189 步。自动和手动两个分支共用 Y004 输出及 X013 到位条件](images/ladder/189-cylinder-4.png)

**计数发生在哪一刻？** [下料总数 D210](images/ladder/152-total.png) 在下料传感器 `X002` 触发时增加，分类计数在各工位检测到物料时增加。因此，工件还在传送带上时，总数可能暂时大于五类计数之和。气缸是否推到位，另看限位信号。

## 梯形图与组态原图

论文附录把完整程序分成三页，适合按步号连续阅读。

| [第 1 页 · 0–87 步](images/ladder/full-1.png) | [第 2 页 · 88–188 步](images/ladder/full-2.png) | [第 3 页 · 189–216 步](images/ladder/full-3.png) |
| :--- | :--- | :--- |
| 运行自锁、故障、输送及金属检测 | 其余四类检测、总数及 1–3 号气缸 | 4、5 号气缸、下料气缸及程序结束 |

<details>
<summary><strong>展开查看启停、故障和空载停机逻辑</strong></summary>

- [自动运行自锁](images/ladder/000-auto-run.png)使用 `Y007` 保持运行状态。[故障指示](images/ladder/008-fault.png)涵盖电机过载、急停，以及同一个气缸的伸出和回位信号同时有效的情况。
- 当[气缸全部回位](images/ladder/041-home.png)、[动作标志均已清除](images/ladder/048-idle.png)、六路气缸输出均关闭且没有检测到来料时，[定时器 T1](images/ladder/029-idle-timer.png) 开始计时。按论文设定，持续 10 秒后，[传送带电机](images/ladder/055-conveyor.png)停止自动运行。
- [下料检测](images/ladder/063-feed.png)置位 `M15`，[下料气缸](images/ladder/207-feeder.png)由 `Y006` 驱动。程序在[第 216 步](images/ladder/216-end.png)结束。

**原图校读**　论文的输入分配表将 2 号气缸手动按钮列为 `X027`，而[第 171 步原图](images/ladder/171-cylinder-2.png)标为 `X026`，与 1 号气缸相同。这里保留了原图，上表列的是自动分拣信号。

</details>

<details>
<summary><strong>展开查看 MCGS 通信配置、监控画面与动画脚本</strong></summary>

MCGS 通过[通用串口父设备](images/mcgs/05-01-device.png)连接三菱 FX 系列编程口。论文分别展示了[串口参数](images/mcgs/05-02-serial.png)和 [FX2N 设备属性](images/mcgs/05-03-fx2n.png)。

从[装置布局](images/mcgs/02-01-layout.png)到[监控画面](images/mcgs/05-05-monitor.png)，右侧增加了启停按钮、运行灯、故障灯和报警记录。MCGS 加载[初始窗口](images/mcgs/06-01-window.png)后，[启动脚本](images/mcgs/05-06-init.png)将位移和计时变量清零，[循环脚本](images/mcgs/05-12-loop.png)每 100 毫秒更新一次动画。

</details>

图文整理自《基于三菱 PLC 和 MCGS 组态物料自动分拣控制系统的设计》第 2–6 章及附录。运行画面来自论文的 MCGS 动画演示，未进行现场设备验证。

## 微信交流

欢迎交流三菱 PLC 梯形图、物料分拣逻辑和 MCGS 组态。添加微信时请备注「1107 物料分拣」，也可以带上想讨论的工位或程序步号。

**微信号**　`kevin5771323`
