# ZhuaTech SBOM · 软件供应链治理平台


## 导入核算台账并核对覆盖范围

入口：登录 /operations.html，打开「台账导入与校验」。本项目字段：记录编号、制品实际组件数、SBOM已列明组件、未关闭严重漏洞、签名已独立验证、SBOM已绑定制品哈希、评估有效至。

1. 下载空白模板或填写示例。保存为 UTF-8 CSV，首行为表头，可重新排序。编号和数值务必按文本保存，日期用 YYYY-MM-DD，枚举用字段格式中列出的编码。最多 100 条，1 MiB。现有结果 CSV 与导入模板用途不同。
2. 仅追加会拒绝已有编号；按编号更新并新增会保留未提到的明细；替换全部可能移出旧记录。编号忽略大小写。点击「校验并预览」，核对新增、更新、相同与移出，查看调整前后值。有错误时可下载错误清单，修正原文件后再选取，整批不改动原表。
3. 涉及覆盖时先勾选确认。导入后执行核算；如已设基线可继续对照两期。仍在同一会话、未改变录入或核对日期时可撤销最近一次导入。切换账号、结束本次核算或刷新会清除预览和撤销缓存。

文件解析在当前浏览器完成，只有主动执行核算才向当前服务提交业务字段。此操作不向业务数据库写单，不执行审批或过账。导出文件需自行妥善保管。实现：[ledger-import.js](frontend/public/ledger-import.js)。

## 制品SBOM齐套与溯源声明核对 · 两期差异复核

**共用电脑交接：** 点击「结束本次核算」清除本页凭据、输入、基线和结果。接口返回 401 或 403 时也会清除。此操作不退出原业务系统；交接前请另行退出原系统并妥善处理已下载文件。

登录 [专项业务核算](/operations.html)，核算后点击「设为基线」，调整本期明细或日期，重新核算并点击「对照两期」。同一编号忽略大小写，按结论定位恶化、改善及持续异常，展开指标即可核对SBOM缺失组件、组件覆盖%、评估已过期。支持按变化类型筛选、导出带原值和新值的 CSV。缺失不等于整改完成，改善也可能仍待复核。

登录后 POST `/api/operations-review/movement`，提交 `{"baseline":原核算输入,"current":本期核算输入}`（两份均使用 evaluate 的请求格式，整体 256 KiB 及原解析预算）。服务端独立重算，不接受外部指定结论；无审批或业务写入。页面基线只在本次会话中暂存，重新加载后清除。

**追溯录入变化：** 对照两期时，可按编号、核算变化、录入变化联合筛选。录入对照按编号匹配，数值按十进制比较，1.00 与 1 视为相同。核对日期单列，新增和缺失不推算输入差值。CSV 按当前筛选分别列出输入和输出，差值为本期减基线。指标未变化不代表原始输入相同。

## 本次升级：制品SBOM齐套与溯源声明核对

核对制品组件覆盖率、未整改严重漏洞、签名及制品哈希绑定声明，缺失溯源或严重漏洞未关闭则阻断。不下载制品或验签。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

这是**只读核算**：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 2026-10-23 功能更新：依赖组件漏洞影响路径

验证组件依赖图，从指定应用根节点追踪可达漏洞组件，返回引用路径、不可达组件及未知通告，避免把所有组件一律当受影响。

登录真实后端后，点击右下角“业务计算工具”，可输入结构化数据、执行计算和导出完整结果。该功能已实现后端算法，并非静态示例响应。

接口：`POST /api/workbench/dependency-impact-paths`（沿用当前登录 JWT）。计算仅处理本次输入，不读取其他用户记录，不写入业务单据、不自动审批、不调用外部模型。算法口径、输入示例、边界和测试方法见[本次更新说明](docs/AI_WORKFLOW_UPGRADE_20261023.md)。

[简体中文](README.md) | [English](README.en.md)

