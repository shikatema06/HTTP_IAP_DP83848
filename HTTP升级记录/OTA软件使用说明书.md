# PC 端升级工具使用说明

> 所属工程：`C:\ST_project\DP83848_IAP_HTTP`
> 更新日期：2026-08-13
> 适用范围：DP83848 IAP Bootloader（TFTP 通道）在线升级

---

## 1. 工具清单

| 文件 | 类型 | 位置 |
|---|---|---|
| `onekey_upgrade.py` | 命令行脚本（纯 Python 标准库） | 新工程 `scripts/`、源工程 `tools/` |
| `DP83848_Upgrade.exe` | 命令行版（单文件 exe，免装 Python） | 新工程 `scripts/release/`、源工程 `tools/` |
| `onekey_upgrade_gui.py` | 图形界面脚本（tkinter） | 新工程 `scripts/` |
| `三探头测试软件.exe` | 图形界面版：**IP 配置 + 固件升级** 一体化（单文件 exe，免装 Python） | 新工程 `scripts/release/`、源工程 `tools/` |

> exe 由 PyInstaller 打包，产线电脑**无需安装 Python**。

---

## 2. 背景：固件链接地址与 spare 槽匹配（务必理解）

Bootloader 的 TFTP 会把上传固件写入 **spare 槽**（active 槽的另一边）：

| 板子 active 槽 | 写入位置（spare） | 需上传的固件 |
|---|---|---|
| Slot A | Slot B = 0x08060000 | 链接到 0x0806xxxx 的固件（Slot B 版） |
| Slot B | Slot A = 0x08010000 | 链接到 0x0801xxxx 的固件（Slot A 版） |

- 固件镜像的链接地址是**编译时定死**的，Bootloader 收到文件后不做重定位。
- 若固件链接地址 ≠ spare 槽地址，升级后启动会跳转错乱。
- 工具会自动解析固件链接槽并校验，**不匹配会拒绝上传**（防呆）。

---

## 3. 命令行版使用

