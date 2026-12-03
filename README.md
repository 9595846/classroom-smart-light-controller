# 教室智能光控定时节能控制器

> 基于 Arduino Uno 的低成本教室节能控制原型：**只有“在工作时间内”且“环境为黑天”时才点灯**，
> 其余情况自动关灯，从而消除教室照明常见的“长明灯”浪费。
> 本项目包含：可烧录的固件、可直接安装的安卓 App、完整接线与演示文档。

| 关键指标 | 实测结果 |
|---|---|
| 固件 Flash 占用 | 17 710 字节 / 32 256（**54%**） |
| 固件 RAM 占用 | 1 129 字节 / 2 048（**55%**，余 919 字节栈空间） |
| 固件第三方库依赖 | **0 个**（OLED / 数码管驱动均为自写，只用 Wire、EEPROM、SoftwareSerial） |
| 单元测试 | 7 个套件 / **279 条断言全部通过** |
| 安卓 App | `android/dist/ClassroomLamp-1.0-debug.apk`，28.5 KB，已签名可安装 |

---

## 1. 功能一览

| # | 功能 | 说明 |
|---|---|---|
| 1 | 光感昼夜检测 | 光敏模块 AO（A0）→ 100 ms 采样 → EMA 滤波 → 滞回判断 → 1.5 s 确认，避免手影/日光闪烁误判 |
| 2 | 模拟时钟 | 上电 08:00 起按倍速（默认 30×）推进，可用旋钮直接改时间；无需 RTC 也能完整演示一整天 |
| 3 | 工作时间段 | 两段可设（默认 08:00–12:00、14:00–18:00），支持跨零点（如 22:00–02:00），EEPROM 掉电保存 |
| 4 | 节能控制 | `时段内 && 黑天` 才开灯；手动模式（强制开/强制关）优先，重启回自动 |
| 5 | 四位数码管 | 实时显示 `HH:MM`，冒号 0.5 s 闪烁；设置时显示被编辑数值并闪烁 |
| 6 | OLED 状态页 | 模式、时间、灯态、昼夜、光照值、倍速、两段时段、蓝牙与自检状态 |
| 7 | 蓝牙远程控制 | JDY-31-SPP（经典蓝牙 SPP）文本协议：开关灯/回自动/查状态/改时间/改时段/改阈值与倍速/保存/恢复默认 |
| 8 | 节能提示音 | 开/关灯瞬间蜂鸣 60 ms（非阻塞，可关） |
| 9 | 开机自检 | OLED / 数码管 / 光照 三项自检，OLED 底行显示 `SELF OK` 或 `SELF ERR`，便于现场排障 |
| 10 | 安卓 App | 连接 JDY-31-SPP、开关灯、实时状态、同步/下发时间、设置两段时段、设置阈值与倍速、通信日志 |

---

## 2. 目录结构

```
.
├─ README.md                         ← 本文件（先看这里）
├─ firmware/ClassroomLightController/ ← Arduino 固件（Arduino IDE 直接打开）
│  ├─ ClassroomLightController.ino   主程序：非阻塞调度
│  ├─ config.h                       引脚 / 时序参数（唯一真源）
│  ├─ defaults.h                     出厂默认值
│  ├─ types.h / app_state.h          数据结构
│  ├─ controller.*                   控制规则（纯逻辑，可单测）
│  ├─ sim_clock.*                    模拟时钟（纯逻辑）
│  ├─ quad_decode.*                  编码器正交解码表（纯逻辑）
│  ├─ settings_store.*               EEPROM 编解码 + CRC（纯逻辑）
│  ├─ bt_protocol.*                  蓝牙文本协议（纯逻辑）
│  ├─ ui_menu.*                      编码器设置界面状态机（纯逻辑）
│  ├─ fmtstr.h / flashstr.h          无分配字符串拼装 / Flash 常量封装
│  ├─ encoder.* light_sensor.* seg7_tm1637.* seg7_glyph.h
│  ├─ oled_ssd1306.* oled_font.h oled_view.*
│  ├─ buzzer.* bt_link.*
│  └─ hex/                           编译产物：可直接 avrdude 烧写的 .hex
├─ tests/                            ← 宿主机单元测试（g++，无需硬件）
│  ├─ test_*.cpp                     7 个测试套件
│  ├─ test_util.h                    断言框架
│  └─ run_tests.ps1                  一键编译 + 运行
├─ android/                          ← 手机端（经典蓝牙 SPP）
│  ├─ app/src/main/...               Java 源码 + 布局 + 图标 + 清单
│  ├─ app/build.gradle.kts 等        Android Studio 工程配置
│  └─ dist/ClassroomLamp-1.0-debug.apk  ← 可直接安装的 APK
├─ docs/
│  ├─ 接线表.md                       逐引脚接线 + 电平/供电注意事项
│  ├─ 系统设计与控制逻辑.md            架构、状态机、真值表、协议、EEPROM、时序
│  ├─ 演示脚本.md                      5 分钟验收流程（含排查表）
│  ├─ 编译报告.txt                    固件编译资源占用（脚本生成）
│  └─ images/                         系统框图 / 接线图 / 状态机 / OLED 界面示意
└─ tools/
   ├─ bin/arduino-cli.exe             便携版编译工具（安装脚本会生成）
   ├─ install_arduino_cli.ps1         安装便携版 arduino-cli + AVR 内核
   ├─ build_firmware.ps1              编译固件 + 生成编译报告 + 复制 hex
   ├─ build_android.ps1               不装 Android Studio 直接出 APK
   ├─ verify_consistency.ps1          引脚/协议/默认值一致性检查
   ├─ gen_diagrams.py                 生成文档插图（Pillow）
   └─ gen_icon.py                     生成 App 图标
```

