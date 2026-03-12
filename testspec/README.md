# TestSpec - 基于规范的测试模式

TestSpec 是一个完整的测试工作流系统，帮助你从需求分析到测试归档的全流程管理。类似于 SDD（Specification-Driven Development），TestSpec 强调规范先行、文档驱动的测试方法。

## 🚀 5分钟快速开始

### 1. 启动完整工作流

```
/testspec:workflow user-login
```

系统会引导你完成 6 个步骤：
1. 新建测试工作 → 创建目录和 proposal.md
2. 需求分析 → 生成 requirements-analysis.md
3. 编写测试点 → 生成 testpoints.md
4. 生成测试用例 → 导出 Excel/XMind
5. 生成测试报告 → 汇总执行结果
6. 归档测试工作 → 移动到 archive/

### 2. 或者分步执行

如果你想更灵活地控制每个步骤：

```bash
# 步骤 1: 新建测试工作
/testspec:new user-login

# 步骤 2: 需求分析
/testspec:analysis user-login

# 步骤 3: 编写测试点
/testspec:points user-login

# 步骤 4: 生成测试用例
/testspec:generate user-login excel
# 或同时生成两种格式
/testspec:generate user-login excel,xmind

# 步骤 5: 生成测试报告
/testspec:report user-login

# 步骤 6: 归档
/testspec:archive user-login
```

## 📁 目录结构

```
testspec/
├── changes/                    # 活跃的测试工作
│   ├── user-login/            # 测试变更目录
│   │   ├── proposal.md        # 测试提案
│   │   ├── requirements-analysis.md  # 需求分析
│   │   ├── strategy.md        # 测试策略（可选）
│   │   ├── specs/             # 测试点
│   │   │   └── testpoints.md
│   │   ├── artifacts/         # 生成的产物
│   │   │   ├── user-login_cases.xlsx
│   │   │   └── user-login_cases.xmind
│   │   ├── testdata/          # 测试数据（可选）
│   │   │   ├── users.json
│   │   │   └── invalid_inputs.json
│   │   └── report.md          # 测试报告
│   └── archive/               # 已归档的测试工作
│       └── 2025-02-11-user-login/
└── examples/                  # 示例项目
    ├── simple-login/
    └── complex-ecommerce/
```

## 📋 核心文档说明

### proposal.md - 测试提案
定义测试的目标、范围和背景。

**包含内容：**
- 被测对象（功能/模块/版本）
- 关联需求文档
- 测试目标
- 范围概要

### requirements-analysis.md - 需求分析
梳理需求并识别可测项。

**包含内容：**
- 需求来源
- 功能与可测项拆解
- 边界与异常场景
- 待澄清项

### strategy.md - 测试策略（可选）
定义测试方法和通过标准。

**包含内容：**
- 测试目标和范围
- 测试类型与覆盖率目标
- 测试环境
- 通过标准
- 风险与依赖

### specs/testpoints.md - 测试点
列出"要测什么"的要点清单。

**特点：**
- 简短要点（1-2行）
- 不写详细步骤
- 不写预期结果
- 供后续展开为完整用例

### specs/perf-spec.md - 性能测试规格（可选）
基于 SDT（规格驱动测试）的性能测试建模。

**包含内容：**
- 压测目标和关键链路
- 负载模型（接口调用比例、目标 TPS）
- 性能指标规格（响应时间、吞吐量、错误率）
- 资源规格（压测环境、数据规格）
- 压测场景设计
- 判定标准（SLA/SLO）

**特点：**
- 将"虚"的业务目标转化为"实"的压测指标
- 支持单一模型和混合模型
- 定义阶梯压力、震荡压力等压力曲线
- 明确通过/不通过标准

### perf-report.md - 性能分析报告（可选）
基于压测结果与 SLA 规格对比生成的性能分析报告。

**包含内容：**
- 执行概要（压测工具、环境、时长、并发数）
- 质量门禁结果（PASS/WARNING/FAIL）
- 性能指标对比（响应时间、吞吐量、错误率）
- 性能瓶颈分析（响应时间分布、资源使用）
- 优化建议（立即优化、建议优化、长期优化）
- 详细统计数据

**特点：**
- 自动解析 K6/Locust/JMeter 压测结果
- 与 perf-spec.md 中的 SLA 指标精确对比
- 质量门禁判定（P0/P1/P2 指标分级）
- 生成结构化数据支持 CI/CD 集成

### artifacts/*.xlsx - 测试用例（Excel）
完整的测试用例，包含详细步骤和预期结果。

**字段：**
- 用例编号
- 用例名称
- 功能模块
- 类型（正向/负向/边界/异常）
- 前置条件
- 测试步骤
- 预期结果
- 优先级（P0/P1/P2）
- 执行结果（通过/失败/阻塞）

