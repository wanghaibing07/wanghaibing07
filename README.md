<p align="center">
  <img src="assets/profile-banner.svg" alt="苏忠睿 · AI 应用与 Agent 工程 / 云原生运维与 AI 技术支持" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Location-Shenzhen%2C%20China-0F172A?style=flat-square" alt="Shenzhen" />
  <img src="https://img.shields.io/badge/Availability-全勤%205天%2F周%20·%206个月%2B-16A34A?style=flat-square" alt="Availability" />
  <img src="https://img.shields.io/badge/AI%20%26%20Agent-FastAPI%20%7C%20Tool%20Calling%20%7C%20RAG-1D4ED8?style=flat-square" alt="AI Stack" />
  <img src="https://img.shields.io/badge/Cloud%20%26%20Ops-Linux%20%7C%20K8s%20%7C%20MySQL%20%7C%20AIOps-0F766E?style=flat-square" alt="Ops Stack" />
</p>

> **一句话定位**：专注把 **AI 应用 / Agent 工程（防幻觉护栏、工具调用、RAG 知识库、自动化评测）** 与 **云原生运维 / AI 技术支持（Linux 生产部署、Kubernetes 交付压测、MySQL 调优恢复、一线故障闭环）** 做到可验证、可复现、可上线。
>
> 深圳本地常驻 · 2027 届（已离校，专业排名前 3%） · 可立即到岗，每周全勤 5 天，稳定全职实习 6 个月以上（可配合转正考核）。

---

## 招聘方快速导航（按岗位直达核心仓库）

