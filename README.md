# clash-source

自建 Clash 节点源仓：**定时抓取多个免费源 → 归一去重 → 硬过滤 → AI 审核 → 按实测质量分桶 → 产出手机可直接订阅的完整 profile**，并用三个视角的真探针维护「源的健康档案」与「节点的稳定性档案」。

存在意义：免费通病是「池子大 = 死节点海」。同一个源在不同视角下通过率能差 **4~13 倍**（见 §7），所以「哪个源好」这件事本身就需要多视角交叉验证，不能靠单一测速。

而「哪个源好」也还不够 —— 同一个源里，快但一周只活 50% 的节点，会被 `url-test` 一直选中，因为它每次测都快。**长期稳定性**是 `url-test` 完全看不见的一维，本系统单独测它（见 §5）。

---

## 1. 日常怎么用

**手机订阅地址**：打开本仓 `dist/profile.yaml`，**文件头注释里印着主链和全部备链**
（订阅链只在 profile 头注释这一处维护，本文档不复制，保证改基底永远不失同步）。
- 主链 = GitHub Pages：gh-pages 每轮全量重建，CI 发布 1~2 分钟内就是新版
- 备链之一 = gh-proxy 中转，**零缓存**（改了配置后最快可拉）
- 备链之一 = jsdelivr：直连可达，但分支引用缓存 ~12h（救急别用它）

添加到 Clash Verge / Clash Meta / Mihomo 为「订阅」即可。⚠ 蜂窝网络（手机流量）
下 nodes 直链几乎必挂——profile 内部已把节点池指向镜像分发（见 §9 已知坑）。

### 1.1 手机上会看到哪些组

| 组 | 类型 | 里面是什么 | 需要管吗 |
|---|---|---|---|
| `PROXY` | select | 默认选 `FAILOVER` | 平时不用动 |
| `FAILOVER` | fallback | 全部启用源，逐个兜底 | 不用动 |
| **`AUTO`** | url-test | **只有「达标源 × 稳节点」**，每 120 秒重测取最快 | **这是你用的那个** |
| `视频` | url-test | **本机实测 ≥0.6 MB/s（约 1080p）的节点**，最多 40 个 | 不用管：视频类规则自动走它 |
| `备用` | select | 达标但未进 AUTO 的源 + T2 位置敏感源 + `不稳定` 组 | 想换源时手动切 |
| `观察` | select | 本机实测通过率 < 8% / 无探针数据的源 | 基本不用管 |
| `不稳定` | url-test | 历史可用率偏低的节点 | 路由变了才需要 |
| `SRC-<源名>` | url-test | 单源的节点 | 排查单源时用 |
| `Claude` / `Gemini` | select | 全部启用源 | 不用动 |

**只有 `AUTO` 和 `视频` 会自动竞速**（视频组只在你手动切过去时参与）。差源和历史不稳的节点被排除在竞速之外 —— 不是删掉，仍然能从 `备用` 组手工切到。

> `视频` 组来自本机 12:30 链的真实下载测速（`state/speed_latest.json`），
> 不是健康检查延迟。实测「存活」节点里有一半真实下载直接失败，
> 所以这个组**只收跑得动的节点**；测速数据超过 48 小时构建侧会跳过该组。
>
> 视频类规则（`YouTube` / `Netflix` / `ProxyMedia` / `Bahamut` /
> `BilibiliHMT`）会自动指向 `视频` 组，**更新订阅即生效，不用手动切组**。
> 大陆 Bilibili / ChinaMedia 仍走 `DIRECT`（国内 CDN 直连更快，也不烧代理流量）。

profile 含两层，节点更新不必等 profile 刷新：

| 层 | 文件 | 更新频率 |
|---|---|---|
| 结构层 | `profile.yaml` | 每 6 小时（= L1 流水线一轮） |
| 节点层 | `nodes/*.yaml` | 每 6 小时（同一条流水线里一起产出） |

> ⚠ **两层是同一轮流水线一起重建的**，不是两个独立任务。
> 而 **L2（本机探针）只推 `state/`，从不碰 `dist/`** ——
> 所以「节点新不新鲜」完全取决于 L1 跑得勤不勤（见 §3）。

### 1.2 iOS 精简版（`mobile.yaml`）

iOS 的系统网络扩展有约 **50 MB 内存上限**，超了会被系统直接杀掉（jetsam，
无错误日志，表现就是「打开代理 2 秒后自动关闭」）。内存的第一变量是**节点数**，
不是源数：7 源完整版仍有 7 个稳定池 + 6~7 个 `SRCFL-*` 不稳定池 = 13~14 个
provider、约 1060~1150 个节点；按 120 节点 46.5 MB / 5700 节点 95 MB 两点估算
约 **55 MB**，仍在 iOS 上限之上。

`dist/mobile.yaml` 是同一轮流水线**顺带产出**的精简版（**不额外抓源、不额外探测、
不额外调 AI**，只是从内存里已有的稳定节点取样）：

| 项 | 完整版 | 精简版 |
|---|---|---|
| provider 数 | 13~14 个（7 稳定池 + 6~7 不稳定池） | **1 个**（`nodes/mobile.yaml` 单池） |
| 节点数 | ~1060~1150 | **≤120**（首选源先吃满、其余源补位 + `server:port` 去重） |
| 组类型 | select / url-test / fallback | **只有 select + url-test**（Karing 官方不支持 fallback/load-balance/relay） |
| rule-provider | 33 个 | 33 个，但**全部 `lazy: true`**（命中才加载） |
| 静态代理「家里路由」 | 有 | 无（手机用不到） |
| 实测峰值 | 95 MB（5700 节点旧版） | **46.5 MB**（同内核、同机器） |

取样不是「按源顺序取满」，而是**两段式**：先按联赛排名从 AUTO 组源里每源取
最多 25 个，再用备用/观察源补到 120。这样首选源因隔离/换位减少时池子不会缩水
（2026-11-20 修：旧实现只取首选源，首选源耗尽就停，实测只有 86/120）。

订阅地址同样只写在 `dist/mobile.yaml` 文件头注释里。iOS 上（Clash Mi / Karing）
优先用这一条；桌面/安卓继续用完整版 `profile.yaml`。

### 1.3 七源末位淘汰联赛（2026-11-02）

启用源稳态 **7 个**（`refill.py` 的 `TARGET_CAP=7`），AUTO 只挂**国内口径
排名前 4**（`build.py` 的 `AUTO_MAX=4`），其余达标源在「备用」组手动可切。

换位规则（`src/league.py`，本机 12:30 链每日一轮）：