> `.cache/` 是构建缓存（约 330 MB，主要是 AVR 工具链），已在 `.gitignore` 中；
> 删掉后重新运行 `tools/install_arduino_cli.ps1` 即可恢复，不影响交付物。

---

## 3. 硬件清单（BOM）

| # | 器件 | 规格 | 数量 | 参考价 |
|---|---|---|---|---|
| 1 | 主控 | Arduino Uno R3 | 1 | ¥25 |
| 2 | 光照 | 光敏传感器模块（LM393，4 脚 AO/DO/VCC/GND） | 1 | ¥2 |
| 3 | 显示 | 0.96" OLED，SSD1306，128×64，I2C（0x3C/0x3D） | 1 | ¥10 |
| 4 | 数码管 | TM1637 四位数码管模块（VCC/GND/CLK/DIO） | 1 | ¥4 |
| 5 | 输入 | EC11 旋转编码器（A/B/C/VCC/GND，**无按键**） | 1 | ¥3 |
| 6 | 输入 | 独立轻触按键（接 D4，内部上拉，无需电阻） | 1 | ¥0.2 |
| 7 | 灯 | 5 mm 高亮 LED + 220 Ω 限流电阻 | 1 套 | ¥1 |
| 8 | 声音 | 蜂鸣器模块（3 脚 I/O/GND/VCC，有源或无源均可） | 1 | ¥2 |
| 9 | 蓝牙 | JDY-31-SPP（经典蓝牙 SPP，默认 9600 8N1，PIN 1234，默认名 `JDY-31-SPP`） | 1 | ¥15 |
| 10 | 电平 | 1 kΩ + 2 kΩ 电阻（JDY-31 RXD 分压） | 各 1 | ¥0.5 |
| 11 | 其他 | 面包板、杜邦线、USB 数据线 | — | ¥15 |

> 全部 5 V 供电、共地；总电流 < 180 mA，Uno 的 5V 引脚足够。
> JDY-31 的 RXD 是 3.3 V 逻辑，**必须**用 1 kΩ/2 kΩ 分压后再接；供电按模块标注：
> 裸模块 3.3 V（Uno 的 3.3V 引脚），带稳压的成品板通常标 3.6–6 V 可接 5 V（详见接线表）。
> 光敏模块、蜂鸣器模块的两种常见变体各有一个 `config.h` 开关，见 §9 常见问题。

---

## 4. 引脚速查

| 功能 | 引脚 | 宏 |
|---|---|---|
| 光敏模块 AO | A0 | `PIN_LIGHT`（DO 悬空不用） |
| OLED SDA / SCL | A4 / A5 | 硬件 I2C |
| 编码器 A / B | D2 / D3 | `PIN_ENC_A/B`（编码器无按键） |
| 独立按键（短按翻页 / 长按保存） | D4 | `PIN_ENC_SW` |
| TM1637 CLK / DIO | D5 / D6 | `PIN_SEG_CLK/DIO` |
| 蜂鸣器模块 I/O | D7 | `PIN_BUZZER` |
| 模拟灯 LED | D9 | `PIN_LAMP` |
| JDY-31 TXD → Uno | D10 | `PIN_BT_RX` |
| Uno → JDY-31 RXD | D11 | `PIN_BT_TX`（经 1k/2k 分压） |
| USB 调试串口 | D0/D1 | 115200 |
| 预留 | D8（外加 D12/D13/A1/A2/A3） | 继电器、人体红外等扩展 |

