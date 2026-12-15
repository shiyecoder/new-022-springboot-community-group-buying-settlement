# 基于SpringBoot+Vue的社区团购团长管理与分佣结算系统

**项目编号** `NEW-022`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-022，基于SpringBoot+Vue的社区团购团长管理与分佣结算系统」。具体材料以回复为准。

## 项目简介

建立团长分级体系与绑定关系，订单自动归属到团长并计算多级佣金，支持提现审批与对账单，运营可按小区、按品类分析团长的产出。

社区团购靠团长拉群，团长拿多少佣金、下级团长怎么分、退货怎么扣，全靠运营用 Excel 手算。团长流失率高，也没人知道哪个小区值得继续投入。

#### 适用角色

- **团长**　管理团员、推广商品、查看佣金与提现。
- **运营**　团长审核与分级、商品排期、活动配置。
- **财务**　佣金对账、提现审批、发票。

#### 核心功能

**团长运营**

- **申请审核**　核验小区与身份，避免同小区恶性竞争。
- **下级团长**　城市合伙人可发展下级，佣金二级分润。

**团购与订单**

- **商品排期**　按团设置可售商品与时间。
- **开团提醒**　到点推送团长与团员。
- **订单归属**　按绑定关系自动归属，避免抢佣。

**佣金结算**

- **实时入账**　订单完成后 T+1 入账。
- **退款冲减**　退款自动扣回对应佣金。
- **提现**　满 100 可提，财务审核后打款。
- **对账单**　按月导出团长对账单。

#### 业务流程与规则

**核心业务流程**

用户申请成为团长，提交小区与门牌信息，运营审核。团长绑定小区并拉新团员，形成归属关系。运营按团设置商品与佣金比例。团员下单，订单自动归属团长与小区。订单完成后佣金入账，退货自动冲减。团长申请提现，财务审核后打款，生成对账单。

**关键业务规则**

同一用户只能绑定一个团长，解绑需运营操作。佣金比例以订单创建时快照为准，后续调价不影响历史订单。提现最低 100 元，且提现金额不得超过可提现余额。同小区团长数量超过 2 人需运营审批。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **团长**　相关记录包括关联账号、姓名、电话、小区、普通、金牌、城市合伙人、上级团长、待审、通过、驳回。
- **团员绑定**　相关记录包括团员、团长、绑定时间、扫码、邀请链接、运营分配。
- **团购订单**　相关记录包括订单号、下单人、归属团长、金额、佣金比例快照、佣金、待付款、待发货、已完成、已退款。
- **佣金流水**　相关记录包括团长、订单、金额、入账、退款冲减、提现扣减、变动后余额。
- **提现申请**　相关记录包括团长、提现金额、收款账户、待审、已通过、已打款、驳回、申请时间、打款时间。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用团长、团员绑定、团购订单定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-022/10.jpg)

### 功能要点

- 团长运营

- 团购与订单

- 佣金结算

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-022」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
