# RuoYi-Vue v3.9.2 数据库表结构与 API 接口文档

> 本文档基于仓库 `sql/ry_20260417.sql` 与 `sql/quartz.sql` 逆向整理。
> - 数据库名：`ry-vue`（字符集建议 `utf8mb4`）
> - 存储引擎：InnoDB
> - 表总数：**31 张**（系统管理/基础表 20 张 + Quartz 调度表 11 张）
> - 默认管理员账号：`admin / admin123`

---

## 一、表清单总览

### 1. 系统管理模块（`sys_` 前缀，共 20 张）

| 序号 | 表名 | 中文名 | 所属模块 |
|----|----------------------|--------------|----------|
| 1 | sys_dept | 部门表 | 部门管理 |
| 2 | sys_user | 用户信息表 | 用户管理 |
| 3 | sys_post | 岗位信息表 | 岗位管理 |
| 4 | sys_role | 角色信息表 | 角色管理 |
| 5 | sys_menu | 菜单权限表 | 菜单管理 |
| 6 | sys_user_role | 用户和角色关联表 | 权限关联 |
| 7 | sys_role_menu | 角色和菜单关联表 | 权限关联 |
| 8 | sys_role_dept | 角色和部门关联表 | 权限关联 |
| 9 | sys_user_post | 用户与岗位关联表 | 权限关联 |
| 10 | sys_oper_log | 操作日志记录 | 日志管理 |
| 11 | sys_dict_type | 字典类型表 | 字典管理 |
| 12 | sys_dict_data | 字典数据表 | 字典管理 |
| 13 | sys_config | 参数配置表 | 参数设置 |
| 14 | sys_logininfor | 系统访问记录 | 日志管理 |
| 15 | sys_job | 定时任务调度表 | 定时任务 |
| 16 | sys_job_log | 定时任务调度日志表 | 定时任务 |
| 17 | sys_notice | 通知公告表 | 通知公告 |
| 18 | sys_notice_read | 公告已读记录表 | 通知公告 |
| 19 | gen_table | 代码生成业务表 | 代码生成 |
| 20 | gen_table_column | 代码生成业务表字段 | 代码生成 |

### 2. Quartz 定时任务调度模块（`QRTZ_` 前缀，共 11 张）

| 序号 | 表名 | 中文名 |
|----|--------------------------|--------------|
| 1 | QRTZ_JOB_DETAILS | 任务详细信息表 |
| 2 | QRTZ_TRIGGERS | 触发器详细信息表 |
| 3 | QRTZ_SIMPLE_TRIGGERS | 简单触发器信息表 |
| 4 | QRTZ_CRON_TRIGGERS | Cron 类型触发器表 |
| 5 | QRTZ_BLOB_TRIGGERS | Blob 类型触发器表 |
| 6 | QRTZ_CALENDARS | 日历信息表 |
| 7 | QRTZ_PAUSED_TRIGGER_GRPS | 暂停的触发器表 |
| 8 | QRTZ_FIRED_TRIGGERS | 已触发的触发器表 |
| 9 | QRTZ_SCHEDULER_STATE | 调度器状态表 |
| 10 | QRTZ_LOCKS | 悲观锁信息表 |
| 11 | QRTZ_SIMPROP_TRIGGERS | 同步机制行锁表 |

> 说明：Quartz 的 11 张表为 Quartz 框架标准表，用于持久化定时任务的触发与调度状态，一般无需手工修改。

---

## 二、核心表结构详情

字段格式：`字段名 | 类型 | 可空 | 默认值 | 说明`

### 2.1 部门表 `sys_dept`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| dept_id | bigint(20) | 否 | 自增 | 部门id（主键） |
| parent_id | bigint(20) | 是 | 0 | 父部门id |
| ancestors | varchar(50) | 是 | '' | 祖级列表 |
| dept_name | varchar(30) | 是 | '' | 部门名称 |
| order_num | int(4) | 是 | 0 | 显示顺序 |
| leader | varchar(20) | 是 | NULL | 负责人 |
| phone | varchar(11) | 是 | NULL | 联系电话 |
| email | varchar(50) | 是 | NULL | 邮箱 |
| status | char(1) | 是 | '0' | 部门状态（0正常 1停用） |
| del_flag | char(1) | 是 | '0' | 删除标志（0存在 2删除） |
| create_by | varchar(64) | 是 | '' | 创建者 |
| create_time | datetime | 是 | NULL | 创建时间 |
| update_by | varchar(64) | 是 | '' | 更新者 |
| update_time | datetime | 是 | NULL | 更新时间 |

