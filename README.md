# pytest-adaptive-planner 技能

**版本**: v1.2  
**目标**: 解决"单元测试通过，集成测试/上线后发现 bug"的问题，同时积累测试用例，减少人工重复劳动

**仓库**: https://github.com/timesky/pytest-adaptive-planner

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
- 创建 `.env.test` (物理隔离测试库)
- 固化规则到 `tests/CLAUDE.md`

**验收标准**:
- [ ] `tests/` 目录结构符合规范
- [ ] `tests/CLAUDE.md` 包含完整规则
- [ ] `.env.test` 文件存在

**输出示例**:
```
tests/
├── unit/                # 纯单元测试
├── integration/         # Service 级集成测试
├── api/                 # 端到端接口测试
├── fixtures/            # 共享资源
│   └── json_samples/    # JSON 样本库
└── CLAUDE.md            # 测试规范
```

### 阶段 2: refactor (存量迁移与覆盖提升)

**做什么**:
- 迁移根目录遗留测试文件到标准目录
- 清洗 Mock（禁止 Mock 内部逻辑）
- 运行覆盖率检查（目标 80%）

**验收标准**:
- [ ] `tests/` 根目录无遗留测试文件
- [ ] 所有测试使用 fixtures+deepcopy 模式
- [ ] 无违规 Mock
- [ ] 覆盖率 >= 80%

**Mock 边界**:
| 允许 Mock | 禁止 Mock |
|-----------|-----------|
| 外部 HTTP API | 内部 services 方法 |
| 数据库连接（非 DB 测试时） | 业务逻辑函数 |
| 第三方 SDK 客户端 | 工具类方法 |

### 阶段 3: create (业务补全与边界覆盖)

**做什么**:
- 为核心业务服务添加边界测试
- 使用真实 API 调用复刻业务场景
- 保存经验到日志

**验收标准**:
- [ ] 核心业务服务异常场景覆盖率 100%
- [ ] 所有业务场景使用真实 API 调用
- [ ] 经验记录已保存

**业务场景复刻流程**:
```
Auth → Ingestion → Action → Assert
  ↓         ↓         ↓        ↓
获取 JWT   管理 API   加载样本  验证结果
        插入规则   修改字段
```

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

### 环境隔离

> **重要**: 单元测试不应修改系统软件版本。正式代码都是可执行的，测试环境配置应在 `.env.test` 中独立管理。

```bash
# .env.test 示例
SQLALCHEMY_DATABASE_URI=mysql+aiomysql://user:pass@host:3306/flight_fare_test
MONGO_URL=mongodb://localhost:27017/test_flight_fare
REDIS_URL=redis://localhost:6379/15
```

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
记录经验到 implementation_log.md
    ↓
人工审核确认
    ↓
skill-creator 优化 SKILL.md
    ↓
[循环] 直到覆盖率达标且技能成熟
```

---

## 常用执行指令

```bash
# 全量测试 (CI/发布前)
pytest tests/

# 快速验证 (开发中)
pytest tests/unit/

# 覆盖率检查
pytest tests/ --cov=app --cov-report=term-missing

# 覆盖率 HTML 报告
pytest tests/ --cov=app --cov-report=html:coverage_report

# 单用例调试
pytest tests/unit/test_xxx.py -vv -s
```

---

## 文件清单

| 文件 | 用途 |
|------|------|
| `SKILL.md` | 技能定义（Claude Code 加载） |
| `README.md` | 技能使用文档 |
| `implementation_log.md` | 实施经验记录 |
| `.gitignore` | Git 忽略规则 |

---

## 常见问题

### Q: 为什么测试失败了？
A: 先检查是否安装了测试依赖：`pip install pytest pytest-asyncio pytest-cov`

### Q: 测试环境配置问题？
A: 确保 `.env.test` 配置正确，使用独立的测试数据库

### Q: 如何添加新的 JSON 样本？
A: 在 `tests/fixtures/json_samples/` 目录下创建 `.json` 文件，然后在 `conftest.py` 添加对应 fixture

### Q: Mock 违规如何修复？
A: 删除 `MagicMock`/`AsyncMock` 对内部方法的包装，改为准备真实测试数据

### Q: 覆盖率不达标怎么办？
A: 运行 `pytest --cov=app --cov-report=term-missing` 查看未覆盖的行，针对性补充测试

---

## 下一步

执行 `/pytest-adaptive-planner:setup` 开始重构，或查看 `tests/CLAUDE.md` 了解详细规范。
