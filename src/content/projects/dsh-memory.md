---
title: "QQ 对话 Agent 长期记忆系统（DSH Memory）"
summary: "为 QQbridge 与 DeepSeek Harness 构建本地长期记忆：后台整理聊天，按需召回人物与事件，让记忆更新可追溯、可回滚。"
kind: "project"
status: "active"
stack: ["Node.js", "DSH Plugin", "JSON Schema", "Agent Memory", "本地检索"]
highlights:
  - "读写分离：DSH 插件提供只读 memory_context 工具，独立 worker 通过持久化 pending 队列异步整理记忆。"
  - "按需召回：可信会话身份复核、作用域过滤、意图排序、近重复去除与字符预算共同约束返回内容。"
  - "可恢复写入：结构化补丁经过来源校验，以文件快照与事务记录支持异常恢复、审计和整批回滚。"
repoUrl: "https://github.com/Xavier14-aqua/DSH_memory"
pubDate: 2026-11-20
---

## 让聊天记忆从上下文窗口里独立出来

群聊里的重要信息并不总是出现在最近几条消息中。一个人的旧称、长期偏好、群里的约定，以及此前发生过的事情，都可能随着聊天窗口滚动而消失。把全部历史不断塞回提示词，又会让上下文越来越长。

DSH Memory 面向 QQbridge 与 DeepSeek Harness，把实时聊天、后台整理和长期记忆检索拆成不同职责：聊天 Agent 在需要历史信息时调用 `memory_context`；独立 worker 在后台把近期消息整理为日常摘要、长期事件、成员事实和动态人设。

## 从消息到记忆，再回到回答

worker 扫描 QQbridge 的消息状态，将待整理内容保存到各会话独立的 pending 队列。已经持久化的消息即使滚出桥接窗口，也能继续等待处理。批处理根据消息量、安静时间、最长等待和恢复状态触发，整理会话也有批次数、步骤数和 Token 预算上限。

检索侧先验证 DSH 提供的会话身份，并与 QQbridge 的绑定记录交叉检查，再构造当前会话允许访问的候选。随后按人物、事件、群规等意图进行本地排序、近重复去除和数量限制，最后裁剪到指定字符预算。身份记录不可用或不匹配时，工具拒绝提供记忆；普通闲聊则不必反复注入整个记忆库。

写入侧让模型返回结构化补丁，由本地代码检查格式与消息来源。应用修改前保存文件快照和事务状态，配合审计、回滚与批次回放，使一次记忆更新能够追踪到具体输入，也能在出错后恢复处理。

## 工程取舍与当前边界

检索采用本地规则和文本匹配，不依赖向量数据库；工具以 DSH 内部插件接入，使用宿主提供的可信身份，而不是由模型自行声明会话范围。项目自身目前没有运行时 npm 依赖，但仍需配套的 QQbridge、DSH 和模型服务。

持久化队列提升的是已采集消息的可恢复性，不能恢复尚未被扫描、就已从上游窗口消失的历史。项目会记录序号缺口和重置，因此不将其描述为“消息零丢失”。记忆内容也仍受模型整理质量影响，来源校验与回滚机制不能替代内容判断。

仓库 README 列出的兼容验证范围为 Windows 10/11、QQbridge 0.2.1-r2 与 DSH Desktop 0.2.2-rc.1；它是独立第三方集成，不是官方记忆功能，也不代表兼容任意宿主版本。

## 源码入口

- [README 与安装说明](https://github.com/Xavier14-aqua/DSH_memory/blob/ae473d4b3921d8c55adb1a1e0fd3f5eaa9a18bb3/README.md)
- [会话身份与只读工具](https://github.com/Xavier14-aqua/DSH_memory/blob/ae473d4b3921d8c55adb1a1e0fd3f5eaa9a18bb3/src/plugin/index.mjs)
- [持久化消息队列](https://github.com/Xavier14-aqua/DSH_memory/blob/ae473d4b3921d8c55adb1a1e0fd3f5eaa9a18bb3/src/core/pending.mjs)、[本地检索](https://github.com/Xavier14-aqua/DSH_memory/blob/ae473d4b3921d8c55adb1a1e0fd3f5eaa9a18bb3/src/core/retrieval.mjs)、[文件事务](https://github.com/Xavier14-aqua/DSH_memory/blob/ae473d4b3921d8c55adb1a1e0fd3f5eaa9a18bb3/src/core/transaction.mjs)
