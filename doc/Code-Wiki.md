# RuoYi-Vue Code Wiki 文档

> **版本**：v3.9.2 (Spring Boot 4.x 分支)
> **技术栈**：Spring Boot 4.1.0 + Spring Security + MyBatis + Redis + JWT + Quartz + Velocity
> **JDK 要求**：JDK 17+
> **数据库**：MySQL (ry-vue)
> **文档定位**：基于仓库代码逆向整理的完整开发文档，覆盖项目架构、模块职责、关键类、依赖关系与运行方式。

---

## 目录

1. [项目整体架构](#一项目整体架构)
2. [Maven 模块划分与依赖关系](#二maven-模块划分与依赖关系)
3. [主要模块职责详解](#三主要模块职责详解)
4. [关键类与函数说明](#四关键类与函数说明)
5. [核心机制与流程](#五核心机制与流程)
6. [数据库设计](#六数据库设计)
7. [项目运行方式](#七项目运行方式)
8. [配置文件说明](#八配置文件说明)
9. [内置功能清单](#九内置功能清单)

---

## 一、项目整体架构

RuoYi-Vue 是一套基于 **Spring Boot + Vue** 前后端分离的 Java 快速开发平台。本仓库为其**后端部分**，前端为独立仓库（RuoYi-Vue2 / RuoYi-Vue3 / RuoYi-Vue3-TypeScript）。

### 1.1 分层架构

项目采用经典的分层架构，自上而下分为：

```
┌─────────────────────────────────────────────────┐
│              前端（Vue2/Vue3/TS，独立仓库）        │
└────────────────────┬────────────────────────────┘
                     │ HTTP / RESTful + JWT
┌────────────────────▼────────────────────────────┐
│  ruoyi-admin（Web 控制层 Controller）            │
├─────────────────────────────────────────────────┤
│  ruoyi-framework（核心框架：安全/AOP/数据源/配置）  │
├─────────────────────────────────────────────────┤
│  ruoyi-system        ruoyi-quartz   ruoyi-generator│
│  （业务 Service+Domain） （定时任务）   （代码生成）  │
├─────────────────────────────────────────────────┤
│  ruoyi-common（通用工具：注解/常量/实体/工具类）    │
└─────────────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │  MySQL（Druid 连接池）     │
        │  Redis（缓存/Token/限流）  │
        └─────────────────────────┘
```

### 1.2 技术栈总览

| 分类 | 技术 | 版本 |
| :--- | :--- | :--- |
| 基础框架 | Spring Boot | 4.1.0 |
| 安全认证 | Spring Security + JWT (jjwt) | 0.9.1 |
| ORM | MyBatis Spring Boot Starter | 4.1.0 |
| 分页 | PageHelper Spring Boot Starter | 4.1.1 |
| 数据库连接池 | Druid | 1.2.28 |
| 缓存 | Redis (Lettuce) | — |
| 定时任务 | Quartz | 随 Spring Boot |
| 代码生成 | Apache Velocity | 2.3 |
| Excel 处理 | Apache POI | 5.5.1 |
| JSON | Fastjson2 | 2.0.64 |
| 验证码 | Kaptcha | 2.3.3 |
| 系统监控 | OSHI | 7.4.4 |
| 接口文档 | springdoc-openapi | 3.1.0 |
| User-Agent 解析 | yauaa | 8.2.0 |
| JDK | OpenJDK | 17+ |

---

## 二、Maven 模块划分与依赖关系

### 2.1 模块清单

根 `pom.xml` 声明了 6 个子模块（[pom.xml#L176-L183](../pom.xml)）：

| 模块 | 说明 | 角色 |
| :--- | :--- | :--- |
| `ruoyi-common` | 通用工具模块 | 最底层基础模块，被所有模块依赖 |
| `ruoyi-framework` | 核心框架模块 | 安全认证、AOP、多数据源、配置中心 |
| `ruoyi-system` | 系统管理业务模块 | 用户/角色/菜单/部门等核心业务 |
| `ruoyi-quartz` | 定时任务模块 | Quartz 任务调度 |
| `ruoyi-generator` | 代码生成模块 | 基于表结构自动生成前后端代码 |
| `ruoyi-admin` | Web 入口模块 | Controller 层 + 启动类 + 配置文件 |

### 2.2 模块依赖关系

依赖方向自上而下，`ruoyi-common` 是所有模块的基础：

```
ruoyi-admin (启动入口)
  ├── ruoyi-framework   (核心框架)
  ├── ruoyi-quartz      (定时任务)
  └── ruoyi-generator   (代码生成)
        │
        ▼
ruoyi-framework ──► ruoyi-system ──► ruoyi-common
ruoyi-quartz    ──► ruoyi-common
ruoyi-generator ──► ruoyi-common
ruoyi-system    ──► ruoyi-common
```

- `ruoyi-common`：不依赖任何内部模块，是纯工具层。
- `ruoyi-system`：依赖 `ruoyi-common`，提供业务领域模型与 Service。
- `ruoyi-framework`：依赖 `ruoyi-system` 和 `ruoyi-common`，编排安全、AOP、数据源。
- `ruoyi-quartz` / `ruoyi-generator`：依赖 `ruoyi-common`，独立业务能力。
- `ruoyi-admin`：聚合入口，依赖 `ruoyi-framework`、`ruoyi-quartz`、`ruoyi-generator`，承载 Controller 与启动类。

### 2.3 外部依赖来源

根 `pom.xml` 的 `<dependencyManagement>`（[pom.xml#L37-L174](../pom.xml)）集中管理所有第三方依赖版本，子模块只需声明 groupId/artifactId，无需指定版本。Maven 仓库使用阿里云 nexus 镜像（[pom.xml#L207-L216](../pom.xml)）。

---

## 三、主要模块职责详解

### 3.1 ruoyi-admin —— Web 入口模块

**职责**：项目的 Web 启动入口与控制层（Controller）集合，负责接收 HTTP 请求并路由到对应业务模块。

**关键内容**：
- **启动类**：[RuoYiApplication.java](../ruoyi-admin/src/main/java/com/ruoyi/RuoYiApplication.java)，使用 `@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })` 排除默认数据源自动配置（项目自定义多数据源）。
- **War 部署入口**：[RuoYiServletInitializer.java](../ruoyi-admin/src/main/java/com/ruoyi/RuoYiServletInitializer.java)，继承 `SpringBootServletInitializer`，用于容器化部署。
- **配置文件**：`application.yml`、`application-druid.yml`、`logback.xml`、`mybatis-config.xml`、`i18n/messages.properties`。
- **Controller 分层**（[controller 包](../ruoyi-admin/src/main/java/com/ruoyi/web/controller)）：

| 子包 | 控制器 | 路由前缀 | 功能 |
| :--- | :--- | :--- | :--- |
| common | CaptchaController | `/captchaImage` | 验证码生成 |
| common | CommonController | `/common` | 文件上传下载 |
| monitor | CacheController | `/cache` | 缓存监控 |
| monitor | ServerController | `/server` | 服务器监控 |
| monitor | SysLogininforController | `/monitor/logininfor` | 登录日志 |
| monitor | SysOperlogController | `/monitor/operlog` | 操作日志 |
| monitor | SysUserOnlineController | `/monitor/online` | 在线用户 |
| system | SysLoginController | `/login`、`/getInfo`、`/getRouters` | 登录认证、用户信息、路由 |
| system | SysRegisterController | `/register` | 用户注册 |
| system | SysUserController | `/system/user` | 用户管理 |
| system | SysRoleController | `/system/role` | 角色管理 |
| system | SysMenuController | `/system/menu` | 菜单管理 |
| system | SysDeptController | `/system/dept` | 部门管理 |
| system | SysPostController | `/system/post` | 岗位管理 |
| system | SysConfigController | `/system/config` | 参数配置 |
| system | SysDictTypeController | `/system/dict/type` | 字典类型 |
| system | SysDictDataController | `/system/dict/data` | 字典数据 |
| system | SysNoticeController | `/system/notice` | 通知公告 |
| system | SysProfileController | `/system/user/profile` | 个人信息 |
| system | SysIndexController | `/` | 首页 |
| tool | TestController | `/tool/test` | Swagger 测试 |

- **Swagger 配置**：[SwaggerConfig.java](../ruoyi-admin/src/main/java/com/ruoyi/web/core/config/SwaggerConfig.java)，基于 springdoc-openapi 3.1.0。

### 3.2 ruoyi-framework —— 核心框架模块

**职责**：项目的核心基础设施层，提供安全认证、AOP 切面、多数据源、各类 Bean 配置与异步管理能力。

**子包结构**：

| 子包 | 职责 |
| :--- | :--- |
| aspectj | AOP 切面：数据权限、数据源切换、操作日志、限流 |
| config | 配置类：数据源、MyBatis、Redis、Captcha、线程池、国际化等 |
| datasource | 多数据源：动态数据源与上下文持有器 |
| interceptor | 拦截器：防重复提交 |
| manager | 异步管理器与关闭管理器 |
| security | 安全：JWT 过滤器、认证入口点、登出处理、上下文 |
| web | Web 服务：Token、登录、权限、注册、用户认证、异常处理 |

详见 [第四节：关键类与函数说明](#四关键类与函数说明)。

### 3.3 ruoyi-system —— 系统管理业务模块

**职责**：承载系统管理的核心业务领域模型、Mapper 与 Service 实现，是业务逻辑的核心。

**领域实体**（[domain 包](../ruoyi-system/src/main/java/com/ruoyi/system/domain)）：

| 实体 | 对应表 | 说明 |
| :--- | :--- | :--- |
| SysConfig | sys_config | 参数配置 |
| SysPost | sys_post | 岗位 |
| SysNotice / SysNoticeRead | sys_notice / sys_notice_read | 通知公告与已读记录 |
| SysOperLog | sys_oper_log | 操作日志 |
| SysLogininfor | sys_logininfor | 登录日志 |
| SysUserOnline | — | 在线用户（内存态） |
| SysRoleDept | sys_role_dept | 角色-部门关联 |
| SysRoleMenu | sys_role_menu | 角色-菜单关联 |
| SysUserPost | sys_user_post | 用户-岗位关联 |
| SysUserRole | sys_user_role | 用户-角色关联 |
| SysCache | — | 缓存信息（内存态） |
| RouterVo / MetaVo | — | 路由视图对象 |

> 注：用户（SysUser）、角色（SysRole）、部门（SysDept）、菜单（SysMenu）、字典（SysDictType/SysDictData）等核心实体定义在 `ruoyi-common` 的 `core/domain/entity` 包中，供 `ruoyi-framework` 与 `ruoyi-system` 共享。

**Service 接口**（[service 包](../ruoyi-system/src/main/java/com/ruoyi/system/service)）：

| 接口 | 职责 |
| :--- | :--- |
| ISysUserService | 用户 CRUD、密码重置、导入导出、角色岗位分配 |
| ISysRoleService | 角色 CRUD、角色-菜单/数据权限分配 |
| ISysMenuService | 菜单 CRUD、权限集合、菜单树、路由构建 |
| ISysDeptService | 部门 CRUD、部门树、数据权限校验 |
| ISysPostService | 岗位 CRUD |
| ISysDictTypeService | 字典类型 CRUD、字典缓存刷新 |
| ISysDictDataService | 字典数据 CRUD |
| ISysConfigService | 参数 CRUD、按 key 取值、缓存管理 |
| ISysNoticeService | 通知公告 CRUD |
| ISysNoticeReadService | 公告已读记录管理 |
| ISysOperLogService | 操作日志记录与查询 |
| ISysLogininforService | 登录日志记录与查询 |
| ISysUserOnlineService | 在线用户查询与强退 |

**Mapper 层**：[mapper 包](../ruoyi-system/src/main/java/com/ruoyi/system/mapper)，对应 XML 在 [resources/mapper/system](../ruoyi-system/src/main/resources/mapper/system)。

### 3.4 ruoyi-quartz —— 定时任务模块

**职责**：基于 Quartz 实现的在线任务调度，支持动态增删改、暂停/恢复、立即执行、并发控制与执行日志。

**关键类**：

| 类 | 职责 |
| :--- | :--- |
| ScheduleConfig | Quartz 调度器 Bean 配置 |
| ScheduleUtils | 调度工具：创建/更新 Job、Trigger，处理 misfire 策略，校验任务白名单 |
| AbstractQuartzJob | 任务抽象基类，处理执行前后日志与异常 |
| QuartzJobExecution | 允许并发的任务执行器 |
| QuartzDisallowConcurrentExecution | 禁止并发的任务执行器 |
| JobInvokeUtil | 反射调用目标 Bean 方法 |
| CronUtils | Cron 表达式校验 |
| RyTask | 内置任务示例 |
| SysJob / SysJobLog | 任务与日志实体 |
| ISysJobService / ISysJobLogService | 业务接口 |

### 3.5 ruoyi-generator —— 代码生成模块

**职责**：读取数据库表结构，基于 Velocity 模板引擎一键生成 Java（Controller/Service/Mapper/Domain）、Vue、JS、TS、SQL、XML 等前后端代码。

**关键类**：

| 类 | 职责 |
| :--- | :--- |
| GenTable | 代码生成业务表实体 |
| GenTableColumn | 代码生成业务表字段实体 |
| GenConfig | 代码生成配置（作者、包前缀、自动去除表前缀等） |
| GenUtils | 生成工具：初始化表/字段属性、列类型映射 |
| VelocityInitializer | Velocity 引擎初始化 |
| VelocityUtils | 模板组装：根据 Vue/TS/Element Plus 选择 .vm 模板 |
| IGenTableService | 业务接口 |
| GenController | 代码生成控制器 |

**模板目录**（[resources/vm](../ruoyi-generator/src/main/resources/vm)）：

- `vm/java/`：controller.java.vm、domain.java.vm、mapper.java.vm、service.java.vm、serviceImpl.java.vm
- `vm/vue/`（v2）、`vm/vue/v3/`、`vm/vue/v3ts/`：index.vue.vm、index-tree.vue.vm、view.vue.vm
- `vm/js/api.js.vm`、`vm/ts/`：前端 API 与类型定义
- `vm/xml/mapper.xml.vm`：MyBatis Mapper XML
- `vm/sql/sql.vm`：菜单 SQL
- `generator.yml`：生成器配置

### 3.6 ruoyi-common —— 通用工具模块

**职责**：全项目共享的基础层，提供自定义注解、常量、领域模型基类、枚举、异常体系、过滤器与各类工具类。

| 子包 | 职责 |
| :--- | :--- |
| annotation | 自定义注解（9 个） |
| constant | 通用常量（6 个） |
| core/domain | 通用响应/实体基类 |
| core/controller | BaseController |
| core/page | 分页对象 |
| core/redis | RedisCache 工具 |
| core/text | 字符串格式化 |
| enums | 业务枚举（8 个） |
| exception | 异常体系 |
| filter | 过滤器（XSS、防重提交、防盗链） |
| utils | 工具类集合 |
| xss | XSS 校验注解与校验器 |
| config | RuoYi 全局配置 |

---

## 四、关键类与函数说明

### 4.1 自定义注解（ruoyi-common/annotation）

| 注解 | 作用位置 | 功能 | 实现切面/拦截器 |
| :--- | :--- | :--- | :--- |
| @Anonymous | 方法/类 | 匿名访问，跳过登录与权限校验 | SecurityConfig 白名单 |
| @DataScope | 方法 | 行级数据权限过滤，拼接 SQL 条件 | DataScopeAspect |
| @DataSource | 方法/类 | 多数据源切换（master/slave） | DataSourceAspect |
| @Excel | 字段 | 单字段 Excel 导出配置（列名/格式/字典/宽度） | ExcelUtil |
| @Excels | 字段 | @Excel 集合，支持多导出配置 | ExcelUtil |
| @Log | 方法 | 操作日志记录（模块/业务类型/请求响应参数） | LogAspect |
| @RateLimiter | 方法 | 基于 Redis 的接口限流 | RateLimiterAspect |
| @RepeatSubmit | 方法 | 防表单重复提交 | RepeatSubmitInterceptor |
| @Sensitive | 字段/方法 | 敏感数据脱敏（配合 SensitiveJsonSerializer） | 序列化器 |

### 4.2 核心常量类（ruoyi-common/constant）

| 常量类 | 关键内容 |
| :--- | :--- |
| Constants | UTF8/GBK、登录成功/失败标识、TOKEN、JWT 用户信息键、资源前缀、RMI/LDAP 等 |
| CacheConstants | Redis 缓存 key：登录 token、验证码、字典、参数、防重提交、限流、密码错误次数 |
| UserConstants | 用户/角色/部门/字典状态常量，用户名密码长度限制 |
| GenConstants | 代码生成常量：CRUD/tree/sub 模板、树字段、菜单字段、生成开关、DB 类型、HTML 控件 |
| HttpStatus | 统一 HTTP 状态码：200/201/400/401/403/404/500/601 等 |
| ScheduleConstants | 调度常量：任务类名、任务属性、misfire 策略、调度状态 |

### 4.3 通用领域模型（ruoyi-common/core/domain）

| 类 | 说明 |
| :--- | :--- |
| AjaxResult | 统一响应封装：code/msg/data，提供 success/warn/error 静态工厂方法 |
| BaseEntity | 实体基类：searchValue、createBy、createTime、updateBy、updateTime、remark、params |
| TreeEntity | 树形实体基类，继承 BaseEntity，新增 parentName/parentId/orderNum/ancestors/children |
| TreeSelect | 树选择组件模型，支持从 Dept/Menu 转换 |
| R | 通用响应对象（含状态码与消息） |

### 4.4 核心控制器基类 BaseController

[BaseController.java](../ruoyi-common/src/main/java/com/ruoyi/common/core/controller/BaseController.java)

| 方法 | 功能 |
| :--- | :--- |
| `toAjax(int rows)` | 根据影响行数返回 success/error |
| `success()` / `error()` | 统一响应构造 |
| `getDataTable(List)` | 构造分页响应 TableDataInfo |
| `startPage()` | PageHelper 分页初始化 |
| `startOrderBy()` | 排序初始化 |
| `getLoginUser()` | 获取当前登录用户 |
| `getUserId()` / `getDeptId()` | 获取当前用户 ID/部门 ID |

### 4.5 Redis 缓存工具 RedisCache

[RedisCache.java](../ruoyi-common/src/main/java/com/ruoyi/common/core/redis/RedisCache.java)，封装 Spring Redis，提供：

- Value/List/Set/Hash 的 set/get/缓存/删除
- 过期时间设置
- 缓存存在性判断
- 是限流、防重提交、登录 token 等缓存逻辑的底层工具

### 4.6 Spring Security 安全配置

[SecurityConfig.java](../ruoyi-framework/src/main/java/com/ruoyi/framework/config/SecurityConfig.java)

- 启用方法级安全 `@EnableMethodSecurity`
- 配置无 CSRF、stateless token 会话
- 匿名访问白名单：登录、注册、验证码、静态资源
- 将 `JwtAuthenticationTokenFilter` 加入过滤器链

### 4.7 JWT 认证流程关键类

**JwtAuthenticationTokenFilter**（[filter 包](../ruoyi-framework/src/main/java/com/ruoyi/framework/security/filter)）：
- 从请求 header 提取 token
- 调用 `TokenService.getLoginUser()` 与 `verifyToken()`
- 成功后构造 `UsernamePasswordAuthenticationToken` 写入 `SecurityContextHolder`

**TokenService**（[web/service 包](../ruoyi-framework/src/main/java/com/ruoyi/framework/web/service/TokenService.java)）：

| 方法 | 功能 |
| :--- | :--- |
| `createToken(LoginUser)` | 生成 JWT 并缓存用户到 Redis |
| `getLoginUser(HttpServletRequest)` | 从 header 解析 token，读取 Redis 用户信息 |
| `verifyToken(LoginUser)` | token 剩余 20 分钟内自动刷新缓存 |
| `refreshToken(LoginUser)` | 刷新 token 缓存 |
| `createToken(Map<String,Object>)` | 使用 HS512 签名生成 token |
| `parseToken(String)` | 解析 claims |
| `getToken(HttpServletRequest)` | 从 header 读取并去掉 `Bearer` 前缀 |

### 4.8 登录与权限服务

| 类 | 职责 |
| :--- | :--- |
| SysLoginService | 登录入口：校验验证码 → 前置校验 → `AuthenticationManager.authenticate()` → 记录日志 → `TokenService.createToken()` |
| SysPasswordService | 密码校验与重试限制：错误次数缓存，超限锁定，成功清缓存 |
| UserDetailsServiceImpl | `loadUserByUsername()`：查询用户 → 校验删除/停用 → `SysPasswordService.validate()` → 创建 LoginUser 加载权限 |
| SysPermissionService | 根据 userId 获取角色权限和菜单权限，管理员拥有全部权限 |
| PermissionService | `@PreAuthorize` 用的权限校验工具（`ss.hasPermi`） |
| SysRegisterService | 用户注册逻辑 |

### 4.9 AOP 切面

| 切面 | 实现机制 |
| :--- | :--- |
| DataScopeAspect | 拦截 @DataScope，根据用户角色、权限、数据范围类型拼接 SQL 过滤条件，实现行级数据权限 |
| DataSourceAspect | 拦截 @DataSource，执行前设置 DynamicDataSourceContextHolder，执行后清理 |
| LogAspect | 拦截 @Log，异步记录操作日志到 sys_oper_log |
| RateLimiterAspect | 拦截 @RateLimiter，基于 Redis 计数实现限流 |

### 4.10 多数据源

| 类 | 职责 |
| :--- | :--- |
| DynamicDataSource | 继承 AbstractRoutingDataSource，`determineCurrentLookupKey()` 返回当前线程数据源类型 |
| DynamicDataSourceContextHolder | 使用 ThreadLocal 保存当前数据源类型，提供 set/get/clear |
| DruidConfig | 创建 master/slave Druid 数据源，组装 DynamicDataSource（slave 仅在 enabled 时加入） |

### 4.11 配置类（ruoyi-framework/config）

| 配置类 | 职责 |
| :--- | :--- |
| ApplicationConfig | Spring 应用基础配置 |
| SecurityConfig | Spring Security 安全配置 |
| DruidConfig | Druid 数据源与动态数据源 |
| MyBatisConfig | MyBatis 配置（SqlSessionFactory、MapperScan） |
| RedisConfig | Redis 序列化配置（FastJson2JsonRedisSerializer） |
| ResourcesConfig | 静态资源映射、CORS |
| ThreadPoolConfig | 异步线程池配置 |
| CaptchaConfig | 验证码 Kaptcha 配置 |
| I18nConfig | 国际化配置 |
| FilterConfig | 过滤器注册（XSS、防重提交、防盗链） |
| ServerConfig | 服务器信息 |

### 4.12 异常处理

| 类 | 职责 |
| :--- | :--- |
| GlobalExceptionHandler | 全局异常处理：业务异常、权限异常、请求方式不支持、运行时异常等 |
| ServiceException | 业务逻辑异常 |
| GlobalException | 全局异常 |
| DemoModeException | 演示模式异常 |
| UserException 系列 | 用户相关：黑名单、验证码、用户不存在、密码不匹配、重试超限等 |
| FileException 系列 | 文件相关：长度超限、大小超限、上传异常、扩展名非法 |

### 4.13 工具类集合（ruoyi-common/utils）

| 工具类 | 主要功能 |
| :--- | :--- |
| SecurityUtils | 获取登录用户、用户ID、部门ID、角色集合、权限校验、加密密码 |
| ServletUtils | 请求/响应/Session 操作，获取 request/response |
| StringUtils | 字符串操作：空判断、格式化、驼峰转换、随机串 |
| DateUtils | 日期：格式化、解析、天数差、当前时间 |
| ExcelUtil | Excel 导入导出（支持 @Excel 注解、字典转换、统计） |
| DictUtils | 字典工具：取字典、缓存 |
| PageUtils | 分页工具 |
| IpUtils / AddressUtils | IP 解析、地址归属 |
| HttpUtils | HTTP 请求工具 |
| FileUploadUtils / FileUtils | 文件上传、读写、删除 |
| SpringUtils | 非 Spring 管理类中获取 Bean |
| IdUtils / UUID / Seq | 唯一 ID 生成 |
| SqlUtil | SQL 注入校验 |
| Arith | 高精度浮点运算 |
| DesensitizedUtil | 数据脱敏 |

### 4.14 过滤器（ruoyi-common/filter）

| 过滤器 | 职责 |
| :--- | :--- |
| XssFilter / XssHttpServletRequestWrapper | XSS 攻击过滤 |
| RepeatableFilter / RepeatedlyRequestWrapper | 请求体可重复读取（用于防重提交） |
| RefererFilter | 防盗链 |
| PropertyPreExcludeFilter | 日志敏感字段过滤 |

---

## 五、核心机制与流程

### 5.1 认证授权流程

```
1. 前端调用 POST /login（SysLoginController.login）
   ↓
2. SysLoginService.login()
   - 校验验证码（captchaType: math/char）
   - 执行前置校验（黑名单等）
   - AuthenticationManager.authenticate()
   ↓
3. UserDetailsServiceImpl.loadUserByUsername()
   - 查询用户
   - 校验删除/停用状态
   - SysPasswordService.validate()（密码错误次数限制 + 锁定）
   - 创建 LoginUser，加载菜单权限
   ↓
4. 认证成功 → SysLoginService 记录登录日志 → TokenService.createToken()
   - 生成 JWT（HS512 签名）
   - 缓存 LoginUser 到 Redis
   - 返回 token
   ↓
5. 后续请求携带 Authorization: Bearer <token>
   ↓
6. JwtAuthenticationTokenFilter 拦截
   - TokenService.getLoginUser() 解析
   - verifyToken() 自动续期（剩余<20min）
   - 写入 SecurityContextHolder
   ↓
7. @PreAuthorize("@ss.hasPermi('xxx')") 权限校验
   - PermissionService.hasPermi()
```

### 5.2 数据权限流程（DataScopeAspect）

```
Controller/Service 方法标注 @DataScope
  ↓
DataScopeAspect 拦截
  - 读取注解参数：deptAlias、userAlias、permission
  - 获取当前用户角色与数据范围类型
  - 根据数据范围类型拼接 SQL 条件：
    * 全部数据权限：不加条件
    * 自定义数据权限：按 role_dept 关联
    * 本部门：dept_id = 用户部门
    * 本部门及以下：ancestors LIKE
    * 仅本人：user_id = 当前用户
  - 将条件写入 params.dataScope
  ↓
Mapper XML 读取 ${params.dataScope} 拼接到查询 SQL
```

### 5.3 多数据源切换流程

```
方法标注 @DataSource(value = DataSourceType.SLAVE)
  ↓
DataSourceAspect 拦截
  - DynamicDataSourceContextHolder.set(DataSourceType.SLAVE)
  - 执行目标方法（使用从库）
  - finally: DynamicDataSourceContextHolder.clear()
```

### 5.4 代码生成流程

```
1. GenController 接收生成请求
   ↓
2. IGenTableService 查询表与字段信息
   ↓
3. GenUtils 初始化表/字段属性、Java 类型映射
   ↓
4. VelocityInitializer 初始化 Velocity 引擎
   ↓
5. VelocityUtils 根据前端类型（Vue2/Vue3/TS）组装模板列表
   ↓
6. 渲染 .vm 模板 → 输出 Java/Vue/JS/TS/SQL/XML 代码
```

---

## 六、数据库设计

数据库 `ry-vue`（utf8mb4 / InnoDB），共 **31 张表**：

### 6.1 系统管理表（sys_ 前缀，20 张）

| 表名 | 说明 |
| :--- | :--- |
| sys_dept | 部门表（树形：parent_id/ancestors） |
| sys_user | 用户信息表（BCrypt 加密密码） |
| sys_role | 角色信息表 |
| sys_menu | 菜单权限表 |
| sys_post | 岗位信息表 |
| sys_user_role | 用户-角色关联 |
| sys_role_menu | 角色-菜单关联 |
| sys_role_dept | 角色-部门关联（数据权限） |
| sys_user_post | 用户-岗位关联 |
| sys_dict_type | 字典类型 |
| sys_dict_data | 字典数据 |
| sys_config | 参数配置 |
| sys_oper_log | 操作日志 |
| sys_logininfor | 登录日志 |
| sys_job | 定时任务调度 |
| sys_job_log | 定时任务调度日志 |
| sys_notice | 通知公告 |
| sys_notice_read | 公告已读记录 |
| gen_table | 代码生成业务表 |
| gen_table_column | 代码生成业务表字段 |

### 6.2 Quartz 调度表（QRTZ_ 前缀，11 张）

QRTZ_JOB_DETAILS、QRTZ_TRIGGERS、QRTZ_SIMPLE_TRIGGERS、QRTZ_CRON_TRIGGERS、QRTZ_BLOB_TRIGGERS、QRTZ_CALENDARS、QRTZ_PAUSED_TRIGGER_GRPS、QRTZ_FIRED_TRIGGERS、QRTZ_SCHEDULER_STATE、QRTZ_LOCKS、QRTZ_SIMPROP_TRIGGERS（Quartz 框架标准表，一般无需手工修改）。

### 6.3 默认账号

`admin / admin123`

详细表结构见 [数据库表结构与API接口文档.md](./数据库表结构与API接口文档.md)，初始化 SQL 见 [sql/ry_20260417.sql](../sql/ry_20260417.sql) 与 [sql/quartz.sql](../sql/quartz.sql)。

---

## 七、项目运行方式

### 7.1 环境要求

| 组件 | 版本 |
| :--- | :--- |
| JDK | 17+ |
| Maven | 3.x |
| MySQL | 5.7+ / 8.x |
| Redis | 5.0+ |

### 7.2 数据库初始化

1. 创建数据库 `ry-vue`（建议 utf8mb4）
2. 执行 [sql/ry_20260417.sql](../sql/ry_20260417.sql)（系统业务表 + 初始数据）
3. 执行 [sql/quartz.sql](../sql/quartz.sql)（Quartz 调度表）

### 7.3 配置修改

修改 [application-druid.yml](../ruoyi-admin/src/main/resources/application-druid.yml)：

- `spring.datasource.druid.master.url`：数据库连接
- `username` / `password`：数据库账号密码

修改 [application.yml](../ruoyi-admin/src/main/resources/application.yml)：

- `spring.data.redis.host/port/password`：Redis 连接
- `ruoyi.profile`：文件上传路径（Windows 如 `D:/ruoyi/uploadPath`）
- `token.secret`：JWT 密钥（生产环境务必修改）

### 7.4 开发环境运行

**方式一：IDE 启动**

直接运行 [RuoYiApplication.java](../ruoyi-admin/src/main/java/com/ruoyi/RuoYiApplication.java) 的 `main` 方法。

**方式二：Maven 命令**

```bash
# 根目录执行
mvn clean install -Dmaven.test.skip=true

# 启动（在 ruoyi-admin 目录）
cd ruoyi-admin
mvn spring-boot:run
```

启动成功后控制台输出若依 banner，默认端口 **8080**。

### 7.5 打包部署

**打包**：

```bash
mvn clean package -Dmaven.test.skip=true
```

或使用脚本 [bin/package.bat](../bin/package.bat)（Windows）。

生成的 jar：`ruoyi-admin/target/ruoyi-admin.jar`

**运行 jar**：

```bash
# Linux
java -jar ruoyi-admin.jar

# 使用脚本（Linux）
./ry.sh start
./ry.sh stop
./ry.sh restart
./ry.sh status

# Windows
ry.bat
# 或
bin/run.bat
```

**War 部署**：通过 [RuoYiServletInitializer.java](../ruoyi-admin/src/main/java/com/ruoyi/RuoYiServletInitializer.java) 支持外部容器部署。

### 7.6 前端联调

前端为独立仓库，按需选择：

| 前端 | 仓库 |
| :--- | :--- |
| RuoYi-Vue2（Vue2 + Element UI） | https://gitcode.com/yangzongzhuan/RuoYi-Vue2 |
| RuoYi-Vue3（Vue3 + Element Plus） | https://gitcode.com/yangzongzhuan/RuoYi-Vue3 |
| RuoYi-Vue3-TypeScript | https://gitcode.com/yangzongzhuan/RuoYi-Vue3/tree/typescript |

### 7.7 接口文档

启动后访问 Swagger：`http://localhost:8080/swagger-ui.html`（配置见 [application.yml](../ruoyi-admin/src/main/resources/application.yml) `springdoc` 段）。

Druid 监控：`http://localhost:8080/druid/`（账号 ruoyi/123456）。

---

## 八、配置文件说明

### 8.1 application.yml 关键配置

| 配置项 | 说明 |
| :--- | :--- |
| `ruoyi.name/version/profile` | 项目名、版本、文件上传路径 |
| `ruoyi.captchaType` | 验证码类型：math（数字计算）/ char（字符） |
| `server.port` | HTTP 端口，默认 8080 |
| `server.tomcat.threads.max` | Tomcat 最大线程数，默认 800 |
| `user.password.maxRetryCount` | 密码最大错误次数，默认 5 |
| `user.password.lockTime` | 密码锁定时间（分钟），默认 10 |
| `spring.profiles.active` | 激活 druid 数据源配置 |
| `spring.data.redis.*` | Redis 连接配置 |
| `token.header/secret/expireTime` | JWT header 名、密钥、有效期（分钟，默认 30） |
| `mybatis.typeAliasesPackage` | 实体别名包 `com.ruoyi.**.domain` |
| `mybatis.mapperLocations` | Mapper XML 扫描路径 `classpath*:mapper/**/*Mapper.xml` |
| `pagehelper.helperDialect` | 分页方言，默认 mysql |
| `springdoc.swagger-ui.enabled` | Swagger UI 开关 |
| `referer.enabled` | 防盗链开关 |
| `xss.enabled` | XSS 过滤开关 |

### 8.2 application-druid.yml 关键配置

| 配置项 | 说明 |
| :--- | :--- |
| `spring.datasource.druid.master.url/username/password` | 主库连接 |
| `spring.datasource.druid.slave.enabled` | 从库开关，默认关闭 |
| `initialSize/minIdle/maxActive` | 连接池：初始 5 / 最小 10 / 最大 20 |
| `maxWait` | 获取连接超时 60000ms |
| `validationQuery` | 连接校验 SQL `SELECT 1 FROM DUAL` |
| `statViewServlet` | Druid 监控控制台（/druid/*） |
| `filter.stat.log-slow-sql` | 慢 SQL 记录（>1000ms） |

### 8.3 其他配置文件

| 文件 | 说明 |
| :--- | :--- |
| [logback.xml](../ruoyi-admin/src/main/resources/logback.xml) | 日志配置 |
| [mybatis-config.xml](../ruoyi-admin/src/main/resources/mybatis/mybatis-config.xml) | MyBatis 全局配置（驼峰映射、超时等） |
| [i18n/messages.properties](../ruoyi-admin/src/main/resources/i18n/messages.properties) | 国际化资源 |
| [generator.yml](../ruoyi-generator/src/main/resources/generator.yml) | 代码生成器配置 |

---

## 九、内置功能清单

| 序号 | 功能 | 模块 | 控制器 |
| :--- | :--- | :--- | :--- |
| 1 | 用户管理 | ruoyi-system | SysUserController |
| 2 | 部门管理（树形+数据权限） | ruoyi-system | SysDeptController |
| 3 | 岗位管理 | ruoyi-system | SysPostController |
| 4 | 菜单管理（按钮级权限） | ruoyi-system | SysMenuController |
| 5 | 角色管理（数据权限） | ruoyi-system | SysRoleController |
| 6 | 字典管理 | ruoyi-system | SysDictType/DataController |
| 7 | 参数管理 | ruoyi-system | SysConfigController |
| 8 | 通知公告 | ruoyi-system | SysNoticeController |
| 9 | 操作日志 | ruoyi-system | SysOperlogController |
| 10 | 登录日志 | ruoyi-system | SysLogininforController |
| 11 | 在线用户 | ruoyi-framework | SysUserOnlineController |
| 12 | 定时任务 | ruoyi-quartz | SysJobController |
| 13 | 代码生成 | ruoyi-generator | GenController |
| 14 | 系统接口（Swagger） | ruoyi-admin | SwaggerConfig |
| 15 | 服务监控 | ruoyi-framework | ServerController |
| 16 | 缓存监控 | ruoyi-framework | CacheController |
| 17 | 连接池监视 | ruoyi-framework | Druid（/druid） |

---

## 附：关键文件路径速查

| 文件 | 路径 |
| :--- | :--- |
| 根 pom | [pom.xml](../pom.xml) |
| 主启动类 | [RuoYiApplication.java](../ruoyi-admin/src/main/java/com/ruoyi/RuoYiApplication.java) |
| 主配置 | [application.yml](../ruoyi-admin/src/main/resources/application.yml) |
| 数据源配置 | [application-druid.yml](../ruoyi-admin/src/main/resources/application-druid.yml) |
| 安全配置 | [SecurityConfig.java](../ruoyi-framework/src/main/java/com/ruoyi/framework/config/SecurityConfig.java) |
| Token 服务 | [TokenService.java](../ruoyi-framework/src/main/java/com/ruoyi/framework/web/service/TokenService.java) |
| 登录服务 | [SysLoginService.java](../ruoyi-framework/src/main/java/com/ruoyi/framework/web/service/SysLoginService.java) |
| 全局异常 | [GlobalExceptionHandler.java](../ruoyi-framework/src/main/java/com/ruoyi/framework/web/exception/GlobalExceptionHandler.java) |
| 基础控制器 | [BaseController.java](../ruoyi-common/src/main/java/com/ruoyi/common/core/controller/BaseController.java) |
| 统一响应 | [AjaxResult.java](../ruoyi-common/src/main/java/com/ruoyi/common/core/domain/AjaxResult.java) |
| 初始化 SQL | [sql/ry_20260417.sql](../sql/ry_20260417.sql) |
| Quartz SQL | [sql/quartz.sql](../sql/quartz.sql) |

---

*本文档基于 RuoYi-Vue v3.9.2 仓库代码逆向整理，如有代码变更请同步更新。*
