# ESP32-C5 5GHz 高信道热点 —— 解决 Intel 网卡"无 5GHz 连接时无法开启热点"问题

## 痛点

如果你使用 Intel 无线网卡（AX200/AX201/AX210/AX211/BE200 等），你大概率遇到过：

- 想用电脑开 5GHz 热点给 Quest/手机用，结果 Windows 提示"无法启动移动热点"
- 用 `netsh wlan start hostednetwork` 永远只能开 2.4GHz
- 明明网卡支持 5GHz，但就是扫不到别人开的高信道（149+）5GHz 热点
- 拿手机开热点，信道是随机的——今天信道 36 能用，明天信道 149 扫不到，纯靠抽奖

**根因不是网卡坏了，而是 Intel 驱动要求网卡必须先处于 5GHz 连接状态，才允许在 5GHz 上发送信号（包括开热点、扫描高信道）。**

```
┌─────────────────────────────────────────────────┐
│  Intel 网卡 5GHz 状态机                          │
│                                                 │
│  未连接 5GHz  ──→  5GHz RF 前端关闭             │
│       │                    │                    │
│       │  ❌ 无法               │  ✅ 可以         │
│       │  开5G热点              │  开5G热点        │
│       │  扫描高信道             │  扫描全部信道     │
│       │                    │                    │
│       ▼                    ▼                    │
│  连上一个 5GHz AP  ──→  5GHz RF 前端激活         │
└─────────────────────────────────────────────────┘
```

## 解决方案

**用 ESP32-C5 做一个专用"5GHz 信道固定器"。**

ESP32-C5 是乐鑫唯一支持双频 Wi-Fi 6 的 RISC-V 芯片，成本极低，可以固定在特定高信道（如 149）上发出 5GHz AP：

```
┌──────────────┐     5GHz Ch.149      ┌──────────────────┐
│  ESP32-C5    │ ──────────────────→  │  Intel 网卡       │
│  (固定信道)   │   ESP32-C5_5GHz     │  检测到5GHz信号    │
│              │                      │  RF前端激活 ✓      │
└──────────────┘                      └──────────────────┘
                                              │
                                              ▼
                                      ┌──────────────────┐
                                      │ 现在可以正常:      │
                                      │  • 开5GHz热点      │
                                      │  • 扫描高信道       │
                                      │  • 连接其他5G AP   │
                                      └──────────────────┘
```

ESP32-C5 上电后自动广播 5GHz 热点，你的 Intel 网卡检测到 5GHz 信号后 RF 前端被激活，后续开热点、扫描高信道全部恢复正常。

你可以选择：
- **不连接**这个热点——只要网卡"扫到"5GHz 信号就行，RF 前端就已经激活
- **连接上**这个热点——此时电脑同时拥有一个 5GHz 连接，可以在此基础上用 Windows 自带功能再开一个 5GHz 移动热点

---

## 硬件要求

- **ESP32-C5 开发板**（ESP32-C5-DevKitC-1 或其他兼容板） × 1
- USB-C 数据线 × 1
- 成本：约 ¥30-50

> ESP32-C3/C6 不支持 5GHz。ESP32-S3 不支持 5GHz。**必须 ESP32-C5**。这是目前唯一低成本支持 5GHz AP 的乐鑫芯片。

---

## 快速开始

```bash
git clone https://github.com/你的用户名/esp32c5-5ghz-ap.git
cd esp32c5-5ghz-ap
idf.py set-target esp32c5
idf.py build
idf.py -p COM3 flash
```

烧录完成后，ESP32-C5 自动开始广播。用手机扫描验证——应该能看到 `ESP32-C5_5GHz`（信道 149）。

### 默认配置

| 参数 | 值 | 说明 |
|------|-----|------|
| SSID | `ESP32-C5_5GHz` | 热点名称 |
| 密码 | `12345678` | WPA2-PSK |
| 信道 | 149 | 5GHz U-NII-3 高信道 |
| 带宽 | 20 MHz | 兼容性最佳 |
| 最大连接 | 4 台 | 仅作激活用不需要太多 |
| IP | 192.168.4.1 | DHCP 自动分配 |

---

## 开发环境

### 安装 ESP-IDF（Windows，通过 EIM 一键安装）

```cmd
winget install Espressif.EIM-CLI
eim install -t esp32c5
```

安装完成后新开 CMD：

```cmd
call "C:\Espressif\tools\Microsoft.v6.0.1_profile.bat"
```