### 2.2 用户信息表 `sys_user`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| user_id | bigint(20) | 否 | 自增 | 用户ID（主键） |
| dept_id | bigint(20) | 是 | NULL | 部门ID |
| user_name | varchar(30) | 否 | — | 用户账号 |
| nick_name | varchar(30) | 否 | — | 用户昵称 |
| user_type | varchar(2) | 是 | '00' | 用户类型（00系统用户） |
| email | varchar(50) | 是 | '' | 用户邮箱 |
| phonenumber | varchar(11) | 是 | '' | 手机号码 |
| sex | char(1) | 是 | '0' | 性别（0男 1女 2未知） |
| avatar | varchar(100) | 是 | '' | 头像地址 |
| password | varchar(100) | 是 | '' | 密码（BCrypt 加密） |
| status | char(1) | 是 | '0' | 账号状态（0正常 1停用） |
| del_flag | char(1) | 是 | '0' | 删除标志（0存在 2删除） |
| login_ip | varchar(128) | 是 | '' | 最后登录IP |
| login_date | datetime | 是 | NULL | 最后登录时间 |
| pwd_update_date | datetime | 是 | NULL | 密码最后更新时间 |
| create_by | varchar(64) | 是 | '' | 创建者 |
| create_time | datetime | 是 | NULL | 创建时间 |
| update_by | varchar(64) | 是 | '' | 更新者 |
| update_time | datetime | 是 | NULL | 更新时间 |
| remark | varchar(500) | 是 | NULL | 备注 |

### 2.3 岗位信息表 `sys_post`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| post_id | bigint(20) | 否 | 自增 | 岗位ID（主键） |
| post_code | varchar(64) | 否 | — | 岗位编码 |
| post_name | varchar(50) | 否 | — | 岗位名称 |
| post_sort | int(4) | 否 | — | 显示顺序 |
| status | char(1) | 否 | — | 状态（0正常 1停用） |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(500) | 是 | NULL | 备注 |

### 2.4 角色信息表 `sys_role`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| role_id | bigint(20) | 否 | 自增 | 角色ID（主键） |
| role_name | varchar(30) | 否 | — | 角色名称 |
| role_key | varchar(100) | 否 | — | 角色权限字符串 |
| role_sort | int(4) | 否 | — | 显示顺序 |
| data_scope | char(1) | 是 | '1' | 数据范围（1全部 2自定义 3本部门 4本部门及以下） |
| menu_check_strictly | tinyint(1) | 是 | 1 | 菜单树选择项是否关联显示 |
| dept_check_strictly | tinyint(1) | 是 | 1 | 部门树选择项是否关联显示 |
| status | char(1) | 否 | — | 角色状态（0正常 1停用） |
| del_flag | char(1) | 是 | '0' | 删除标志（0存在 2删除） |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(500) | 是 | NULL | 备注 |

### 2.5 菜单权限表 `sys_menu`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| menu_id | bigint(20) | 否 | 自增 | 菜单ID（主键） |
| menu_name | varchar(50) | 否 | — | 菜单名称 |
| parent_id | bigint(20) | 是 | 0 | 父菜单ID |
| order_num | int(4) | 是 | 0 | 显示顺序 |
| path | varchar(200) | 是 | '' | 路由地址 |
| component | varchar(255) | 是 | NULL | 组件路径 |
| query | varchar(255) | 是 | NULL | 路由参数 |
| route_name | varchar(50) | 是 | '' | 路由名称 |
| is_frame | int(1) | 是 | 1 | 是否为外链（0是 1否） |
| is_cache | int(1) | 是 | 0 | 是否缓存（0缓存 1不缓存） |
| menu_type | char(1) | 是 | '' | 菜单类型（M目录 C菜单 F按钮） |
| visible | char(1) | 是 | 0 | 菜单状态（0显示 1隐藏） |
| status | char(1) | 是 | 0 | 菜单状态（0正常 1停用） |
| perms | varchar(100) | 是 | NULL | 权限标识 |
| icon | varchar(100) | 是 | '#' | 菜单图标 |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(500) | 是 | '' | 备注 |

### 2.6 关联关系表（3 张权限关联 + 1 张用户岗位关联）

| 表名 | 字段 | 主键 | 说明 |
|------|------|------|------|
| sys_user_role | user_id, role_id | (user_id, role_id) | 用户与角色关联（用户 N-1 角色） |
| sys_role_menu | role_id, menu_id | (role_id, menu_id) | 角色与菜单关联（角色 1-N 菜单） |
| sys_role_dept | role_id, dept_id | (role_id, dept_id) | 角色与部门关联（数据权限范围） |
| sys_user_post | user_id, post_id | (user_id, post_id) | 用户与岗位关联（用户 1-N 岗位） |

