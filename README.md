# 内网打印及扫描服务（增强版）

一个运行在 Windows 上的局域网打印 / 扫描 Web 服务，浏览器访问即可打印文件、操作扫描仪。本项目基于 [a937750307/lan-printing](https://github.com/a937750307/lan-printing) 的 `2.6` 分支进行功能增强。

> 本仓库：`https://github.com/YXuuan/lan-printing_fork`

## 功能

1. **可定义的扫描选项**
   - 扫描页提供单/双面、扫描格式（JPEG/PNG）、扫描方案、DPI（100/150/200/300）、JPEG 品质（60/75/85/95）、批次名称输入。
   - WIA 双面真机适配：写入 `Document Handling Select(3088)=FEEDER|DUPLEX`，不改写 `Pages(3096)`，自动识别 ADF 送纸器。

2. **批次命名与管理**
   - 文件名格式：默认 `scan_YYYYMMDD_001.jpg`；输入批次名（如"合同"）则为 `合同_001.jpg`、`合同_002.jpg`……
   - 「扫描文件管理」按批次成组，每组可独立全选并下载 ZIP；历史文件按文件名日期归组。

3. **扫描结果保持原始方向**
   - 不做自动转正、不做倾斜矫正。扫描出来的页面方向即原始方向，由摆放方式决定。

4. **自动裁剪灰底，校正为 A4**
   - 动态识别白色纸张主体进行裁剪，干净去除扫描灰底背景；按原始宽高比输出固定 A4 分辨率，等比缩放不拉伸；自动剔除空白页。

5. **异步逐页扫描（实时进度、连续进纸）**
   - 点击后立即返回，后台逐页采集；WIA 一张接一张连续进纸，后处理在独立线程池并行执行。
   - 进度与结果全部在「开始扫描」按钮上显示：点击后禁用并显示进度，完成显示"扫描完成，共扫描 X 张"，失败显示错误信息，随后恢复可点击。
   - 扫描上限默认 9999（靠"送纸器无纸"自然结束），可用环境变量 `LAN_PRINT_MAX_PAGES` 调整。

6. **扫描方案可切换（换电脑/扫描仪兼容）**
   - 下拉可选：自动（依次尝试）、WIA 静默（速度快）、VBS 兼容（老设备）、scanimage（SANE）。

7. **下载后自动清理**
   - 单文件/批量下载完成后自动删除本次已下载源文件（下载即取走）。

8. **服务端扫描文件自动清理（托盘菜单）**
   - 托盘右键「扫描文件清理」可选择保留时长：1天/3天/1周/2周/1月/3月/6月/1年，策略持久化到配置，后台按策略定时清理；也可"立即清理一次"。默认保留1周。

9. **默认 JPEG 压缩至约 1~2MB**；默认进入「扫描」页。

## 发布产物（Release）

| 产物 | 说明 |
|---|---|
| `lan-printing_32bit.exe` | 32 位单文件 exe，正常运行版（精简日志） |
| `lan-printing_64bit.exe` | 64 位单文件 exe，正常运行版（精简日志） |
| `lan-printing_32bit_debug.exe` | 32 位调试版 exe，需配合 `start_debug_32bit.bat` 启动以输出详细日志 |
| `lan-printing_64bit_debug.exe` | 64 位调试版 exe，需配合 `start_debug_64bit.bat` 启动 |
| `start_debug_32bit.bat` / `start_debug_64bit.bat` | 设置 `LAN_PRINT_DEBUG=1` 后启动对应 debug exe |
| `LanPrint_32bit_offline_20261215.zip` | 32 位便携 Python 3.7.9 + 全部依赖，双击 `启动服务.bat` |
| `LanPrint_64bit_offline_20261215.zip` | 64 位便携 Python 3.7.9 + 全部依赖 |

**debug 与 release 的区别**：debug 版输出 WIA 属性读写、每页 Transfer、后处理细节等详细日志；release 版仅保留关键错误与成功信息。两者业务功能一致。

> debug exe 直接双击运行不会输出详细日志；需通过 `start_debug_XX位.bat` 设置环境变量 `LAN_PRINT_DEBUG=1` 后再启动。

**debug 日志去哪了**：开启 debug 后，详细日志会同时显示在控制台黑窗口，并写入 **`debug_log.txt`**（位于 exe 所在目录，即程序根目录，与 `print_log.txt` 操作日志相互独立）。每次启动会写入一段"DEBUG 会话开始"分隔标记。若程序目录不可写，则退回到脚本/exe 同目录或当前工作目录。

**扫描流程日志**（`[SCAN]` 前缀，仅 debug 模式）：覆盖扫描开始 `SCAN_START`、逐页进度 `PAGE_TRANSFER_START` / `PAGE_SAVED` / `PAGE_ABORTED`、正常无纸结束 `TRANSFER_END`、卡纸或其他异常终止 `TRANSFER_ABNORMAL`（会明确提示"扫描仪内可能仍有纸张未处理完"）、达到页数上限且可能仍有纸 `TRANSFER_LIMIT_REACHED`、错误 `TRANSFER_ERROR` / `SESSION_ERROR`、超时 `TIMEOUT`、状态切换 `STATE_BUSY` / `STATE_IDLE` / `STATE_RESET`。每条含时间戳、页码 `page`、已采页数 `pages_done`、总页数 `pages_total`、送纸器状态 `feeder`（WIA 3087，含 FEED_READY/PAPER_JAM 等标志）、触发原因 `reason` 及上下文。用于排查"扫描中途停止但纸未扫完"等场景；这些日志为只读观测，不改变扫描行为。

## 源码运行

需要 Python 3.7 环境及依赖（Flask、Pillow、pywin32、comtypes、WMI、pystray、pdf2image、requests、pysnmp 等）：

```bash
python print_server2.6.py --port=5000
# 详细日志
set LAN_PRINT_DEBUG=1 && python print_server2.6.py --port=5000
```

源码说明：

- `print_server2.6.py`：主程序（Web 服务、WIA 扫描、打印、下载清理、托盘）。
- `scan_image_utils.py`：扫描后处理（灰底裁剪 / A4 校正 / JPEG 压缩），纯 Pillow 实现；方向调整默认关闭。

## 已验证环境

- Windows 10 32 位 / 64 位
- 扫描仪：WinMage M3260（WIA 2.0，硬件双面 ADF）
- Python 3.7.9

## 致谢

功能增强基于原项目 `a937750307/lan-printing` 的 2.6 分支。
