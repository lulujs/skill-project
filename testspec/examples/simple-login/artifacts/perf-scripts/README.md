# 性能测试脚本示例

本目录包含基于 `specs/perf-spec.md` 自动生成的压测脚本示例。

## 生成方式

```bash
# 生成 Locust 脚本
python skills/testspec-perf-script/scripts/generate_locust.py \
  --spec-file testspec/examples/simple-login/specs/perf-spec.md \
  --output testspec/examples/simple-login/artifacts/perf-scripts/locust_test.py

# 生成 K6 脚本
python skills/testspec-perf-script/scripts/generate_k6.py \
  --spec-file testspec/examples/simple-login/specs/perf-spec.md \
  --output testspec/examples/simple-login/artifacts/perf-scripts/k6_test.js

# 生成 JMeter 脚本
python skills/testspec-perf-script/scripts/generate_jmeter.py \
  --spec-file testspec/examples/simple-login/specs/perf-spec.md \
  --output testspec/examples/simple-login/artifacts/perf-scripts/jmeter_test.jmx
```

## 运行方式

### Locust
```bash
# 安装依赖
pip install locust

# 运行压测
locust -f locust_test.py --host=http://localhost:8080

# 命令行模式
locust -f locust_test.py --host=http://localhost:8080 -u 500 -r 10 -t 300s --headless
```

### K6
```bash
# 安装 K6
# macOS: brew install k6
# Windows: choco install k6
# Linux: 参考 https://k6.io/docs/getting-started/installation/

# 运行压测
k6 run k6_test.js

# 指定参数
k6 run --vus 500 --duration 300s k6_test.js

# 指定环境变量
k6 run --env BASE_URL=http://your-api.com k6_test.js
```

### JMeter
```bash
# 安装 JMeter
# 下载：https://jmeter.apache.org/download_jmeter.cgi

# GUI 模式（开发调试）
jmeter -t jmeter_test.jmx

# 命令行模式（正式压测）
jmeter -n -t jmeter_test.jmx -l results.jtl

# 指定参数
jmeter -n -t jmeter_test.jmx -l results.jtl -JUSERS=500 -JDURATION=600 -JBASE_URL=http://your-api.com

# 生成 HTML 报告
jmeter -g results.jtl -o html_report/
```

## 脚本特性对比

| 特性 | Locust | K6 | JMeter |
|------|--------|----|---------| 
| 语言 | Python | JavaScript | Java/GUI |
| 学习曲线 | 低 | 中 | 高 |
| 脚本编写 | 简单 | 中等 | 复杂（GUI辅助） |
| 性能 | 中 | 高 | 高 |
| 扩展性 | 高 | 高 | 中 |
| 社区支持 | 好 | 好 | 很好 |
| 监控功能 | 基础 | 丰富 | 完整 |
| 报告功能 | Web UI | 内置 | 丰富 |
| 适用场景 | 快速开发 | 现代化CI/CD | 企业级测试 |

### 2. 使用建议

**选择 Locust 当：**
- 团队熟悉 Python
- 需要快速编写和调试脚本
- 测试逻辑相对简单
- 需要灵活的用户行为模拟

**选择 K6 当：**
- 团队熟悉 JavaScript
- 需要集成到现代化 CI/CD 流程
- 需要丰富的内置性能指标
- 对性能要求较高

**选择 JMeter 当：**
- 需要图形化界面设计测试
- 企业级测试需求
- 需要完整的测试报告
- 团队有 JMeter 使用经验

## 监控建议

### 应用监控
- 响应时间（P50/P95/P99）
- 吞吐量（TPS/QPS）
- 错误率
- 并发连接数

### 系统监控
- CPU 使用率
- 内存使用率
- 磁盘 I/O
- 网络带宽

### 数据库监控
- 连接池使用率
- 慢查询数量
- 锁等待时间
- 缓冲池命中率

## 注意事项

1. **预热阶段**：避免冷启动对测试结果的影响
2. **数据准备**：确保测试数据充足且分布合理
3. **网络环境**：压测机与被测系统网络延迟要低
4. **资源监控**：实时监控系统资源使用情况
5. **错误处理**：及时发现和处理测试过程中的错误
6. **结果分析**：关注响应时间分布，不只是平均值

## 故障排除

### 常见问题

1. **连接超时**
   - 检查网络连接
   - 调整超时设置
   - 确认服务可用性

2. **响应时间过长**
   - 检查系统资源使用
   - 分析慢查询
   - 优化数据库连接池

3. **错误率过高**
   - 检查应用日志
   - 确认测试数据正确性
   - 调整并发数

4. **TPS 达不到预期**
   - 检查系统瓶颈
   - 优化应用性能
   - 调整压测策略

### 调试技巧

1. **小规模测试**：先用少量用户验证脚本正确性
2. **逐步加压**：按阶梯增加并发数，观察系统表现
3. **日志分析**：结合应用日志分析性能问题
4. **监控对比**：对比不同压力下的系统指标变化