- 挑战者 = 评估通道里 approved 且未入组的候选 + 被降级的 `relegated` 源（每轮重探）
- 通道候选要求**至少 5 个样本**（2026-11-21 由 20 下调，与评估阶段
  `MIN_NODES=5` 对齐；低于 5 的候选在评估时已被拒）：7 个节点里 3 个活的
  42.9% 与 184 个节点的 26% 不是同一量纲，靠 alive ≥ 3 + 5pp 防抖兜底
- 通道候选按**仓库内文件身份 + 仓库**两级判重：同一源在通道里会有 raw /
  ghproxy / jsdelivr 三种写法（实测一份源三条结论），同一运营方的另一个文件
  也不许重复入册
- 挑战者（alive ≥ 3）超过**在册末位 +5pp** → 换位：末位打 `relegated` 日期标
  退回竞争池，挑战者入册；每轮 ≤1 次、间隔 ≥24h
- 被淘汰源**不消失**：留在 `sources.yaml`（enabled=false）每轮重探，翻盘即回归
- 隔离源（`archive/`）恢复也走这条池子：`health.py` 本机连续 2 轮达标后打
  `relegated` 标、保持 `enabled: false`，同样要赢在册末位 +5pp 才入册
- 排名只用国内口径（美国 CI rho=0.48 不可排序）；scope=ci 的探针文件会被
  league 拒绝消费
- 0 节点源按 0 分排名、不冻结联赛：探针里 `nodes==0` 且未 settled，或构建
  `dist/manifest.json` 确认 `kept==0`（典型：与更优源 100% 内容重复、本轮
  不挂载，连 `dist/nodes` 文件都不写）→ 按 `(0.0, 0.0)` 参与排名；只有
  `nodes>0` 未 settled（探针时间盒没测完）才按「缺速率」整轮 hold，避免
  把好源误判成末位
- 退出码：0=已换位，2=拒绝写入，3=本轮无换位（调用方不得产生空提交）

门禁：`tools/test_league.py`（决策/防抖/alive 门槛/通道样本门槛/通道与回归
两条写入路径/换位对账/cap 守恒/0 节点与未挂载源不冻结联赛）。

---

## 2. 系统怎么跑

```
    ┌────────────────────────────────────────────────────────────┐
    │  每 6 小时（自动）  GitHub Actions（美国 runner）            │
    │  抓取 7 源 → 硬过滤 → AI 审核 → build                      │
    │                                          │                  │
    │                              ┌───────────┴────────────┐     │
    │                              │ 按实测质量分桶          │     │
    │                              │ + 节点稳定性加权        │     │
    │                              └───────────┬────────────┘     │
    └──────────────────────────────────────────┼──────────────────┘
                                       提交 dist/
                                               ▼
                     gh-pages ──▶ 手机订阅（profile.yaml + nodes/*.yaml）
                                               │
       ┌───────────────────────────────────────┼────────────────────────┐
       ▼                                       ▼                        ▼
 source_health.json                 probe_latest.json            node_stability.json
 （源健康档案，含双视角分级）        （本机本轮全量探针）         （节点级可用率档案）
       ▲                                       ▲                        ▲
       │                    ┌──────────────────┴────────────┐           │
       │                    │  每日 12:30  本机全量探针      │───────────┘
       │                    │  scope=local（家用宽带）       │
       │                    │  与手机同源，唯一有权判优      │
       │                    └───────────────────────────────┘
       │
       │   ┌────────────────────────────────┐      ┌──────────────────────────────┐
       ├──▶│ 每日 04:00 云效杭州（第二视角）│      │ 每 6 小时 美国 CI（判死唯一）│
       │   │ scope=cnci，抽样 30/源，~75 秒 │      │ 连续 0 活且横跨 48h → 降级   │
       │   │ 结果推回主仓 state/            │      └──────────────────────────────┘
       │   │ 只做交叉分级，无否决权        │
       │   └────────────────────────────────┘
```

云效那一层的数据经 `tools/ci_push_main.py` 推到主仓（Contents API 优先，git 兜底）。**推失败不影响探针**，结果仍安全存在 Codeup 的 `results/`。

> ✅ **2026-10-16 已打通**：实测 `status=ok-api`，主仓里已出现**云效自己推的提交**
> （`chore: cnci 探针存档 <时间戳>`），`state/probe_cnci_latest.json` 与 `results/`
> 都由云效写进来了。现在想知道通没通，跑 `python tools\cnci_status.py` 即可
> （读 Codeup 里的 `results/push_main_last.json`）。
>
> 前提是流水线变量里有 **`GH_PAT`**（私密模式）—— 缺了脚本会**直接跳过且不报错**，
> 留痕会把这种情况写成 `status=no-pat`。
>
> ⚠ 两条通道的实测脾性：**git 通道从云效基本不通**
> （`fatal: unable to access ...：Empty reply from server`），
> Contents API 才是主通道，而且**会间歇失败**（同一天 19 ✓ / 20 ✗ / 21 ✓）——
> 所以 API 重试提到了 5 次，留痕也会把 API 那次失败的原因单独记下来。
>
> ⚠ git 后备通道现在有**总墙钟预算**（`PUSH_GIT_DEADLINE`，默认 150 秒）：
> 预算用完就认输（`status=fail-git-timeout`）。加它是因为实测一次回退把一轮
> 从 90 秒拖到 **578 秒（核分 3 → 19，6 倍）**，而结果还是失败。

---

## 3. 三层各干什么、谁能改什么

| 层 | 位置 | 频率 | 规模 | **权限** | 成本 |
|---|---|---|---|---|---|
| **L1** | 美国 GitHub Actions | **每 6 小时** | 全量（~3800 节点） | **唯一有权判死**（降级） | public 仓免费 |
| **L2** | 你的 PC（计划任务） | **每日 12:30** | 全量 | **主判优**（排序分桶、节点加权） | 0 |
| **L3** | 云效杭州 | 每日 04:00 | 抽样 30/源，75s | **第二视角分级**（T1~T4） | 3000 核分额度用 **3.1%**（~3 核分/轮） |
| 备份 | Gitee `andywx/ci-probe-test` | — | — | 内容与 Codeup 逐字节一致 | 0 |

权限分配的依据见 §7。

