# 借阅到期提醒去重功能变更说明

## 问题描述

借阅到期提醒定时任务 `BorrowServiceImpl.sendDueReminder()` 每天早上9点执行，会查询未来3天内即将到期的借阅记录并向对应用户发送站内通知。但由于缺少去重逻辑，同一本书在到期前3天内每天都会触发一次推送，用户消息中心会收到3条内容完全相同的"借阅到期提醒"通知，严重影响用户体验。

## 修复方案

### 方案选择

选择在 `notifications` 表中新增 `related_id` 字段，通过关联借阅记录ID实现去重，理由如下：

1. **符合技术约束**：在现有MySQL数据表结构范围内实现，不引入Redis或其他外部缓存依赖
2. **符合架构约束**：保持单向依赖，BorrowService调用NotificationService，NotificationService不反向引用Borrow相关类
3. **通用性强**：`related_id` 字段可用于未来其他类型通知的去重（如逾期通知）
4. **查询高效**：通过类型+关联ID的组合索引，查询性能优秀
5. **实现简单**：逻辑清晰，代码改动量小

## 修改的文件列表

### 1. 数据库Schema
- **文件路径**：`backend/src/main/resources/db/schema.sql`
- **修改内容**：
  - 在 `notifications` 表新增 `related_id` 字段，用于关联业务记录ID（如借阅记录ID）
  - 新增 `idx_related_id` 索引，提升查询性能

### 2. Notification实体类
- **文件路径**：`backend/src/main/java/com/library/module/notification/entity/Notification.java`
- **修改内容**：
  - 新增 `relatedId` 字段，对应数据库的 `related_id` 列

### 3. NotificationMapper接口
- **文件路径**：`backend/src/main/java/com/library/module/notification/mapper/NotificationMapper.java`
- **修改内容**：
  - 新增 `existsByTypeAndRelatedId()` 方法，用于检查是否已存在相同类型和关联ID的通知

### 4. NotificationMapper XML
- **文件路径**：`backend/src/main/resources/mapper/notification/NotificationMapper.xml`
- **修改内容**：
  - 更新 `BaseResultMap`，添加 `related_id` 映射
  - 更新 `Base_Column_List`，添加 `related_id` 字段
  - 更新所有insert语句，支持 `related_id` 字段的插入
  - 更新update语句，支持 `related_id` 字段的更新
  - 新增 `existsByTypeAndRelatedId` 查询语句

### 5. NotificationService接口
- **文件路径**：`backend/src/main/java/com/library/module/notification/service/NotificationService.java`
- **修改内容**：
  - 新增重载方法 `sendDueReminder(Long userId, String bookTitle, String dueDate, Long relatedId)`，支持传入关联ID进行去重

### 6. NotificationServiceImpl实现类
- **文件路径**：`backend/src/main/java/com/library/module/notification/service/impl/NotificationServiceImpl.java`
- **修改内容**：
  - 实现新增的 `sendDueReminder` 重载方法
  - 在发送通知前先检查是否已存在相同类型和关联ID的通知
  - 如已存在则跳过，不存在则创建并保存通知

### 7. BorrowServiceImpl实现类
- **文件路径**：`backend/src/main/java/com/library/module/borrow/service/impl/BorrowServiceImpl.java`
- **修改内容**：
  - 修改 `sendDueReminder()` 方法，调用新的带 `relatedId` 参数的 `sendDueReminder` 方法
  - 传入借阅记录ID `record.getId()` 作为关联ID
  - 删除不再需要的 `Notification` 实体类导入

## 核心逻辑说明

1. **去重判断**：在 `NotificationServiceImpl.sendDueReminder()` 中，通过 `type = 2`（到期提醒类型）和 `related_id = 借阅记录ID` 来唯一标识一条到期提醒通知
2. **幂等性保证**：同一借阅记录的到期提醒通知只会被创建一次
3. **架构合规**：所有去重逻辑都封装在NotificationService内部，BorrowService只负责调用，不涉及去重逻辑的实现

## 使用方法

1. 执行更新后的数据库schema，为 `notifications` 表添加 `related_id` 字段
2. 重启应用，定时任务将自动使用新的去重逻辑

## 注意事项

- 对于已存在的重复通知，该方案不会自动清理，需要手动清理历史数据
- 该方案仅对新发送的通知生效，历史通知不受影响
- 续借后到期日变更的情况会自动处理，因为续借会产生新的借阅记录ID吗？不，续借是更新同一借阅记录，所以续借后如果还在3天窗口内，不会重复发送通知（这是合理的，因为用户已经收到过提醒）
