# 分布式微服务架构学习之旅 — 设计文档

**日期**: 2026-03-28
**学习者**: Java Engineer Lead，带8人团队
**目标**: 体系化掌握分布式系统

---

## 学习模式

- **每日时间投入**: 30分钟
- **节奏**: 工作日每天一个知识点 + 测试题，周末自由复习
- **交付形式**: MD文件推送到仓库 `docs/learning/`
- **测试**: 每天3道题，正确率>80%连续3天 → 进入下一主题

---

## 学习路径（暂定）

1. 分布式系统基础（CAP、BASE、FLP不可能定理）
2. 一致性与共识（Raft、Paxos、ZAB）
3. 分布式事务（Saga、2PC、TCC）
4. 服务发现与注册（Eureka、Nacos、Consul）
5. 负载均衡与路由（Ribbon、Feign、Gateway）
6. 熔断、降级、限流（Hystrix、Sentinel）
7. 分布式锁（Redis/ZK/Etcd）
8. 链路追踪与可观测性（Zipkin、Jaeger、OpenTelemetry）
9. 服务网格（Istio、Envoy、Sidecar）
10. 分布式缓存（Redis Cluster、Caffeine）
11. 消息队列与事件驱动（Kafka、RocketMQ）
12. 实战综合场景分析

---

## 交付物结构

```
docs/learning/
├── 2026-03/
│   ├── 01-distributed-basics.md      # 学习资料
│   ├── 01-distributed-basics-test.md # 测试题
│   └── 01-distributed-basics-result.md # 答题结果（仅本对话中记录）
├── progress.json                     # 进度追踪
└── README.md                         # 学习路径总览
```

---

## 规则

1. 每天先发资料，看完后发答案
2. 我批改并反馈，不懂的地方详细解释
3. 连续3天>80%正确率 → 解锁下一主题
4. 未达标 → 次日重做同主题变体题，直到通过
5. 每周最后一个工作日发周总结，回顾本周知识点

---

## 正确率规则

- 3题全对(100%) → 强烈通过
- 对2题(67%) → 通过，记录为"合格"
- 对1题或全错(<67%) → 不通过，需要复习

---

*此文档约束我们的学习节奏和交付约定，根据实际运行情况动态调整。*
