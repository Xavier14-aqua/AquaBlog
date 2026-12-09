---
title: "WaterCut"
summary: "本地优先的视频创作工作台，把零散灵感、脚本、分镜、素材和粗剪串成一条可保存、可迁移、可交接的创作流程。"
kind: "project"
status: "active"
stack: ["Electron", "React", "TypeScript", "SQLite", "Web Audio", "MediaInfo WASM"]
highlights:
  - "串联灵感库、白板、脚本、分镜、粗剪与待拍清单，保留素材、镜头和灵感之间的来源关系。"
  - "以 SQLite 保存项目和全局库，串行自动保存与后台数据队列协调编辑、文件任务和退出前保存。"
  - "支持版本快照、含原件的独立项目包、CSV / PDF 清单与剪映草稿交接，便于备份和跨电脑继续创作。"
repoUrl: "https://github.com/Xavier14-aqua/WaterCut"
pubDate: 2026-11-18
---

## 从零散想法走向可以拍摄的故事

视频创作往往从一些尚未成形的片段开始：一句话、一张图片、一段音乐，或某种想留下来的情绪。WaterCut 围绕这些素材逐渐成为故事的过程，将灵感整理、脚本编写、分镜规划和粗剪预览放进同一个本地工作台。

全局总库用于长期积累，项目库用于围绕一条作品组织内容。灵感可以通过收纳盒、标签和颜色筛选整理，再引入项目白板、连接成叙事顺序，继续生成镜头骨架或进入脚本编辑。镜头能够关联灵感来源和候选素材，设置裁剪区间，并在时间轴中调整顺序和时长。

## 把创作过程和数据一起保存

WaterCut 使用 Electron、React 与 TypeScript 构建桌面界面，以 SQLite 分别保存项目和全局库。渲染进程通过受控 preload / IPC 调用后台业务，数据库工作交给数据线程；大文件复制与哈希任务使用独立队列，减少它们对日常保存的阻塞。

自动保存由统一的 SaveCoordinator 协调防抖、串行写入和失败重试。切换项目后，旧请求的返回值不能重新覆盖当前项目；快照、导出和退出等操作需要等待保存。项目与总库通过 outbox 和对账机制协调，避免将“全局库暂时离线”等同于“当前项目不能保存”。

版本快照保存编辑状态，项目包则负责携带原件迁移。导出时汇集项目依赖的素材，按内容哈希去重并改写导出副本的引用；导入时校验路径、大小、摘要和数据库边界，创建独立项目副本。缺少原件的包会被标记为不完整，而不是默认为已经完成备份。

## 从工作台交接到下一步创作

粗剪支持视频入出点、图片时长，以及 BGM 和原声的独立音量与淡入淡出；预览使用 Web Audio 时钟协调播放。离线媒体探测通过 MediaInfo WASM 工作线程读取参数。待拍清单可以按场景、昼夜、道具和缺口筛选，再导出 CSV 或 PDF。

交付侧还支持剪映草稿：复制所需原件，并为缺失镜头生成文字占位图，让分镜和素材能够进入后续剪辑。AI 是可选的草案辅助：用户主动生成建议，确认后再采纳；不配置密钥也可以完成手工创作。

## 当前版本与使用边界

本次查阅时仓库标记版本为 v1.4.5，提供 Windows x64 便携 ZIP。仓库中包含自动测试、原生场景检查、分发审计和剪映实机验收记录。

WaterCut 的定位是创作规划、素材组织和粗剪交接。浏览器媒体预览不保证逐帧精度，能够探测媒体参数也不代表系统能够解码所有格式。仓库记录的剪映基础交接验证针对 Windows 剪映专业版 11.8.0.14778 的指定场景，不能据此推断所有版本或复杂工程都能兼容。

## 源码入口

- [README 与使用流程](https://github.com/Xavier14-aqua/WaterCut/blob/f55c47cb44703a5b725fed9c0a954b7da4509ef4/README.md)
- [架构与保存规则](https://github.com/Xavier14-aqua/WaterCut/blob/f55c47cb44703a5b725fed9c0a954b7da4509ef4/docs/architecture/README.md)
- [自动保存协调](https://github.com/Xavier14-aqua/WaterCut/blob/f55c47cb44703a5b725fed9c0a954b7da4509ef4/src/renderer/app/save/SaveCoordinator.ts)、[项目包导出](https://github.com/Xavier14-aqua/WaterCut/blob/f55c47cb44703a5b725fed9c0a954b7da4509ef4/src/modules/delivery/package/export.ts)、[剪映交接](https://github.com/Xavier14-aqua/WaterCut/blob/f55c47cb44703a5b725fed9c0a954b7da4509ef4/src/modules/delivery/jianying-handoff.ts)