### report.md - 测试报告
汇总测试执行结果和质量分析。

**包含内容：**
- 执行概要
- 通过率与覆盖率
- 缺陷摘要
- 结论与建议

## 🎯 常见使用场景

### 场景 1：新功能测试

```bash
# 1. 创建测试工作
/testspec:workflow new-feature

# 2. 跟随向导完成所有步骤
# 3. 执行测试并填写 Excel 中的执行结果
# 4. 生成报告并归档
```

**适用于：**
- 新功能上线前的验证
- 需要完整文档记录的测试

### 场景 2：快速回归测试

```bash
# 1. 从归档中复制之前的测试
cp -r testspec/changes/archive/2025-01-15-user-login testspec/changes/user-login-regression

# 2. 更新 proposal.md 说明这是回归测试
# 3. 直接使用已有的测试用例
# 4. 执行测试并生成新报告
/testspec:report user-login-regression
```

**适用于：**
- 版本升级后的回归测试
- 缺陷修复后的验证

### 场景 3：探索性测试记录

```bash
# 1. 创建测试工作
/testspec:new exploratory-test

# 2. 只创建 proposal 和 testpoints
/testspec:points exploratory-test

# 3. 手工测试并记录发现
# 4. 直接生成报告（不需要完整用例）
/testspec:report exploratory-test
```

**适用于：**
- 探索性测试
- 快速验证
- 问题调查

### 场景 4：性能测试

```bash
# 1. 创建测试工作（选择性能测试分支）
/testspec:workflow api-performance

# 2. 完成需求分析后选择"性能测试"
# 3. 系统会生成 perf-spec.md
# 4. 可选择生成压测脚本（Locust/JMeter/K6）
# 5. 执行压测后分析结果
/testspec:perf-analysis api-performance
```

**适用于：**
- 性能基准测试
- 压力测试
- 容量规划
- 性能回归测试

### 场景 5：性能监控与分析

```bash
# 1. 已有性能测试规格和压测结果
# 2. 直接分析压测结果
/testspec:perf-analysis api-performance

# 3. 查看生成的性能分析报告
# perf-report.md - 详细分析报告
# perf-analysis.json - 结构化数据（CI/CD 集成）
```

**适用于：**
- 压测结果自动化分析
- 质量门禁判定
- CI/CD 流水线集成
- 性能趋势分析

## 🔧 支持的命令

### 完整工作流命令

| 命令 | 功能 | 示例 |
|------|------|------|
| `/testspec:workflow <name>` | 完整测试工作流 | `/testspec:workflow user-login` |

### 分步执行命令

| 命令 | 功能 | 示例 |
|------|------|------|
| `/testspec:new <name>` | 新建测试工作 | `/testspec:new user-login` |
| `/testspec:analysis <name>` | 需求分析 | `/testspec:analysis user-login` |
| `/testspec:points <name>` | 编写测试点 | `/testspec:points user-login` |
| `/testspec:generate <name> <format>` | 生成测试用例 | `/testspec:generate user-login excel` |
| `/testspec:report <name>` | 生成测试报告 | `/testspec:report user-login` |
| `/testspec:archive <name>` | 归档测试工作 | `/testspec:archive user-login` |

### 性能测试命令

| 命令 | 功能 | 示例 |
|------|------|------|
| `/testspec:perf <name>` | 性能测试建模 | `/testspec:perf user-login` |
| `/testspec:perf-script <name> <tool>` | 生成压测脚本 | `/testspec:perf-script user-login k6` |
| `/testspec:perf-analysis <name>` | 性能监控与分析 | `/testspec:perf-analysis user-login` |

### 支持的压测工具

- **K6**：现代化 JavaScript 压测工具（推荐）
- **Locust**：Python 压测工具，易于编写和维护
- **JMeter**：企业级压测工具，图形化界面

## 💡 最佳实践

### 测试提案编写

✅ **好的提案：**
```markdown
## 被测对象
- 功能：用户登录模块 v2.0
- 关联需求：PRD-2025-001（路径：docs/requirements/user-auth.md）

## 测试目标
- 验证新增的"记住我"功能
- 确保密码加密升级后的兼容性
- 验证会话管理的安全性

## 范围概要
- 在范围内：用户名密码登录、记住我、会话管理
- 不在范围内：第三方登录（由另一个测试覆盖）
```

❌ **不好的提案：**
```markdown
## 被测对象
- 登录功能

## 测试目标
- 测试登录

## 范围概要
- 测试所有登录相关的东西
```

### 测试点编写