完整接线、器件朝向与常见接错后果见 [`docs/接线表.md`](docs/接线表.md)。

完整接线、器件朝向与常见接错后果见 [`docs/接线表.md`](docs/接线表.md)。

---

## 5. 快速开始

### 5.1 烧录固件（两种方式，任选其一）

**方式 A：Arduino IDE（推荐给第一次上手）**

1. 安装 [Arduino IDE 2.x](https://www.arduino.cc/en/software)；
2. 打开 `firmware/ClassroomLightController/ClassroomLightController.ino`；
3. 开发板选 **Arduino Uno**，端口选对应 COM 口，点“上传”；
4. **不需要安装任何第三方库**（OLED/数码管驱动都是工程自带）。

**方式 B：命令行（本仓库已实测）**

```powershell
powershell -ExecutionPolicy Bypass -File tools\install_arduino_cli.ps1   # 仅首次
powershell -ExecutionPolicy Bypass -File tools\build_firmware.ps1         # 编译 + 生成报告
```

`build_firmware.ps1` 会把源码复制到 `%TEMP%\clroom-build`（纯 ASCII 路径）再编译，
避免中文/空格路径导致 avr-gcc 报错；同时把 hex 复制到 `firmware/hex/`，
可用 `avrdude` 直接烧写。

### 5.2 安装手机 App

1. 把 `android/dist/ClassroomLamp-1.0-debug.apk` 传到手机（微信/QQ/数据线均可）；
2. 点击安装，允许“安装未知来源应用”；
3. 手机系统蓝牙里搜索并配对 `JDY-31-SPP`（默认名，PIN `1234`）；
4. 打开 App → 「选择已配对设备」→ 选 `JDY-31-SPP` → 看到“已连接”即可操作。

> 说明：JDY-31-SPP 是**经典蓝牙串口（SSP/SPP）**，不是 BLE，且**不支持苹果设备**。
> 浏览器 Web Bluetooth、iOS 都无法直接连接；请用本 App，或安卓手机上的
> “蓝牙串口助手”类 App。即使不装 App，用任意串口终端 App 发文本命令（见 §7）也能完整控制。
> 模块默认会在串口打印 `CONNECTED` 等状态提示，固件已自动忽略，不会误回 ERR。

---

## 6. 使用方法

### 6.1 旋钮与按键

> 你的编码器是 5 脚（A/B/C/VCC/GND）**没有按键**，所以另配了一个独立轻触按键接 D4；
> 下表的“短按/长按”都指这个按键。

| 操作 | 运行页（RUN） | 设置页 |
|---|---|---|
| 旋转 | 调整当前模拟时间：±1 分钟/格，快速旋转 ±5 分钟 | 修改当前字段（时 0–23、分 0–59 自动回绕） |
| 短按 | 进入设置页第 1 个字段 | 跳到下一个字段（10 个字段后回到运行页） |
| 长按 ≥0.8 s | 切换控制模式：自动 → 强制开 → 强制关 → 自动 | 有改动则写入 EEPROM，并回到运行页 |

设置字段顺序：`TIME HOUR → TIME MIN → P1 ON HOUR → P1 ON MIN → P1 OFF HOUR → P1 OFF MIN → P2 ON HOUR → P2 ON MIN → P2 OFF HOUR → P2 OFF MIN → RUN`。

### 6.2 OLED 运行页

```
AUTO            LAMP      ← 控制模式 | 灯标签
08:30            ON       ← 大字号时间 | 大字号灯态
DARK  L=312          x30  ← 昼夜 + 光照 ADC 值 | 时间倍速
P1 08:00-12:00            ← 时段 1
P2 14:00-18:00            ← 时段 2
CLICK=SET HOLD=MODE       ← 操作提示
BT:OK            SELF OK  ← 蓝牙在线 | 自检结果
```

- 光照传感器没接好时显示 `NO SENSOR!`，此时控制退化为“只按时段点灯”，仍可演示；
- 自检有异常时底行显示 `SELF ERR`（哪一路异常对照 §9 排查）。

### 6.3 数码管

- 运行页显示 `HH:MM`，冒号 0.5 s 闪烁表示时钟在走；
- 设置页显示 `--` + 两位被编辑数值（随冒号闪烁，避免误读）；
- 开灯时亮度 7，关灯时亮度 4（省电，也能一眼看出灯态）。

### 6.4 蜂鸣器

每次灯的开关状态变化响 60 ms；可用蓝牙命令 `BEEP=0` 关闭（`BEEP=1` 打开）。

---

## 7. 蓝牙协议（所有命令大小写不敏感，行尾 `\r` 或 `\n`）

| 手机 → 板子 | 作用 | 板子典型回复 |
|---|---|---|
| `ON` / `OFF` / `AUTO` | 强制开 / 强制关 / 回自动 | `OK ON` |
| `STATUS` 或 `?` | 查询状态 | `STATUS time=08:30 mode=AUTO ...` |
| `TIME=HH:MM` | 设定模拟时间 | `OK TIME` |
| `P1=HH:MM-HH:MM` | 设定时段 1（`P2=` 同理） | `OK P1` |
| `TH=0..1023` | 黑天判定阈值（越大越“不容易认为天黑”） | `OK TH` |
| `SPD=1..300` | 模拟时间倍速 | `OK SPD` |
| `BEEP=0/1` | 关/开开关灯提示音 | `OK BEEP` |
| `SAVE` | 立即写 EEPROM | `OK SAVE` |
| `RESET` | 恢复出厂默认并保存 | `OK RESET` |
| `VER` / `HELP` | 版本 / 命令表 | `OK VER ...` |

板子主动上报：

- 每秒一条 `STATUS`（仅在链路在线时，20 s 无收包视为离线）；
- 灯状态变化时推送 `EVT lamp=ON reason=auto`（`reason` 为 `auto` / `manual` / `boot`）；
- 链路空闲 2 s 后首次收到数据时回 `HELLO CLSRM-CTRL v1.0`。

示例会话：

```
→ STATUS
← STATUS time=08:30 mode=AUTO light=312 dark=1 lamp=ON p1=08:00-12:00 p2=14:00-18:00 th=300 spd=30
→ OFF
← OK OFF
← EVT lamp=OFF reason=manual
→ P1=07:30-11:45
← OK P1
```

---

## 8. 手机 App 说明

- 界面分 7 个区块：连接、灯控制、实时状态、时间、时间段、阈值与倍速、通信日志；
- 每 5 s 自动发一次 `STATUS` 保活；12 s 无应答会在顶部提示“连接无响应”，可断开重连；
- 所有命令与应答都显示在日志区，答辩演示时可直接展示交互过程；
- 已适配 Android 12+ 的蓝牙运行时权限；旧系统（< 12）自动退化为定位权限；
- 没有第三方依赖，因此 APK 只有 29 KB。

**自己重新编译 App**（不装 Android Studio 也行，本机已实测）：

```powershell
powershell -ExecutionPolicy Bypass -File tools\build_android.ps1
```

脚本会依次调用 SDK 自带的 `aapt2 → javac → d8 → zipalign → apksigner`，
产物在 `android/dist/`。也可以用 Android Studio 直接打开 `android/` 目录（标准 Gradle 工程）。

---

## 9. 常见问题排查

| 现象 | 可能原因 | 处理 |
|---|---|---|
| OLED 全黑 | I2C 接反/未上拉/地址不是 0x3C | 检查 A4/A5，代码会自动探测 0x3C/0x3D；换模块试试 |
| 数码管不亮 | CLK/DIO 接反、模块供电 | D5=CLK、D6=DIO，5V 供电 |
| 灯一直不亮 | 光照阈值不合适 / 不在时段内 / 被强制关 | 看 OLED 的 `DARK`/`L` 值和 `AUTO` 字样；旋钮把时间调到时段内 |
| 灯白天也亮 | 光敏被遮挡或阈值太小 | 手遮住再松开看 `L=` 变化；用 `TH=` 调阈值（默认 300） |
| 遮光时 `L=` 反而变大 | 光敏模块方向与你相反 | 本项目默认按“越亮数值越小”的模块设为 `LIGHT_ADC_INVERT = 1`；若你的模块相反，把它改回 `0` 重新烧录 |
| 全黑/强光时误报 `NO SENSOR!` | 模块输出顶到量程两端，被当成短路 | 默认已关闭该误判（`LIGHT_FAULT_ENABLE = 0`）；只有裸光敏分压才建议开 |
| 蜂鸣器不响 / 只有“嗒”声 | 无源模块当成有源用 | 把 `config.h` 的 `BUZZER_PASSIVE` 改成 `1`，重新烧录 |
| 蜂鸣器一直响 | I/O 接到了 VCC | I/O 只接 D7 |
| 编码器跳步/无反应 | A/B 相接反或 C 没接 GND | A=D2、B=D3、C=GND，内部上拉无需外接电阻 |
| 按键没反应/乱跳 | 按键两端接错或没接地 | 一端 D4、一端 GND；按下时 D4 应为低 |
| JDY-31 连不上 | 未配对 / 波特率不是 9600 / RXD 没分压 / 供电不对 | 先在系统蓝牙里配对（PIN 1234）；RXD 经 1k/2k 分压；供电按模块标注；共地 |
| App 提示“未连接” | 没点设备 / 权限被拒 | 首页选择设备；在系统设置里给 App 蓝牙权限 |
| 断电后设置丢失 | 长按保存前直接断电 | 设置页长按（或用 `SAVE` 命令）落盘后再断电 |
| 串口看不到日志 | 波特率不对 | USB 串口固定 115200 |

---

## 10. 已验证的内容（可复现）

```powershell
# 1) 纯逻辑单元测试（无需硬件）
powershell -ExecutionPolicy Bypass -File tests\run_tests.ps1
#    → 7 个套件 / 279 条断言全部通过（约 2 秒）

# 2) 固件编译（Arduino Uno）
powershell -ExecutionPolicy Bypass -File tools\build_firmware.ps1
#    → Flash 17 710 字节(54%) / RAM 1 129 字节(55%)，无低内存告警
#    → 报告写入 docs\编译报告.txt，hex 导出到 firmware\hex\
#    → 另外验证了 BUZZER_PASSIVE=1 + LIGHT_ADC_INVERT=1 的组合也能编译（56%/55%）

# 3) APK 构建 + 签名校验（不依赖 Android Studio / Gradle）
powershell -ExecutionPolicy Bypass -File tools\build_android.ps1
#    → android/dist/ClassroomLamp-1.0-debug.apk（28.5 KB，apksigner verify 通过）

# 4) 引脚 / 协议 / 默认值一致性检查
powershell -ExecutionPolicy Bypass -File tools\verify_consistency.ps1
#    → 全部检查项通过
```

> 标准 Gradle 工程也实测可用（`android/gradlew.bat assembleDebug` 构建成功，
> 产物 `android/app/build/outputs/apk/debug/app-debug.apk`）；
> 但命令行出包走的是 `tools\build_android.ps1` 的 SDK 工具链，不依赖 Gradle 与网络。
> 注意本仓库位于中文路径下，AGP 需要 `android.overridePathCheck=true`（已写进 `gradle.properties`）。

> 说明：本仓库在无实物硬件的环境下完成“编译 + 单元测试 + APK 构建 + 一致性检查”，
> 真机行为请按 [`docs/演示脚本.md`](docs/演示脚本.md) 逐条验收；
> 演示脚本里为每一步都写了“预期现象”和“不符时怎么查”。

---

## 11. 设计取舍（答辩常问）

1. **为什么不用 RTC？** 课堂演示只需要体现“按时段控制”，用倍速模拟时钟可以在 30 秒内看完一整天，
   比等真实时间更直观；需要真实时钟时加 DS3231 即可（`sim_clock` 换实现，控制层不用改）。
2. **为什么自己写 OLED/数码管驱动？** Uno 只有 2 KB RAM。Adafruit_SSD1306 需要 1 KB 显存，
   加上 GFX 库约 8 KB Flash，实测会到 Flash 88% / RAM 80%（触发低内存警告）。
   改为“按页拼装 + 脏标记发送”的自写驱动后降到 54% / 55%，且去掉第三方库依赖，环境更好复现。
   顺带解决了刷新体验：**只有内容变化的页才发 I2C**，稳态下每秒只刷 1~2 页（几毫秒），
   不会出现整屏清空再重画的闪烁，也不会每帧阻塞几十毫秒拖慢按键响应。
3. **为什么用文本协议而不是二进制/JSON？** 手机和串口助手都能直接发，出错也看得懂；
   解析代码在单片机侧只有几百字节。
4. **为什么两段工作时间？** 真实教室中午通常关灯，两段能体现“午休节能”，
   而控制代码只多一个数组循环。
5. **可靠性怎么保证？** 纯逻辑（时段、滞回、协议、EEPROM 编解码）全部拆出来在 PC 上单测；
   硬件相关集中到 `config.h` 与三个驱动文件；EEPROM 带版本号 + CRC，损坏自动回默认值。

## 12. 可扩展方向

- 接 RTC（DS3231）用真实时间；
- 接 BH1750 用真实照度（lux）替代 ADC 阈值；
- 用继电器/MOS 管驱动真实灯管或灯带（D8 预留，PWM 调光可用 D9）；
- 加人体红外（HC-SR501）实现“无人延时关灯”；
- 多教室组网（RS485/ESP8266）与用电量统计。

---

## 13. 许可与致谢

- 本项目代码可自由用于课程设计、教学与二次开发。
- `firmware/ClassroomLightController/oled_font.h` 的 5×7 点阵字库取自
  [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library)（BSD 许可）的可打印 ASCII 部分。
