<div align="center">
  <a href="https://github.com/czh010">
    <img src="https://readme-typing-svg.demolab.com/?font=Courier+New&weight=600&size=24&color=d48a48&center=true&vCenter=true&width=700&repeat=false&height=50&lines=Hi,+I'm+czh010.+Embedded+Developer." alt="Typing SVG" />
  </a>
  <br>
  <a href="https://github.com/czh010">
    <img src="https://readme-typing-svg.demolab.com/?font=Courier+New&weight=500&size=16&color=d48a48&center=true&vCenter=true&width=800&repeat=false&height=40&lines=MCU+Firmware+%7C+ESP32+IoT+Terminal+%7C+Embedded+Linux+Driver+Basics" alt="Typing SVG" />
  </a>
</div>

<div align="center" style="margin: 15px 0;">
  <img src="https://img.shields.io/badge/🎯_求职方向-嵌入式软件开发（MCU_裸机_/_RTOS_·_ESP32_·_Linux_驱动）-F4F4F5?style=flat&color=F4F4F5" alt="Position" />
  <br><br>
  <img src="https://img.shields.io/badge/📚_计算机科学与技术-本科在读-F4F4F5?style=flat&color=F4F4F5" alt="Education" />
  &nbsp;&nbsp;
  <img src="https://img.shields.io/badge/📍_China_/_Remote-F4F4F5?style=flat&color=F4F4F5" alt="Location" />
</div>

---

### 核心项目

按"能编译、能上板、能讲清为什么这么写"的标准整理，每个仓库都包含架构说明、编译烧录步骤与调试复盘：

| 项目 | 方向 | 关键实现 |
| --- | --- | --- |
| [**esp32-iot-terminal**](https://github.com/czh010/esp32-iot-terminal) | ESP32 物联网终端 | SoftAP + HTTP 配网、NVS 凭据持久化、Wi-Fi 断线指数退避重连、五状态联网状态机、MQTT 上报与下行命令、ADC 采集 |
| [**linux-char-driver**](https://github.com/czh010/linux-char-driver) | 嵌入式 Linux 驱动 | `file_operations` 全套接口、kfifo 环形缓冲、mutex + wait_queue 并发控制、poll/ioctl、设备树 overlay、用户态验证程序 |
| [**mcu-lowlevel-lab**](https://github.com/czh010/mcu-lowlevel-lab) | MCU 底层验证 | 51 五态按键状态机 + 多级菜单（非阻塞 10ms 节拍）、STM32 HAL + DMA 空闲中断不定长收包、CRC8 组帧与错误统计 |
| [**51-Study**](https://github.com/czh010/51-Study) | 51 学习笔记 | 基础外设、定时器、中断与常用通信协议的实验记录 |
| [**c-embedded-learning**](https://github.com/czh010/c-embedded-learning) | 学习路线仓库 | C 语言基础 → 51 → STM32 的例程与踩坑记录（持续更新） |

### 技术栈

```text
语言        C（主）/ C++（能读）/ Python（脚本联调）
MCU         8051 · STM32F103（HAL）· ESP32（ESP-IDF）
RTOS        FreeRTOS（任务 / 队列 / 信号量 / 事件组）
Linux       字符设备驱动 · 设备树 · Kbuild · dmesg / pr_debug
通信        UART（中断 / DMA / 空闲中断）· I2C · SPI · MQTT · TCP/IP · 自定义帧协议
工具        Keil MDK · SDCC · ESP-IDF · arm-none-eabi-gcc + CMake · Make/Kbuild · ST-Link/SWD
```

### 关于我

- 在 **c-embedded-learning** 中系统学习嵌入式方向，点进去能看到完整学习轨迹。
- 做项目更愿意把异常路径走通：断网、掉电、干扰、缓冲区边界，而不是只跑通正常流程。
- 正在补：设备树高级用法、Linux 平台驱动、Bootloader / OTA。

---

### 链接

[![Email](https://img.shields.io/badge/Email-ixin5148%40163.com-D14836?style=flat&logo=gmail&labelColor=333333)](mailto:ixin5148@163.com)
[![iCloud](https://img.shields.io/badge/iCloud-ixin5148%40icloud.com-555555?style=flat&logo=icloud&labelColor=333333)](mailto:ixin5148@icloud.com)
[![CSDN](https://img.shields.io/badge/CSDN-2201_75582496-FF6600?style=flat&logo=csdn&labelColor=333333)](https://blog.csdn.net/2201_75582496)
[![LeetCode](https://img.shields.io/badge/LeetCode-han--xiang--eepi-FFA116?style=flat&logo=leetcode&labelColor=333333)](https://leetcode.cn/u/han-xiang-eepi/)
[![Bilibili](https://img.shields.io/badge/Bilibili-401625561-FF69B4?style=flat&logo=bilibili&labelColor=333333)](https://space.bilibili.com/401625561)

- 个人笔记：[czh010_note](https://github.com/czh010/czh010_note)
- 嵌入式学习仓库：[c-embedded-learning](https://github.com/czh010/c-embedded-learning)

> "学习的目的是了解各种设计。"
>
> "尝试通过自动化手段实现任何可持续的行为。"