✅ **好的测试点：**
```markdown
### 功能模块：用户认证

- 验证有效用户名和密码可以成功登录
- 验证错误密码显示提示且不允许登录
- 验证连续5次密码错误后锁定账户
- 验证"记住我"功能在关闭浏览器后保持登录状态
- 验证会话超时后自动登出
```

❌ **不好的测试点：**
```markdown
### 功能模块：用户认证

- 测试登录
- 测试密码
- 测试记住我
```

### 测试用例编写

✅ **好的测试用例：**

| 用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---------|---------|---------|---------|
| 正常登录-有效账号密码 | 1. 系统已启动<br>2. 用户已注册（testuser1/Test@123） | 1. 打开登录页<br>2. 输入用户名：testuser1<br>3. 输入密码：Test@123<br>4. 点击"登录"按钮 | 1. 登录成功<br>2. 跳转到首页<br>3. 右上角显示用户名 |

❌ **不好的测试用例：**

| 用例名称 | 前置条件 | 测试步骤 | 预期结果 |
|---------|---------|---------|---------|
| 登录测试 | 无 | 登录 | 成功 |

### 测试报告编写

✅ **好的报告：**
```markdown
## 执行概要
- 执行时间：2025-02-11 ~ 2025-02-13
- 测试环境：测试环境（http://test.example.com）
- 总用例数：50 个
- 通过：45 个（90%）
- 失败：3 个（6%）
- 阻塞：1 个（2%）
- 未执行：1 个（2%）

## 缺陷摘要

### 按严重程度
- P0（严重）：1 个
- P1（一般）：2 个
- P2（轻微）：0 个

### 缺陷列表
1. [P0] BUG-001: 密码错误5次后未锁定账户
   - 影响：安全风险，可能被暴力破解
   - 状态：已修复，待回归验证
   
2. [P1] BUG-002: "记住我"功能在 Safari 浏览器失效
   - 影响：Safari 用户体验下降
   - 状态：开发中

## 结论与建议

### 测试结论
- 是否达到通过标准：否（存在 P0 缺陷）
- 整体质量评估：良好（P0 缺陷已修复，待验证）

### 后续建议
1. 完成 BUG-001 的回归验证后可以发布
2. BUG-002 可以在下个版本修复
3. 建议增加自动化测试覆盖密码锁定功能
```

## 🔧 工具和依赖

### Python 依赖

```bash
# Excel 生成和读取
pip install openpyxl

# 或使用 requirements.txt
pip install -r skills/testspec-generate/requirements.txt
```

### 支持的格式

- **Excel (.xlsx)**：标准测试用例格式，支持手工填写执行结果
- **XMind (.xmind)**：思维导图格式，适合评审和展示

## 🎨 Skills 说明

TestSpec 系统由多个 skills 组成，每个 skill 负责一个特定的步骤：

| Skill | 职责 | 触发词 |
|-------|------|--------|
| testspec-new | 新建测试工作 | testspec-new, testspec new |
| testspec-analysis | 需求分析和梳理 | testspec-analysis, testspec analysis |
| testspec-perf | 性能测试建模 | testspec-perf, testspec perf |
| testspec-points | 编写测试点 | testspec-points, testspec points |
| testspec-generate | 生成测试用例 | testspec-generate, testspec generate |
| testspec-perf-script | 生成压测脚本 | testspec-perf-script, testspec script |
| testspec-perf-analysis | 性能监控与分析 | testspec-perf-analysis, testspec analysis |
| testspec-report | 生成测试报告 | testspec-report, testspec report |
| testspec-archive | 归档测试工作 | testspec-archive, testspec archive |

### 完整工作流

使用 `testspec-workflow` 可以一次性完成所有步骤，系统会在每个步骤后询问是否继续。

## 📊 质量指标

### 测试覆盖率

- **需求覆盖率** = 已覆盖需求数 / 总需求数
- **场景覆盖率** = 已覆盖场景数 / 总场景数
- **用例通过率** = 通过用例数 / 执行用例数

### 缺陷密度

- **缺陷密度** = 发现缺陷数 / 总用例数
- **严重缺陷率** = P0 缺陷数 / 总缺陷数

### 测试效率

- **平均用例执行时间** = 总执行时间 / 总用例数
- **缺陷修复周期** = 缺陷修复时间 / 缺陷数

## 🤝 团队协作

### 角色分工

| 角色 | 职责 | 参与步骤 |
|------|------|---------|
| 测试工程师 | 主导测试工作 | 全部步骤 |
| 开发工程师 | 提供技术支持，修复缺陷 | 需求分析、缺陷修复 |
| 产品经理 | 确认需求和验收标准 | 需求分析、测试报告 |
| 项目经理 | 跟踪进度和质量 | 测试报告 |

