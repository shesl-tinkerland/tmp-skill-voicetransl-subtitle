---
name: VoiceTransl 灵译
description: |
  一站式离线AI视频字幕生成和翻译助手。协助用户完成视频下载、
  音频提取、Whisper听写打轴、字幕翻译、视频合成的完整工作流。
---

# VoiceTransl 灵译 — 视频字幕生成与翻译技能

> 来源项目: [shinnpuru/VoiceTransl](https://github.com/shinnpuru/VoiceTransl)
> 发现页面: https://www.bilibili.com/video/BV1MWhGz5Ej9/

## 用户任务

帮助用户使用 VoiceTransl 完成离线视频字幕的生成、翻译和合成。涵盖
以下五种工作模式的配置指导和问题排查:

1. **下载模式** — 从 YouTube/Bilibili 链接下载视频
2. **听写模式** — 使用 Whisper 模型对音视频做语音识别、生成带时间轴的 SRT 字幕
3. **翻译模式** — 对已有字幕文件使用 LLM（在线或本地模型）进行多语言翻译
4. **完整模式** — 下载→听写→翻译→合成的全流程自动化
5. **工具模式** — 人声分离、音频切分、字幕合并、视频合成、视频总结

## 输入

用户可能提供:

- 待处理的音视频文件或在线视频链接（YouTube/Bilibili/直链）
- 已有的 SRT/LRC 字幕文件
- 翻译模型偏好（在线 OpenAI 兼容接口、本地 Sakura/GalTransl/Ollama/LlamaCpp）
- 目标语言（日语、英语、韩语、俄语、法语等）
- GPU 配置信息（AMD/NVIDIA/Intel，显存限制）
- 自定义翻译字典或世界书/台本参考资料

## 工作流程

### 环境搭建

- Mac: 从 [Releases](https://github.com/shinnpuru/VoiceTransl/releases/) 下载解压即用
- Windows: 下载 exe 解压运行 `VoiceTransl.exe`
- 在线镜像: 优云智算平台可直接使用预配置环境
- 依赖: ffmpeg（已内置）、Whisper 模型（首次自动下载）

### 语音识别（听写打轴）

- 支持 faster-whisper 引擎，可选不同模型大小
- VAD（语音活动检测）自动裁切静音段
- GPU 加速可调节显存占用参数
- 输出带时间轴的 SRT 字幕

### 字幕翻译

- 基于 [GalTransl](https://github.com/xd2333/GalTransl) 翻译引擎
- 在线模型: 任意 OpenAI 兼容接口
- 本地模型: Sakura、GalTransl、Ollama、LlamaCpp
- 支持自定义翻译字典（替换输入输出）
- 支持世界书/台本输入作为翻译参考
- 翻译规范可参考内置的 `translation_guidelines/`

### 视频合成与后处理

- 字幕烧录/封装到视频
- 人声分离（多种模型可选）
- 音频切分与字幕合并
- 视频总结（生成带时间轴的摘要文本）

## 输出

- 配置指导、模式选择建议、参数调优方案
- 常见问题排查（GPU 不识别、模型下载失败、字幕时间轴偏移等）
- 翻译字典和规范文件的编写建议
- 批量处理工作流规划

## 注意事项

- 本软件基于 GPLv3 许可，仅供学习交流
- 翻译结果需人工校对，不保证完全准确
- 本地模型需要足够的 GPU 显存或 CPU 算力
