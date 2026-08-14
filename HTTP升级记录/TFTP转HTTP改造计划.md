# TFTP → HTTP 改造计划（IAP Bootloader 升级通道切换）

> 所属工程：`C:\ST_project\DP83848_IAP_HTTP`
> 创建日期：2026-08-13
> 状态：计划（未实施）

---

## 0. 修订记录

### 2026-08-13 可行性评估后修订

经对工程代码逐项核实（实测数据、宏定义、ST 参考代码、升级状态机），对原计划做如下修订：

1. **flag 区选址变更（关键）**：原计划迁至 sector 4 末尾（0x0801FFD0+）不可行——`iap_slot.c` 的 `meta_commit()` 每次更新 meta 都会**整扇区擦除** flag 所在扇区，而 HTTP Boot ~70KB 代码必然溢出到 sector 4，擦除会自毁 Boot 代码。现改为迁至 **sector 10 末尾**（原 Reserved，无任何代码/数据引用），详见 §3。
2. **§2.1 实测数据更正**：当前 FLASH 占用实测 48 972 B（99.65%，余量仅 172 B），非原记录的 46 856 B（95.3%）。
3. **§4.1 清单修正**：`BOOT_SLOT_ADDR` 实际定义在 `flash_if.h`（非 `iap_slot.h`）；`flash_if.c` 移入"需改动"（加擦除下界保护）。
4. **§4.2/§8 补充**：`USERID/PASSWORD/LOGIN_SIZE` 需新增定义；`sizestring` 缓冲放宽；首包最小长度累积。
5. **§6 S1 验收补充**：增加 App 0x0C 命令联调项。

---

## 1. 背景与目标

现有 IAP Bootloader 使用 **TFTP**（UDP 69，`Bootloader/tftp_server.c`）作为在线升级的数据传输通道，
PC 端通过 TFTP 客户端上传固件（`payload + 4 字节 CRC32`）完成升级。

本工程目标：**新建 HTTP 升级通道替代 TFTP**，具体约定：

1. **升级逻辑完全不动** —— CRC32 校验、惰性逐扇区擦除、A/B 槽提交（`iap_slot_mark_new` + `iap_slot_commit`）、
   `NVIC_SystemReset` 复位等状态机与 TFTP 版逐字保留，仅替换"数据包从哪里来"。
2. **传输途径 TFTP → HTTP** —— Bootloader 内嵌 HTTP 服务器（端口 80），支持**浏览器 multipart POST 上传**。
3. **完全移除 TFTP** —— 不再编译 `tftp_server.c`，Bootloader 仅保留 HTTP 一个升级通道。
4. **镜像格式不变** —— 上传文件仍为 `固件 payload + 4 字节 CRC32 尾部`，PC 端生成脚本可复用。

已确认的交互方案：

- 浏览器访问 `http://172.16.1.69`（Entry IP）→ 登录页 → 选择固件 `.bin` 上传 → 设备校验/提交/复位。
- 参考 ST 官方代码：`STM32F4x7_ETH_IAP_V1.0.0/Project/src/httpserver.c`、`fsdata.c`（已复制到本工程）。

---

## 2. Flash 容量分析（关键约束）

### 2.1 当前 TFTP Bootloader 占用（实测）

| 项目 | 数值 |
|---|---|
| Boot 链接脚本 FLASH 上限 | **48 KB**（sector 0-2，`STM32F407XX_BOOT.ld`） |
| 当前 FLASH 占用 | 48 972 B / 49 152 B = **99.65%**（实测：.isr_vector 392 + .text 42 352 + .rodata 6 052 + .ARM 8 + .init/.fini_array 8 + .data 160） |
| 当前 `.bin` 大小 | 48 980 B |
| 其中 `tftp_server.c`（-Os） | 772 B |
| 当前 RAM 占用 | 34 504 B / 128 KB = 26.3%（.data 160 + .bss 32 804 + heap/stack 1 540） |

> 剩余空间仅 **172 B**，已顶到天花板——任何小改动都会先爆仓，S1 布局调整必须先于一切。

### 2.2 HTTP 改造的代码增量估算

数据来源：App 工程内 LwIP 2.1.2 各模块 `.o` 实测（-O0）+ ST 官方 IAR 工程 map 参考 + -Os 换算。

