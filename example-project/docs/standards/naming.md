# 命名规范

## 后端

| 类型 | 约定 | 示例 |
|------|------|------|
| Controller | `XxxController` | `AppointmentController` |
| Service | `XxxService` | `AppointmentService` |
| Repository 接口 | `XxxRepository` | `AppointmentRepository` |
| Repository 实现 | `XxxRepositoryImpl` | `AppointmentRepositoryImpl` |
| Mapper | `XxxMapper` | `AppointmentMapper` |
| PO | `XxxPO` | `AppointmentPO` |
| Assembler | `XxxAssembler` | `AppointmentAssembler` |
| Converter | `XxxConverter` | `AppointmentConverter` |

## 前端

| 类型 | 约定 | 示例 |
|------|------|------|
| 组件文件 | PascalCase `.vue` | `BookingWizard.vue` |
| 视图文件 | PascalCase `.vue` | `UserDashboard.vue` |
| Service 文件 | camelCase `.ts` | `appointmentService.ts` |
| Store 文件 | camelCase `.ts` | `authStore.ts` |
| Composable | `useXxx` `.ts` | `useBooking.ts` |
| 变量/方法 | camelCase | `currentUser`, `fetchAppointments()` |
| 目录名 | kebab-case | `user-dashboard/` |
| 路由路径 | kebab-case | `/user/dashboard` |
| 组件名（多词） | PascalCase | `<BookingCalendar />` |
| Props 定义 | camelCase | `:userName="..."` |
| Events | kebab-case | `@update-profile` |

## 数据库

- 小写蛇形，单数表名：`appointment`、`consultant`
- 字段小写蛇形：`appointment_date`、`start_time`
- 唯一索引前缀 `uk_`：`uk_appointment_slot`
- 普通索引前缀 `idx_`：`idx_user_id`

## 注释

默认 **不写手写说明注释**。代码意图优先靠包边界、可见性、类型、业务命名、早返回、短函数与测试名自表达；需要写「这段在干什么」时，先拆函数或改命名，而不是补注释。

| 类别 | 处理 | 范围 |
|---|---|---|
| **禁止（4 类高频噪音）** | 评审要求清理 | ① 复述代码/签名/步骤或框架常规行为；<br>② 工单号、迭代/阶段编号、「后续再改」等易过期过程标记；<br>③ 面向评审的表态或免责宣言（如「已校验」「真实库非 Mock」）；<br>④ 注释掉的死代码（历史代码直接删除，由 Git 追溯） |
| **保留（极短 `why`）** | 按需简写 | 结构与命名表达不了的原因与约束：外部协议/依赖怪癖、反直觉的并发/锁序/幂等/安全约束、刻意取舍依据 |
| **保留（工具与契约）** | 按要求保留 | 带明确原因的 lint/类型抑制、对外公开 API/SDK 文档、数据库 `COMMENT ON`、许可证头与代码生成标记 |

- **修改旧代码**：顺手清理 **本次触达代码块内** 的过期或冗余注释（删前确认不含外部隐藏约束），不扩大到无关文件。
