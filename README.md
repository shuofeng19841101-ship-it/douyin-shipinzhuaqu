# douyin-shipinzhuaqu

抖音视频抓取与声画拆解全流程 Skill：下载抖音公开作品原视频，提取并校对语音逐字稿，拆解动画分镜与语音风格，整理为规范 Word，并按目标文件夹（如桌面「秋芝2046」）内已有子文件夹自动归集视频与文档。

## 包含文件

- `SKILL.md`：主流程入口（Skill 元数据与五步执行规范）。
- `scripts/cli_bootstrap.py`：跨平台检测 `douyin-open-cli`（已有二进制自动跳过安装）、按需安装与导入配套 Skill。
- `scripts/fetch_douyin_video.py`：分享口令/短链解析、多候选 CDN 探测、HTTP Range 分片断点续传下载与 ffmpeg 解码校验。
- `scripts/prep_analysis.py`：音频提取与 EBU R128 响度/静音统计、总览抽帧、硬字幕校对条、MediaKit ASR 转写与按时间戳零丢字合并。
- `scripts/build_report_docx.py`：三联分镜图生成（`--strips-only` 先核对）、规范 Word 生成与子文件夹自动归集、防覆盖保护。
- `references/`：CLI 安装认证、下载与 ASR/多模态听音、字幕校对与 Word 规范三份详细参考文档。

## 安装

将整个目录（含 `SKILL.md`）复制到 Agent 的用户技能目录，文件夹名保持 `douyin-shipinzhuaqu`（例如豆包办公 `.user_skills/douyin-shipinzhuaqu` 或通用 `~/.agents/skills/douyin-shipinzhuaqu`）。

Python 依赖：`requests`、`Pillow`、`python-docx`、`opencv-python-headless`、`imageio-ffmpeg`（脚本会自动查找其中的 ffmpeg 二进制）。MediaKit ASR/听音需要运行环境具备 `mediakit-cli` 并遵循对应 `byted-mediakit-*` Skill 规则。

## 使用示例

> 用 douyin-shipinzhuaqu 把这个抖音链接下载下来，逐字稿、动画分镜、语音风格都拆解出来，整理成 Word 放到桌面「秋芝2046」里，视频和逐字稿按子文件夹自动归集。
