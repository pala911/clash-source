# clash-source 运行报告

- 生成时间：2026-12-02 02:30:51（UTC 记录：2026-12-02T02:30:50Z）
- AI 模式：`http`
- 订阅入口：`https://pala911.github.io/clash-source/profile.yaml`
- 备用入口（github.io 不达时）：`https://gh-proxy.com/raw.githubusercontent.com/pala911/clash-source/gh-pages/profile.yaml`
- jsdelivr 备用：`https://cdn.jsdelivr.net/gh/pala911/clash-source@gh-pages/profile.yaml`

## 质量分桶（决定手机上 AUTO 组里有哪些源）

| 组 | 含义 | 源 |
|---|---|---|
| AUTO | 参与自动竞速 | ruk1ng001、zhuhaiuk、anaer、ssrsub |
| 备用 | 不自动竞速，手动切 | leilaomi、passcro |
| 观察 | 本机实测不达标 | - |
| 视频 | 本机实测高带宽（手动切） | 未生成：达标且能在本轮稳定池里对上的节点只有 3 个（< 4） |

排序依据是**国内口径**（本机全量探针的多轮均值）。美国 CI 口径不用来排序 —— 实测 Spearman rho 仅 0.48，排名不可信。

| 源 | 多轮均值 | 分组依据 |
|---|---:|---|
| anaer | 62.6% | 本机 62.6% |
| leilaomi | 59.7% | 本机 59.7%（达标，但 AUTO 只取前 4） |
| passcro | 57.9% | 本机 57.9%（达标，但 AUTO 只取前 4） |
| ruk1ng001 | 66.2% | 本机 66.2% |
| ssrsub | 61.8% | 本机 61.8% |
| zhuhaiuk | 65.0% | 本机 65.0% |

## 各源漏斗

| 源 | 原始 | 产出 | AI 剔除(簇/节点) | 镜像回退 | 分组 | 备注 |
|---|---:|---:|---:|---|---|---|
| anaer | 42 | 35 | 0 节点 | 否 | auto | 跨源去重 -3 |
| passcro | 32 | 12 | 0 节点 | 否 | 备用 | 跨源去重 -16 |
| zhuhaiuk | 35 | 33 | 0 节点 | 否 | auto | 跨源去重 -1 |
| ssrsub | 410 | 390 | 0 节点 | 否 | auto | 跨源去重 -9 |
| ruk1ng001 | 53 | 49 | 0 节点 | 否 | auto | - |
| leilaomi | 55 | 54 | 0 节点 | 否 | 备用 | 跨源去重 -1 |
| wzmfree | 58 | 0 | 0 节点 | 否 | - | 跨源去重 -50 |

合计产出 **573** 节点（合并池 573；跨源内容去重剔除 80）。

> 注意：节点数 ≠ 可用性。真实质量门禁是 **youtube/generate_204 探针**（手机/PC 侧 mihomo 自己跑）；CI 在美国机，连通性检查只能删明显死的。

## ⚠ 本次告警

- anaer AI 部分批次不可用（相关批次保留全部节点）：全部批次失败
- passcro AI 部分批次不可用（相关批次保留全部节点）：全部批次失败
- zhuhaiuk AI 部分批次不可用（相关批次保留全部节点）：全部批次失败
- ssrsub AI 部分批次不可用（相关批次保留全部节点）：全部批次失败
- ruk1ng001 AI 部分批次不可用（相关批次保留全部节点）：全部批次失败
- leilaomi AI 部分批次不可用（相关批次保留全部节点）：全部批次失败
- wzmfree AI 部分批次不可用（相关批次保留全部节点）：全部批次失败
- wzmfree 全部 50 个节点与更优源内容重复，本轮不挂载该源（sources.yaml 未改；是否换源由联赛/补员决定）
- 视频组未生成：达标且能在本轮稳定池里对上的节点只有 3 个（< 4）

## 硬过滤命中 TOP（按源）

- 无记录

## AI 处置摘要

- **anaer**：审 0 节点，剔除 0 节点（全部批次失败）
- **passcro**：审 0 节点，剔除 0 节点（全部批次失败）
- **zhuhaiuk**：审 0 节点，剔除 0 节点（全部批次失败）
- **ssrsub**：审 0 节点，剔除 0 节点（全部批次失败）
- **ruk1ng001**：审 0 节点，剔除 0 节点（全部批次失败）
- **leilaomi**：审 0 节点，剔除 0 节点（全部批次失败）
- **wzmfree**：审 0 节点，剔除 0 节点（全部批次失败）

## 产物

- `dist/profile.yaml` —— 手机订阅入口（组结构 + 规则 + providers）
- `dist/nodes/<源>.yaml` —— 各源过滤后节点池（provider 格式）
- `dist/nodes/all.yaml` —— 全源合并池（名字带源前缀）
- `dist/raw/<源>.yaml` —— 未过滤原始（仅当 `--keep-raw`，对比用，手机别订阅）
