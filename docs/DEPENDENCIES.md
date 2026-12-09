# Cloud Function dependency policy / 云函数依赖策略

This security-upgrade candidate pins all 14 Cloud Functions to `wx-server-sdk@4.0.2`, with scoped npm overrides for `@cloudbase/node-sdk`'s `axios@0.34.0` and `@cloudbase/database@1.5.1`. It is not a cloud-validated release. The validator rejects manifest/lock drift, missing overrides and stale nested versions.

本安全升级候选将 14 个云函数同步固定到 `wx-server-sdk@4.0.2`，并定向覆盖 CloudBase 子依赖中的 Axios 与数据库库。版本与覆盖策略均有离线防回退检查；尚未完成云端验收，不得直接视为生产发布。

## Why the version is pinned / 为什么精确固定版本

- Cloud Functions are deployed as separate packages, so an uncoordinated edit can make runtime behavior differ between functions.
- Exact direct versions alone do not lock transitive dependencies. Each function now also commits an npm v3 `package-lock.json`; `npm run check:locks` rejects manifest drift, wrong direct versions and local/unverified package links. `npm ci` reproduces that recorded tree locally; the chosen cloud deployment mode must separately be verified to honor it.
- A newer major version is not assumed compatible. Database transactions, query/update result shapes, `serverDate`, storage URLs, and `getWXContext` must be rechecked before a repository-wide upgrade.

The pin is a reviewed repository candidate, not a claim that a version is permanently preferred or certified compatible by WeChat with these overrides.

固定版本与定向覆盖便于复现和审查，不表示微信官方已经认证这个覆盖组合。

## Upgrade procedure / 升级流程

1. Open one dependency-upgrade Issue or draft pull request and record the target version, upstream release notes, compatibility risks, and rollback owner. If API write permission is unavailable, commit the review record and publish the candidate branch for maintainer review.
2. Change all `cloudfunctions/*/package.json` files in one pull request. Do not mix the SDK upgrade with unrelated features.
3. Update `CLOUD_FUNCTION_SDK_VERSION` in `scripts/validate-project.js` and the matching assertion in `tests/project-structure.test.js`.
4. Run `npm test`, `npm run check:locks`, `npm run test:sdk` (after `npm ci` in `cloudfunctions/sendMessage`) and `npm run audit:cloud` locally and in GitHub Actions.
5. Verify the actual runtime and resolved versions before business tests. For this candidate, the tested WeChat cloud-side installer did not reproduce the lock; do not deploy it over historical functions. Cloud acceptance is separate from repository maintenance.
6. Execute the positive and negative matrix in [Deployment guide](DEPLOYMENT.md), including transactions, authorization, temporary file URLs, video analysis, and replay behavior.
7. Record the environment type, test date, SDK version, pass/fail result, and sanitized evidence in [Testing and evidence](TESTING.md).
8. Record source review and cloud acceptance separately. An explicitly authorized source-only merge does not approve deployment or release. If a future staged deployment fails, stop the rollout.

## Update cadence / 检查周期

Review upstream stable releases at least once per tagged release and when a security advisory affects the pinned version. Do not automatically merge dependency updates or deploy them directly to a historical/production environment.

每次准备发布标签时至少检查一次上游稳定版本；若固定版本受到安全公告影响，应立即复核。依赖更新不得自动合并，也不得绕过隔离环境直接部署到历史或生产环境。

## Audit and current upgrade gate / 审计与当前升级门槛