| 组件 | 增量估算 | 依据 |
|---|---|---|
| TCP 协议栈（`tcp.c`+`tcp_in.c`+`tcp_out.c`） | **+15.5 ~ 16.5 KB** | App -O0 实测 28.7 KB；-Os 按 50~60% 折算；ST 官方 IAR 参考 ≈ 10.9 KB |
| `http_server.c`（multipart 解析，去 LCD） | +3.0 ~ 3.5 KB | ST 官方 `.text` 2.37 KB（IAR）+ 状态机增量 |
| `fsdata.c`（4 个 HTML 页面） | +3.2 KB | ST 官方 `.rodata` 实测 |
| nano `sprintf` 依赖 | +1.0 ~ 1.5 KB | Boot 链接已含 `--specs=nano.specs` |
| TCP 配置表 / memp 池杂项 | +0.5 KB | — |
| 移除 `tftp_server.c` | **−0.75 KB** | 实测 |
| **净增量合计** | **≈ +22 ~ 24 KB** | — |
| **HTTP Boot 总量估算** | **≈ 69 ~ 71 KB** | 47.1 KB（48 200 B，去 TFTP）+ 增量 |

### 2.3 结论：48KB 不够，必须扩展 Boot 区

| Boot 区方案 | 容量 | 结论 |
|---|---|---|
| 保持 48 KB（sector 0-2） | 49 152 B | ❌ 差 ~20 KB |
| 扩到 64 KB（sector 0-3） | 65 536 B | ❌ 仍不够，且撞 sector 3 顶部 flag 区（0x0800FFD0+） |
| **扩到 128 KB（sector 0-4）** | 131 072 B | ✅ **采用**，利用率 ~55%，余量充足 |

RAM 同步核算：现有 33.7 KB + MEM_SIZE 扩容（6K→12K）+ TCP 收发缓冲（~12K）≈ **52 KB / 128 KB = 40%**，充足。

> 硬件为 STM32F407IGT6，Flash 1 MB，满足扩展需求。

---

## 3. 新 Flash 布局

```
0x08000000 ┌────────────────────────────────────────┐
           │ Bootloader 代码（sector 0-4, 实际 ~70KB） │  128KB 连续无孔洞
           │ （sector 0-3 各 16KB + sector 4 64KB）   │
0x08020000 ├════════════════════════════════════════╤══════════════
           │ Slot A（sector 5-6, 256KB）              │  ← App 起点移动
0x08060000 ├────────────────────────────────────────┤
           │ Slot B（sector 7-9, 384KB）              │  ← 不变
0x080C0000 ├────────────────────────────────────────┤
           │ 槽管理标志区（sector 10, 128KB）          │  ← 原 Reserved 改为 flag 区
           │ （擦除粒度 = 整扇区，禁止存放代码/数据）   │
0x080DFFD0 │  slot A meta (16B) / slot B meta (16B)  │  ← flag 置于扇区末尾
0x080DFFF8 │  boot_request (4B)                      │
0x080DFFFC │  boot_slot (4B)                         │
0x080E0000 ├────────────────────────────────────────┤
           │ net_config（sector 11, 128KB）           │  ← 不变（禁止擦除）
0x08100000 └────────────────────────────────────────┘
```

> **为什么 flag 区不能在 sector 4 末尾（已废弃的原方案）：**
> `iap_slot.c` 的 `meta_commit()` 每次更新 meta（`iap_slot_mark_new` / `iap_slot_commit` /
> rollback / init 修复均经此路径）都会 `FLASH_If_Erase_Sector(FLAG_SECTOR_START_ADDR)`
> **整扇区擦除** flag 所在扇区，再重写两个 meta + boot_slot。HTTP Boot ~70KB 代码必然溢出到
> sector 4（0x08010000 起约 6KB+），若 flag 置于 sector 4 末尾，升级收尾的 `iap_slot_mark_new()`
> 会把正在运行的 Boot 代码尾部连同 flag 区一起擦除 → 复位后执行到已擦除区域 → 变砖（只能 SWD 救回）。
> **flag 区必须位于无任何代码的独立扇区**，全片唯一候选是 sector 10（原 Reserved）。
> 代价：128KB 扇区擦除约 1~2s × 2 次/升级（mark_new + commit），可接受；Reserved 区取消。

**flag 区地址迁移对照：**

| 符号 | 原地址（sector 3 末尾） | ~~废弃方案（sector 4 末尾）~~ | 新地址（sector 10 末尾） |
|---|---|---|---|
| `SLOT_A_META_ADDR` | 0x0800FFD0 | ~~0x0801FFD0~~ | **0x080DFFD0** |
| `SLOT_B_META_ADDR` | 0x0800FFE0 | ~~0x0801FFE0~~ | **0x080DFFE0** |
| `BOOT_REQUEST_ADDR` | 0x0800FFF8 | ~~0x0801FFF8~~ | **0x080DFFF8** |
| `BOOT_SLOT_ADDR` | 0x0800FFFC | ~~0x0801FFFC~~ | **0x080DFFFC** |