> ⚠ **L3 现在是「单次触发」：每天 04:00 一轮。** 云效的定时触发有两种，
> 用错会静默变成「一天跑很多轮」：
>
> | 模式 | 语义 |
> |---|---|
> | **单次触发**（线上用的） | 指定日期（周一~周日）+ 指定时间，每个选定日**一次** |
> | 周期触发 | 指定日期 + **时间段**，在时间段内**每 N 分钟触发一次** |
>
> 曾经配成过 `周期触发 04:23 → 04:30 / 间隔 10 分钟`，于是窗口里跑了两轮
> （实测 04:23:05 与 04:30:05）—— 那不是"每天两轮"的设计，是周期语义的必然结果。
>
> 触发器**没有 OpenAPI**（`UpdatePipeline` 的 body 只有流水线 YAML），只能在控制台改；
> 但可以读回来核对：`python tools\cnci_trigger.py --triggers`。
>
> 另：每天一轮会让双视角分级攒够 7 轮需要 **7 天**（两轮时 ~3.5 天）——
> 额度上完全无所谓：实测 **~3 核分/轮**（构建 90 秒 × 2 核 × 系数 1），
> 每天一轮才用掉 3000 核分/月的 **3.1%**（每小时一轮也才 75%）。
> 真正贵的是**失败轮**：API 挂了回退 git 通道，一轮要烧 578 秒 = 19 核分。

---

## 4. 各个模块的作用

### 主流程（`src/`，每 6 小时的 CI 跑）

| 模块 | 作用 | 关键点 |
|---|---|---|
| `fetch.py` | 抓 `sources.yaml` 里启用的源（当前 7 个） | 走 GitHub API 取 base64（`raw.githubusercontent.com` 国内必墙） |
| `filters.py` | 硬过滤：明文协议放行、按簇聚类、`exclude_filter` | **明文 http/socks5 必须放行**（实测 545 明文通过 32%，733 加密协议只 1.9%）；`exclude_filter` **必须逐源取值** |
| `ai_review.py` | AI 审核，按「簇」而非按节点审 | 4831 节点 → 1683 簇。给 LLM 的协议是「只报要删的」 |
| `ai_backends.yaml` | 多后端故障转移链 | 腾讯 tokenhub / 硅基流动 / OpenRouter 三云冗余 |
| `build.py` | 产出 profile + 节点文件 | **代理组全部动态生成**（见 §5）；模板只提供规则/dns |
| `run.py` | 流水线主入口 | 两阶段并发：抓取+硬过滤 ‖ AI 审核 |
| `report.py` | 生成 `reports/` 审计留痕 | 含质量分桶表：每个源为什么在那组 |

### 健康档案（`src/health.py`）

维护 `state/source_health.json`，就地改写 `sources.yaml` 的 `enabled`。

- **降级**：CI 口径连续 3 轮 `alive == 0`，**且这些轮次横跨 >= 48 小时** → `enabled: false` + 移入 `archive/`
  （跨度这条是 2026-10-16 加的：cron 从每周提到每 6 小时后，只数轮数会把判死从 3 周变成 18 小时）
- **恢复**：本机口径连续 2 轮达标（`alive >= 5` 且 `rate >= 8%`）→ 从 `archive/` 摘掉、
  打 `relegated: 'YYYY-MM-DD'` 标交回**联赛挑战者池**（**不直接 `enabled: true`**）。
  是否真正入册由「超在册末位 +5pp」决定（见 §1.3「七源末位淘汰联赛」）。
  回归通道：`local_probe` 每轮把历史库源抓取+分层抽样 30 个写到
  `state/archive_nodes/<name>.yaml`（gitignore），`probe.py` 以 `arch__<name>` 一并探。
- **双视角分级**：本机 × 云效交叉，分 T1/T2/T3（见 §7）；分级只用于展示与 enabled 源的排序
- 永不删除源本体，只改开关

### 真探针（`src/probe.py`）

用 mihomo 内核起 file provider，探测 `youtube.com/generate_204`。

| 参数 | 作用 | 注意 |
|---|---|---|
| `--sample N` | 每源分层抽样 N 个节点 | **按服务器 IP 网段分层**，不是随机抽 |
| `--scope` | `ci` / `local` / `cnci` | 决定这轮数据能参与什么决策 |
| `--hc-timeout` | 单节点探测超时，默认 8000ms | **直接线性偏置 alive**。调小它 = 批量制造假死亡 |

✅ **收敛现在很快**（2026-10-16 实测，当时 12 源）：CI 全量 **262 秒**、本机
**8.7 分钟**、12/12 源全部测完（现在 7 源只会更快）。以前跑满预算仍不收敛，
根因是「一个加载不了的 provider 会让收敛判定永不成立」—— 见 §9 的 sni 那条。

### 节点稳定性（`src/node_stability.py`）

维护 `state/node_stability.json`：`{源, 轮次, 存活轮次, 最近 8 个存活延迟}`。

- **指纹取「整份配置去掉 name」的 sha1** —— 用节点名做键是错的，名字每天都在变（国家标签、序号重排）
- **只记录 `scope=local` 的全量轮次**（抽样会误伤未抽中的节点；`ci` 是美国视角）
- 剪掉 30 天未出现的

### 云端与运维（`tools/`）

| 文件 | 作用 |
|---|---|
| `local_probe.py` | 本机探针入口，供计划任务调用 |
| `run_local_probe.cmd` | 手动入口（计划任务已改为 **pythonw 直跑** `src/local_probe.py`，无窗；本 .cmd 仅剩手动用途，效果相同，**必须纯 ASCII + CRLF**） |
| `probe_payload.py` | 云端仓库内容的**唯一来源**（Codeup 与 Gitee 共用） |
| `sync_and_probe.sh` | 云端探针唯一入口：同步（带重试）→ 跑探针 → 推主仓 |
| `ci_probe_run.py` | 云端探针执行器：解压内核、vendor yaml、跑探针、commit 结果 |
| `ci_push_main.py` | 把云效结果推回主仓（Contents API 优先，git 兜底，**永不失败**）；本轮结果落成 `results/push_main_last.json` |
| `cnci_status.py` | 本机读上面那份留痕，直接给结论：回传通没通、为什么没通 |
| `cnci_trigger.py` | 用云效 OpenAPI 触发/查看 L3 流水线（**接入点别弄错**，见 §9） |
| `check_ci_scripts.py` | **Python 3.6 静态门禁**（28 个文件，交付前必跑） |
| `speed_test.py` | **节点带宽实测**（本机口径；起独立 mihomo 逐个切节点真下载，结果写 `state/speed_latest.json`，供「视频」组消费） |
| `test_stability.py` / `test_build_groups.py` / `test_health_tiering.py` | 三组回归测试 |
| `verify_profile.py` | **用真 mihomo 内核校验生成的 profile**（见 §9） |
| `restore_codeup.py` / `CI_RECOVERY.md` | 云效组织被删后的灾难恢复 |
| `codeup_push.py` / `gitee_push.py` | 推送云端内容到两个远端 |