### 评审检查点

1. **需求分析评审**：确保需求理解正确，可测项完整
2. **测试点评审**：确保测试覆盖充分，优先级合理
3. **测试报告评审**：确认质量达标，决定是否发布

## 🔍 故障排除

### 问题 1：Excel 生成失败

**错误信息：**
```
错误：需要安装 openpyxl，请运行：pip install openpyxl
```

**解决方案：**
```bash
pip install openpyxl
```

### 问题 2：找不到变更目录

**错误信息：**
```
错误：找不到变更目录 'user-login'
```

**解决方案：**
1. 检查变更名是否正确
2. 确认变更目录存在：`ls testspec/changes/`
3. 如果变更已归档，从 archive 中恢复

### 问题 3：无法读取 Excel 执行结果

**可能原因：**
- Excel 文件不存在
- Excel 文件格式不正确
- 未填写执行结果列

**解决方案：**
1. 确认 Excel 文件存在于 `artifacts/` 目录
2. 确认"执行结果"列已填写（通过/失败/阻塞）
3. 如果仍然失败，可以手动提供执行结果

### 问题 4：工作流中断后如何恢复

**解决方案：**
```bash
# 方法 1：自动检测并恢复
/testspec:workflow user-login

# 方法 2：手动指定从哪一步开始
/testspec:workflow user-login --from points

# 方法 3：分步执行
/testspec:points user-login
```

## 📚 参考资源

### 模板文件

- `skills/testspec-new/reference/proposal-template.md` - 提案模板
- `skills/testspec-new/reference/strategy-template.md` - 策略模板
- `skills/testspec-analysis/reference/requirements-analysis-template.md` - 需求分析模板
- `skills/testspec-points/reference/testpoints-template.md` - 测试点模板
- `skills/testspec-report/reference/report-template.md` - 报告模板

### 示例项目

- `testspec/examples/simple-login/` - 简单登录功能测试示例
- `testspec/examples/complex-ecommerce/` - 复杂电商系统测试示例

### 相关 Skills

- `test-master` - 综合测试专家，提供测试策略和最佳实践
- 参考文档：`skills/test-master/references/`

## 🚀 进阶使用

### 自定义模板

你可以修改 `skills/testspec-*/reference/` 下的模板文件来适应你的团队规范。

### 集成到 CI/CD

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Install dependencies
        run: pip install openpyxl
      
      - name: Generate test report
        run: |
          python skills/testspec-report/scripts/read_execution_results.py \
            --change-dir testspec/changes/user-login
```

### 与自动化测试集成

在测试用例 Excel 中增加"自动化脚本"列，记录对应的自动化测试代码路径：

| 用例编号 | 用例名称 | ... | 自动化脚本 |
|---------|---------|-----|-----------|
| TC-001 | 正常登录 | ... | tests/test_login.py::test_valid_login |

## 📝 更新日志

### v1.0.0 (2025-02-11)
- ✨ 初始版本发布
- ✨ 完整的 6 步工作流
- ✨ Excel 和 XMind 用例生成
- ✨ 自动读取 Excel 执行结果
- ✨ 测试报告生成

## 🤔 常见问题

### Q: TestSpec 和传统测试管理工具有什么区别？

A: TestSpec 是基于文档和规范的测试方法，强调：
- 文档驱动：所有产物都是 Markdown 文件，易于版本控制
- AI 辅助：利用 AI 自动生成测试点和用例
- 轻量级：不需要复杂的测试管理系统
- 灵活性：可以根据项目需要调整流程

### Q: 是否必须完成所有 6 个步骤？

A: 不是。你可以根据实际需要选择步骤：
- 简单测试：只需要 proposal + testpoints + report
- 完整测试：建议完成所有步骤
- 快速验证：可以跳过 generate 步骤，直接手工测试

### Q: 如何处理多人协作？

A: 建议：
1. 使用 Git 管理 testspec/ 目录
2. 每个人负责不同的变更目录
3. 使用 Pull Request 进行评审
4. 在 proposal.md 中记录负责人

### Q: 测试数据如何管理？

A: 建议：
1. 在变更目录下创建 `testdata/` 目录
2. 使用 JSON 格式存储测试数据
3. 在测试用例中引用测试数据文件
4. 敏感数据使用脱敏或 mock

## 📞 获取帮助

如果你在使用过程中遇到问题：

1. 查看本文档的"故障排除"部分
2. 查看示例项目：`testspec/examples/`
3. 查看模板文件：`skills/testspec-*/reference/`
4. 查看改进建议：`IMPROVEMENT_SUGGESTIONS.md`

---

**Happy Testing! 🎉**