> 新地址保持"扇区末尾"布局风格，低 16 位偏移与旧地址完全相同（0xFFD0/0xFFE0/0xFFF8/0xFFFC），
> 仅扇区基址由 0x0800xxxx → 0x080Dxxxx，新旧对照直观。

---

## 4. 改造范围与文件清单

### 4.1 Flash 布局相关（先改，独立可验证）

| 文件 | 改动 |
|---|---|
| `Bootloader/STM32F407XX_BOOT.ld` | FLASH LENGTH **48K → 128K** |
| `Bootloader/flash_if.h` | `BOOTLOADER_SIZE`→128K；`USER_FLASH_FIRST_PAGE_ADDR`→0x08020000；`SLOT_A_START_ADDR`→0x08020000；`SLOT_A_SIZE`→256K；`FLAG_SECTOR_START_ADDR`→**0x080C0000**、`FLAG_SECTOR_END_ADDR`→**0x080E0000**；`BOOT_SLOT_ADDR`→**0x080DFFFC**（注意：此宏定义在 `flash_if.h:27`，不在 `iap_slot.h`） |
| `Core/Inc/boot_request.h` | `BOOT_REQUEST_ADDR` 0x0800FFF8 → **0x080DFFF8** |
| `Bootloader/iap_slot.h` | `SLOT_A_META_ADDR`→**0x080DFFD0**；`SLOT_B_META_ADDR`→**0x080DFFE0** |
| `Bootloader/flash_if.c` | `FLASH_If_Erase_Sector()` 增加**擦除下界保护**：地址 `< USER_FLASH_FIRST_PAGE_ADDR` 且不在 flag 扇区 [0x080C0000, 0x080E0000) 内时拒绝擦除（落实 §8 风险 #6，防止误擦 Boot 代码区） |
| `STM32F407XX_APP.ld` | FLASH ORIGIN 0x08010000 → **0x08020000**，LENGTH 320K → **256K** |
| `STM32F407XX_SLOT_A.ld` | 同上 |
| `STM32F407XX_SLOT_B.ld` | **不变**（0x08060000, 384K） |
| `IAP_Flash_Layout.md` | 同步更新布局图（顺带修正 §1 芯片型号笔误：STM32F407VG → IGT6） |

**无需改动**（已核实）：

- `Bootloader/flash_if.c` 的 `FLASH_Get_Sector()` —— 通用地址映射，与布局无关（0x080DFFD0 自动映射到 FLASH_SECTOR_10）
- `Bootloader/iap_slot.c` 的 `meta_commit()` —— 擦除目标由 `FLAG_SECTOR_START_ADDR` 宏决定，逻辑零改动（这正是 flag 区可以安全迁移的前提）
- `Core/Src/main.c` 的 App VTOR —— `SCB->VTOR = (uint32_t)g_pfnVectors`，跟随链接地址自动适配
- `Core/Src/net_config.c` —— 仅引用 0x080E0000 / FLASH_SECTOR_11，不受影响
- `Core/Src/tcp_echoserver.c` —— 通过宏引用 `BOOT_REQUEST_ADDR`，自动适配
- `Bootloader/bootloader_main.c` 的 `jump_to_app()` —— 用 `iap_slot_start_addr()` 动态取地址

### 4.2 Bootloader HTTP 移植（核心改动）

**新增：**

| 文件 | 内容 |
|---|---|
| `Bootloader/http_server.c` | 改编 ST 官方 `httpserver.c`：TCP raw API + multipart 解析 + 4 页状态机（Login/Upload/Done/Reset），写 Flash 逻辑替换为本项目 iap_slot 版本 |
| `Bootloader/http_server.h` | 对外接口 `IAP_httpd_init(void)` + `IAP_httpd_has_activity(void)`；**新增定义 `USERID` / `PASSWORD` / `LOGIN_SIZE`**（ST 原工程中这三个宏的定义头未随复制，当前无来源，必须补齐） |
| `Bootloader/fsdata.c` | 4 个 HTML 页面（index/upload/uploaddone/reset），基于 ST 官方数据，文案按需中文化 |
| `Bootloader/fsdata.h` | fsdata 头（含 `FS_ROOT`、`struct fsdata_file`） |

**删除：**

| 文件 | 说明 |
|---|---|
| `Bootloader/tftp_server.c` | TFTP 服务器，移除 |
| `Bootloader/tftp_server.h` | 同上 |

**修改：**

