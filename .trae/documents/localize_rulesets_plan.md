# 提取并本地化配置文件规则集计划

## 摘要
将 `config.ini` 中的外部 ACL4SSR 规则集全部下载到本地项目中，保留原始的目录结构，并将配置文件中的链接全部替换为您个人的 GitHub 仓库 Raw 链接。这样当您将项目 push 到 GitHub 后，即可完全自主管理这些规则。

## 现状分析
- [config.ini](file:///c:/Users/allan/projects/Personal-ACL/config.ini) 目前是一个基于 ACL4SSR 的模板文件。
- 文件中包含 13 个 `ruleset` 规则，均指向 `https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/` 域名下的 `.list` 文件。
- 项目当前仅有 `config.ini` 文件，不包含具体的规则内容。

## 提议更改
1. **自动下载并创建规则集文件**
   - 通过脚本自动提取 `config.ini` 中的所有 `.list` URL。
   - 在本地项目中建立对应的文件夹结构（即 `Clash/` 和 `Clash/Ruleset/` 目录）。
   - 将所有 13 个 `.list` 文件（如 `LocalAreaNetwork.list`, `SteamCN.list` 等）的内容抓取并保存到上述对应的本地目录中。
2. **更新 [config.ini](file:///c:/Users/allan/projects/Personal-ACL/config.ini)**
   - 将文件中的基础引用路径：
     `https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/`
   - 全局替换为您个人仓库的路径：
     `https://raw.githubusercontent.com/allankevinrichie/Personal-ACL/master/`
   - 此更改适用于在线版的 Subconverter 订阅转换服务。

## 假设与决策
- **目录结构**: 已与您确认，保持原有的目录结构进行存放，方便后续与开源仓库进行对照或合并。
- **引用方式**: 已与您确认，使用您的 GitHub Raw 链接作为规则的在线引用目标，而不是本地相对路径。

## 验证步骤
1. 确认 `Clash/` 及 `Clash/Ruleset/` 目录已成功创建，且包含 13 个带有有效规则内容的 `.list` 文件。
2. 确认 `config.ini` 中的 `ruleset` 链接均已更新指向 `allankevinrichie/Personal-ACL`。