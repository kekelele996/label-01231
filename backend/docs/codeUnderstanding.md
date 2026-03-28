# 图书馆系统借阅到期提醒去重功能变更说明

## 问题描述
借阅到期提醒定时任务存在重复推送Bug。`BorrowServiceImpl.sendDueReminder()` 每天早上9点执行，会查询未来3天内即将到期的借阅记录并向对应用户发送站内通知。但由于缺少去重逻辑，同一本书在到期前3天内每天都会触发一次推送，用户消息中心会收到3条内容完全相同的"借阅到期提醒"通知，严重影响用户体验。

## 去重方案选择理由
1. **数据库层面去重**：选择在Notification表中新增`borrowRecordId`字段，通过用户ID、借阅记录ID和通知类型（2-到期提醒）的组合唯一性实现去重。这种方案的优势：
   - 不需要引入Redis或其他外部缓存，完全在现有MySQL结构内实现，符合技术栈约束
   - 数据持久化，系统重启或服务宕机后不会丢失去重状态
   - 查询性能有保障，可通过联合索引优化查询速度

2. **单向依赖保持**：修复过程中严格遵循了架构约束，保持了BorrowService到NotificationService的单向依赖。BorrowService调用NotificationService的接口方法，而NotificationService不需要了解BorrowService或BorrowRecord的具体实现。

## 修改的文件及核心逻辑说明

### 1. Notification实体类（/Users/gaobo/repositories/gitlab/评审项目/project/generate/label-01231-comparison/cotv21-pro/backend/src/main/java/com/library/module/notification/entity/Notification.java）
- **新增字段**：`private Long borrowRecordId;` 用于关联借阅记录，实现去重的核心标识
- **作用**：每条通知现在可以唯一关联到一条借阅记录，为后续去重检查提供依据

### 2. NotificationMapper接口（/Users/gaobo/repositories/gitlab/评审项目/project/generate/label-01231-comparison/cotv21-pro/backend/src/main/java/com/library/module/notification/mapper/NotificationMapper.java）
- **新增方法**：`boolean existsByUserIdAndBorrowRecordIdAndType(...)`
- **作用**：数据库层面查询是否已存在该用户针对特定借阅记录的到期提醒通知

### 3. NotificationMapper.xml（/Users/gaobo/repositories/gitlab/评审项目/project/generate/label-01231-comparison/cotv21-pro/backend/src/main/resources/mapper/notification/NotificationMapper.xml）
- **更新resultMap**：添加`borrow_record_id`字段的映射
- **更新Base_Column_List**：包含新增的`borrow_record_id`字段
- **更新insert语句**：支持插入`borrow_record_id`字段
- **新增查询**：实现`existsByUserIdAndBorrowRecordIdAndType`方法的SQL，用于去重检查

### 4. NotificationService接口（/Users/gaobo/repositories/gitlab/评审项目/project/generate/label-01231-comparison/cotv21-pro/backend/src/main/java/com/library/module/notification/service/NotificationService.java）
- **新增重载方法**：`void sendDueReminder(Long userId, String bookTitle, String dueDate, Long borrowRecordId)`
  - 作用：发送带借阅记录ID的到期提醒，用于去重
- **新增检查方法**：`boolean hasReceivedDueReminder(Long userId, Long borrowRecordId)`
  - 作用：检查用户是否已收到某条借阅记录的到期提醒

### 5. NotificationServiceImpl实现类（/Users/gaobo/repositories/gitlab/评审项目/project/generate/label-01231-comparison/cotv21-pro/backend/src/main/java/com/library/module/notification/service/impl/NotificationServiceImpl.java）
- **实现重载的sendDueReminder方法**：在创建通知时设置borrowRecordId字段
- **实现hasReceivedDueReminder方法**：调用Mapper的exists方法进行去重检查

### 6. BorrowServiceImpl实现类（/Users/gaobo/repositories/gitlab/评审项目/project/generate/label-01231-comparison/cotv21-pro/backend/src/main/java/com/library/module/borrow/service/impl/BorrowServiceImpl.java）
- **修改sendDueReminder方法**：
  - 为每条到期借阅记录添加去重检查
  - 只有当用户未收到过该借阅记录的提醒时才发送通知
  - 使用新的带borrowRecordId参数的sendDueReminder方法
  - 改进日志输出，显示待提醒总数和实际发送数

## 去重逻辑流程
1. 定时任务查询未来3天内即将到期的所有借阅记录
2. 对每条借阅记录，调用`notificationService.hasReceivedDueReminder(userId, borrowRecordId)`进行检查
3. 如果返回false（未收到过），则调用`notificationService.sendDueReminder(..., borrowRecordId)`发送通知
4. 通知发送时会在Notification表中记录borrowRecordId，下次查询时会自动过滤

## 验证说明
修复后，同一本书在到期前3天内只会发送一次到期提醒，有效解决了重复推送问题，同时保持了系统的架构设计原则。