### 2.7 操作日志记录 `sys_oper_log`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| oper_id | bigint(20) | 否 | 自增 | 日志主键 |
| title | varchar(50) | 是 | '' | 模块标题 |
| business_type | int(2) | 是 | 0 | 业务类型（0其它 1新增 2修改 3删除） |
| method | varchar(200) | 是 | '' | 方法名称 |
| request_method | varchar(10) | 是 | '' | 请求方式 |
| operator_type | int(1) | 是 | 0 | 操作类别（0其它 1后台 2手机端） |
| oper_name | varchar(50) | 是 | '' | 操作人员 |
| dept_name | varchar(50) | 是 | '' | 部门名称 |
| oper_url | varchar(255) | 是 | '' | 请求URL |
| oper_ip | varchar(128) | 是 | '' | 主机地址 |
| oper_location | varchar(255) | 是 | '' | 操作地点 |
| oper_param | varchar(2000) | 是 | '' | 请求参数 |
| json_result | varchar(2000) | 是 | '' | 返回参数 |
| status | int(1) | 是 | 0 | 操作状态（0正常 1异常） |
| error_msg | varchar(2000) | 是 | '' | 错误消息 |
| oper_time | datetime | 是 | NULL | 操作时间 |
| cost_time | bigint(20) | 是 | 0 | 消耗时间（毫秒） |

> 索引：`business_type`、`status`、`oper_time` 各建有单列索引。

### 2.8 字典类型表 `sys_dict_type`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| dict_id | bigint(20) | 否 | 自增 | 字典主键 |
| dict_name | varchar(100) | 是 | '' | 字典名称 |
| dict_type | varchar(100) | 是 | '' | 字典类型（唯一） |
| status | char(1) | 是 | '0' | 状态（0正常 1停用） |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(500) | 是 | NULL | 备注 |

### 2.9 字典数据表 `sys_dict_data`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| dict_code | bigint(20) | 否 | 自增 | 字典编码（主键） |
| dict_sort | int(4) | 是 | 0 | 字典排序 |
| dict_label | varchar(100) | 是 | '' | 字典标签 |
| dict_value | varchar(100) | 是 | '' | 字典键值 |
| dict_type | varchar(100) | 是 | '' | 字典类型（关联 sys_dict_type） |
| css_class | varchar(100) | 是 | NULL | 样式属性 |
| list_class | varchar(100) | 是 | NULL | 表格回显样式 |
| is_default | char(1) | 是 | 'N' | 是否默认（Y是 N否） |
| status | char(1) | 是 | '0' | 状态（0正常 1停用） |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(500) | 是 | NULL | 备注 |

### 2.10 参数配置表 `sys_config`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| config_id | int(5) | 否 | 自增 | 参数主键 |
| config_name | varchar(100) | 是 | '' | 参数名称 |
| config_key | varchar(100) | 是 | '' | 参数键名 |
| config_value | varchar(500) | 是 | '' | 参数键值 |
| config_type | char(1) | 是 | 'N' | 系统内置（Y是 N否） |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(500) | 是 | NULL | 备注 |

### 2.11 系统访问记录 `sys_logininfor`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| info_id | bigint(20) | 否 | 自增 | 访问ID（主键） |
| user_name | varchar(50) | 是 | '' | 用户账号 |
| ipaddr | varchar(128) | 是 | '' | 登录IP地址 |
| login_location | varchar(255) | 是 | '' | 登录地点 |
| browser | varchar(50) | 是 | '' | 浏览器类型 |
| os | varchar(50) | 是 | '' | 操作系统 |
| status | char(1) | 是 | '0' | 登录状态（0成功 1失败） |
| msg | varchar(255) | 是 | '' | 提示消息 |
| login_time | datetime | 是 | NULL | 访问时间 |

> 索引：`status`、`login_time` 各建有单列索引。

### 2.12 定时任务调度表 `sys_job`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| job_id | bigint(20) | 否 | 自增 | 任务ID（联合主键） |
| job_name | varchar(64) | 否 | — | 任务名称（联合主键） |
| job_group | varchar(64) | 否 | 'DEFAULT' | 任务组名（联合主键） |
| invoke_target | varchar(500) | 否 | — | 调用目标字符串 |
| cron_expression | varchar(255) | 是 | '' | cron 执行表达式 |
| misfire_policy | varchar(20) | 是 | '3' | 错误策略（1立即 2一次 3放弃） |
| concurrent | char(1) | 是 | '1' | 是否并发（0允许 1禁止） |
| status | char(1) | 是 | '0' | 状态（0正常 1暂停） |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(500) | 是 | '' | 备注信息 |

