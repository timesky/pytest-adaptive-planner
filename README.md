# pytest-adaptive-planner 技能

**版本**: v1.1  
**目标**: 解决"单元测试通过，集成测试/上线后发现 bug"的问题，同时积累测试用例，减少人工重复劳动

**实施日期**: 2026-04-09  
**实施日志**: [implementation_log.md](./implementation_log.md)

---

## 快速开始

### Claude Code Slash Command

```bash
# 阶段 1: 初始化与规范固化
/pytest-adaptive-planner:setup

# 阶段 2: 存量迁移与 Mock 清洗
/pytest-adaptive-planner:refactor

# 阶段 3: 业务补全与边界覆盖
/pytest-adaptive-planner:create
```

### 命令行执行（备选）

```bash
# 需要安装依赖：pip install typer loguru
python skills/pytest_adaptive_planner.py setup
python skills/pytest_adaptive_planner.py refactor
python skills/pytest_adaptive_planner.py create
```

---

## 三阶段工作流

### 阶段 1: setup (初始化与规范固化)

**做什么**:
- 创建标准目录：`unit/`, `integration/`, `api/`, `fixtures/`
- 创建 `.env.test.example`
- 固化规则到 `tests/CLAUDE.md`

**验收标准**:
- [ ] `tests/` 目录结构符合规范
- [ ] `tests/CLAUDE.md` 包含完整规则
- [ ] `.env.test.example` 文件存在

### 阶段 2: refactor (存量迁移与覆盖提升)

**做什么**:
- 迁移根目录遗留测试文件到对应子目录
- 检测 Mock 违规（禁止 Mock 内部逻辑）
- 运行覆盖率检查（目标 80%）

**验收标准**:
- [ ] `tests/` 根目录无遗留测试文件
- [ ] 所有测试使用 fixtures+deepcopy 模式
- [ ] 无违规 Mock
- [ ] 覆盖率 >= 80%

### 阶段 3: create (业务补全与边界覆盖)

**做什么**:
- 为核心业务服务添加边界测试
- 使用真实 API 调用复刻业务场景
- 保存经验到 Memorix（临时存储）

**验收标准**:
- [ ] 核心业务服务异常场景覆盖率 100%
- [ ] 所有业务场景使用真实 API 调用
- [ ] 经验记录已保存

---

## 核心原则

### Fixtures-Driven 模式

```python
# ✅ 正确：从 fixtures 加载 + deepcopy
@pytest.fixture
def order_create_payload():
    with open("tests/fixtures/json_samples/order_create.json") as f:
        return json.load(f)

def test_order_create(order_create_payload):
    payload = copy.deepcopy(order_create_payload)
    payload["user_id"] = 999  # 仅修改测试相关字段
    resp = client.post("/order", json=payload)
    assert resp.status_code == 200
```

### Mock 边界

| 允许 Mock | 禁止 Mock |
|-----------|-----------|
| 外部 HTTP API | 内部 services 方法 |
| 数据库连接（非 DB 测试时） | 业务逻辑函数 |
| 第三方 SDK 客户端 | 工具类方法 |

---

## 工作流闭环

```
/pytest-adaptive-planner:setup
    ↓
/pytest-adaptive-planner:refactor
    ↓
/pytest-adaptive-planner:create
    ↓
执行测试：pytest tests/
    ↓
分析失败、覆盖率缺口
    ↓
memorix_store 临时经验
    ↓
人工审核确认
    ↓
skill-creator 优化 SKILL.md
    ↓
[循环] 直到覆盖率达标且技能成熟
```

---

## 文件清单

| 文件 | 用途 |
|------|------|
| `.claude/commands/pytest-adaptive-planner.md` | Claude Code Slash Command 定义 |
| `skills/pytest_adaptive_planner.py` | Python 执行器（可独立运行） |
| `tests/CLAUDE.md` | 测试规范固化文件 |
| `tests/fixtures/json_samples/` | JSON 样本库 |
| `.env.test.example` | 测试环境配置模板 |

---

## 常见问题

### Q: 为什么测试失败了？
A: 先检查是否安装了测试依赖：`pip install pytest pytest-asyncio httpx sqlalchemy`

### Q: 测试环境配置问题？
A: 确保 `.env.test` 配置正确：
```bash
# 数据库配置（示例）
SQLALCHEMY_DATABASE_URI=mysql+aiomysql://root:password@host:3306/flight_fare_test
MONGO_URL=mongodb://localhost:27017/test_flight_fare
REDIS_URL=redis://localhost:6379/15
```

### Q: pymongo/motor 导入错误？
A: 使用兼容版本组合：
```bash
pip install pymongo==4.7.3 motor==3.5.1
```

### Q: 如何添加新的 JSON 样本？
A: 在 `tests/fixtures/json_samples/` 目录下创建 `.json` 文件，然后在 `conftest.py` 添加对应 fixture

### Q: Mock 违规如何修复？
A: 删除 `MagicMock`/`AsyncMock` 对内部方法的包装，改为准备真实测试数据

### Q: 覆盖率不达标怎么办？
A: 运行 `pytest --cov=app --cov-report=term-missing` 查看未覆盖的行，针对性补充测试

### Q: 如何查看实施日志？
A: 查看 [implementation_log.md](./implementation_log.md) 了解详细的配置教训和最佳实践

---

## 下一步

执行 `/pytest-adaptive-planner:setup` 开始重构，或查看 `tests/CLAUDE.md` 了解详细规范。