| 文件 | 改动 |
|---|---|
| `Bootloader/CMakeLists.txt` | ① sources：删 `tftp_server.c`，加 `http_server.c`、`fsdata.c`；② LwIP_Boot 源列表新增 `core/tcp.c`、`core/tcp_in.c`、`core/tcp_out.c` |
| `Bootloader/lwipopts.h` | ① `LWIP_TCP` 1；② `MEMP_NUM_TCP_PCB` 4、`MEMP_NUM_TCP_SEG` 8；③ `TCP_MSS` 1460、`TCP_WND` 4×MSS、`TCP_SND_BUF` 4×MSS；④ `TCP_QUEUE_OOSEQ` 0、`TCP_TIMESTAMPS` 0；⑤ `MEM_SIZE` 6K → 12K |
| `Bootloader/bootloader_main.c` | `IAP_tftpd_init()` → `IAP_httpd_init()`；UPGRADE 分支注释更新（永久等待逻辑不变） |

### 4.3 App 侧

无逻辑改动（仅布局宏/链接脚本随 §4.1 调整）。PC 端 `scripts/ota_upgrade.py` 后续需从 TFTP 上传改造为 HTTP 上传（可选步骤）。

---

## 5. HTTP 服务器移植设计

### 5.1 保留 ST 官方骨架

```
IAP_httpd_init()  → tcp_new → tcp_bind(IP_ADDR_ANY, 80) → tcp_listen → tcp_accept(http_accept)
http_accept()     → tcp_arg/recv/err/poll(http_recv/conn_err/http_poll)
http_recv()       → 解析 GET/POST：
                    GET /resetmcu.cgi      → ResetDone 页 + 复位
                    GET /                  → Login 页（index.html）
                    POST /checklogin.cgi   → 校验 USERID/PASSWORD
                    POST /upload.cgi       → multipart/form-data 解析：
                        Content-Length / octet-stream / filename / boundary
                        逐段提取 body → 写 Flash
http_sent()       → 发送完页面后 close_conn / NVIC_SystemReset
```

### 5.2 关键改造点（替换 ST 官方 Flash 逻辑 → 本项目升级逻辑）

| ST 官方原逻辑 | 本项目替换为（从 `tftp_server.c` 原样搬入） |
|---|---|
| `FLASH_If_Erase(USER_FLASH_FIRST_PAGE_ADDRESS)` 整片擦除 | `lazy_erase_sector()` 惰性逐扇区擦除 |
| `FlashWriteAddress = USER_FLASH_FIRST_PAGE_ADDRESS` | `s_flash_addr = iap_slot_start_addr(iap_slot_get_spare())` |
| 上传结束即显示完成 | 收到 `payload + 4B CRC32` 后：`crc32_calc()` 校验 → `iap_slot_mark_new()` → `iap_slot_commit()` → `NVIC_SystemReset()` |
| 使用 `mem_malloc` 分配 `http_state` | 改为**静态数组**（沿用本项目"不用 malloc"的历史教训，Bootloader/tftp_server.c 有 use-after-free 记录） |
| LCD 显示（`USE_LCD`） | 全部移除 |

### 5.3 升级逻辑映射（TFTP ↔ HTTP，语义 1:1）

| TFTP 事件 | HTTP 对应事件 |
|---|---|
| WRQ（收到升级请求） | POST /upload.cgi（含 multipart 头） |
| DATA 块（≤512B 逐个 ACK） | multipart body 分片（按 TCP 段到达） |
| 短块 < 516B → 传输结束 | `TotalReceived == Content-Length` → body 结束 |
| 末尾 4 字节 = CRC32 | 末尾 4 字节 = CRC32（格式不变） |
| `finish_transfer_and_reset()` | 同逻辑：CRC 通过 → commit；失败 → 不 commit，复位后回滚旧槽 |

---

## 6. 实施步骤

| 阶段 | 内容 | 验收 |
|---|---|---|
| **S1 布局调整** | 改 §4.1 全部地址宏 + 链接脚本 + 文档 | `cmake --build` 通过；Boot FLASH ≤128K；App 从 0x08020000 链接；bin 大小与改前一致（仅地址偏移）；**联调：App 发 0x0C（ENTER_BOOTLOADER）→ 复位 → 确认进入 IAP 模式**（flag 地址变更后 App/Boot 两侧宏必须同步，漏改一侧的症状是"按 0x0C 没反应"，此步可快速定位） |
| **S2 TCP 使能** | `lwipopts.h` + `CMakeLists.txt` 加 TCP 源 | 构建通过；RAM 占用 < 50%；Boot FLASH 增量 ≈ 16KB（TFTP 版对照） |
| **S3 HTTP 服务器** | 新增 `http_server.c/h` + `fsdata.c/h`；替换 §5.2 逻辑 | 构建通过；Boot FLASH ≈ 69~71KB（≤128K 上限内余量 ~45%）；链接无报错 |
| **S4 移除 TFTP** | 删 `tftp_server.*`；`bootloader_main.c` 切到 `IAP_httpd_init` | 构建通过；`tftp_server` 符号消失 |
| **S5 联调验证** | 烧录 → 浏览器流程测试 | 见 §7 |

