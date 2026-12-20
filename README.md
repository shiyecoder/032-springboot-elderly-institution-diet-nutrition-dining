# 养老机构膳食营养与用餐管理系统

**项目编号** `032`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 032，养老机构膳食营养与用餐管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

系统面向养老机构食堂与护理部门，管理老人饮食档案、过敏与禁忌、膳食类型、周菜单、订餐变更、备餐、送餐、留样、残食和满意度。系统只用于管理，不自动诊断或生成医疗食谱。

#### 适用角色

- **护理员**　维护居住者当日用餐状态、临时停餐、送餐确认和进食反馈。
- **营养/膳食管理员**　维护饮食标签、审核菜单、检查禁忌冲突和分析。
- **厨房人员**　查看备餐量、特殊膳食、登记出餐、留样和残食。
- **机构管理员**　维护楼层、房间、人员、餐标、配餐规则和报表。

#### 核心功能

- **用餐档案**　姓名、房间、餐别、餐标、食物过敏、禁忌、哀嚼/吞咽要求和当前膳食类型。
- **周菜单**　按日期、餐次和膳食类型排菜，系统检查重复菜品、过敏原和菜品适用性。
- **菜单审核**　营养人员审核周菜单、特殊膳食覆盖和不适用冲突，驳回修改。
- **备餐出餐**　厨房按普通/特殊膳食查看人数、打印配餐标签并登记实际出餐。
- **满意度与调整**　老人/家属或护理员评价菜品，营养员处理低分与重复拒食情况。

关联区域展示养老膳食菜单与老人用餐计划的上下游关系。点击关联编号在新页签或抽屉打开详情。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统读取老人过敏、慢病禁忌和餐型要求，对菜单食材标签进行冲突校验，并按能量、蛋白质和蔬菜份数给出当日营养平衡提示。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **订餐备餐统计**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **用餐登记页**　单独呈现“禁忌冲突与营养平衡校验”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **菜单**　草稿→待审核→已发布。已发布后修改需创建变更记录。
- 膳食变更设生效日期，已生成但未出餐的订餐应同步重新校验。
- 存在过敏或禁忌冲突时不允许发布菜单，必须更换菜品或由授权人记录特殊说明。
- 留样未完成时该餐次不可归档，用餐与健康数据不对普通用户展示。

- **主流程**　菜单制定→营养审核→老人订餐→备餐统计→用餐登记→评价归档。

#### 系统设计

**技术与安全要求**

菜品、留样、残食和异常图片使用上传组件，老人健康相关字段严格限权。所有过敏与禁忌冲突由后端校验，但系统提示不代替专业人员确认。

#### 可演示的业务场景

**统计与验收**

统计膳食类型、每餐人数、特殊膳食占比、送餐及时率、未用餐/拒食、残食率、菜品评分和冲突数。验收覆盖过敏冲突、膳食变更、菜单审核、订餐汇总、出餐标签、送餐异常、留样和隐私权限。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/032/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「购买项目 032」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
