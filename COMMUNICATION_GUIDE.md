# HardwareSerialMonitor 上位机通信说明

本指南概述 HardwareSerialMonitor 上位机在 Windows 平台上如何采集 PC 硬件信息、如何通过串口向下位机下发数据，以及常见的串口协议选型建议，便于快速完成与微控制器类显示终端（如 Gnat-Stats、Phat-Stats）之间的联机调试。

## 1. 硬件信息获取流程

1. **调用 OpenHardwareMonitorLib 采集传感器数据**：程序基于 `OpenHardwareMonitorLib.dll` 构建，对 CPU、GPU、内存等部件的温度、负载、频率等传感器进行轮询，形成实时性能数据。该库同样支持最新的多代 Intel 平台，可覆盖桌面与移动端处理器。【F:README.md†L5-L19】
2. **以管理员身份运行**：为保证能够访问所有硬件计数器与串口，请按 README 所述在可执行文件属性中勾选“以管理员身份运行”。【F:README.md†L54-L63】
3. **选择要监控的指标**：启动程序后，可在界面中选择需要采集的传感器项；默认会加载 CPU/GPU 温度、负载、内存占用等核心指标。若需扩展，可在设置中启用更多 OpenHardwareMonitor 传感器，或结合附带的 HWiNFO（若已配置）。
4. **设定采样与输出间隔**：依据下位机刷新需求调整轮询频率。例如默认每 3 秒一次，可根据屏幕刷新性能或串口带宽增减频率，以平衡实时性与稳定性。

## 2. 数据下发流程

1. **串口连接**：上位机通过 USB 或蓝牙虚拟串口连接到下位机，适配 Arduino 等微控制器项目。【F:README.md†L5-L29】
2. **端口配置**：在“Serial Port Settings”中选择目标 COM 口，并设置波特率、校验位、数据位与停止位。官方发布的 `appsettings.json` 默认使用 9600 波特率、8N1 帧格式，并启用 DTR/RTS 以兼容常见的 Arduino 自动复位电路：

   ```json
   "SerialPortSettings": {
       "Port": "COM5",
       "BaudRate": 9600,
       "Parity": "None",
       "DataBits": 8,
       "StopBits": "One",
       "ReadTimeout": 500,
       "WriteTimeout": 500,
       "DtrEnable": true,
       "RtsEnable": true
   }
   ```

   建议在首次上电后通过串口调试助手确认下位机期望的参数，再同步更新到程序配置中。
3. **数据帧模板**：开启自定义输出（`CustomOutput = true`）后，应用会基于模板字符串生成一次性文本帧，并周期性写入串口。默认模板以 `|` 分隔多个键值片段，便于在下位机逐段解析，例如：

   ```text
   C{CpuTemperature}c {CpuLoad}%|G{GpuTemperature}c {GpuLoad}%|R{RamUsed}GB|RA{RamAvailable}|RL{RamLoad}|GMT{GpuMemoryTotal}|GMU{GpuMemoryUsed}|GML{GpuMemoryLoad}|GFANL{GpuFanSpeedLoad}|GRPM{GpuFanSpeedRpm}|GPWR{GpuPower}|CPU:{CpuName}GPU:{GpuName}|GCC{GpuCoreClock}|GMC{GpuMemoryClock}|GSC{GpuShaderClock}|CHC{CpuClock}|ETD{EthernetDownloadSpeed}|ETU{EthernetUploadSpeed}|
   ```

4. **串口写入**：应用按照设定的输出间隔逐帧写入串口缓存，下位机根据协议解析收到的数据字段，并驱动显示或执行相应逻辑。

## 3. 协议与解析策略

硬件信息经串口下发后，可根据下位机的处理能力与显示需求选择合适的解析协议：

* **管道分隔的键值文本（默认）**：延续官方模板，以 `|` 分隔片段、各片段内使用前缀标识指标名称，便于在 Arduino 等资源有限的设备上通过字符串查找解析。
* **JSON/CSV 等结构化文本**：若下位机具备更强的处理能力，可将模板改写为 JSON 或 CSV 格式（例如 `{ "cpuTemp": {CpuTemperature}, ... }`），提升可读性并便于与日志系统或网络服务集成。
* **二进制帧或校验扩展**：对于对实时性与可靠性要求更高的场景，可在下位机固件中约定固定长度的二进制帧，并在模板中输出经过编码的数值；亦可在文本帧末尾追加 CRC、序列号等字段，以便检测丢包与顺序。

> **提示**：无论选择哪种协议，都应保持上位机模板与下位机解析逻辑同步更新，并在更改输出格式后通过串口调试工具验证数据结构。

## 4. 故障排查建议

* 当串口无法打开或周期性断开时，优先检查是否以管理员身份运行，以及虚拟串口是否被其他程序占用。
* 若下位机解析异常，可通过串口监视器查看原始输出，与模板逐项对照，确认分隔符与字段顺序是否被修改。
* 针对蓝牙虚拟串口，需在每次重连后重新选择 COM 口，因为系统不会记录上一次的虚拟端口映射。【F:README.md†L27-L29】

通过以上流程，即可在 HardwareSerialMonitor 上位机中完成硬件信息采集、串口发送与协议设计，快速对接自定义的下位机显示或控制方案。