---

## 7. 验证计划

1. **构建验证**：`cmake --preset Debug && cmake --build build/Debug -j 8`，检查 Memory region（Boot ≤ 128KB，App ≤ 256KB，余量 ~50%）。
2. **登录/页面**：浏览器打开 `http://172.16.1.69` → 登录页显示 → 输入 USERID/PASSWORD 正确进入上传页、错误停留登录页。
3. **正常升级**：上传 `app_a.bin`（`payload + CRC32`）→ 设备打印进度 → 完成页 → `NVIC_SystemReset` → Boot 跳到新 App（串口打印版本号验证）。
4. **CRC 失败回滚**：上传篡改的 bin → 不 commit → 复位后仍运行旧 App。
5. **中断恢复**：上传中拔网线/断电 → 复位后旧 App 正常（`iap_slot_init` 修复未完成槽）。
6. **大文件**：接近 Slot 上限（~250KB）的固件上传，验证窗口与擦除时序不丢包。
7. **复位页**：升级完成后点击 Reset MCU 触发复位。

---

## 8. 风险与注意事项

1. **multipart boundary 跨包**：ST 官方按"单包内查找 boundary/filename"实现，Chrome/大文件时 body 会跨越多个 TCP 段。移植时必须改为**跨 pbuf 状态累积**（沿用现有 `LeftBytesTab` 字对齐补位，boundary 查找需跨包）。补充两点实测确认的细节：
   - `Parse_Content_Length` 的 `sizestring[6]` 缓冲偏小：multipart body 总长 = 固件 + boundary 开销，250KB 固件对应 6~7 位数字，需放宽到 ≥10 位；
   - HTTP 请求头本身跨段时 ST 代码也不处理（首包过短会解析失败），首包需做最小长度累积后再解析；
   - 利好：本工程 `ethernetif.c` RX 为零拷贝自定义 pbuf（`PBUF_REF` + 整帧缓冲），单个 TCP 段在内存中天然连续，ST 代码 `p->payload / p->tot_len` 的"单 pbuf 连续"假设在本驱动下成立（App 的 TCP 服务器已实证），无需为此重构。
2. **TCP 窗口与 Flash 擦除阻塞**：扇区擦除 ~百 ms 在回调内同步执行，注意 `tcp_recved()` 调用时机，避免接收窗口耗尽（TFTP 版同样同步阻塞，无新问题）。
3. **`sprintf` 依赖**：Boot 已用 `--specs=nano.specs`，`sprintf` 体积可控；登录校验如担心体积可改手工字符串比较。
4. **镜像尾部 CRC32**：浏览器上传的是"带 4 字节 CRC32 尾部的 .bin"，需在页面/文档中明确说明，或提供 PC 端打包脚本（`scripts/` 内）。
5. **已部署设备过渡**：新 Boot 占用 sector 4，老设备上的旧 App（0x08010000）会被覆盖——**本工程为全新工程，从烧录器完整烧录 Boot + App**，不涉及在线过渡。
6. **flag 区整扇区擦除语义（已随 §3 选址解决，保留原理）**：`iap_slot.c` 的 `meta_commit()` 每次更新 meta 都会整扇区擦除 flag 所在扇区，因此 flag 区必须位于无代码扇区（现选址 sector 10 末尾）。配套措施：`flash_if.c` 的 `FLASH_If_Erase_Sector()` 增加下界保护（见 §4.1），确保 Boot 代码区不会被任何升级路径误擦。

---

## 9. 参考代码

- ST 官方 IAP HTTP 示例：`STM32F4x7_ETH_IAP_V1.0.0/Project/src/httpserver.c`、`fsdata.c`（本工程已保留）
- ST 官方工程原始目录：`C:\ST_project\DP83848\STM32F4x7_ETH_IAP_V1.0.0`（未随复制进入新工程，仅作对照）
- 本项目现有升级逻辑（保持不动）：`Bootloader/tftp_server.c` → `flash_if.c` → `iap_slot.c`

---

*本文档为新工程 `DP83848_IAP_HTTP` 的 HTTP 改造唯一计划源，实施完成后应补充"实际改动记录"。*
