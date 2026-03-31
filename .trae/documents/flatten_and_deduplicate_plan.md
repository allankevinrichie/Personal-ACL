# Clash 规则集结构重构与去重计划

## 摘要
基于对所有 `.list` 文件内容的深度分析以及您的选择反馈，我们将对目前的规则集进行一次彻底的重构。目标是将目录层级简化为 **先区分区域 (China/Global)，再体现场景** 的扁平化结构。同时，我们将打破臃肿的“超级大合集”文件（如 `ChinaDomain.list`），保留精细化的独立文件，并剔除因内容完全一致导致的冗余文件。不进行流媒体规则的合并，保持每个流媒体平台的独立性。

## 现状分析与决策
根据深度内容分析：
1. **AI 规则重复**: `Claude.list` 和 `ClaudeAI.list` 内容完全相同；`AI.list` 是一个合集，包含了 `OpenAi.list` 等的内容。根据您的指示，**删除合集文件 `AI.list` 和完全重复的文件**，仅保留细分的独立文件。
2. **大合集与细分规则冲突**: `ChinaDomain.list`、`ChinaMedia.list` 等都是超级合集，与各个独立的细分文件存在大量重复。根据您的指示，**删除所有这类合集性质的文件，仅保留细分的独立文件**以确保无冗余。
3. **流媒体文件**: 存在大量零碎的独立文件。您选择**不合并流媒体**，保留现状。
4. **目录结构**: 目前是 `场景/区域` 的三级结构。您选择**先区分 China/Global** 的两级结构。

## 提议更改 (实施步骤)

### 阶段一：建立新目录结构
在 `c:\Users\allan\projects\Personal-ACL\Clash` 下创建两个主目录：
- `China`
- `Global`

### 阶段二：彻底清理合集文件与重复文件
1. **删除所有合集性质的文件**：
   - `AdBlock/China/ChinaDomain.list` (国内域名大合集)
   - `Streaming/China/ChinaMedia.list` (国内媒体大合集)
   - `Streaming/Global/ProxyMedia.list` (海外媒体大合集)
   - `AI/Global/AI.list` (AI服务大合集)
   - `Network/Global/ProxyGFWlist.list` (基础翻墙列表，通常也是各种海外站点的合集)
   - `Network/Global/AccelerateDirectSites.list` (加速直连合集)
   - 以及其他任何明显属于“合集”而非针对单一平台/服务的列表文件。
2. **清理完全重复的文件**：
   - 删除 `AI/Global/ClaudeAI.list`（与 `Claude.list` 内容完全一致）。

### 阶段三：将文件平铺迁移到新结构
我们将废除 `AdBlock`, `AI`, `Companies`, `Games`, `Network`, `Other`, `Streaming` 这 7 个顶层目录。所有的 `.list` 文件将直接被移动到 `China` 或 `Global` 目录下。

**迁移逻辑：**
- 所有位于原 `*/China/` 下的剩余细分 `.list` 文件，移动到新的 `China/` 目录。
- 所有位于原 `*/Global/` 下的剩余细分 `.list` 文件，移动到新的 `Global/` 目录。

### 阶段四：清理与配置更新
1. **删除旧目录**: 删除所有空的场景目录（`AdBlock`, `AI`, `Companies` 等）。
2. **更新 config.ini**: 
   - 由于我们删除了几乎所有 `config.ini` 中引用的“合集”文件（如 `ProxyMedia.list`, `ChinaDomain.list`, `AI.list` 等），这会导致原有的简单 `ruleset` 引用全部失效。
   - **重大调整**：我们将重写 `config.ini` 中的 `ruleset` 部分。我们需要遍历 `China/` 和 `Global/` 下保留的数百个细分文件，在 `config.ini` 中为它们分别生成对应的 `ruleset` 条目，并分别指向 `🎯 全球直连` 或 `🚀 节点选择` 等对应的策略组。

## 验证步骤
1. 确认 `Clash/` 目录下仅剩下 `China` 和 `Global` 两个文件夹。
2. 确认所有的“合集”文件已被彻底删除，目录中仅剩下细分的平台/服务文件。
3. 确认 `config.ini` 被成功重写，包含了指向新结构下所有细分文件的长列表。