| 目标方向 | 优先看这几个仓库 | 核心能力证据 |
| --- | --- | --- |
| **AI 应用开发 / Agent 工程 / Python 后端** | [`multistore-ai-ops`](https://github.com/wanghaibing07/multistore-ai-ops) · [`procureflow`](https://github.com/wanghaibing07/procureflow) · [`aisre-incident-workbench`](https://github.com/wanghaibing07/aisre-incident-workbench) | 防幻觉受限问账（30 场景离线评测）、模型与规则解耦 + 真实 GGUF 模型 E2E（25 场景 0 越权）、HolmesGPT 只读 RBAC 护栏（18 项权限拒绝）、真实业务 9,301 条语料脱敏与 RAG/QA/SFT 流水线 |
| **云原生运维 / AI 部署与技术支持 / AIOps** | [`multistore-ai-ops`](https://github.com/wanghaibing07/multistore-ai-ops) · [`retail-reliability-lab`](https://github.com/wanghaibing07/retail-reliability-lab) · [`ops-fault-recovery`](https://github.com/wanghaibing07/ops-fault-recovery) · [`aisre-incident-workbench`](https://github.com/wanghaibing07/aisre-incident-workbench) | 云端 Linux（`systemd + Caddy` HTTPS）生产托管与 3 平台接口排障、三节点 K8s 交付与 39 vs 42 RPS 拐点定位、50 万行 MySQL 调优（30.55→0.84 ms）+ binlog PITR、368 客户一线技术支持与 10 套 SOP |

---

## 核心开源项目矩阵

| 项目仓库 | 方向定位 | CI / 门禁状态 | 核心验证与量化指标 |
| --- | --- | --- | --- |
| [**multistore-ai-ops**](https://github.com/wanghaibing07/multistore-ai-ops) | 生产级多店铺账本、防幻觉 AI 工作台与自动化履约平台 | [![CI](https://github.com/wanghaibing07/multistore-ai-ops/actions/workflows/ci.yml/badge.svg)](https://github.com/wanghaibing07/multistore-ai-ops/actions/workflows/ci.yml) | **212 项 pytest**（96+18+98）· 12 轮 Alembic 迁移 · 5/5 CI 全绿 · 双 SQLite WAL 隔离 · CAS 防双花 · 云端 `systemd + Caddy` 托管 |
| [**procureflow**](https://github.com/wanghaibing07/procureflow) | AI 采购补货协同 Agent 与 ERP 幂等审批闭环 | [![Tests](https://github.com/wanghaibing07/procureflow/actions/workflows/test.yml/badge.svg)](https://github.com/wanghaibing07/procureflow/actions/workflows/test.yml) [![Real-Model E2E](https://github.com/wanghaibing07/procureflow/actions/workflows/hosted-compose-real-model.yml/badge.svg)](https://github.com/wanghaibing07/procureflow/actions/workflows/hosted-compose-real-model.yml) | **188 离线单测 + 126 MySQL 集成 + 15 浏览器测试** · CI 托管真实 GGUF 模型 E2E · **25 场景评测 0 越权建单 / 0 规则失败** |
| [**aisre-incident-workbench**](https://github.com/wanghaibing07/aisre-incident-workbench) | 基于 HolmesGPT 的只读 AIOps 故障诊断工作台 | [![Incident Lab](https://github.com/wanghaibing07/aisre-incident-workbench/actions/workflows/incident-lab.yml/badge.svg)](https://github.com/wanghaibing07/aisre-incident-workbench/actions/workflows/incident-lab.yml) | **18 项 RBAC 权限拒绝通过** · **33 单测 + kind 集群 E2E CI** · T1/T3 网关与路由故障复现 · GLM vs Qwen2.5-7B 多模型对照 |
| [**retail-reliability-lab**](https://github.com/wanghaibing07/retail-reliability-lab) | 三节点 VMware Kubernetes 可靠性工程与压测实验室 | [![CI](https://github.com/wanghaibing07/retail-reliability-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/wanghaibing07/retail-reliability-lab/actions/workflows/ci.yml) | **167 次提交** · 无人值守重建 **4m29s / 3m47s** · 校验 **113 K8s 资源** · **21 轮压测锁死 39 RPS 稳态 vs 42 RPS 饱和拐点** |
| [**ops-fault-recovery**](https://github.com/wanghaibing07/ops-fault-recovery) | Rocky Linux 9.8 故障演练、SQL 调优与 MySQL PITR | `opsdrill` + SHA-256 证据链 | SELinux Enforcing 四维审计 · Nginx 502/504 排障 · **50 万行订单查询 30.55 → 0.84 ms（降 97.3% / 提速 36×）** · binlog PITR |

---

## 重点项目亮点速览

### 1. [MultiStore AI Ops](https://github.com/wanghaibing07/multistore-ai-ops) — 生产级 AI 运营与履约三模块平台
`Python 3.12 (uv)` · `FastAPI` · `SQLAlchemy 2.0` · `Alembic` · `React 19 / TypeScript` · `SQLite WAL` · `Docker` · `systemd + Caddy`
- **防幻觉受限 AI 工作台**：`canonical_intent()` 意图归一（不直传原始提示词）+ 3 个零参只读白名单工具 + 经营数据脱敏 + 服务端确定性重算与 `model_numeric_mismatch` 审计，支持无模型降级，配备 **30 场景离线评测集**。
- **资金与并发硬护栏**：三模块物理隔离；落地双 SQLite WAL（账本与明文凭证分离）、`BEGIN IMMEDIATE` 原子 CAS 防兑换码并发双花、`Idempotency-Key` 幂等恢复、`dry_run` 默认双锁实单、涨价 >35% 自动下架与日预算熔断。
- **云端生产交付与多平台履约**：对接 3 家开放平台 API 与 Webhook（MD5 验签 + 600s 防重放、退款自动作废回滚），落地 Telethon + Playwright 双通道工单转发与邮件兜底；云端 Linux（`systemd + Caddy` HTTPS）稳定托管，**212 项 pytest + 前端构建 + `.githooks` 防泄密 5/5 CI 全绿**。

<details>
<summary>展开查看 MultiStore AI Ops 界面预览（均由本地 dry_run 与合成数据生成）</summary>
<br />

| 店铺账本与 AI 工作台（根目录） | Plan 2 线上自助提货与商家后台 |
| --- | --- |
| ![店铺账本工作台概览](https://raw.githubusercontent.com/wanghaibing07/multistore-ai-ops/master/docs/screenshots/overview.png) | ![Plan 2 商家后台总览](https://raw.githubusercontent.com/wanghaibing07/multistore-ai-ops/master/docs/screenshots/plan2-admin-overview.png) |

</details>

### 2. [ProcureFlow](https://github.com/wanghaibing07/procureflow) — AI 采购补货协同 Agent 与 ERP 幂等闭环
`Python` · `FastAPI` · `MySQL` · `OpenAI 兼容 Tool Calling` · `Docker Compose` · `llama.cpp (Qwen2.5-GGUF)` · `pytest`
- **模型与规则彻底解耦**：仅向 LLM 开放 3 个只读查询工具；缺口与采购金额由 Python 确定性规则计算并生成 15 分钟一次性 `preview_hash`，人工审批后经模拟 ERP 回执，从架构层杜绝写操作越权与数值幻觉。
- **跨系统幂等与真实模型 CI**：主体 + `Idempotency-Key` + 原始意图绑定，解决响应丢失且库存变化后的重复提交；累计 **188 离线单测 + 126 MySQL 集成测试 + 15 浏览器测试**，CI 托管本地 `Qwen2.5-0.5B-GGUF` + Chromium + MySQL 全链路 E2E，**25 场景评测（含 10 项越权/注入对抗）实现 0 越权建单 / 0 规则失败**，并诚实留存 `Qwen2.5-3B` 幻觉样本与 `needs_review` 标记。

### 3. [AI SRE Incident Workbench](https://github.com/wanghaibing07/aisre-incident-workbench) — 只读 AIOps 故障诊断 Agent
`Python` · `Shell` · `HolmesGPT v0.43` · `Kubernetes (kind)` · `Nginx 1.25` · `RBAC`
- **最小权限护栏**：运行时禁用框架内置高危工具并断言固定 3 类只读工具（Pod、Service/EndpointSlice 路由、Nginx 日志），配合 Namespace 级最小 RBAC 通过 **18 项权限拒绝验证**，阻断越权修复建议。
- **跨层排障与多模型对照**：复现 Service Selector 失配（T1）与 Nginx 上游端口 81/80 错配致 502/504（T3）；**33 项单测 + kind 集群 E2E CI 全绿**，实测记录 GLM（2 轮定位根因）与 Qwen2.5-7B（432–444s 误判 / 600s 超时）的完整对照样本。

### 4. [Retail Reliability Lab](https://github.com/wanghaibing07/retail-reliability-lab) & [Ops Fault Recovery](https://github.com/wanghaibing07/ops-fault-recovery) — 云原生可靠性与 Linux 深度排障
`VMware 三节点 K8s` · `Argo CD` · `Prometheus / Alertmanager` · `Artillery` · `Rocky Linux 9.8` · `SELinux Enforcing` · `MySQL 8.4` · `PostgreSQL`
- **K8s 交付、GitOps 与容量拐点**（[架构图](https://github.com/wanghaibing07/retail-reliability-lab/blob/main/docs/portfolio/architecture.md) · [压测结论](https://github.com/wanghaibing07/retail-reliability-lab/blob/main/docs/performance/stage7-closeout.md)）：无人值守 Shell 全量重建 **4m29s / 3m47s**，CI 校验 **113 个 K8s 资源**并禁用 `latest`；Argo CD 自动纠偏（含 `repo-server` 超时排障）+ readiness 故障发布拦截 + Blackbox/Alertmanager 告警恢复闭环 + PostgreSQL `pg_dump/pg_restore` 与 Retain PVC 迁移；**21 轮 Artillery 压测**测得 **39 RPS 稳态全绿**（33,750 请求 100% HTTP 200，p95 54–85 ms），在 **42 RPS** 定位 `catalog-mysql-0` CPU 达 **0.748/0.8 核**配额上限引发 2,856 VUs 丢弃与 p95 飙升至 8,213 ms。
- **Linux 故障演练、SQL 调优与 PITR**：统一 `opsdrill`（`start/check/resolve/reset` + `run_id` + SHA-256 证据链），在 **SELinux Enforcing** 下完成 `AVC/SYSCALL/SOCKADDR/PID` 四维审计（含 180s 看门狗防锁死）与 Nginx 502/504 排障；50 万行合成订单表结合 `EXPLAIN` 与 `INVISIBLE` 索引对照，平均查询耗时由 **30.55 ms 降至 0.84 ms（耗时降 97.3% / 提速 36 倍）**；完成 MySQL 全备 + binlog 隔离实例 PITR 恢复与 API 读回验证。

---

## 真实业务实践：AI 客服知识库构建与一线技术支持闭环

在自营 AI 数字产品运营与用户支持实践中，面向真实客户咨询与交付异常场景，沉淀了从**数据清洗脱敏 → RAG/QA 资产化 → 一线排障 SOP** 的完整闭环（敏感业务数据均留存本地隔离目录，不进入公开仓库）：
- **多源语料清洗与零泄漏脱敏**：10 天真实业务窗口内从 374 名独立客户筛选出 **368 名有效业务客户、9,301 条多源会话**（工作台 6,277 条 + 接待端 OCR 3,024 条），编写自动化脱敏流水线精准替换 **414 处**订单号、邮箱、凭据与链接，实现零隐私泄漏。
- **多源冲突仲裁与知识工程**：通过血缘去重与优先级仲裁消解 **10 项业务口径冲突**，结构化产出 **138 条标准 QA、54 篇 RAG 切片、24 组高质量 SFT 对话、10 套交付排障 SOP** 及可直接导入客服机器人的问答表，严格划分内部事实与对外输出边界。
- **一线技术排障与上游协同**：独立定位客户模型调用异常、客户端环境配置、网络连通与权益核验工单，协同多渠道上游完成异常补发与售后回滚，持续迭代 4 份图文使用手册降低重复咨询成本。

---

## 补充开源工具与项目

- [**investlab-monitor**](https://github.com/wanghaibing07/investlab-monitor) [![CI](https://github.com/wanghaibing07/investlab-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/wanghaibing07/investlab-monitor/actions/workflows/ci.yml) — 开源 ETF 持仓监控、行情核验与策略研究工具（**327 项自动化测试**，Python 3.11–3.13 多版本 CI，线上部署）。
- [**vmware-workstation-ops**](https://github.com/wanghaibing07/vmware-workstation-ops) — 遵循 `agentskills.io` 规范的中英双语 Agent Skill，用于 VMware Workstation 虚拟机/快照链自动化与 MobaXterm SSH 交接。

---

## 核心技术栈

| 领域 | 常用技术与工程实践 |
| --- | --- |
| **AI / Agent 工程** | OpenAI 兼容 API、Function / Tool Calling、Prompt 约束与服务端确定性核验、RAG 知识库清洗脱敏与切片、多模型对照评测（GPT / Claude / Gemini / Qwen / GLM）、HolmesGPT、Agent Skill 开发 |
| **后端与数据工程** | Python 3.12 (`uv`)、FastAPI、SQLAlchemy 2.0、Alembic、React / TypeScript、MySQL（EXPLAIN 联合索引、全备与 binlog PITR）、PostgreSQL、SQLite WAL（CAS 事务、双库隔离、幂等键）、Playwright、pytest、GitHub Actions CI |
| **云原生与 Linux 运维** | Rocky Linux、`systemd` / `journalctl` / `SELinux` / `Nginx` / `Caddy` / `firewalld`、Docker / Docker Compose、Kubernetes（Deployment / Service / EndpointSlice / RBAC / readiness / PVC）、Argo CD、Prometheus + Blackbox + Alertmanager、Artillery 压测 |

---

<sub>所有公开仓库均遵循防泄密门禁，仅保留脱敏模板、合成数据与可复现验证证据。欢迎通过简历联系方式或 GitHub Issue 交流合作。</sub>
