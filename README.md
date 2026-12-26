<img width="358" height="608" alt="2" src="https://github.com/user-attachments/assets/0b1b2dc4-1e4a-433e-9da1-40224338461f" />
<img width="358" height="608" alt="1" src="https://github.com/user-attachments/assets/1b4eb1d2-ac2c-4352-9856-27bbe69a3e9f" />
# TokenLens_Codex

TokenLens is a small Windows desktop widget for checking how many tokens you
have used in Codex, which models used them, and when your quota resets.

Getting started
---------------
Extract the Windows x64 release and double-click TokenLens.exe. The packaged
app includes Python and Qt. The interface is in Chinese. The menu labels below
match the ones you will see on screen.

1. Track multiple Codex accounts
   Open ⋯ → 统计范围 to view all records on this computer or select one
   account identified in the logs. This lets you compare accounts without
   signing in to each one through the widget.

2. Understand token usage
   See the total, input tokens, output tokens, and cache hit rate for the
   selected period. Hover over the summary for exact counts. Cached tokens
   count toward input, and reasoning tokens count toward output. Neither
   is added to the total a second time.

3. Compare models
   Choose a model in 全部模型 to filter the chart. Open 模型明细 to see
   each model's token count and percentage of the selected total. Drag the
   scrollbar to browse longer lists. Refreshes preserve your scroll position.

4. Find usage peaks
   Switch between today (今日), this week (本周), the last eight weeks
   (近 8 周), and a quota reset cycle (重置周期). Hover over a bar for
   details or select a previous cycle to review past usage.

5. Check quota and reset times
   The quota panel shows the latest percentage reported by Codex, the reset
   time, and a countdown. For Plus accounts with both limits available, green
   shows the seven-day window and blue shows the five-hour window. Each has
   its own 0–100% scale. The two percentages are independent.

   With all accounts selected, token counts are combined. The quota overview
   follows the account with the latest quota report. If a window expires
   before a new report arrives, 上次 marks the last known value.

   If you use Plus and see 套餐待识别, open ⋯ → 启动与日志设置 and select
   我使用 ChatGPT Plus. This fills in a missing plan label only. An explicit
   plan in the logs, including Pro, takes precedence.

6. Keep the widget in view
   Drag the title bar to move it between displays. Width and height scale
   independently to keep a similar share of each screen. Resize from any
   edge or corner. Numbers and charts scale with the window, and long model
   names wrap. Double-click the title bar to collapse or expand the widget.

7. Customize the appearance
   Choose ⋯ → 主题切换 for a white or deep green background. Click 置顶
   to keep the widget on top. Adjust ⋯ → 背景透明度 from 0% to 60%
   without fading the text. Your theme, size, and position are saved.

8. Run in the system tray
   Click × to hide the window. TokenLens continues checking for new records
   every five seconds. Click the tray icon or run TokenLens.exe again to
   restore the window. Right-click the tray icon and choose 窗口设置 to
   adjust settings. To quit, choose ⋯ → 退出 Token Lens or press Ctrl+Q
   while the widget has focus.

9. Start at Windows sign-in
   Open ⋯ → 启动与日志设置, enable 登录 Windows 后自动启动, and save.
   This is off by default and applies only to your Windows user. If you move
   TokenLens.exe or rename its folder, launch it once from the new location
   to update the existing startup entry. If you keep multiple copies with
   this feature, the last one you launch manually sets the startup path.

10. Choose log sources and keep data local
    TokenLens looks for session logs in CODEX_HOME, user data directories,
    and near custom installations. If it finds no logs, open 启动与日志设置
    and select the folder containing sessions or archived_sessions.
    Settings and the usage cache are stored in %LOCALAPPDATA%\TokenLens.
    The usage database excludes chat text and login credentials.

    Only locally available records contribute to totals. Activity on other
    devices may be missing. Quota percentages come from Codex reports and
    cannot be inferred from token counts. The widget does not poll your
    account for live quota data. Local totals may differ from account billing.

Diagnostics and licenses
------------------------
For quota display issues, choose ⋯ → 复制额度诊断. The copied report omits
conversations, credentials, and folder paths. The release package contains
no personal logs, credentials, or usage cache. For third-party notices and
license texts, see 第三方许可.txt and the licenses folder.



TokenLens 是一款 Windows 桌面悬浮组件。你可以随时查看 Codex 用了多少
Token、各个模型分别占多少，以及距离下一次额度重置还有多久。