### 2.13 定时任务调度日志表 `sys_job_log`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| job_log_id | bigint(20) | 否 | 自增 | 任务日志ID（主键） |
| job_name | varchar(64) | 否 | — | 任务名称 |
| job_group | varchar(64) | 否 | — | 任务组名 |
| invoke_target | varchar(500) | 否 | — | 调用目标字符串 |
| job_message | varchar(500) | 是 | NULL | 日志信息 |
| status | char(1) | 是 | '0' | 执行状态（0正常 1失败） |
| exception_info | varchar(2000) | 是 | '' | 异常信息 |
| start_time | datetime | 是 | NULL | 执行开始时间 |
| end_time | datetime | 是 | NULL | 执行结束时间 |
| create_time | datetime | 是 | NULL | 创建时间 |

### 2.14 通知公告表 `sys_notice`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| notice_id | int(4) | 否 | 自增 | 公告ID（主键） |
| notice_title | varchar(50) | 否 | — | 公告标题 |
| notice_type | char(1) | 否 | — | 公告类型（1通知 2公告） |
| notice_content | longblob | 是 | NULL | 公告内容 |
| status | char(1) | 是 | '0' | 公告状态（0正常 1关闭） |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(255) | 是 | NULL | 备注 |

### 2.15 公告已读记录表 `sys_notice_read`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| read_id | bigint(20) | 否 | 自增 | 已读主键 |
| notice_id | int(4) | 否 | — | 公告id |
| user_id | bigint(20) | 否 | — | 用户id |
| read_time | datetime | 否 | — | 阅读时间 |

> 唯一索引：`(user_id, notice_id)`，同一用户对同一公告仅记录一次。

### 2.16 代码生成业务表 `gen_table`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| table_id | bigint(20) | 否 | 自增 | 编号（主键） |
| table_name | varchar(200) | 是 | '' | 表名称 |
| table_comment | varchar(500) | 是 | '' | 表描述 |
| sub_table_name | varchar(64) | 是 | NULL | 关联子表名 |
| sub_table_fk_name | varchar(64) | 是 | NULL | 子表关联外键名 |
| class_name | varchar(100) | 是 | '' | 实体类名称 |
| tpl_category | varchar(200) | 是 | 'crud' | 模板（crud单表 tree树表） |
| tpl_web_type | varchar(30) | 是 | '' | 前端模板类型 |
| package_name | varchar(100) | 否 | — | 生成包路径 |
| module_name | varchar(30) | 否 | — | 生成模块名 |
| business_name | varchar(30) | 否 | — | 生成业务名 |
| function_name | varchar(50) | 否 | — | 生成功能名 |
| function_author | varchar(50) | 否 | — | 生成功能作者 |
| form_col_num | int(1) | 是 | 1 | 表单布局（1/2/3列） |
| gen_type | char(1) | 是 | '0' | 生成方式（0zip 1自定义路径） |
| gen_path | varchar(200) | 是 | '/' | 生成路径 |
| options | varchar(1000) | 否 | — | 其它生成选项 |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |
| remark | varchar(500) | 是 | NULL | 备注 |

### 2.17 代码生成业务表字段 `gen_table_column`

| 字段名 | 类型 | 可空 | 默认值 | 说明 |
|--------|------|------|--------|------|
| column_id | bigint(20) | 否 | 自增 | 编号（主键） |
| table_id | bigint(20) | 否 | — | 归属表编号 |
| column_name | varchar(200) | 否 | — | 列名称 |
| column_comment | varchar(500) | 否 | — | 列描述 |
| column_type | varchar(100) | 否 | — | 列类型 |
| java_type | varchar(500) | 否 | — | JAVA类型 |
| java_field | varchar(200) | 否 | — | JAVA字段名 |
| is_pk | char(1) | 否 | — | 是否主键（1是） |
| is_increment | char(1) | 否 | — | 是否自增（1是） |
| is_required | char(1) | 否 | — | 是否必填（1是） |
| is_insert | char(1) | 否 | — | 是否插入字段（1是） |
| is_edit | char(1) | 否 | — | 是否编辑字段（1是） |
| is_list | char(1) | 否 | — | 是否列表字段（1是） |
| is_query | char(1) | 否 | — | 是否查询字段（1是） |
| query_type | varchar(200) | 是 | 'EQ' | 查询方式 |
| html_type | varchar(200) | 否 | — | 显示类型 |
| dict_type | varchar(200) | 是 | '' | 字典类型 |
| sort | int | 否 | — | 排序 |
| create_by / update_by | varchar(64) | 是 | '' | 创建者 / 更新者 |
| create_time / update_time | datetime | 是 | NULL | 创建 / 更新时间 |