---

## 5. 「每次用都是多源中最优」是怎么实现的

这是三个维度分给三个执行者，**各管各的时间尺度**：

| 维度 | 谁负责 | 为什么不是别人 |
|---|---|---|
| **选哪个源** | 探针（多轮均值 + 云效否决） | 源质量是**天**级别的慢变量 |
| **选哪些节点进池子** | 探针（历史可用率） | 稳定性是**周**级别的慢变量 |
| **此刻选哪个节点** | Clash `url-test`（每 120 秒） | 节点状态是**秒**级别的快变量 |

三层探针**做不到**第三件事，也不该做 —— 每天跑一次的探针，用它选节点等于用昨天的信息挑今天的。

### 5.1 质量分桶（build.py 动态生成）

```
AUTO   url-test   只放达标源（本机多轮均值 ≥ 8%），前 4 名降序（AUTO_MAX）
备用   select     达标但未进 AUTO（前 4 名之外）+ T2 位置敏感 + 不稳定组
观察   select     本机 < 8% / 无本机探针数据
FAILOVER fallback 保留全部启用源（安全网不被质量分桶削掉）
```

`dist/manifest.json` 和 `reports/latest.md` 的「备用」行与 profile 的备用组同源，
包含被 `AUTO_MAX` 挤出的达标源 —— 2026-11-04 修过一次只写 T2 源、导致报告显示
「备用 -」而手机里实际有源的口径不一致。

**跨源内容指纹去重（2026-11-05）。** 同一份节点配置（去掉 `name` 后的完整字段）
在多个源出现时只保留一份，按本机质量分降序优先保留高质量源。**不是按
`server:port` 去重**：同一 IP:port 上可能有不同 uuid/password 的合法节点
（`ruk1ng001` 单源内就有 34 个），按端口去重会误删。剔除数记在
`manifest.totals.dup_removed` 与 `manifest.sources[].dup_removed`，报告漏斗的
备注列写「跨源去重 -N」。若某个源 100% 都是重复内容，本轮**不挂载该源**
（`sources.yaml` 不动，是否换源仍由联赛/补员决定），并在告警区说明。

**排序只用国内口径。** 美国 CI 的 Spearman rho 仅 0.48，不可排序（shaoyouvip 美国 81.2% #4 / 国内 6.2% #11 垫底）。

达标源不足 3 个时**构建直接失败** —— 宁可不出也不给一个残缺的自动组。

### 5.2 节点稳定性加权

被判不稳的节点写进 `nodes/<源>--flaky.yaml`，从 `nodes/<源>.yaml` 里移出，
以 `SRCFL-*` provider 挂到「不稳定」组 —— **仍可用，只是不自动竞速**。

三重保险，每条对应一种「把池子砍空」的失败方式：

| # | 触发条件 | 行为 |
|---|---|---|
| 1 | 攒够 5 轮的节点 < 100 个 | **完全不加权** |
| 2 | 节点没有历史 | **一律保留**（新节点不该因「未知」被淘汰） |
| 3 | 单源保留数低于地板 | 该源整体不砍 |

**被移出的节点仍会被探针测量**（探针的发现逻辑是 `glob('*.yaml')`）——
不测就永远无法翻盘。`<源>--flaky` 这个伪源名在 `health.py` 里被过滤，不进健康档案。

---

## 6. 前置要求

| 组件 | 要求 | 备注 |
|---|---|---|
| GitHub Actions | 本仓 public，**Actions 分钟数免费** | job 超时 90 分钟 |
| 云效（L3） | **Python 3.6.8**、2 核、38GB 磁盘 | 内核与 vendor PyYAML **已预置进仓库**，不现场下载 |
| 云效环境变量 | `GH_PAT` = 对本仓有 Contents 写权限的令牌 | 不配也能跑，只是数据不回主仓 |
| 本机（L2） | Windows + Clash Verge 的 `verge-mihomo.exe` | 每日 12:30 |
| 开发 | portable-git（无系统 git）、Python 3.11 | GitHub 直连被墙，push/API 走 `127.0.0.1:7897` |

**凭据**（全部在 `.gitignore` 内，仓库是 public 绝不能入库）：

```
.aikey-token        GitHub PAT（写 Actions secrets + 推云效结果）
codeup.token        云效个人访问令牌（原始）
codeup.https        登录账号 + 令牌（由 codeup_auth.py 生成）
gitee.token         Gitee 私人令牌
aliyun.token        阿里云账号密码
tx.aikey-token      腾讯 tokenhub
```

---

## 7. 三条铁律

### ① 判死（降级）只能由 L1（美国）做

国内发起探测时 `alive == 0` 是**歧义的** —— 节点真死了？还是它的 IP 被 GFW 阻断、我根本连不上？两者在数据上完全一样。

> 推论：**即使买国内服务器，也只能把「判优」搬过去，判死仍得留在美国。**

### ② 排序与节点加权以 L2（本机）为主，L3 只做交叉验证

**L2 是主排序依据**，因为家用宽带与手机同源。

L3（云效）**不参与排序、不决定升降级**，只提供第二个固定视角：

```
隔离源恢复（archive → 挑战者池）：本机连续 2 轮达标 → 打 relegated 标
是否入册：联赛 +5pp 换位规则（比较当前在册末位），仍受每轮 ≤1 次 / 24h 节流
云效的角色：给 enabled 源算 T1/T2/T3/T4（T2 会被 build 降到「备用」），
           并对 auto_added 源的质量退出提供第二口径
```

为什么恢复不再要求云效否决：**cnci 只探 enabled 源**（`tools/ci_probe_run.py`
读 `dist/nodes`），隔离源永远攒不到 ≥7 轮云效数据 —— 旧 T1 回收闸门是一条
**永远过不了**的死路（2026-10-30 隔离的 anaer/passcro/wzmfree 实证）。
联赛的 +5pp 比较的是当前池子末位，比固定 8% 更贴合真实竞争；且恢复只是回到
挑战者池，**不直接启用**，失败方向是「继续留在池子里」，可逆无害。

### ③ 为什么需要三个视角，而不是一个

假设「用户的手机在家宽上用」，则本机是唯一真值。但**手机位置是移动的** ——
跨运营商、跨地区、跨 4G/家宽。实测 `rho(云效, 本机)` 仅 **0.734**：
两个视角看的是不同的网络，各自成立但都不完整。

所以**分歧本身就是要用的信息**，据此分四档：