Run `npm run check:locks` offline, then `npm run audit:cloud` with npm-registry access. The audit groups byte-equivalent dependency trees (ignoring each function's root name/version) to avoid querying the same tree fourteen times. A changed tree gets its own audit. It checks every function, prints function names, a tree fingerprint, severity counts and public advisory URLs; it never prints credentials or executes dependency install scripts. Network/registry failure is an incomplete audit, never a pass.

The separate **Dependency audit** workflow runs on pushes to `main` and `codex/sdk-*`, on pull requests, and on manual dispatch. A documentation-only commit is also audited: the advisory database can change without a lockfile diff. The workflow has read-only repository permissions, no deployment keys, and no automatic fixes, merges or deployment. High/critical findings fail it; moderate/low findings remain visible. The **Validate** workflow checks behavior on Node 22 and 24. Review the [official Node release status](https://nodejs.org/en/about/previous-releases) when maintaining this matrix; the host test runtime is not the CloudBase runtime.

**2026-10-22 comparison:** the previous `3.0.4` tree reported 12 affected entries (4 moderate, 6 high, 2 critical, including inherited findings). Unmodified `4.0.2` still reported 6 (1 moderate, 5 high). The candidate below reports **0 low/moderate/high/critical findings** across all 14 function locks. These are advisory snapshots, not proof that an application has no vulnerabilities or that earlier advisories were exploited.

**2026-12-09 recheck:** [the failing main-branch audit](https://github.com/YxCarl/yinjiao-bangbang/actions/runs/39789992745/job/119863187195) is the October result above. The October candidate `edf33bd` now reports one high finding against `follow-redirects@1.16.1`. All 14 candidate locks now resolve `1.16.3` within Axios's existing range, without an additional override. A fresh registry audit of that tree reports zero findings. See the [upstream advisory](https://github.com/follow-redirects/follow-redirects/security/advisories/GHSA-mrwp-f3q8-3g9p). The Actions job summary shows severity counts, affected packages and advisory links; an unavailable registry result is not reported as zero.

### Candidate rationale and risks / 候选选择与风险

- `wx-server-sdk@4.0.2` is the registry stable release at review time. Its [upstream notes](https://github.com/wechat-miniprogram/wx-server-sdk/blob/master/README.md) describe the move from CloudBase Node SDK 2.10.0 to 3.17.2; this removes the legacy request/form-data/jsonwebtoken dependency chains.
- Its bundled CloudBase Node SDK still pins vulnerable Axios and database libraries. Under **only `@cloudbase/node-sdk`**, override Axios to `0.34.0`, from the maintained 0.x line. [Axios release notes](https://github.com/axios/axios/releases/tag/v0.34.0) describe configuration/proxy hardening and changes to inherited options and NO_PROXY behavior. Real loopback HTTP tests cover the SDK bridge's JSON, header, redirect, failure and timeout paths; production proxy settings remain unverified.
- Override `@cloudbase/database` to `1.5.1`, an official published package that removes the separate vulnerable lodash.set/unset packages. **It is published under the upstream `next` tag**, not the current `latest` database major. This scoped override is our candidate, not an upstream-supported wx-server-sdk dependency combination. It also upgrades BSON from 4.x to 6.x and changes transaction document requests to normal database endpoints with a transaction ID. Those changes specifically require isolated platform acceptance.
- BSON 6 declares Node `>=16.20.1`; all installed entry points and contracts are tested on supported Node 22/24 in CI. This does not certify an old Cloud Function runtime. Record and test the actual selected platform runtime before deployment; do not deploy to Node 12/14/16.0.
- No alias shim, vendored patched dependency, install script, audit suppression, beta wx-server-sdk or `audit fix --force` is used. Remove the overrides only when an upstream SDK supplies clean equivalents and the same acceptance checks pass.

December tree fingerprint: `7490294e09cf467286a451b68c4e6dd492265ccd64cccd13e0fe35feb44aa202` (all 14 functions). Re-run the online audit at review/release time; advisories change.

### Source acceptance vs. cloud acceptance / 源码验收与云端验收

On 2026-12-09 the maintainer approved **a source-only merge of PR #8** after the latest Node 22/24 repository and installed-SDK tests and the dependency audit pass. CI checks the installed versions against the reviewed lock and the declared Node requirements. This decision does not change the requirements for a cloud rollout, approve a release, or close [Issue #1](https://github.com/YxCarl/yinjiao-bangbang/issues/1).

**Not cleared for cloud deployment or release:**

1. Verify that the target actually runs the reviewed dependencies on a supported Node version. The 2026-10-23 diagnostic reported Node 16.13.1, SDK 4.0.2, CloudBase Node SDK 3.17.2, Axios 0.27.2 and database 1.4.3 (BSON not reported). Axios and database did not match the lock; Node 16.13.1 is also below BSON 6's declared minimum of 16.20.1. Uploading the locked dependencies alone would not fix that runtime. [Tencent's configuration reference](https://cloud.tencent.com/document/product/583/18580) states that a function's runtime cannot be changed after creation.
2. Exercise real transactions (conflicts, rollback, retries), Date queries and update results. Verify student/mentor permissions and protected files with two real test identities, without historical user data. Local transport fixtures cannot prove these properties.
3. Record sanitized cloud evidence and repeat the audit before release. Do not deploy to the historical environment or tag `v0.2.0` on the strength of the source merge. Any future rollout needs maintainer approval and a separately verified rollback artifact; `26ad3dc` has known advisories.

本次只按源码验收合并，不部署、不发版。旧云端安装与锁文件不一致是已知不兼容项，事务、双账号和文件权限仍待真实环境验证；均未记为通过。