快速开始
--------
解压 Windows x64 发行包，双击 TokenLens.exe 即可运行。发行版已包含
Python 和 Qt，无需另外安装。首次使用时，程序会自动查找本机的 Codex 日志。

1. 监控多个 Codex 账号的用量
   打开「⋯ → 统计范围」，可以汇总全部本机记录，也可以单独查看日志中
   能识别的某个账号。无需在组件里逐一登录账号。

2. 查看输入、输出和缓存明细
   查看所选时段的 Token 总量、输入量、输出量和缓存命中率。将鼠标悬停在
   用量摘要上，可以查看精确数值。缓存 Token 已计入输入，推理 Token 已计入
   输出，计算总量时不会重复累加。

3. 比较各模型的用量和占比
   在「全部模型」下拉框中选择模型，即可筛选图表。展开「模型明细」，
   可查看每个模型的 Token 数量及其在当前统计范围内的占比。模型较多时，
   拖动右侧滚动条即可浏览，自动刷新后仍保留浏览位置。

4. 查看用量趋势和历史周期
   支持「今日」「本周」「近 8 周」「重置周期」四种视图。将鼠标悬停在
   柱状图上可查看对应时段的明细，也可以选择过去的重置周期回看用量。

5. 查看额度和重置倒计时
   额度面板显示 Codex 最近上报的已用百分比、重置时间和剩余时长。
   对于同时有两种额度记录的 Plus 账号，绿色表示 7 天额度，蓝色表示
   5 小时额度。两条进度条各自按 0–100% 显示，百分比互不相加。

   选择「全部本机记录」时，Token 用量会跨账号汇总，额度概览显示最近
   上报额度的那个账号。若周期已结束但尚无新记录，组件用「上次」标注
   最近一次已知的额度，避免误以为用量已清零。

   如果你使用 Plus 却看到“套餐待识别”，请打开「⋯ → 启动与日志设置」，
   选择「我使用 ChatGPT Plus」。该选项只补充缺失的套餐信息。若日志明确
   标记了 Pro 等套餐，以日志为准。

6. 多屏移动与自由缩放
   拖动标题栏即可跨屏移动，窗口会按目标屏幕的宽高分别缩放，尽量保持
   相同的屏幕占比。拖动四边或四角可调整尺寸，数字和图表随之缩放。
   窄窗口下长模型名自动换行。双击标题栏可在迷你条和完整窗口之间切换。

7. 切换主题、置顶和透明度
   在「⋯ → 主题切换」中选择白底浅色或深绿底深色。点击「置顶」可让窗口
   保持在前方。「⋯ → 背景透明度」支持 0%–60% 调节，文字保持不透明。
   主题、窗口尺寸和位置会自动保存。

8. 在系统托盘后台运行
   点击「×」将窗口收起到系统托盘，后台仍每 5 秒检查一次新增用量记录。
   点击托盘图标或再次双击 TokenLens.exe 可恢复窗口。右键点击托盘图标，
   选择「窗口设置」即可调整选项。要完全退出，请选择「⋯ → 退出 Token Lens」，
   或在窗口获得焦点时按 Ctrl+Q。

9. 登录 Windows 后自动启动
   在「⋯ → 启动与日志设置」中勾选「登录 Windows 后自动启动」并保存。
   此功能默认关闭，仅对当前 Windows 用户生效。启用后，移动 TokenLens.exe
   或重命名所在文件夹，只需从新位置手动打开一次，已有启动项就会更新。
   如果保留多份支持此功能的程序，以最后一次手动打开的位置为准。

10. 选择日志目录与本地存储
    程序会在 CODEX_HOME、用户数据目录及非默认安装位置附近查找 Codex
    会话日志，读取其中的用量信息。若未找到日志，
    可在「启动与日志设置」中手动选择包含 sessions 或 archived_sessions
    的目录。配置和统计缓存保存在 %LOCALAPPDATA%\TokenLens，统计数据库
    不保存聊天正文或登录凭据。

    用量总计仅覆盖本机可读取的记录，可能缺少其他设备上的使用情况。
    额度百分比来自 Codex 的实际日志上报，无法由 Token 数量反推。
    组件不会主动联网查询账号的实时额度。本机统计结果可能与账号账单不同。

诊断与第三方许可
----------------
额度显示异常时，可选择「⋯ → 复制额度诊断」。复制的内容不含对话、登录凭据
或目录路径。发行包不含个人日志、登录凭据或用量缓存。第三方许可说明及原文
请查看同目录下的「第三方许可.txt」和 licenses 文件夹。
