# 基于内容的规则集重新分类计划

## 摘要
通过对所有 `.list` 文件内容的详细分析，发现大部分文件已经按照我们之前的脚本正确分类。但仍有几个文件因为命名具有迷惑性（例如 `Vip.list`，`Download.list`，`PrivateTracker.list`），其当前分类与实际内容不符。本计划旨在纠正这些剩余的分类错误，并确保最终结构完全基于文件内容。

## 现状分析
目前文件结构为 `场景 / 区域` 的二维分类（如 `Streaming / Global`），整体结构合理。
然而，`search` Agent 的分析报告指出了以下几个分类错误的文件：
1. `Network/Global/Vip.list`: 实际内容是**唯品会 (vip.com)** 的域名，属于国内电商，而非全球网络基础设施。
2. `AdBlock/Global/Download.list`: 实际内容是**下载器进程** (如迅雷, aria2) 的进程名或域名，用于流量控制而非广告拦截。
3. `AdBlock/Global/PrivateTracker.list`: 实际内容是 **PT (Private Tracker) 站点** 的域名，用于直连或特定路由，不属于广告拦截。

## 提议更改
1. **移动文件**
   - 将 `Vip.list` 移动到 `Other/China/`。
   - 将 `Download.list` 移动到 `Network/Global/`。
   - 将 `PrivateTracker.list` 移动到 `Other/Global/`。
2. **检查并更新 config.ini**
   - 检查 `config.ini` 中是否引用了上述被移动的文件。如果有，则更新其路径。如果没有，则无需修改 `config.ini`。

## 假设与决策
- **分类逻辑**: 严格依据文件内容（文件头部注释、域名特征、进程特征）进行分类。
- **目标目录**:
  - `Vip.list` -> `Other/China`
  - `Download.list` -> `Network/Global`
  - `PrivateTracker.list` -> `Other/Global`

## 验证步骤
1. 确认上述 3 个文件已成功移动到目标目录。
2. 确认原目录中不再包含这 3 个文件。
3. 检查 `config.ini` 文件的状态，确保其中没有损坏的链接。