| 本机 | 云效 | 分级 | 含义 |
|---|---|---|---|
| 达标 | 达标 | **T1** | 到处能用 |
| 达标 | 不达标 | **T2** | 位置敏感，build 会把它降到「备用」组 |
| 不达标 | 达标 | **T3** | 机房友好，低优先级 |
| 不达标 | 不达标 | **T4** | 两视角都不行，该考虑降级 |

实测印证：`snakem982` 云效 0% / 本机 15.4% → **T2 位置敏感**（该源 63 个节点里 40 个是域名型免费中转，普遍封禁机房 IP）；`ermaozi` 云效 13.3% / 本机 2.9%、`autojiedian` 云效 16.7% / 本机 4.0% → **T3 机房友好**。
> 注：分级生效后（9 轮窗口）snakem982 落在 **T3**（本机 5.5%/云效 18.6%）而非 T2 ——
> 它本机最近几轮掉到了 5~7%，四格归属随数据走，这正是分级要的效果。

> ⚠ **T4 这一格曾经根本不存在。** 代码只有三个分支，`else` 同时吃掉了
> 「本机差+云效达标」和「本机差+云效也差」，于是**到处都不行的源被标成
> 「机房友好」**——而 T3 按规划要用于降优先级，这个标签是主动误导。
> 更巧的是 12 个真实源里**没有一个落在第 4 格**，所以测试全绿也说明不了问题。
> 现在 `test_health_tiering.py` 用合成源 `demo_t4` 覆盖该格，并断言**四格全覆盖**。

> ⚠ 云效轮次不足 7 轮时分级显示 `?`，只影响展示与 AUTO 排序，**不影响恢复**。
> 单轮噪声实测 avg 5.5pp / max 16.7pp，与 8% 阈值同量级，单轮不可用于判定。
>
> ✅ **2026-10-16 分级已生效**（把 Codeup 里攒着的 9 轮历史回放给 health.py，
> 不用等一周）。当时 12 源：9 × T1、ermaozi / snakem982 / autojiedian × T3
> （2026-11-02 起稳态 7 源）。
> ⚠ 别用"一天多跑几轮"去凑 7 轮 —— 7 轮的用意是**跨时间平均**抵消单轮噪声，
> 同一天里连跑的轮次高度相关，抵消不了。额度也完全够（~3 核分/轮）。
>
> **阈值校准已排期（2026-10-30）**：跑 `python tools\calibrate_report.py`
> 生成 `reports/calibration_<日期>.md`（只出数据：各源 σ、噪声-窗口曲线、
> 8% 线附近的临界源），**由人**据此决定 8%/7 轮要不要动。
> 首份基线报告见 `reports/calibration_20261017.md`（当时云效仅 9 轮，
> 噪声-窗口曲线在 N=7 处 ~3.0pp，尚未到 2pp 目标 —— 届时数据翻倍再判）。

---

## 8. 出问题的影响

| 故障 | 影响 | 严重度 | 表现 |
|---|---|---|---|
| **L1 挂了** | 订阅不更新；差源不下线 | **高**（唯一影响日常体验的） | 手机上节点越来越旧 |
| **L2 挂了** | 排序用旧数据、分桶退化；节点加权停更 | 中 | 分桶反映的是上次跑时的质量 |
| **L3 挂了** | enabled 源只剩本机单视角分级；恢复与订阅不受影响 | 低 | 主仓 `state/probe_cnci_latest.json` 停止更新 |
| **本机连不上 GitHub** | 云效结果进不了主仓 | 低 | 分级显示「无云效口径数据」，其余正常 |
| AI 后端全挂 | 不再剔除广告节点 | 中 | 节点名里出现引流信息 |
| 某个源挂了 | 连续 3 轮 0 活、横跨 >= 48h 后自动降级 | 无 | `sources.yaml` 里 `enabled: false` |
| **稳定性档案被污染** | 池子被误砍 | 中 | AUTO 里节点数骤减 |
| 云效组织被删 | L3 停摆 + Codeup 仓库丢失 | 中（有备份） | `restore_codeup.py --apply` + 按 `CI_RECOVERY.md` 重建 |

**共识：探针层的故障都是「保守失败」** —— 不会误杀源、不会让订阅变坏，只是少做事。真正不能挂的是 L1。

---

## 9. 运维

### 手动触发

```powershell
python tools\dispatch_workflow.py      # 触发 L1
python tools\check_run.py              # 看运行状态
tools\run_local_probe.cmd              # 跑 L2（+ --no-push / --scope-only）
python tools\cnci_status.py            # 看 L3 -> 主仓 的回传通没通（不用翻云效日志）
python tools\cnci_trigger.py            # 触发一轮云效探针，盯到结束，再自动读回传留痕
python tools\cnci_trigger.py --status   # 只看云效最近几次运行，不触发
```

> **`cnci_status.py`** 是 L3 那一层唯一的可读信号。回传链路刻意「绝不失败」
> （云效日志面板实测渲染不全，把流水线染红只会掩盖真失败），所以
> `ci_push_main.py` 每轮往 Codeup 仓落一份 `results/push_main_last.json`，
> 这个脚本 shallow-clone 出来直接给结论（回传正常 / 不通 + 原因 / 还没留痕过）。
> 退出码 0=正常、1=不通或主仓落后、2=读不到。
>
> ⚠ **云效有两套 OpenAPI 接入点，用错必然 404/401**（2026-10-16 在这上面栽了整轮）：
>
> | 版本 | 接入点 | 流水线路径 |
> |---|---|---|
> | 中心版 | `https://openapi-rdc.aliyuncs.com` | `/oapi/v1/flow/organizations/{orgId}/pipelines` |
> | **Region 版（我们）** | `https://{实例访问域名}` = 控制台那个 host | `/oapi/v1/flow/pipelines`（**不带 organizationId**） |
>
> 鉴权头一律 `x-yunxiao-token: pt-...`。找接口时的判据：
> `401 InvalidToken` = 路由存在但鉴权没过；`404 NotFound` = 没有这条路由；
> `200 + HTML` = 被控制台 SPA 兜底了、根本不是接口。

云效 → 流水线 → 运行。命令行：

```bash
ok=0; for i in $(seq 1 8); do git fetch origin && git reset --hard origin/master && { ok=1; break; }; sleep 20; done; [ "$ok" = "1" ] && bash tools/sync_and_probe.sh || { echo "同步失败"; exit 1; }
```

### 交付前必跑（全部二十二道）

