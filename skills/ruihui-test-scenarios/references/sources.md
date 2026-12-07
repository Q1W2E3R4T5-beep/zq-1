# 来源与范围

整理日期：2026-11-27。仅处理本地“自动化测试”目录；设计图、工业可视化大屏与驾驶舱均未纳入。

在线交接表未核验；本场景库来源于授权整理的本地交接测试资料。

来源根目录：原交接资料中的“自动化测试”目录（各成员自行提供，非运行依赖）。

源包包含11个SKILL.md、6份补充Markdown及1份README；原文件保持不变。整理稿不照搬原文件中的操作授权、个人偏好和执行状态。

| 原文件（相对本地来源根目录） | 整理去向 |
|---|---|
| `01-公共底座与造数工具/automation-sop-core/SKILL.md` | SKILL.md / history.md |
| `01-公共底座与造数工具/mom-excel-template-fill/00-研究笔记.md` | test-data.md |
| `01-公共底座与造数工具/mom-excel-template-fill/SKILL.md` | test-data.md |
| `02-WMS仓储物流场景/wms-config-strategy-init/SKILL.md` | wms.md |
| `02-WMS仓储物流场景/wms-outsourcing-flow/SKILL.md` | wms.md |
| `02-WMS仓储物流场景/wms-production-material/references/TC-WMS-014-production-material.md` | wms.md |
| `02-WMS仓储物流场景/wms-production-material/SKILL.md` | wms.md |
| `02-WMS仓储物流场景/wms-purchase-inbound/references/purchase-test-cases.md` | wms.md |
| `02-WMS仓储物流场景/wms-purchase-inbound/SKILL.md` | wms.md |
| `02-WMS仓储物流场景/wms-sales-delivery/references/sales-shipment-test-cases.md` | wms.md |
| `02-WMS仓储物流场景/wms-sales-delivery/SKILL.md` | wms.md |
| `03-MOM制造运营场景/mom-batch-flow-manufacture/SKILL.md` | mom.md |
| `03-MOM制造运营场景/mom-dispatch-order-flow/SKILL.md` | mom.md |
| `03-MOM制造运营场景/mom-rework-and-scrap/references/MOM-INTERACTION-LIB.md` | mom.md |
| `03-MOM制造运营场景/mom-rework-and-scrap/references/REWORK-SCRAP-MANUAL.md` | mom.md |
| `03-MOM制造运营场景/mom-rework-and-scrap/SKILL.md` | mom.md |
| `03-MOM制造运营场景/mom-single-sn-manufacture/SKILL.md` | mom.md |
| `README.md` | SKILL.md / history.md |

## 与已有技能的关系

`guided-test-workflow`负责跨项目问答、规则确认、用例评审、执行与缺陷闭环；本技能负责瑞辉MOM/WMS业务知识，保持两个技能职责独立，不修改原技能。

## 覆盖边界

已整理11个技能及补充材料中的业务链路、关键前置、负例、数量/状态核验和历史问题。没有将历史逐行用例全部复制为本次已评审用例；具体项目需按当前需求生成可执行用例。