```powershell
# 产线推荐：显式指定目标 spare 槽（板子 active=A → spare=B）
DP83848_Upgrade.exe --firmware app_b.bin --slot B

# 修改设备 IP
DP83848_Upgrade.exe --firmware app_b.bin --slot B --ip 172.16.1.69

# 自动模式（需板子跑支持 Active slot 查询的固件）
DP83848_Upgrade.exe --firmware app_b.bin --slot auto
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `--firmware` | 固件 `.bin` 路径（必填） | — |
| `--ip` | 设备 IP | `172.16.1.69` |
| `--slot` | 目标 spare 槽：`auto` / `A` / `B` | `auto` |
| `--wait` | 发 `0x0C` 后等待 Bootloader 初始化秒数 | `5` |
| `--tftp-retries` | TFTP 每块重试次数 | `5` |

Python 版用法相同（`python onekey_upgrade.py ...`）。

### 工作流程（自动完成）

1. 解析固件链接槽（读向量表 `Reset_Handler`）→ 判定 Slot A/B
2. 确定目标 spare 槽（`--slot auto` 时连 TCP 1030 发 `0x07` 查询）
3. 校验 固件链接槽 == spare 槽，不匹配立即拒绝
4. 发 `ENTER_BOOTLOADER(0x0C)` → 设备复位进 Bootloader
5. TFTP 上传（自动附加 4 字节 CRC32 尾部，与板内 `crc32_calc` 一致）
6. 设备校验 CRC → `iap_slot_commit` → 复位运行新固件

---

## 4. GUI 版使用（产线推荐，无需命令行）

1. 双击 `三探头测试软件.exe`
2. 填写/确认：
   - **设备 IP**：默认 `172.16.1.69`
   - **固件文件**：点「浏览…」选择 `.bin`
   - **目标槽**：默认「自动」；旧固件（不支持槽查询）时手动选 Slot A / B
3. 点「开始升级」
4. 窗口内实时显示日志（槽解析、CRC、TFTP 进度），完成/失败弹窗提示

> 首次启动 exe 需解压到临时目录，约 2~3 秒出窗口，属正常。

---

## 4.1 GUI「IP 配置」页（IP 切换功能）

GUI 采用**两个标签页**：`IP 配置` + `固件升级`。

「IP 配置」页功能：

| 操作 | 说明 |
|---|---|
| 连接 IP + 「查询列表」 | 发 `0x09` 查询设备 Flash 中的 8 组 IP 列表，显示序号 / IP / 状态（当前 active 高亮） |
| 「切换到此 IP」 | 选中一行 → 发 `0x0A` 切换 → **自动用新 IP 重连验证（最多重试 3 次，确认 active）** → **自动同步新 IP 到「固件升级」页** |
| 「恢复默认」 | 发 `0x0B` 切回 idx0 = `172.16.1.69`，自动重连验证并同步 |

**固件行为说明（重要）：**

- 设备收到 `0x0A`/`0x0B` 后，会**先回 ACK → 立即切换 IP → 关闭（RST）旧连接**，切换是即时生效的。
- 由于 ACK 与连接断开几乎同时发生，PC 端日志偶尔显示"超时/断连"**属正常现象**，不代表切换失败。
- **切换是否成功，一律以"用新 IP 重连验证到的 active"为准**（工具自动重试，无需人工判断）。

**注意事项：**
- 切换后设备 IP 立即变化（写 Flash），原连接关闭，工具会自动用新 IP 重连。
- **30s 配置窗口**：设备上电后 30 秒内固定使用 `172.16.1.69`（idx0），之后才切换到 Flash 保存的 active IP。若切换 IP 后设备被复位，30s 窗口内会先出现在 `172.16.1.69`，属正常现象。
- 目标 IP 网段必须与 PC 网卡同段（`172.16.x.x/24`），否则重连失败，提示后手动配置 PC 网卡。
- `valid=0` 或 `idx ≥ count` 的项固件会拒绝，请勿选择。
- IP 切换与固件升级相互独立：先在 IP 页切好地址，再到升级页直接升级即可（升级页 IP 已自动同步）。

固件侧命令（无需改动）：`0x09` 查列表 / `0x0A` 切换 / `0x0B` 恢复默认。

---

## 4.2 GUI「数据采集」页（三探头实时监控 + CSV）

GUI 第 3 个标签页「数据采集」，集成了单板 0x05 采集 / 0x06 停止 / 0x07 版本号功能。

| 操作 | 说明 |
|---|---|
| 读版本号 | 发 `0x07`，显示版本号 + Active IP + Active slot |
| 开始采集 | 发 `0x05`，设备启动 200µs 定时采样并持续推送数据帧 |
| 停止采集 | 发 `0x06`，设备停止采样（关闭窗口时自动停止） |
| 保存 CSV | 勾选后选路径，采集时按所选策略写入 CSV 文件 |

**显示与坐标轴：**
- **Y 轴比例**：`自动`（默认，按三通道数据 min/max 动态缩放并平滑）或 `固定`（手动输入范围，如 0~65535）
- 波形 Canvas 带 Y 轴刻度/网格线 + X 轴点序号刻度（窗口最近 1000 点 ≈ 1s）
- 曲线颜色：红=探头1 / 绿=探头2 / 蓝=探头3

**噪声监测（实时统计，每帧 80 点计算）：**
- 每通道显示：**均值**（直流分量）、**σ 标准差**（噪声水平）、**峰峰值 Pk-Pk**（幅值噪声）
- 下方窄 Canvas 绘制三通道 **σ 趋势曲线**（滚动保留最近 ~200 帧），Y 轴自动，左上角显示最大 σ

**数据帧格式（498 字节，TCP 流式）：**

```
[0:7]     帧头  02 01 25 31 32 33 34
[7:487]   数据  480B = 探头1(160B) | 探头2(160B) | 探头3(160B)
               每通道 80 点 × uint16(大端, ADC 原始值 0~65535)