---

## 三、核心表关系（ER 概览）

```
            ┌──────────┐         ┌──────────────┐
            │ sys_dept │◄───┐    │  sys_role    │
            └──────────┘    │    └──────┬───────┘
                  ▲         │           │
                  │         │           │ sys_role_menu
            ┌─────┴────┐    │    ┌──────▼───────┐
            │ sys_user │    │    │   sys_menu   │
            └─────┬────┘    │    └──────────────┘
                  │         │
      sys_user_role│         │ sys_role_dept
                  ▼         │
            ┌──────────┐    │    ┌──────────────┐
            │ sys_role │────┘    │  sys_dept    │
            └──────────┘         └──────────────┘
                  │
      sys_user_post
                  ▼
            ┌──────────┐
            │ sys_post │
            └──────────┘
```

- **用户 ↔ 角色**：多对多，通过 `sys_user_role` 关联。
- **角色 ↔ 菜单**：多对多，通过 `sys_role_menu` 关联（实现按钮级权限 `perms`）。
- **角色 ↔ 部门**：多对多，通过 `sys_role_dept` 关联（实现数据权限范围）。
- **用户 ↔ 岗位**：多对多，通过 `sys_user_post` 关联。
- **定时任务**：`sys_job`（业务层定义） + `QRTZ_*` 11 张表（Quartz 持久化执行层）。

---

## 四、如何查看 API 接口文档

本项目后端使用 **springdoc-openapi**（基于 Spring Boot 4.1 + OpenAPI 3），自动根据 Controller 上的注解生成接口文档。

### 方式一：Swagger UI 在线页面（最常用）

后端启动后（默认端口 8080），浏览器直接访问：

```
http://localhost:8080/swagger-ui.html
```

页面会列出所有 Controller 的接口，支持**在线调试**（填参数 → Try it out → Execute）。

> 注意：默认 `Authorization` 头部需带登录后获取的 JWT Token（格式：`Bearer xxx`），否则受保护接口会返回 401。
> 相关配置见 `ruoyi-admin/src/main/resources/application.yml` 的 `springdoc` 节点：
> - `api-docs.path: /v3/api-docs`（原始 OpenAPI JSON）
> - `swagger-ui.path: /swagger-ui.html`

### 方式二：原生 OpenAPI JSON

```
http://localhost:8080/v3/api-docs
```

返回标准 OpenAPI 3 规范的 JSON，可导入 **Postman / Apifox / YApi** 等工具自动生成接口集合与 Mock。

### 方式三：若依前端内置「系统接口」页

登录前端后，进入菜单 **系统工具 → 系统接口**，该页面内嵌了 Swagger UI，无需单独记地址。

### 方式四：在 IDE 中查看源码注解

接口定义集中在 `ruoyi-admin` 模块下 `com.ruoyi.web.controller.*` 包中，每个方法上的 `@Operation` / `@GetMapping` / `@PostMapping` 等注解即为接口文档来源，可结合代码直接阅读。

### 调试接口的小提示

1. 大部分业务接口需要登录态，先调用登录接口 `POST /login` 拿到 `token`，再在 Swagger 页面点 **Authorize** 填入 `Bearer <token>`。
2. 验证码开关由参数 `sys.account.captchaEnabled` 控制（默认开启），登录时需注意验证码。
3. 若 Swagger 页面打不开，确认后端已正常启动、端口（8080）未被占用，且未关闭 `springdoc.swagger-ui.enabled`。

---

## 五、附：建库与初始化命令

```sql
-- 1. 创建数据库（字符集 utf8mb4）
CREATE DATABASE `ry-vue` CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

-- 2. 使用数据库
USE `ry-vue`;

-- 3. 按顺序执行仓库中的两个 SQL 文件
SOURCE /path/to/sql/ry_20260417.sql;   -- 系统表 + 初始化数据
SOURCE /path/to/sql/quartz.sql;        -- Quartz 调度表
```

> 初始化数据包含：管理员 `admin`（密码 `admin123`）、测试用户 `ry`、若干部门/角色/菜单/字典/参数/公告等演示数据。