> **`python.exe doesn't exist` 错误？** 见下方 [环境变量问题](#1-eim-安装后-idfpy-报错-pythonexe-doesnt-exist)。

### 其他平台

- **Linux**：参考 [ESP-IDF Linux 安装指南](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/get-started/linux-macos-setup.html)
- **macOS**：同上

---

## 调整信道

如果你想让 ESP32-C5 使用其他信道，修改 `main/main.c`：

```c
#define WIFI_CHANNEL   36   // 改成你要的信道
```

| 信道 | 频段 | Intel 网卡能否直接扫描到 | 说明 |
|------|------|------------------------|------|
| 36-48 | U-NII-1 | 通常可以 | 室内频段，兼容性最好 |
| 52-64 | U-NII-2A | 有时可以 | DFS 频段，部分地区受限 |
| 100-144 | U-NII-2C | 不稳定 | DFS 频段，中国支持不完整 |
| **149-165** | U-NII-3 | **必须在 5GHz 连接状态下** | 本项目重点解决的频段 |

> 如果你需要的高信道是 149-165，这正是本项目存在的意义。
> 如果只需要 36-48，直接把信道改成 36 即可，Intel 网卡通常能直接扫描到。

---

## 为什么会这样：技术解释

### Intel 网卡驱动的工作方式

Intel 无线网卡的 Windows 驱动（NetAdapterCx 框架）在管理 5GHz 射频前端时，遵循以下逻辑：

1. **RF 前端默认关闭**：电脑启动后，5GHz RF 前端处于休眠状态以省电
2. **需要触发源**：只有主动连接一个 5GHz AP，RF 前端才会被激活
3. **Hosted Network 无法独立激活**：Windows 的虚拟 Wi-Fi（`netsh wlan start hostednetwork`）复用的是当前 STA 模式的 RF 状态。如果 STA 模式没有 5GHz 连接，虚拟 AP 就只能在 2.4GHz 工作

这不是硬件缺陷，而是**驱动策略**——Intel 选择了"保守省电"而非"随时就绪"。

### 为什么手机/ESP32 没有这个问题

- **手机**：高通/联发科/博通的 WiFi 芯片在 AP 模式下有独立的状态机，不受 STA 模式影响
- **ESP32-C5**：作为专用 IoT 芯片，设计目标就是"随时可以开 AP"，不存在 STA 依赖

---

## 故障排查

### 1. EIM 安装后 `idf.py` 报错 `python.exe doesn't exist`

EIM 生成的激活脚本没有设置 `IDF_TOOLS_PATH` 和 `IDF_PYTHON_ENV_PATH`。编辑 `C:\Espressif\tools\Microsoft.v6.0.1_profile.bat`，在 `set ESP_IDF_VERSION=...` 后面添加：

```bat
set IDF_PATH=你的ESP-IDF路径
set IDF_TOOLS_PATH=C:\Espressif\tools
set IDF_PYTHON_ENV_PATH=C:\Espressif\tools\python\v6.0.1\venv
```

### 2. 编译时 `expected ')' before 'MACSTR'`

ESP-IDF v6.0.x 的 `MACSTR`/`MAC2STR` 宏与日志宏有兼容问题，本项目已绕过，无需处理。

### 3. 烧录后 Intel 网卡仍扫描不到

- 先用**手机**扫描验证 ESP32-C5 热点确实在工作
- 手机能扫到但电脑扫不到 → 正是 Intel 网卡限制，让电脑先随便连上一个 5GHz Wi-Fi，再重新扫描
- 都扫不到 → 检查 ESP32-C5 供电和串口输出确认 AP 已启动

### 4. 闪存大小警告

```
W (316) spi_flash: Detected size(8192k) larger than the size in the binary image header(2048k)
```

无害，表示实际闪存比固件配置大。不影响使用。

---

## 项目结构

```
esp32c5_5g_ap/
├── CMakeLists.txt          # CMake 项目文件
├── sdkconfig.defaults       # 默认配置（启用 Wi-Fi SoftAP）
├── .gitignore
├── README.md
├── main/
│   ├── CMakeLists.txt
│   └── main.c              # 全部源码（不到 80 行）
├── build/                   # 构建产物（git 忽略）
└── sdkconfig                # 自动生成（git 忽略）
```

---

## 相关资源

- [ESP32-C5 技术规格](https://www.espressif.com/zh-hans/products/socs/esp32-c5)
- [ESP-IDF Wi-Fi API](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/network/esp_wifi.html)
- [Intel 802.11ac 高级设置](https://www.intel.com/content/www/us/en/support/articles/000024678/wireless.html)
- [Windows Hosted Network 架构](https://learn.microsoft.com/en-us/windows/win32/nativewifi/about-the-wireless-hosted-network)

## 许可证

MIT
