# Public roadmap / 公开路线图

**Last updated / 最后更新：2026-12-09**

This roadmap communicates current priorities, not guaranteed delivery dates. Planned work should be linked to a public issue before implementation, and completed work should include tests or other reproducible evidence.

本路线图用于说明当前优先级，不承诺具体交付日期。计划项在实施前应关联公开 Issue；完成项应提供测试、文档或其他可复现证据。

## Shipped: v0.1.0 open-source baseline / 已发布：v0.1.0 开源基线

Evidence: [v0.1.0 public beta](https://github.com/YxCarl/yinjiao-bangbang/releases/tag/v0.1.0) and the repository's `Validate` workflow.

- [x] Remove committed AppID-like deployment identifiers and cloud-environment IDs.
- [x] Add the MIT license, maintainer governance, contribution guide, code of conduct, and security policy.
- [x] Route protected profile, order, conversation, and message mutations through Cloud Functions.
- [x] Add order-access and conversation-membership authorization checks.
- [x] Add structural tests, repository validation, and GitHub Actions.
- [x] Publish bilingual project, architecture, deployment, and release documentation.
- [x] Publish a sanitized interface overview with identifiers and wallet balances masked.
- [x] Publish the first tagged source pre-release with automatic ZIP and TAR.GZ archives.

## Now: v0.2.0 secure and reproducible deployment / 当前：安全且可复现的部署

2026-12-09：14 个锁文件已更新 `follow-redirects` 并重新审计。[PR #8](https://github.com/YxCarl/yinjiao-bangbang/pull/8) 按源码范围验收，合并不触发部署或发版。10 月微信云端实测与锁文件不符，云端事务、双账号和受保护文件验证仍未完成。详见[依赖策略](DEPENDENCIES.md)。

2026-10-23 compatibility follow-up: the installed-SDK suite now has **12 passing contracts**, alongside 132 repository tests and zero dependency audit findings. WeChat Developer Tools 2.02.2608070 successfully compiled a **203,828-byte development preview**. This is not a Cloud Function deployment: the maintainer deferred creating an isolated environment, so live SDK/runtime, rules and dual-account verification remain pending. See [Testing and evidence](TESTING.md).

2026-10-23 兼容性进展：12 项真实 SDK 契约与 132 项仓库测试通过，依赖审计为 0 告警；微信平台编译与开发预览成功。维护者暂缓创建隔离环境，当前不将云端验收、合并门槛或 v0.2.0 发布标记完成。

2026-10-22 security follow-up: the SDK candidate upgrades all 14 functions, adds two scoped security overrides and reports zero audit findings. There are 132 passing repository tests plus 9 installed-SDK contracts; CI targets Node 22/24. Review and isolated runtime/installer verification remain required before merge or release. See [Maintenance review](MAINTENANCE.md) and [Dependency upgrade gate](DEPENDENCIES.md).

Repository checkpoint on 2026-09-28: 120 local tests and repository validation passed; atomic claim code, cursor pagination and synthetic fixtures are implemented. The maintainer has not yet prepared the isolated environment and two test accounts, so no new cloud deployment or `v0.2.0` release is claimed. See [Testing and evidence](TESTING.md).

2026-09-28 仓库检查点：120 项本地测试与仓库校验通过；接单事务、游标分页和合成数据已实现。隔离环境与双测试账号尚未准备，因此本轮没有云端部署，也没有将 `v0.2.0` 标记为已发布。

Deployment checkpoint: on 2026-08-14, four additive Cloud Functions were deployed and queried as `Active` after an off-repository backup of the 14 pre-existing functions. This is recorded in [Testing and evidence](TESTING.md), but it does not complete the fresh-environment smoke test or its cross-account authorization matrix.

部署检查点：2026-08-14，在对 14 个既有云函数完成仓库外备份后，4 个新增云函数已部署并查询为 `Active`。证据记录在[测试与证据](TESTING.md)中，但这并不等于已经完成全新环境烟雾测试或跨账号授权矩阵。

Platform compile checkpoint: on 2026-08-16, the authenticated WeChat Developer Tools CLI produced a successful preview after repository-only assets were excluded from the Mini Program package. The resulting source package was 210,305 bytes. The account still lists only the historical 18-function environment, so this does not complete item 1.

平台编译检查点：2026-08-16，已登录的微信开发者工具 CLI 在排除仓库专用素材后成功生成预览，源码包为 210,305 字节。当前账号仍只列出包含 18 个函数的历史环境，因此该结果不能完成第 1 项。

The first simulator-level negative calls reached the deployed validation paths successfully. A redacted, count-only data audit also identified migration blockers: an absent `contents` collection, client-readable historical data, legacy mentor records without approval status, and inconsistent legacy user/order state. Existing authorization-sensitive functions and deny-by-default rules remain intentionally undeployed until those records are reviewed.

首轮模拟器负向调用已经成功到达已部署函数的参数校验路径。脱敏且仅计数的数据审计同时发现了迁移阻塞项：缺少 `contents` 集合、历史数据仍可由客户端读取、历史师傅缺少审核状态，以及用户与订单状态不一致。在这些记录完成复核前，既有授权敏感函数与默认拒绝规则仍不会部署。

Priority order / 优先顺序：

1. [ ] Perform and document a full smoke test in WeChat Developer Tools using a maintainer-owned AppID and isolated test cloud environment.
2. [x] Publish deny-by-default database and storage rule examples with automated rule tests ([Issue #2](https://github.com/YxCarl/yinjiao-bangbang/issues/2)).
3. [x] Replace self-selected mentor access with an independently approved mentor-verification state and authorization checks ([Issue #4](https://github.com/YxCarl/yinjiao-bangbang/issues/4)).
4. [x] Introduce mockable Cloud Database adapters and add behavior-level tests for critical Cloud Functions ([Issue #6](https://github.com/YxCarl/yinjiao-bangbang/issues/6), covering mentor orders, messages, order creation, video analysis, and cleanup).
5. [x] Add caller-scoped rate limits and replay/abuse controls for messages, orders, request-bound file uploads, and AI tasks; broader moderation and operational monitoring remain production-hardening work.
6. [ ] Define and enforce file-size, video-duration, retention, deletion, and consent policies (bounds, versioned video acknowledgement, diagnosis-task binding, and disabled-by-default cleanup for unbound AI tasks/rate counters implemented; immutable order attachments and deletion of active business records remain deployment-policy work).
7. [x] Standardize Cloud Functions on one pinned, tested SDK version and document the upgrade process ([Dependency policy](DEPENDENCIES.md)).
8. [x] Publish an evidence-based project-positioning note that distinguishes common two-sided Mini Program patterns from this repository's specific contribution and avoids unsupported originality claims ([Project positioning](PROJECT_POSITIONING.md)).
9. [x] Restrict the mentor demand hall to generic unclaimed-order summaries and the current mentor's assigned orders; remove actionable fake-order fallback on load failure. Local authorization regression tests pass; fresh CloudBase verification is still pending.
10. [x] Publish a [candidate database-index checklist](INDEXES.md) for fresh-environment setup. Creation, query-plan checks, and performance evidence remain pending.
11. [x] Put order claiming and both participant memberships in one retry-safe transaction; local tests cover rollback at each write, competing mentors, legacy-membership repair and preserved message state. Real CloudBase concurrency and migration checks remain part of item 1, not completed by these tests.
12. [x] Mask profile names for anonymous question orders and mentor-facing conversations, including legacy title-marked orders; verify cross-role behavior locally. This is name masking, not full anonymity, and fresh-environment checks remain pending.
13. [x] Recheck message sender and recipient permissions inside the message transaction, including revoked approvals, reassigned orders, changed memberships and replays; add regressions against the actual adapter callback.
14. [ ] Finish isolated verification and review of the coordinated SDK security candidate. The October cloud installer/runtime check failed; a matching dependency tree, live transactions and two-account permissions remain unverified. See [dependency evidence](DEPENDENCIES.md).

### v0.2.0 definition of done / 完成标准

- A new contributor can deploy a test instance by following only the public documentation and supplying their own private credentials.
- Authorization and storage-rule tests run in CI and cover negative as well as successful paths.
- Security-sensitive limitations and migration steps are reflected in `SECURITY.md`, deployment documentation, and release notes.
- A tagged `v0.2.0` pre-release records test results and known limitations without exposing production data.

## Next: v0.3.0 maintainer and contributor experience / 下一阶段：维护与贡献体验

- [x] Fix keyword search beyond the first 30 content records and prevent late responses from replacing newer results. Local regression tests pass; isolated CloudBase verification remains pending.
- [x] Label synthetic teacher, course, rating, usage, and wallet data as demonstration content; prevent demo recharge and withdrawal actions from reporting successful transactions; remove fake local conversations, questions, favorites, and order notifications from account-facing pages.
- [x] Read the newest 50 messages and return up to 50 authorized conversations after scanning past stale memberships (up to 200 scanned records), instead of silently losing recent entries.
- [x] Stop presenting unconfirmed chat/reply sends, unsupported ratings, or unverified response-time guarantees as successful live service behavior.
- [x] Add scoped timestamp/document-ID cursors for older messages, incremental polling and conversation lists; reauthorize every page, continue after stale-membership scan limits, and test equal timestamps plus client deduplication. Real SDK queries and indexes still require isolated-environment verification.
- [ ] Replace the bounded 300-record scan with indexed/server-side search if the public content catalog outgrows the reference dataset; measure CloudBase query cost first.
- [x] Add a local-only [synthetic fixture generator and reset instructions](DEMO_FIXTURES.md) for the seven collections; AI tasks and rate counters start empty, and no private file uploads or provider results are fabricated. Private account binding and actual imports remain operator-run steps.
- [ ] Add an optional `miniprogram-ci` preview workflow with protected GitHub secrets and no credentials in logs or artifacts.
- [ ] Publish a short, sanitized walkthrough showing clone, configuration, deployment, and the four core user flows.
- [x] Add per-function lockfiles, offline drift checks, deduplicated online dependency auditing, supported-LTS CI and a documented review cadence. The audit intentionally fails on unresolved high/critical findings; SDK remediation is tracked separately above.
- [ ] Add a provider interface for video analysis and an optional OpenAI-compatible adapter without changing the client pages.
- [ ] Document an opt-in, human-reviewed Codex workflow for issue triage, test generation, pull-request review, and release-note drafting.
- [ ] Label and maintain scoped `good first issue` tasks backed by contributor fixtures and acceptance criteria.

### v0.3.0 definition of done / 完成标准

- A pull request from a new contributor can be installed, tested, and reviewed without access to production services.
- Maintainer automation is reproducible, requires human approval for repository changes, and never exposes secrets.
- The demo walkthrough and contributor documentation match the tagged release.

## Later: v1.0 pilot readiness and maintenance evidence / 后续：试点准备与维护证据

- [ ] Run a documented, consent-based pilot only after the v0.2.0 security controls are complete.
- [ ] Publish anonymized aggregate usage and reliability metrics with collection methodology and limitations.
- [ ] Complete accessibility checks for supported Mini Program interactions and document remaining platform constraints.
- [ ] Publish backup, restore, rollback, data-export, and account-deletion procedures.
- [ ] Establish a sustainable release, dependency-update, issue-triage, and vulnerability-response cadence.
- [ ] Define the stability and migration guarantees required to remove the pre-release label.

## How progress is tracked / 如何跟踪进度

- Propose features and security work through [GitHub Issues](https://github.com/YxCarl/yinjiao-bangbang/issues/new/choose).
- Keep one primary roadmap item per Issue and link the implementing pull request.
- Mark an item complete only after the implementation and its verification evidence are public.
- Do not publish unverifiable user counts, school pilots, adoption, security, or performance claims.
- Security vulnerabilities should follow [SECURITY.md](../SECURITY.md), not a public Issue.
