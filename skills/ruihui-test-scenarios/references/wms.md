# WMS 场景索引

以下均是交接记载的候选业务规则，需核对当前项目参数。来源名可在 sources.md 定位。

## WMS-01 基础单元与策略（wms-config-strategy-init）

链路：仓库→库区；货架关联仓库；库位关联仓库/库区。原文称“四级”，同时说明货架与库位解耦，不预设四者强制树状依赖。

前提：仓库类别、启用状态、ERP映射、容量单位可用。验证未填必填不可提交、未启用仓库下级选择行为、切仓刷新库区、跨仓关联拦截、被引用实体删除保护。

策略：拉动、波次、FIFO、拣货、盘点，以及物料拉动配置。原文“7大策略”计数未给完整一致清单，不补造第七类。拉动验证供需库区、阈值、包装倍数与取整；波次验证生效区间；FIFO验证业务/物料/时间口径及开关；拣货验证多选和仓库绑定；盘点验证三步向导、范围和重复提交。策略保存后还需验证业务生效，保存成功不等于生效。

入口线索：`ConfigurationManage/WarehouseConfiguration`、`ReservoirAreaConfiguration`、`ShelfConfiguration`、`StoragelocationConfiguration`、`FIFOStrategyConfiguration`、`InventoryStrategy`。

## WMS-02 采购收货、IQC、入库与退货（wms-purchase-inbound）

链路：采购单 Pur→预收货 PurR→PDA预收→生成标签→IQC通知/任务→明细检验及整单放行→良品入库→增补/不良处置→采购退货 PurO及审核。

前提：供应商、物料、采购数量、包装规则、仓位、IQC方案与免检参数。候选规则：主表先保存再建明细；标签总量=张数×每张包装数量；已核销整箱标签不可重扫；余量生成新标签；不良先增补入库再退货仅适用于允许该路径的当前质量/库区配置，不能默认放入良品可用库存。

主流程核验来源单、物料、批次、标签、检验数量和库存流水一致。负例：无模板/批次、未检验入库、重复扫码、超收、超退、错误物料/库位；边界依据超收比例和实际精度。退货审核历史存在两次确认，执行时核对当前界面和最终状态。

回归：通知与任务关联、完成状态/日期回写、重复建检验任务、缺陷登记计量口径、汇总与条码明细差异。历史异常不写入正常预期。

入口：`SupplierPortal/PurchaseOrderManagement`、`PurchaseOrderDetails`、`PurchaseInboundLabelPrinting`；PDA `PurchaseAdvanceReceipt`；`InventoryOperations/PurchaseReturnProcessing`、`PurchaseReturnAudit`。

## WMS-03 生产领料、拉动、补料、退料（wms-production-material）

链路：生产计划PL→BOM投料需求→推式领料/看板拉动→审核→异常补料→剩余或不良退料→审核与仓库/线边仓对账。

前提：计划已下达、BOM子件及额定需求、超领参数、FIFO、在库与可用库存、线边仓与盘点冻结范围。候选规则：有效源单绑定；原料属于BOM子件；条码仓库与单据头一致；未启用超领时限制累计领量；退料先定位仓位再扫条码；累计退量不得超可退余额，补料是否计入可退基数另行确认。

覆盖：正常推式、拉式触发及需求合并；非BOM、跨仓、冻结、逆FIFO、超领、零/负/最小单位数量、重复提交；补料独立来源与流水；退料超额和未定位仓位。

对账分口径：净领用=领料+补料−退料；实际消耗还要考虑线边期初/期末和其他出入，不直接把净领用等同实际消耗。库存期末=期初+期间入库−期间出库，移库双方分仓核对且整体不重复计数。

PDA入口：`PickingOutWarehouse`、`PullPicking`、`PickingMoreOutWarehouse`、`PickingReturnedInWarehouse`。历史接口名仅供定位：`SubmitProductPickedOutDatas`、`SubmitMaterialPullTransferDatas`、`SubmitProductReplenishmentDatas`、`SubmitProductReturnWarehousingDatas`。补退历史阻断见 history.md。

## WMS-04 销售出库、OQC与成品发运（wms-sales-delivery）

两模式分别覆盖：A销售单Sal→配料移入配货区→OQC→PDA发运→FYD；B销售单→发货通知SalD→出库办理SalO→配料→OQC→发运→FYD。能否精简由项目配置确定，不能擅自跳过业务审批。

前提：已审核源单、可用库存、实际配货区、OQC方案、FIFO、混单配置。门禁候选：条码在配货区；OQC明细保存及整单放行；非混单时条码占用归属一致。FIFO按当前配置最早批次验证，不能通过关闭FIFO解锁。

核验：出库与发运各阶段在库/占用/可用量；发运后FYD源单、车牌、人员、物料、批次、数量；两种模式分别验证自动生成及防重复。负例：未放行、错误库区、逆FIFO、跨单占用、超发、重复扫码/提交、车牌非法。旧车牌正则只代表旧实现，新能源等适用范围先确认。

入口：PDA `SaleOutWarehouse`及成品发运；PC `InventoryOperations/WaybillManagement`。OQC采用“明细实测保存→整单合格放行”的历史两步路径。

## WMS-05 委外（wms-outsourcing-flow）

链路：委外需求下达→BOM子件发料→OQC→加工送回预收→IQC→委外入库/审核→台账核销。区分子件原料委外出库与半成品工序外协，两条不同业务不能替代。

前提：委外供应商、源计划、BOM与版本、子件库存、发料仓、加工件和检验方案。覆盖非BOM/成品误扫、跨仓混扫、切仓清空已扫数据、数量齐套、未检验入库、重复收货/审核和分批送回。

若同仓是当前约束，跨仓归集是额外有副作用的准备流程，须在授权内并保留原始负例；先确认是否支持分仓单据，不自动调拨。核验原料扣减、在外数量、回货质量与成品入账，原料/加工件可能不同单位，按BOM换算而非直接相减。

入口：PDA `OutSourcingOutWarehouse`（原料）、`OutsourcedProcessedParts`（半成品）、`PurchaseAdvanceReceipt`；PC `InventoryOperations/OutsourcingInboundAudit`。历史BOM空值及映射异常见 history.md。
