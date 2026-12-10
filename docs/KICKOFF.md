# jev-chat-windows — 接续说明（OCR 版）

个人用的聊天回复辅助工具，挂在自己电脑的微信旁边：读到对方最新消息 → 判断意图/情绪 →
给出 3 条候选回复（已排序）→ 人一键**填入**微信输入框。**发送永远手动，程序不自动发。**

## 硬约束（照做，别破）

1. 只读**自己设备上、自己有权查看**的对话。
2. 采集只用**窗口级截图 + 本地离线 OCR**。不 hook、不注入、不读微信数据库、不解密、不碰微信进程。
3. **截图不落盘**：捕获得到的位图始终是内存里的对象（numpy/PIL），全程不写磁盘、不进日志、不上传。
4. **绝不自动发送**，不点发送按钮；填入输入框后停手。
5. **不碰钱**：转账、红包、收款相关界面元素一律不碰。
6. 全局只有两把 key：Jev 一把（`JEV_API_KEY`）、语言模型一把（`LLM_API_KEY`），只从环境变量 / 注册表读，任何文件不出现 key。
7. Python 读写文件一律 `encoding='utf-8'`。

## 为什么走 OCR（已实测的结论，别重测）

- 目标窗口界面自绘在一块 GPU 合成画布上（`MMUIRenderSubWindowHW`）。UIA 树只有 2 个节点、**没有控件树**——实测证伪。
- 所以唯一干净的非侵入采集路 = 截自己的微信窗口 + 本地 OCR。离线、零 token。

## 已经建好，直接用（`core/`，平台无关）

| 文件 | 作用 |
|---|---|
| `core/jev_client.py` | Jev 判断 API 客户端（stdlib、脱敏、429/529 退避）。`ask(state, questions)` |
| `core/questions.py` | 7 道判断题 + `build_state()` + `build_rank_question()` |
| `core/draft.py` | 生成模型起草 3 条候选（OpenRouter，默认 DeepSeek）。解析器已自测 |
| `core/engine.py` | **唯一入口** `analyze(messages, relationship)` → `{candidates, best_index, best_reply, answers, usage}` |
| `tools/demo.py` | 端到端冒烟（需 key + 联网）：`python tools/demo.py` |

`messages` 形如 `[("her","中文"),("me","中文")]`，`from` 只用 `her`/`me`，最新一条在最后。
引擎完全不关心消息怎么来的——OCR 把屏幕上的对话整理成这个 list 喂进 `analyze()` 即可。

## 已经落地

下面这些当初列在待建里，现在都在仓库里：

- `app/capture.py` — WGC 窗口截图，帧只在内存
- `app/ocr.py` — RapidOCR，按气泡颜色分 me/her
- `app/overlay.py` — 置顶悬浮窗
- `app/fill.py` — 填入不发送
- `main.py` — 采集子进程 + 界面

## 技术坑备忘

- GPU 窗口截图黑屏 → 用 Windows Graphics Capture，别用普通 BitBlt/PrintWindow。
- 图片全程内存对象（numpy/PIL），OCR 引擎吃数组不吃路径，天然不落盘。
- 中文 OCR：RapidOCR 够用；不够准就换 PaddleOCR 或只 OCR 裁剪后的聊天区。
- 群聊按一对一分析会不准，先只做单聊。

## 参考项目

安卓原版 `Finderchangchang/jev-chat-JARVIS`（同一套 Jev 判断内核，采集是安卓无障碍）。
Jev 接口、题目口径都跟 `core/` 里一致。