```powershell
python tools\check_ci_scripts.py      # Python 3.6 静态门禁
python tools\test_probe_wiring.py     # 探针 ↔ 稳定性档案 的接线
python tools\test_health_tiering.py   # 双视角分级（四格全覆盖）+ 判死轮数/跨度双闸门 + 注释零丢失 + 判死→relegated 交回联赛（arch__ 回归通道）+ 自动补员退出（auto_added 旗标限定）+ 历史库 staging 抽样/stale 清理
python tools\test_build_groups.py     # 质量分桶 + 档案坏/缺时**降级发布** + 动态组容差形态
python tools\test_stability.py        # 节点稳定性加权 + 档案损坏时不许静默重建 + 未知=保留（样本不足不移出）
python tools\test_flaky_reprobe.py    # 被移出的节点能否翻盘
python tools\test_fault_injection.py  # 坏数据进来时是否明确报错
python tools\test_io_safety.py        # 坏数据不炸（列表混类型/畸形 src）+ 原子写（写一半不毁旧数据）
python tools\test_provider_load.py    # 一个畸形节点会不会让整源加载失败（真内核）
python tools\test_src_cfg_write.py    # 写回源清单只改 enabled，不抹注释
python tools\test_push_status.py      # 云效回传的留痕必落且本机不留垃圾
python tools\test_local_probe_obs.py  # pythonw（计划任务）下 health.py 的输出与失败必须可观测
python tools\test_local_probe_push.py # 本机推送：真竞态自愈 + 冲突干净 + 推送三连败后的「克隆-合并-补推」自动救援（成功/失败两向）+ 代理自愈开关 + pythonw 子进程全静默扫描
python tools\test_report_ai.py        # AI 留痕链：生产端键名 ↔ 报告/manifest
python tools\test_ci_workflow.py      # CI 推送必须带重试、失败不许染红（连带 skip 下游）
python tools\test_hardening.py        # 硬化回归：dist 残留清理 / raw 快照原貌 / TPM 闸门不死循环 / review_source 源级合同
python tools\test_refill.py           # 自动补员：cap/节流/排重/选优/命名/损坏/停用/dry-run + append-only 子序列断言
python tools\test_league.py           # 末位淘汰：决策/防抖/alive 门槛/通道样本门槛/通道与回归两条写入路径/换位对账/cap 守恒/0 节点与未挂载源不冻结联赛
python tools\test_mobile_profile.py   # 移动端精简版：单 provider / 120 节点上限 / 首选源不足时其余源补满 / 源间去重 / 只含 select+url-test（Karing 兼容）/ 规则集全 lazy
python tools\test_speed_test.py       # 带宽测速抽样：每源一半快+一半随机 / 跨源指纹去重 / 排除 mobile 与 --flaky / 按源轮转 / 分档统计 / 单节点硬截止
python tools\test_video_group.py      # 视频组：测速档案缺失/损坏/过期/非本机口径都跳过 / 阈值与上限 / 指纹关联 / provider+组+PROXY / video.yaml 生命周期 / iOS 不新增组
python tools\verify_profile.py        # 真 mihomo 内核校验
python tools\probe_field_types.py     # mihomo 接受哪些字段类型
```

> ⚠️ **`test_ci_workflow.py`** 守的是「**一次推送撞车 = 一轮 L1 层静默消失**」。
> 2026-10-18 实测（run #19）：`04:41:07` 本机探针推上 `078d4e7`，
> `04:41:32` CI 拿 25 秒前检出的旧基点做**裸 `git push`** → non-fast-forward 被拒
> → step 6 失败 → **后面 9 个步骤全部 skip**：gh-pages 不发布（手机订阅最多
> 6 小时不更新）、美国口径探针不跑（**唯一有判死权的那层没执行**）、健康档案
> 不算不提交（判死要攒的轮数被悄悄推迟）。
> workflow 里这样的裸 `git push` 有**四处**（产物 / 健康档案 / 候选池 / 自动补员）。
> 现在四处都走 `tools/ci_git_push.sh`：被拒就 `pull --rebase --autostash` 再推，
> 最多 3 次；**绝不是 force**（远端可能有本机探针的提交，force 会抹掉它）；3 次都失败降级成
> `::warning::` 且 `exit 0` —— 红只会连带 skip 下游，而提交还留在 workspace 里
> 会被后续步骤带上去，失败方向是「晚一轮」而不是「丢一轮」。
>
> 这道门禁**不只看静态**：第 6 段用 portable-git 的 `sh.exe` + 临时 git 仓库**真跑**
> 那个脚本（空跑 / 基点旧 / 用 `pre-push` 钩子真造出「pull 与 push 之间被插队」/
> 远端不可达），而且一律带 `-e`（GitHub 的 `run: |` 默认就是 `bash -e`）。
> 真跑当天就抓出三个坑：① 钩子是在 `GIT_DIR=<本仓>/.git` 的环境里跑的，不 `unset`
> 的话 `git -C 别的仓 push` 推的还是本仓的 ref（症状：外层 push 变空推、一次就成，
> 测试假通过）；② 「插队方」自己的基点也得先跟上远端，否则它自己先被 `fetch first` 拒；
> ③ 本机 `sh.exe` 里**没有 `sleep`**，所以重试间隔用 `CI_PUSH_GAP=0` 关掉
> （GitHub 上仍是 15 秒）。

> ⚠️ **健康档案坏/缺时：降级发布 + 大声告警**（2026-10-18 拍板，§75 #6）。
> 以前 `build.load_health()` 是 `except Exception: return {}` —— 档案一坏，
> 所有源都变成「无本机探针数据」→ 全进观察桶 → `AUTO_MIN` 断言炸 →
> **CI 每 6 小时红一次**，而报错说的是「本机探针没跑」，把方向指到了别处。
> 现在：订阅照发（手机不能因为一个辅助档案坏掉就 6 小时不更新），
> AUTO 名单退化成上一轮 `dist/manifest.json` 的名单（再退一步才用启用源顺序），
> 降级同时在三处喊出来（`::warning::` 注解 / 流水线日志 / `reports/latest.md` 告警区）。
> **损坏文件绝不重建、绝不改名** —— 那是 `health.py` 的职责（它 `exit 2` 并留证），
> `build.py` 只读（多轮历史覆盖掉就不可恢复，宁可不写）。
> 守这一条的是 `test_build_groups.py` 的场景 D/E。

> ⚠️ **`test_local_probe_push.py`** 用临时裸仓 + 两个克隆**真造**两种竞态
> （正常 / 被 CI 插队 / 同文件真冲突）。它上线当天就抓出一个真隐患：
> `git pull --rebase` **重放**提交时同样需要 committer 身份，而身份
> `-c user.name/email` 原来只传给了 `commit` 命令 —— 换机器、重克隆、或用别的
> 账号跑计划任务时，rebase 会 `fatal: unable to auto-detect email address`，
> 三次重试全废，最后还提示「多半是代理没开或 PAT 过期」（指错方向）。
> 现在身份随身带，失败提示附**最后一条真实错误**；而且每轮尝试前先
> `rebase --abort`，失败方向只能是「这轮推不上去」，绝不会是「仓库卡死」。
> 用例 B 会**断言第 1 次 push 真的被拒** —— 竞态没发生就必须红，不许绿着骗人。