![Java](https://img.shields.io/badge/Java-21-6656a5) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-6DB33F) ![Vue](https://img.shields.io/badge/Vue-3-42b883) ![Usage](https://img.shields.io/badge/usage-non--commercial-c05a4d)

发布一套软件之前，团队应该能够回答：它包含什么组件、从哪里来、有哪些漏洞、许可证是否兼容、由谁构建以及整改是否真正进入最终发布物。

ZhuaTech SBOM 把这些问题放进持续的产品供应链台账。项目由**上海如静知华信息科技有限公司（知华科技）**维护，官网为 [https://www.zhuatech.cn/](https://www.zhuatech.cn/)。

## 项目能力地图

1. 从代码仓库、容器镜像、制品和固件生成 SBOM
2. 使用 PURL、版本和哈希归一化组件身份
3. 匹配 CVE、CVSS、已知利用状态与修复版本
4. 执行许可证允许、复核和禁止策略
5. 跟踪整改 SLA、发布门禁、签名与构建证明
6. 导出 CycloneDX 数据并保留产品版本历史

社区版核心接口 `POST /api/shopfloor/component-risk` 会合并漏洞分数、可利用性、直接依赖、许可证和修复状态，返回 `ALLOW / REMEDIATE / BLOCK` 以及处置 SLA。

## 管理中心预览

![知华科技 SBOM 软件供应链控制中心](docs/images/sbom-security-dashboard.png)

管理端集中呈现在管产品、组件版本、高危漏洞、许可证命中和发布阻断。

## 工程师 H5 预览

![知华科技 SBOM H5 工作台](docs/images/sbom-analyst-h5.png)

工程师可以在移动端查看治理任务、搜索组件、确认扫描设施并提交升级或缓解证明。

## 源码组成

```text
zhuatech-sbom/
├── backend/       Java 21 + Spring Boot + JWT + JPA + Flyway
├── frontend/      Vue 3 管理端与 H5
├── docs/          API、架构、数据库说明与截图
├── deploy/        容器部署说明
└── compose.yaml   MySQL、后端与 Nginx 编排
```

工程命名空间为 `cn.zhuatech.sbom`，默认数据库 `zhuatech_sbom`。社区演示采用虚构产品、组件和漏洞数据。

## 启动演示界面

```bash
cd frontend
npm install
npm run dev:demo
```

访问 `http://localhost:5173`。治理负责人：`planner / Demo@2026`；组件工程师：`operator / Demo@2026`。更多信息见 [docs/api.md](docs/api.md)和 [deploy/README.md](deploy/README.md)。

## 授权说明

该工程仅能用于个人学习、研究与非商业技术交流，**不得商用**。企业内部部署、生产运行、SaaS、客户交付、收费培训、咨询实施、品牌替换、商业分发等用途均需上海如静知华信息科技有限公司书面授权，具体以 [LICENSE](LICENSE) 为准。

如果需要供应链治理咨询、扫描器集成、漏洞与许可证策略、私有化部署或深度开发定制，可访问[知华科技官网](https://www.zhuatech.cn/)并通过微信咨询：

| 软件供应链咨询 | 商业授权与定制 |
| --- | --- |
| ![知华科技微信二维码一](docs/images/zhuatech-wechat-consulting.png) | ![知华科技微信二维码二](docs/images/zhuatech-wechat-consulting-2.png) |

SEO：SBOM 平台、软件物料清单、软件供应链安全、CycloneDX、SCA、开源许可证治理、Java SBOM、Vue SBOM、知华科技。

## 制品发布漏洞门禁

新增 `POST /api/sbom/insights/release-vulnerability-gate`。发布前综合严重漏洞数量、是否已有公开利用、组件可达性、许可证问题及制品签名状态，输出 `PASS`、`REVIEW` 或 `BLOCK`，使软件供应链风险能够在流水线中得到可解释的自动判断。

## 企业级软件供应链来源证明

新增 `POST /api/enterprise/sbom/provenance-attestation`，覆盖 SBOM 签名、构建来源、依赖锁定、漏洞、许可证、例外豁免、可复现构建和制品摘要，返回 `ATTEST / REVIEW / BLOCKED`。详见 [来源证明说明](docs/ENTERPRISE_PROVENANCE_ATTESTATION.md)。
