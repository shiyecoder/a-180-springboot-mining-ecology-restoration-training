# 基于SpringBoot+Vue的矿区土地生态修复在线培训平台的研究与开发

**项目编号** `A-180`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-180，基于SpringBoot+Vue的矿区土地生态修复在线培训平台的研究与开发」。具体材料以回复为准。

## 项目简介

**可视化管理**　通过数据看板与三张全屏数据大屏，向管理员直观呈现用户、课程、学习行为等运营数据。

**三类角色协同**　管理员（admin）、讲师（teacher）、学员（user）各司其职。

为管理员提供角色、Live、课程、仪表盘、考试、Announcement等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员（admin）**　平台管理、用户/课程/数据/菜单/角色。
- **学员（user）**　学习课程、做测试、查看推荐、个人中心。
- 菜单管理 + 角色管理 + 给角色分配菜单。
- 菜单根据角色权限动态获取。
- 「菜单管理」与「分配菜单中的菜单管理项」需隐藏。

#### 核心功能

**用户管理服务（user-service）**

- **个人信息**　查看、修改资料、修改密码、上传头像。头像即时同步到右上角。
- **用户列表（管理员）**　分页、搜索、启用/禁用、重置密码、分配角色。
- **角色管理**　CRUD、给角色分配菜单。
- 登录后根据角色动态返回菜单树。

**课程管理服务（course-service）**

- **课程管理**　CRUD（标题、封面图上传、分类、讲师、简介、难度、是否上架）。
- **章节/课时管理**　CRUD（绑定视频）。
- 课程详情 + 课程评论/点赞/收藏。

**视频服务（video-service）**

视频点播播放（支持倍速、进度记忆）。直播课信息管理（直播标题、讲师、开播时间、直播间链接）。

**学习行为分析服务（learn-service）**

- **埋点采集**　视频观看进度、停留时长、播放/暂停事件、完成状态。
- **测试答题记录**　题库管理（CRUD）、随堂测验、成绩统计。
- **互动**　评论、点赞、收藏、学习笔记。
- **学习者画像**　偏好分类、薄弱知识点、活跃度。

基于 协同过滤算法（User-CF）的课程推荐。

平台用户总数 / 课程总数 / 学习时长 / 完课率 等指标卡。

**附加要求清单（务必落实）**

- 后台首页 5-7 图表 + 一屏显示。
- 登录注册页面美化（含主题背景图，重做样式）。
- SQL 测试数据时间真实分散。
- **个人中心**　改资料/密码/头像，头像同步右上角。

- **页面顶部为查询条件区**　账号/昵称关键字 kw、状态下拉（启用/禁用）、角色下拉（admin/teacher/user）、"查询""重置"按钮，右侧"新增"按钮。

- **顶部筛选**　课程下拉（动态加载）、关键字、新增按钮。表格列：ID、课程、章节标题、视频时长（格式化为 mm:ss）、排序、创建时间、操作（编辑、删除）。

讲师只看到自己（按 nickname 匹配）。新增时讲师字段自动填为当前 nickname。点击"进入直播间"跳转 /live/room/:id。

- **树形表格展示 sys_menu 全部记录。列**　菜单名、类型 Tag（目录/菜单/按钮）、路径、组件、图标、权限标识、隐藏、排序。新增/编辑可指定上级菜单。

CORS 在网关与业务服务两层均配置 allowedOriginPatterns=、allowedMethods=，便于本地联调。

#### 系统设计

**技术栈与基础约定**

- **后端**　Spring Cloud + Spring Boot + MyBatis。注册中心 Nacos。缓存 Redis（密码 666666）。MySQL（密码 123456）。
- **配色**　避免紫色/橙色，使用专业商务的蓝灰主色。
- **时间格式化**　全局函数统一处理。
- 个性化推荐使用 协同过滤算法。

**数据库设计概览**

learn_record 学习记录（事实表）。每张表都需要 ≥10 条测试数据，创建时间分散在多个真实日期。

## 界面截图

[![系统登录页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/01.jpg)
[![课程分类管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/02.jpg)

[![课程列表管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/03.jpg)
[![章节管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/04.jpg)

[![课程详情页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/05.jpg)
[![直播课堂界面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/06.jpg)

[![视频学习页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/07.jpg)
[![学员学习中心截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/08.jpg)

[![我的学习截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/09.jpg)
[![题库管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-180/10.jpg)

图片来自项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