> ⚠️ **推送前主动自愈代理**（2026-11-04 用户要求）：2026-11-03 12:37 代理不可用
> 时 push 三连败，救援也因 fetch 四连败告终，本机数据积压一天。现在
> `push_to_github()` / `rescue_push()` 会先做「7897 端口 + 经代理真实 HTTPS
> 访问 api.github.com」双重检查；不通就按「GUI 不在就起 Clash Verge、GUI 在但
> 内核死了就直接起 `verge-mihomo`」拉起，最多等 90 秒再推。
> 门禁里用 `ENSURE_PROXY=False` 关掉真网络调用，本地裸仓测试不受影响。

> ⚠️ **`test_health_tiering.py` 的 D 段**在 2026-11-20 之前守的是一条**从来没被
> 执行过的代码路径**：回收分支自 2026-10-15 分级抽成 `compute_tier()` 之后就读不到
> `cnci_ready`/`cn`（它们成了那个函数的局部变量），一进来就 `NameError`。
> 更根本的是 cnci 只探 enabled 源，隔离源永远攒不到 7 轮 —— 那条闸门本身是死路。
> B 方案把 D 段改成「`arch__` 抽样探针 → 本机 2 轮 → `relegated` 交回联赛」。
> 这段历史要留着：**退出码没人看、输出被 pythonw 吞掉，三个缺陷叠在一起，
> 才会长期看起来一切正常**。

> ⚠️ **`test_local_probe_obs.py`** 守的是「**静默**」本身：本机探针由计划任务用
> `pythonw` 跑（GUI 子系统，没有控制台，`sys.stdout is None`）。脚本自己把 stdout
> 接到 `logs/local_probe_stdout.log`、也给 `probe.py` 显式递了句柄，但 `health.py`
> 那处没有 —— 实测 12:41 那轮日志里 `[probe]` 行有、`[health]` **一行都没有**，
> 而且它的退出码从来没人看。健康档案那一步跑没跑、是不是崩了，全程不可观测。
> 现在：显式递句柄 + 检查退出码，失败会写进日志并反映到进程退出码。
> （⚠ 测试本体在**临时副本**里跑：真跑一轮 health.py 会往真实档案追加轮次、改写
> `src/sources.yaml`，那是判定历史，不能被测试污染。）

> ⚠️ **`test_report_ai.py`** 守的是一份**看起来很确定的假结论**：`report.py` 读
> `ai.reviewed`/`ai.dropped`，而线上在用的簇级口径只产出
> `dropped_clusters`/`dropped_nodes` —— `.get()` 全部落到默认值 0，于是
> 「AI 处置摘要：审 0，剔除 0」印了三天，而同一份 `manifest.json` 里
> `ai_usage.calls` 有几十次调用。两个函数各自都是自洽的，只有跨文件的键名对不上
> —— 所以它有一层是**扫消费端源码**、拿它去要求生产端，专门防这类漂移。

> ⚠️ **`test_src_cfg_write.py`** 守的是一个静默数据丢失：`write_src_cfg` 原来是
> `yaml.safe_dump(cfg) + 4 行固定表头`，**一次降级就把 `src/sources.yaml` 的注释从
> 23 行抹到 4 行**（实测）。丢掉的正是「为什么 `exclude_filter` 必须逐源」
> 「12% 通过率但 2100+ 节点」这类唯一留痕 —— `note:` 字段能留下结论，
> 留不下「为什么这么定」。现在改成**就地只改 `enabled:` 值**，
> 并加了一道「文本里的源与 cfg 对不上就整轮不写」的守卫。

> ⚠️ **`test_provider_load.py`** 补的是「**真内核跑起来整源消失**」这一类 ——
> 2026-10-16 实测：`dist/nodes/autojiedian.yaml` 里一个 `sni: false`（布尔塞进
> string 字段）让 mihomo 报 `'sni' expected type 'string'`，**892 个节点一个都没
> 加载进来**，而当时 7 道门禁全绿：
>
> | 为什么没抓到 | 它验的是什么 |
> |---|---|
> | `test_fault_injection.py` | 坏**数据**进不进来（这个是合法 YAML、字段名也在白名单里） |
> | `verify_profile.py` / `test_stability.py` 的 `mihomo -t` | **`-t` 不加载 provider** —— provider 的解析错误只在实例启动时才出现 |
> | `probe_field_types.py` | 逐类型规则本身对不对，不是「产出物能不能加载」 |
>
> 和坑 §33 同一类：**provider 级失败是全有全无、不报错、只少一个源**。
> 所以这个测试的**场景 A 必须复现基线**（原文件喂内核必须被拒），否则后面的
> 「修复后能加载」什么都不证明。

> ⚠️ **`test_fault_injection.py`** 逐个把输入搞坏（截断 JSON、字段类型漂移、
> 越界数值、空源清单），断言系统是**明确报错/明确降级**而不是静默按默认值走。
> 它逮到过三个静默失败：健康档案损坏会**静默从零开始**（丢光累积的多轮历史）、
> `sources: []` 会被**照单全收写回**（源清单进 git）、单源字段类型漂移会**崩掉整轮**。

> ⚠️ **`test_probe_wiring.py`** 补的是一个真实的、长期存在的静默失败：
> `probe.node_fingerprints()` 漏 `import yaml`，每次调用抛 `NameError` 被
> `except Exception: continue` 吞掉 → 稳定性档案**压根没生成**，而探针照常
> 打印正常结果、退出码 0。`test_stability.py` 那时是全绿的 —— 因为它测的是
> `node_stability.merge()` 这个**模块**，坏掉的是**模块与探针之间的连线**。
> **测模块不等于测接线。**

### ⚠ 为什么最后一道不能省

**真内核校验逮到过三个断言全绿但产出物坏掉的问题**：

| 症状 | 断言为什么没抓到 |
|---|---|
| `rules[43] [RULE-SET,claude,Claude] error: proxy [Claude] not found` | 只验了「组之间自洽」，没验「rules 的目标存在」 |
| `proxy group[14]: 备用: 'SRCFL-xxx' not found` | 断言写成 `p in gp or p in providers` —— provider 名也满足，而内核不接受 |
| 停用任一源导致构建失败 | 模板把 `SRC-*` 写死，断言没覆盖「源被停用」这个状态 |