[487:491] 保留  00 00 00 00
[491:493] 包序号 uint16 大端（每帧 +1）
[493]     校验  前 493B 的 8 位累加和
[494:498] 帧尾  AD DA DD AA
```

**丢帧检测**：按包序号连续性判断，不连续时把差值计入"丢帧 N"并在状态栏实时显示、结束日志汇总。固件双缓冲在上一帧未发出时会丢帧，属正常，丢帧计数供参考。

**CSV 保存策略（三种模式）：**

| 模式 | 每行内容 | 一周(约) | 适用场景 |
|---|---|---|---|
| 原始全量 | `timestamp, pkg, ch1[0..79], ch2[0..79], ch3[0..79]`（242 列） | ~10.6 GB | 短时详细分析 |
| 每帧首点 | `timestamp, pkg, ch1, ch2, ch3`（5 列，12.5 Hz） | ~287 MB | 中等时长 |
| **间隔统计（推荐）** | `timestamp, ch1_avg,min,max, ch2_avg,min,max, ch3_avg,min,max`（10 列） | **~4 MB**（10s 间隔） | **长期监测（一周）** |

- 间隔下拉：`1s / 10s / 60s`，仅间隔统计模式生效
- 间隔统计对窗口内所有帧做 sum/min/max 聚合，写 avg/min/max，体积最小且信息量大（可直接做噪声/漂移分析）

**采集速率**：200µs×5 平均 = 1ms/点 → 80ms/帧 → 约 **12.5 帧/秒**（原始全量约 6 KB/s）。

> 数据为 ADC 16 位原始值（0~65535）。如需电压换算（ADS8354 ±2.5V 量程），可在分析时按 `V = (raw-32768)/32768 × 2.5` 换算，软件未内置换算系数。

---

## 5. 使 `--slot auto` 生效的固件改动（已完成）

App 固件新增 **Active slot 查询**（供工具自动判定 spare）：

| 文件 | 改动 |
|---|---|
| `Core/Inc/boot_request.h` | 新增共享宏 `BOOT_SLOT_ADDR` / `BOOT_SLOT_MAGIC` / `BOOT_SLOT_DECODE`（单一事实源） |
| `Bootloader/flash_if.h` | 删除重复的 `BOOT_SLOT_ADDR` 定义 |
| `Core/Src/tcp_echoserver.c` | 新增 `tcp_echoserver_active_slot()`；`0x07` 和 `ver` 响应输出 `Active slot: A/B` |

已重新生成固件：`C:\ST_project\DP83848\test_app_v2.bin`（链接 Slot A）。

**启用 auto 模式的第 1 步（只需一次）**：烧录一次支持槽查询的新 App：

```powershell
STM32_Programmer_CLI -c port=SWD -w C:\ST_project\DP83848\test_app_v2.bin 0x08010000 -v -rst
```

> 布局调整提醒：新工程未来把 Boot 区扩到 128KB 时，只需同步修改
> `boot_request.h` 中的 `BOOT_SLOT_ADDR`（0x0800FFFC → 0x0801FFFC），Boot 与 App 自动一致。

---

## 6. 产线部署建议（FAB 免装 Python）

1. 把 `三探头测试软件.exe` 拷贝到产线电脑，**双击即用**。
2. 升级链路为**局域网直连**（网线/小交换机），不需要外网。
3. 完全离线环境（无网络）时改用烧录器直烧：
   ```powershell
   STM32_Programmer_CLI -c port=SWD -w test_app_v2.bin 0x08010000 -v -rst
   ```

---

## 7. 常见问题

| 现象 | 原因 / 处理 |
|---|---|
| `No such file or directory: 'xxx.bin'` | 固件路径不对，用完整路径 |
| `无法将 "DP83848_Upgrade.exe" 项识别为...` | exe 不在当前目录 / PATH，用完整路径或 `cd` 到 exe 目录 |
| auto 模式提示"无法查询 active 槽" | 板子跑的是旧固件（无槽查询），改用 `--slot A/B` 显式指定；或先烧 `test_app_v2.bin` |
| `WRQ 无响应（Bootloader 不在 IAP / 网络不通?）` | 设备未进入 IAP 模式：确认已发过 `0x0C`（App 在线时自动发）；检查网线/IP/防火墙 |
| 固件链接槽与 spare 槽不匹配被拒 | 换用链接到 spare 槽的固件版本，或改选目标槽 |
| 升级后启动失败/跑旧版本 | 固件链接地址与写入槽不匹配（上传了错误槽的固件），工具校验可避免 |
| IP 切换后重连验证失败 | PC 网卡未配置目标网段（如切到 172.16.69.1 需 PC 网卡配 172.16.69.x/24）；或设备复位处于 30s 窗口期（窗口内在 172.16.1.69），稍后重试 |
| IP 切换日志显示"超时/断连" | 固件回 ACK 后立即切 IP 并 RST 旧连接，属正常现象；是否成功以新 IP 重连验证到的 active 为准 |
| 「查询列表」无响应 | 设备 IP 不在线/网段不通；确认连接 IP 填的是设备当前 IP（可能已被切换过） |

---

## 8. 相关文件

- 升级工具源码：`scripts/onekey_upgrade.py`、`scripts/onekey_upgrade_gui.py`
- 打包产物：`scripts/release/DP83848_Upgrade.exe`、`scripts/release/三探头测试软件.exe`
- 改造总计划：`HTTP升级记录/TFTP转HTTP改造计划.md`
