# 基于SpringBoot+Vue的筷子物流管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向竹木筷制品供应链客户与物流调度人员的仓储集散与干线配送平台，针对货品与仓配信息分散、运单调度靠电话沟通、车厢防潮要求难落实、轨迹节点与异常理赔割裂、客户难实时掌握干线进度等问题，把货品目录、仓储中心与库存流水、托运下单与运单调度、干线轨迹节点、异常工单、物流公告以及管理端数据看板整合到同一套前后端分离工程中，形成“下单—调度—在途—签收—异常闭环”的筷子专线物流能力。

系统采用 SpringBoot + Vue 架构，区分合作客户与管理员：客户端浏览货品与公告、发起托运、追踪运单节点并提交受潮/破损异常；管理端维护仓库车辆货品、审核调度出库、回写轨迹与湿度备注、处理异常并运营公告。货品/仓库/车辆配图本地 uploads 映射访问，看板可统计待调度、运输中、异常与学院式区域分布，适合作为毕设、课设与垂直品类物流数字化学习参考。

## 主要功能模块

- **统一登录与角色分流**：合作客户与管理员统一入口，JWT 鉴权；按 USER/ADMIN 进入客户大厅或管理后台
- **合作客户首页**：累计运单、干线运输中、签收与运费结算等 KPI，近期运单与主推货品、防潮公告快捷入口
- **货品目录**：竹筷/木筷/合金筷/工艺礼盒等货品主图、箱规运费与库存箱数，在线发起托运下单
- **仓储中心**：南平总仓与区域分拨仓温湿度容量档案，仓库实景封面维护
- **库存流水**：出入库作业登记与箱数变动追溯，支撑备货与发运核销
- **运单调度**：管理员指派出库仓与车辆，更新运输状态并关联现场照片
- **物流追踪**：按运单号查看节点时间线（备货、装车、在途、待签、签收）与节点配图
- **异常工单**：客户上报受潮/破损等异常并上传现场图，管理员回复处理结果
- **物流公告**：防潮规范、班车时刻与包装验收等置顶资讯
- **管理数据看板**：运单量、待调度、在途、异常与区域/货品结构可视化
- **车辆档案**：恒温防潮厢式车等车辆状态、载重与驾驶员信息维护
- **本地文件上传映射**：货品/仓库/车辆/公告/异常图统一 uploads，对外 /api/uploads/** 访问

## 技术架构

- **后端**：Spring Boot 2.7 + MyBatis-Plus + JWT + Hutool
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E5%90%88%E4%BD%9C%E5%AE%A2%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="合作客户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E8%B4%A7%E5%93%81%E7%9B%AE%E5%BD%95.png" alt="货品目录" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E4%BB%93%E5%82%A8%E4%B8%AD%E5%BF%83.png" alt="仓储中心" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E6%88%91%E7%9A%84%E8%BF%90%E5%8D%95.png" alt="我的运单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E8%BF%90%E5%8D%95%E8%B0%83%E5%BA%A6.png" alt="运单调度" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E7%89%A9%E6%B5%81%E8%BF%BD%E8%B8%AA.png" alt="物流追踪" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E5%BA%93%E5%AD%98%E6%B5%81%E6%B0%B4.png" alt="库存流水" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E7%AE%A1%E7%90%86%E5%91%98%E6%95%B0%E6%8D%AE%E7%9C%8B%E6%9D%BF.png" alt="管理员数据看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/chopsticklogistics/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
