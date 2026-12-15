# 基于SpringBoot+Vue的养生保健信息交流论坛的设计与实现

**项目编号** `A-071`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-071，基于SpringBoot+Vue的养生保健信息交流论坛的设计与实现」。具体材料以回复为准。

## 项目简介

**项目名称**　养生保健信息交流论坛的设计与实现。

**项目目标**　构建一个面向大众的养生保健信息交流平台，提供知识科普、社区互动、用户管理等功能，帮助用户获取科学的养生保健信息并进行交流分享。

**系统角色**　普通用户、管理员（两级权限体系）。

为管理员提供用户、文章、仪表盘、帖子、评论、Experience等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 核心功能

**数据实体概要**

- **用户 (User)**　用户ID、账号、密码（加密）、昵称、头像、角色、状态、创建时间。
- **科普文章 (Article)**　文章ID、标题、内容、分类（领域）、适用人群、作者、浏览量、发布时间。
- **帖子 (Post)**　帖子ID、标题、内容、作者ID、话题分类、浏览量、点赞数、发布时间。
- **评论 (Comment)**　评论ID、帖子ID、用户ID、内容、发布时间。
- **经验分享 (Experience)**　分享ID、标题、内容、作者ID、浏览量、发布时间。
- **收藏记录 (Favorite)**　收藏ID、用户ID、目标ID、目标类型、收藏时间。
- **敏感词 (SensitiveWord)**　词ID、词内容、类型（基础/行业）、状态。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　帖子标题 / 帖子内容 / 封面图片 / 发帖用户ID / 话题分类 / 浏览次数 / 点赞次数 / 评论数量。

- **展示列**　用户ID / 目标ID / 目标类型：1帖子 2经验分享 3文章 / 点赞时间。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 业务流程与规则

**用户注册登录流程**

用户访问注册页面 → 填写账号、密码等信息 → 提交注册。系统校验信息合法性 → 检查账号是否重复 → 创建用户账号。用户使用账号密码登录 → 系统验证身份 → 登录成功跳转至首页。

**内容发布流程（含敏感词过滤）**

系统对内容进行敏感词算法筛选（基础敏感词 + 行业敏感词）。若检测到敏感词 → 拒绝发布并提示用户修改。若未检测到敏感词 → 发布成功，内容展示在相应板块。

**智能推荐流程**

系统根据用户健康档案（年龄、性别、健康状况等）匹配相关科普内容。结合用户浏览历史进一步优化推荐。在首页/推荐位展示个性化推荐内容。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-071/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-071」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