> **断言只能验证你想到的东西。** 每次改组结构都必须让真 mihomo 吃一遍。

另外：`mihomo -t` 会试图从 GitHub 下 MMDB，国内连不上时 exit 也是 1，**会把真失败掩盖掉**。`verify_profile.py` 已先拷 Clash Verge 自带的 geodata 规避。

### 已知坑

| 坑 | 现象 | 真因 |
|---|---|---|
| 云效 workspace 不刷新 | 改了代码但跑的还是旧的 | 复用带缓存 workspace → **必须 `git reset --hard`** |
| 同步脚本无法自举 | 首次 `No such file or directory` | 脚本在仓库里而 workspace 太旧 → **CI 首条命令必须自包含** |
| 云效 git 端点抖动 | `502` / `port 80 连不上` | 未鉴权返回 **302 跳 SSO**，报错极具误导性，**不是凭据问题** |
| `probe_payload` 落地路径 | `bash tools/sync_and_probe.sh` 找不到 | `*.sh` 落 `tools/`，`*.py` 落根目录 |
| `.cmd` 中文注释炸 cmd.exe | 报「xxx 不是内部或外部命令」 | 按 OEM 码页读 → **必须纯 ASCII** |
| `.cmd` 用 LF 行尾 | 退出码传不出来 | **必须 CRLF** |
| `grep -c` 掐死 `&&` 链 | 计数为 0 时后续不执行 | 写 `$(grep -c x f \|\| true)` |
| 云端日志面板不可靠 | 跑满 67 秒只渲染部分输出 | 所以结果必须 commit 回仓库，**日志只用于排查** |
| `mihomo -t` 不校验 provider | 配置校验 exit=0，实例一启动整源消失 | provider 的解析错误**只在实例启动时**才打进日志；`-t` 只验配置结构 |
| 一个畸形节点毁掉整源 | 892 个节点 0 加载，日志只有一行 error | provider 级失败**全有全无**；字段**类型**不在白名单检查范围内（坑 §33） |
| 测试/临时脚本把源清单改坏 | `src/sources.yaml` 变成 `sources: []` + 4 行历史库表头 | 备份名用了 `os.path.basename` → `src/sources.yaml` 与 `archive/sources.yaml` **撞名**互盖。**已踩三次**（10-16 正式测试、10-17 与 10-18 各一次核实脚本）；第三次还被 `local_probe` 的 `git add -A state archive src/sources.yaml` **连带提交推送**出去了。规矩：备份名一律显式取别名，`.tools/` 下的临时脚本同样受这条约束 |
| 临时脚本污染 `state/` | `node_stability.json.corrupt-<时间戳>` 被提交进仓库 | 改名留证**是对的**（别丢证据），但 `.gitignore` 要挡住 `state/*.corrupt-*`，测试也要清掉自己造的那些（`test_fault_injection` 现在会核对 `state/` 新增文件） |
| 钩子里的 git 不是你以为的那个仓 | 造竞态时 `git -C B push` 推的还是 A 的 ref，外层 push 变成空推、**测试假通过**（"竞态"根本没发生） | `pre-push` 这类钩子是**在 `GIT_DIR=<本仓>/.git` 的环境里**跑的（git 会把这些变量导出给钩子）。要操作别的仓必须 `( unset GIT_DIR GIT_WORK_TREE GIT_INDEX_FILE GIT_PREFIX; cd 别的仓 && git … )`。同理「插队方」自己的基点也得先跟上远端，否则它先被 `fetch first` 拒 |
| 一次推送撞车 = 一轮 L1 整层缺失 | CI step 6 被拒 → 后面 9 步 skip：gh-pages 不发布、美国口径判死不跑、健康档案不提交 | L1（GitHub CI，`17 */6 * * *` 会被排队延迟几十分钟）与 L2（本机探针，固定 12:30）**时间窗天然会撞**。三处裸 `git push` 都必须带重试；且失败要降级成 warning 不染红（红只会连带 skip 下游）。见 `tools/ci_git_push.sh` 与 `tools/test_ci_workflow.py` |
| 测试往源清单里追加合成源 | 报 `mapping values are not allowed here` | `sources:` 的条目缩进 2 格，且文件末尾是另一个顶层键 `excluded:` |
| **iOS 蜂窝下「几乎用不了」**（10-31 用户实测） | 手机流量下 13 个 SRC 组全空、订阅几乎不可用；WiFi 宽带却一切正常 | provider 节点池直链（github.io / raw 国内直链）蜂窝网络几乎拉不动 → **池 URL 基底全走镜像**，`build.mirror_base()` 一处定义（现=gh-proxy 中转 gh-pages raw，**零缓存**；曾先用 jsdelivr 因分支缓存 ~12h 被用户否掉）。⚠ 写断言时区分：gh-proxy 中转 URL **含** `raw.githubusercontent` **子串**——禁的是「直链**起头**」，用 `startswith` 判，别用子串 `in`（否则把合法中转也误杀）。池子更新时效：CI 每 6h 重建，零缓存下手机 ≤1h 内拿到新池 |

---

## 10. 新增一个源

1. 把 URL 加进 `src/sources.yaml`
2. **必须真探针验证** —— README 说的"测速筛选"不可信
3. `exclude_filter` **逐源取值**，不要复制粘贴
4. 跑 `python src\local_probe.py --no-push` 看真实国内通过率
5. 通过率 < 5% 且稳定的，别加

`src/discover.py` 每轮（schedule 触发时）自动从 GitHub 扫新共享源，但**只进 `data/discovered_pool.json` 候选池，绝不自动入池** —— 源的结论必须来自真探针。

---

## 11. 目录结构

```
src/
  sources.yaml          源清单（12 个），enabled 由 health.py 维护
  probe.py              真探针（含分层抽样、settle 检测、节点级留档）
  health.py             源健康档案（双口径 + 双视角分级）
  node_stability.py     节点级稳定性档案
  build.py              产出 profile + 节点文件（组结构动态生成）
  ai_review.py          AI 审核      filters.py  硬过滤
  fetch.py  discover.py  run.py  report.py
.github/workflows/update.yml   13 步流水线
dist/                   产物：profile.yaml + mobile.yaml + nodes/*.yaml（含 *--flaky.yaml）
reports/                审计留痕（含质量分桶表）
state/                  probe_latest.json / probe_cnci_latest.json
                        source_health.json / node_stability.json
results/                云效探针历史存档
tools/                  云端执行、运维、测试、校验（见 §4）
```