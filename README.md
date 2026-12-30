![M1Chen90517 · 电子工程作品集，右侧为字符 ! 的 UART 波形](portfolio.svg)

我在学 PCB 设计、FPGA 和单片机。遇到难解释的现象，我会把波形、代码和测试用例整理在一起，方便下次调试时对照。

**[18 个离线互动实验 ↓](https://github.com/M1Chen90517/M1Chen90517/raw/main/Lab-18.zip)**　·　[全部 22 个项目](#全部项目)　·　[实验与复测指南](GUIDE.md)

**第一次来？** 试试 [UART Scope 离线版](https://github.com/M1Chen90517/UART-Scope/archive/refs/heads/main.zip)。解压后打开 `index.html`，选中第 6 个事件。数据位明明拼出了 `0x21`，为什么接收端却漏掉了感叹号？对照页首波形，看看最后一个停止位。

## 代表作品

| [M1 设计审查 ↗](https://github.com/M1Chen90517/JLCEDA-Tools) | [四口 USB 2.0 集线器 ↗](https://github.com/M1Chen90517/USB-Hub-4Port) |
| :--- | :--- |
| [![嘉立创 EDA 双电阻测试板](https://raw.githubusercontent.com/M1Chen90517/JLCEDA-Tools/main/board.jpg)](https://github.com/M1Chen90517/JLCEDA-Tools#实机演示) | [![集线器正面三维预览](https://raw.githubusercontent.com/M1Chen90517/USB-Hub-4Port/main/front.png)](https://github.com/M1Chen90517/USB-Hub-4Port) |
| 原理图改了，PCB 跟上了吗？在嘉立创 EDA 内比对网表，结合 DRC 定位差异，也可交给 Codex 复核。 | 沿 μPD720114 追踪四对下行数据线。附原理图、双面布线和物料清单，当前处于设计阶段。 |
| [实机演示](https://github.com/M1Chen90517/JLCEDA-Tools#实机演示) · [下载 v0.4.0](https://github.com/M1Chen90517/JLCEDA-Tools/releases/tag/v0.4.0) | [查看可编辑工程](https://github.com/M1Chen90517/USB-Hub-4Port/blob/main/USB-Hub.epro2) |

| 项目 | 可以动手验证的问题 | 技术 |
| --- | --- | --- |
| [UART Scope](https://github.com/M1Chen90517/UART-Scope) | 停止位出错时，接收器如何处理这一帧？[看波形](https://github.com/M1Chen90517/UART-Scope/blob/main/docs/preview.png) · [验证记录](https://github.com/M1Chen90517/UART-Scope/blob/main/docs/verification.md) | Verilog · ModelSim |
| [六位数字钟](https://github.com/M1Chen90517/FPGA-Digital-Clock) | 从 23:59:59 到午夜，计数器和数码管扫描各做了什么？ | Cyclone IV E · Quartus |
| [8051 频率计](https://github.com/M1Chen90517/MCU-Frequency-Counter) | 把输入从 65,535 Hz 调到 65,536 Hz，如何避免读数归零？ | Keil C51 · 定时器 |
| [数字芯片测试台](https://github.com/M1Chen90517/Digital-IC-Test-Lab) | 翻转 74HC138 的一个输出位，能否定位到具体向量和引脚？ | 真值表 · CSV |

## 最新实验

下载页首的离线包，完整解压后打开 `index.html`。我建议从这三道问题开始。

| 方向 | 试一试 | 对应源码 |
| --- | --- | --- |
| FPGA | 同样长的置位与清零脉冲，为什么只有一个改变了 Q？ | [触发器波形](https://github.com/M1Chen90517/Verilog-Mini-Labs/blob/main/dff.html) |
| 数字电路 | 两个阶段都剩 5 拍，怎么知道下一段是 20 还是 30？ | [四阶段计数](https://github.com/M1Chen90517/Digital-Logic-Labs/blob/main/phase60.html) |
| 模拟电路 | 两个输入电压相同，为什么仪表放大器仍有输出？ | [电阻失配](https://github.com/M1Chen90517/OpAmp-Lab/blob/main/instrument.html) |

<details><summary>展开基础篇 · 9 个入门实验</summary>


**[下载九个实验的离线合集](https://github.com/M1Chen90517/M1Chen90517/raw/main/Electronics-Labs-09.zip)**，解压后双击总目录里的 `index.html`。也可以点表中的项目名，单独下载仓库，打开右侧文件。

| 试一试 | 打开文件 |
| :--- | :--- |
| [七段数码管](https://github.com/M1Chen90517/Segment-Studio) · 数字 3 为什么写成 0x4F？ | `index.html` |
| [51 定时器](https://github.com/M1Chen90517/Timer51-Lab) · 单步走完 20 次中断，观察 9 变成 8 | `index.html` |
| [晶面与晶向](https://github.com/M1Chen90517/Crystal-Sketch) · 把 (110) 和 [110] 画在同一个晶胞里 | `index.html` |
| [74LS279](https://github.com/M1Chen90517/LS279-Lab) · 两次松手后，灯为什么一亮一灭？ | `intro.html` |
| [RC 充放电](https://github.com/M1Chen90517/OpAmp-Lab) · 把电容换大十倍，观察时间常数和截止频率 | `rc.html` |
| [五键消抖](https://github.com/M1Chen90517/MCU-Basics) · 改变一次采样，找出模式切换的时刻 | `debounce.html` |
| [三变量卡诺图](https://github.com/M1Chen90517/Digital-Logic-Labs) · 哪些格子可以跨边界合并？ | `kmap.html` |
| [ADC0804 误差](https://github.com/M1Chen90517/ADC0804-Lab) · 读高五位后还能还原原电压吗？ | `error.html` |
| [ICC 电流判定](https://github.com/M1Chen90517/Digital-IC-Test-Lab) · 判断 7000 μA 和 7.000001 mA 是否超过 7 mA | `icc.html` |

</details>

## 全部项目

| 方向 | 项目 |
| :--- | :--- |
| EDA 与 PCB | [M1 设计审查](https://github.com/M1Chen90517/JLCEDA-Tools) · [USB 集线器](https://github.com/M1Chen90517/USB-Hub-4Port) · [电子沙漏](https://github.com/M1Chen90517/Electronic-Hourglass) · [插卡音响](https://github.com/M1Chen90517/Audio-Player-PCB) |
| FPGA 与数字逻辑 | [UART Scope](https://github.com/M1Chen90517/UART-Scope) · [数字钟](https://github.com/M1Chen90517/FPGA-Digital-Clock) · [Verilog 时序与仿真](https://github.com/M1Chen90517/Verilog-Mini-Labs) · [四路锁存器](https://github.com/M1Chen90517/LS279-Lab) · [数字逻辑](https://github.com/M1Chen90517/Digital-Logic-Labs) · [芯片测试台](https://github.com/M1Chen90517/Digital-IC-Test-Lab) |
| 器件与基础实验 | [晶面与晶向](https://github.com/M1Chen90517/Crystal-Sketch) · [数码管段码](https://github.com/M1Chen90517/Segment-Studio) · [51 定时器](https://github.com/M1Chen90517/Timer51-Lab) |
| 单片机与控制 | [按键与流水灯](https://github.com/M1Chen90517/MCU-Basics) · [多路抢答器](https://github.com/M1Chen90517/MCU-Quiz-Buzzer) · [报警锁存](https://github.com/M1Chen90517/MCU-Alarm) · [频率计](https://github.com/M1Chen90517/MCU-Frequency-Counter) · [交通灯时序](https://github.com/M1Chen90517/Traffic-Light-Lab) |
| 模拟电路与信号 | [ADC0804](https://github.com/M1Chen90517/ADC0804-Lab) · [运放与滤波器](https://github.com/M1Chen90517/OpAmp-Lab) · [话筒前端](https://github.com/M1Chen90517/Audio-Front-End) · [桥接功放](https://github.com/M1Chen90517/Audio-Amplifier-PCB) |

## 单片机练习

[从 999 回到 000](https://github.com/M1Chen90517/Segment-Studio/blob/main/up999.c) · [一键启动、暂停和灯段检查](https://github.com/M1Chen90517/Timer51-Lab/blob/main/trikey.c) · [抢答冲突回放](https://github.com/M1Chen90517/MCU-Quiz-Buzzer/blob/main/replay.html)

## 学习与复现

我也在用 STM32 练习外设驱动和板级调试。具体测试条件与待复核项见各项目 README。
