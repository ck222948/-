# 分布式小车控制系统

## 项目概述
基于Java开发的分布式控制系统，集成Redis和ActiveMQ，实现以下核心功能：
- 多小车任务调度与控制
- 实时导航指令派发
- 可视化状态监控
- 分布式地图管理

## 功能特性
- 🚗 基于线程池的小车任务并行处理
- 📡 ActiveMQ消息队列实现组件间通信
- 🗺️ Redis位图操作实现高效地图状态管理
- ⏲️ 定时状态检测（500ms间隔）
- 🔄 自动重连机制（Redis/MQ）
- 🧪 完备的单元测试覆盖

## 环境要求
- JDK 11+
- Maven 3.8+
- Redis 6.2+
- ActiveMQ 5.16+

## 快速启动
```bash
# 1. 启动Redis服务
redis-server

# 2. 启动ActiveMQ
activemq start

# 3. 编译并运行项目
mvn clean install
mvn exec:java -Dexec.mainClass="org.example.Main"
项目配置
在src/main/resources/application.properties中配置：

properties
Apply
# Redis配置
redis.host=192.168.43.69
redis.port=6379

# ActiveMQ配置
activemq.url=tcp://192.168.43.69:61616
核心类说明
| 类名 | 功能描述 | |--------------------|----------------------------| | Control | 系统控制中枢，处理所有调度逻辑 | | RedisConnector | Redis连接与位图操作实现 | | TaskProducer | ActiveMQ消息生产者 | | ActiveMQTaskQueue| 消息队列连接管理 | | SystemStatus | 系统连接状态监控 |

测试运行
bash
mvn test
```
## 项目结构

- plainText
- FenbushiCar/
- ├── src/
- │   ├── main/java/org/example/
- │   │   ├── Control.java        # 核心控制逻辑
- │   │   ├── RedisConnector.java # Redis操作
- │   │   └── TaskProducer.java   # 消息队列管理
- │   └── test/                   # 单元测试
- └── pom.xml                     # Maven依赖配置
## 注意事项
- 确保Redis和ActiveMQ服务已启动
- 根据实际网络环境修改IP配置
- 生产环境建议启用Redis持久化
- 日志文件路径：logs/app.log
## 开发者指南
- 代码规范：遵循Google Java Style Guide
- 分支策略：Git Flow工作流
- 测试要求：新增功能需包含单元测试
- 提交信息：遵循Conventional Commits规范
- 项目负责人：@ck
- 最后更新：2025年6月13日