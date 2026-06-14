# GxP / CSV 三语术语对照表（JP / EN / CN）

> 收录 **约 80 个** 制药 GxP / 计算机化系统验证（CSV）高频术语。
> 每条给出 **英语标准词 + 日语标准译法 + 中文标准译法 + 易错译法/注意点**。
> 标准译法以日本 PMDA / 厚生労働省 GMP 省令、ICH、PIC/S、ISPE GAMP、中国 NMPA 现行法规用语为准。

**易错点图例**：⚠️ = 中日"假朋友"（写法像但含义不同）　❌ = 常见错译

---

## 目录

1. [质量管理体系 / Quality Management System](#1-质量管理体系--quality-management-system)
2. [验证与确认（CSV） / Validation & Qualification](#2-验证与确认csv--validation--qualification)
3. [数据完整性 / Data Integrity（ALCOA+）](#3-数据完整性--data-integrityalcoa)
4. [偏差·变更·CAPA / Deviation, Change, CAPA](#4-偏差变更capa--deviation-change-capa)
5. [文档与记录 / Documentation](#5-文档与记录--documentation)
6. [审计与检查 / Audit & Inspection](#6-审计与检查--audit--inspection)
7. [计算机化系统·法规 / Computerized Systems & Regulations](#7-计算机化系统法规--computerized-systems--regulations)

---

## 1. 质量管理体系 / Quality Management System

| EN（英语标准词） | JA（日语标准译法） | CN（中文标准译法） | 易错译法 / 注意点 |
|---|---|---|---|
| Good Manufacturing Practice (GMP) | 製造管理及び品質管理の基準（GMP） | 药品生产质量管理规范（GMP） | ❌ 直译"良好生产规范"非法规用语 |
| Good Practice (GxP) | GxP（医薬品等の適正基準の総称） | 良好规范（GxP） | x 代表 M/C/L/D/P 等领域 |
| Quality Management System (QMS) | 品質マネジメントシステム | 质量管理体系 | ❌ "质量管理系统" |
| Pharmaceutical Quality System (PQS) | 医薬品品質システム | 制药质量体系 | ICH Q10 用语 |
| Quality Assurance (QA) | 品質保証 | 质量保证 | 与 QC 区分：QA 重体系/预防 |
| Quality Control (QC) | 品質管理 | 质量控制 | ⚠️ 日语「品質管理」= QC = 中文"质量控制"，**不是**"质量管理" |
| Quality (overall) Management | 品質マネジメント | 质量管理 | ⚠️ 中文"质量管理"≈日语「品質マネジメント」，勿与「品質管理(QC)」混 |
| Quality Risk Management (QRM) | 品質リスクマネジメント | 质量风险管理 | ICH Q9 |
| Standard Operating Procedure (SOP) | 標準操作手順書（手順書） | 标准操作规程 | ❌ "标准作业程序"（偏台湾/工程用语） |
| Continual Improvement | 継続的改善 | 持续改进 | ❌ "连续改善" |
| Management Review | マネジメントレビュー | 管理评审 | ❌ "管理审查" |

---

## 2. 验证与确认（CSV） / Validation & Qualification

| EN | JA | CN | 易错译法 / 注意点 |
|---|---|---|---|
| Validation | バリデーション | 验证 | ❌ 译成"确认"——「确认」对应 Qualification |
| Qualification | 適格性評価 | 确认 | ⚠️ 与 Validation 区分：设备/系统用 Qualification=确认，过程/方法用 Validation=验证 |
| Computerized System Validation (CSV) | コンピュータ化システムバリデーション | 计算机化系统验证 | ❌ "计算机系统验证"（漏"化"，与原文范围不同） |
| Design Qualification (DQ) | 設計時適格性評価（DQ） | 设计确认 | |
| Installation Qualification (IQ) | 据付時適格性評価（IQ） | 安装确认 | ❌ "安装鉴定" |
| Operational Qualification (OQ) | 運転時適格性評価（OQ） | 运行确认 | ❌ "操作确认" |
| Performance Qualification (PQ) | 性能適格性評価（PQ） | 性能确认 | |
| User Requirement Specification (URS) | ユーザー要求仕様書（URS） | 用户需求说明 | ❌ "用户需求规格书"（可，但 NMPA 多用"说明"） |
| Functional Specification (FS) | 機能仕様書（FS） | 功能说明 / 功能规格 | |
| Validation Master Plan (VMP) | バリデーションマスタープラン（VMP） | 验证主计划 | ❌ "验证总计划" |
| Validation Protocol | バリデーション計画書（プロトコル） | 验证方案 | ❌ Protocol 译"协议"——此处=方案 |
| Validation Report | バリデーション報告書 | 验证报告 | |
| Traceability Matrix (RTM) | トレーサビリティマトリクス | 追溯矩阵 / 可追溯性矩阵 | |
| GAMP (Good Automated Mfg Practice) | GAMP | 良好自动化生产规范 | ISPE 指南，通常保留缩写 GAMP 5 |
| GAMP Software Category | ソフトウェアカテゴリ | 软件类别 | Cat 1/3/4/5 |
| Periodic Review | 定期レビュー | 定期审查 / 周期性回顾 | ❌ "定期复查" |
| Risk Assessment | リスクアセスメント / リスク評価 | 风险评估 | |
| Test Script | テストスクリプト | 测试脚本 | |
| Acceptance Criteria | 受入基準 / 許容基準 | 接受标准 / 可接受标准 | ❌ "合格标准" |
| Requalification | 再適格性評価 | 再确认 | |
| Revalidation | 再バリデーション | 再验证 | |

---

## 3. 数据完整性 / Data Integrity（ALCOA+）

| EN | JA | CN | 易错译法 / 注意点 |
|---|---|---|---|
| Data Integrity | データインテグリティ | 数据完整性 | ❌ "数据完整度" |
| ALCOA / ALCOA+ | ALCOA（＋） | ALCOA 原则 | 通常不译，保留缩写 |
| Attributable | 帰属性 | 可归属性 | A |
| Legible | 判読性 | 易读性 / 清晰性 | L |
| Contemporaneous | 同時性 | 同步性 / 同期性 | C ❌ "当时性" |
| Original | 原本性 | 原始性 | O |
| Accurate | 正確性 | 准确性 | A |
| Complete / Consistent / Enduring / Available | 完全性 / 一貫性 / 永続性 / 利用可能性 | 完整 / 一致 / 持久 / 可获得 | ALCOA**+** 追加项 |
| Audit Trail | 監査証跡 | 审计追踪 | ❌ "审计轨迹"不规范；"审计跟踪"可接受 |
| Electronic Record | 電子記録 | 电子记录 | |
| Electronic Signature | 電子署名 | 电子签名 | ❌ "电子签章" |
| Metadata | メタデータ | 元数据 | ❌ "原数据"（应为"元数据"） |
| Raw Data | 生データ | 原始数据 | ⚠️ 注意与「原本(Original)」区分 |
| Dynamic Data | ダイナミックデータ | 动态数据 | |
| True Copy | 真正コピー / 原本の写し | 真实副本 | ❌ "真copy" |
| Data Lifecycle | データライフサイクル | 数据生命周期 | |

---

## 4. 偏差·变更·CAPA / Deviation, Change, CAPA

| EN | JA | CN | 易错译法 / 注意点 |
|---|---|---|---|
| Deviation | 逸脱 | 偏差 | ⚠️ 日语用「逸脱(いつだつ)」，**非**「偏差(へんさ=统计偏差)」 |
| Out of Specification (OOS) | 規格外（OOS） | 不合格 / 检验结果超标（OOS） | ❌ 直译"规格外"在中文不作正式术语 |
| Out of Trend (OOT) | トレンド外（OOT） | 超趋势 | |
| CAPA (Corrective & Preventive Action) | 是正措置・予防措置（CAPA） | 纠正和预防措施 | ❌ "改正措施" |
| Corrective Action | 是正措置 | 纠正措施 | ⚠️ 日语用「是正」，**非**「修正/改正」 |
| Preventive Action | 予防措置 | 预防措施 | |
| Correction（即时纠正） | 修正 | 纠正（即时处置） | ⚠️ 与 Corrective Action 区分：Correction=应急修复 |
| Root Cause Analysis (RCA) | 根本原因分析 / 原因究明 | 根本原因分析 | ❌ "根源分析" |
| Change Control | 変更管理 | 变更控制 | ⚠️ 日语「変更管理」对应中文"变更控制"（NMPA 用"控制"） |
| Change Request | 変更申請 | 变更申请 | |
| Nonconformance / Nonconformity | 不適合 | 不符合（项） / 不合格 | ❌ "不一致" |
| Recall | 回収 | 召回 | ❌ 日语"回収"勿直译为中文"回收" |
| Risk-based Approach | リスクベースのアプローチ | 基于风险的方法 | ❌ "风险为本的方式" |
| Impact Assessment | 影響評価 | 影响评估 | |

---

## 5. 文档与记录 / Documentation

| EN | JA | CN | 易错译法 / 注意点 |
|---|---|---|---|
| Batch Record | 製造記録 / バッチレコード | 批记录 | |
| Master Batch Record (MBR) | 製造指図書（原本） | 主批记录 | ❌ "母批记录" |
| Batch Manufacturing Record (BMR) | 製造記録書 | 批生产记录 | |
| Logbook | ログブック / 記録簿 | 日志 / 使用记录 | ❌ "log本" |
| Specification | 規格（書） | 质量标准 / 规格 | ❌ "规范"（规范=Practice/Code） |
| Certificate of Analysis (CoA) | 試験成績書 / 分析証明書 | 检验报告 / 分析证书 | ❌ "分析证明书"在中文非正式用语 |
| Good Documentation Practice (GDP) | 適正文書化規範（GDP） | 良好文件记录规范 | ⚠️ 与 GDP=Good Distribution Practice 同缩写，靠上下文区分 |
| Document Control | 文書管理 | 文件控制 / 文件管理 | |
| Version Control | 版数管理 / バージョン管理 | 版本控制 | |
| Controlled Copy | 管理コピー | 受控副本 | ❌ "控制版" |
| Template | 様式 / テンプレート | 模板 / 表格样式 | |
| Effective Date | 発効日 | 生效日期 | ❌ "有效日期"（=Expiry，含义相反） |

---

## 6. 审计与检查 / Audit & Inspection

| EN | JA | CN | 易错译法 / 注意点 |
|---|---|---|---|
| Audit | 監査 | 审计 | ⚠️ 日语「監査」≠「検査(test)」≠「査察(inspection)」 |
| Inspection（当局） | 査察 | 检查（官方/监管） | ⚠️ 日语「査察」=当局检查；「検査」=检验/试验 |
| Examination / Test | 検査 / 試験 | 检验 / 试验 | ⚠️ 勿与上面的 Inspection 混 |
| Self-Inspection | 自己点検 | 自检 | ❌ "自我检查" |
| Supplier / Vendor Qualification | サプライヤ評価 / 供給者適格性評価 | 供应商确认 / 供应商审计 | |
| Finding | 指摘事項 | 发现项 / 缺陷项 | ❌ "发现" |
| Observation | 所見 / オブザベーション | 观察项 | |
| Critical / Major / Minor | 重大 / 重要 / 軽微 | 严重 / 主要 / 次要 | 缺陷分级 |
| Regulatory Inspection | 当局査察 | 官方检查 / 监管检查 | |
| FDA Form 483 | FDA 483 | FDA 483 表 | 检查缺陷通知 |
| Warning Letter | ワーニングレター | 警告信 | |
| Mock Inspection | 模擬査察 | 模拟检查 | |

---

## 7. 计算机化系统·法规 / Computerized Systems & Regulations

| EN | JA | CN | 易错译法 / 注意点 |
|---|---|---|---|
| Computerized System | コンピュータ化システム | 计算机化系统 | ❌ "计算机系统"（漏"化"） |
| Infrastructure | インフラ（ストラクチャ） | 基础设施 | |
| Access Control | アクセス管理 / アクセス制御 | 访问控制 / 权限管理 | |
| Audit Trail Review | 監査証跡レビュー | 审计追踪审查 | |
| Backup | バックアップ | 备份 | |
| Disaster Recovery (DR) | 災害復旧（DR） | 灾难恢复 | ❌ "灾难复原" |
| Business Continuity Plan (BCP) | 事業継続計画（BCP） | 业务连续性计划 | |
| Data Migration | データ移行 | 数据迁移 | ❌ "数据移植" |
| System Owner | システムオーナー | 系统所有者 / 系统责任人 | |
| Process Owner | プロセスオーナー | 流程责任人 | |
| Decommissioning / Retirement | 廃棄 / システム廃止 | 退役 / 废弃 | ❌ "解除" |
| 21 CFR Part 11 | 21 CFR Part 11 | 21 CFR 第 11 部分 | 美国电子记录/签名法规 |
| EU GMP Annex 11 | EU GMP Annex 11（付属書11） | 欧盟 GMP 附录 11 | 计算机化系统 |
| Electronic Batch Record (EBR) | 電子製造記録（EBR） | 电子批记录 | |
| LIMS | LIMS（実験室情報管理システム） | 实验室信息管理系统 | |
| MES | MES（製造実行システム） | 制造执行系统 | |

---

## 高频"假朋友"速查（中日易混 Top 10）

| 日语 | 看似中文 | **实际对应英语/中文** |
|---|---|---|
| 品質管理 | 质量管理 | ❗ **QC = 质量控制** |
| 品質マネジメント | — | 质量管理（整体）|
| 逸脱 | — | **Deviation = 偏差** |
| 是正措置 | — | **Corrective Action = 纠正措施** |
| 修正 | — | **Correction = 即时纠正/修复** |
| 査察 | 查察 | **Inspection = 官方检查** |
| 検査 | 检查 | **Examination/Test = 检验/试验** |
| 監査 | — | **Audit = 审计** |
| 回収 | 回收 | **Recall = 召回** |
| 適格性評価 | — | **Qualification = 确认** |

---

## 参考来源

- ICH Q7 / Q9 / Q10 / Q12
- PIC/S GMP Guide、PIC/S PI 011（计算机化系统）
- ISPE GAMP 5 (2nd Ed.)
- 厚生労働省 GMP 省令、PMDA 关连通知
- US FDA 21 CFR Part 11、EU GMP Annex 11
- 中国 NMPA《药品生产质量管理规范》及附录、《计算机化系统》附录

> ⚠️ 本表为学习/参考用，正式提交以各司当地现行法规与公司 SOP 用语为准。
