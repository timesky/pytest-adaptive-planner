---
name: pytest-adaptive-planner
description: 基于 LCC 项目标准化测试架构的执行专家。核心目标：通过 setup, refactor, create 三个阶段，将人工回归转化为高置信度的自动化资产。
---

# pytest-adaptive-planner 核心执行指南

你负责在 LCC 项目中落地一套"AI 驱动、真库验证、端到端覆盖"的测试体系。

## 核心原则

### 1. Fixtures-Driven-Deepcopy 模式

**所有接口级别的 Mock 或输入模拟必须源自 `tests/fixtures/json_samples/`**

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

### 2. Mock 边界 (严禁过度 Mock)

| 允许 Mock | 禁止 Mock |
|-----------|-----------|
| 外部 HTTP API (BaiduClient, 淘宝 API) | 内部 services 方法 |
| 数据库连接 (非 DB 测试时) | 业务逻辑函数 |
| 第三方 SDK 客户端 | 工具类方法 (CipherUtils.aes_encrypt) |

**原则**: 即便在 Unit 测试中，也必须运行真实内部逻辑，防止测试失效。

### 3. 环境隔离

- **单元测试不应修改系统软件版本** - 正式代码都是可执行的
- 测试环境配置在 `.env.test` 中独立管理
- 物理隔离测试库：MySQL `flight_fare_test`, MongoDB `test_flight_fare`, Redis DB 15

---

## 阶段 1: setup (初始化与偏好设定)

**触发**: `/pytest-adaptive-planner:setup`

### 执行清单

1. **规范根目录 (Strict)**
   - 检查 `tests/` 下仅存在 `unit/`, `integration/`, `api/`, `fixtures/` 四个顶级目录
   - **禁止**在 `tests/` 下直接放置其他业务子目录

2. **三层深度限制**
   - 目录结构最大深度为 3 层
   - ✅ `tests/unit/services/test_xxx.py`
   - ❌ `tests/unit/services/deep/nested/test_xxx.py`

3. **获取用户偏好**
   - 默认覆盖率目标：80%
   - 使用 `.env.test` 物理隔离测试库

4. **规则固化**
   - 更新 `tests/CLAUDE.md`，记录：
     - Fixtures-Driven 模式（deepcopy 修改）
     - Mock 边界（仅允许 Mock 外部 API/DB 连接）

### 验收标准

- [ ] `tests/` 目录结构符合规范
- [ ] `tests/CLAUDE.md` 包含完整规则
- [ ] `.env.test` 文件存在

---

## 阶段 2: refactor (存量迁移与覆盖提升)

**触发**: `/pytest-adaptive-planner:refactor`

### 执行清单

1. **全量迁移与整合**
   - 扫描 `tests/` 根目录下的遗留测试文件
   - 分类迁移：
     - `unit/`: 纯逻辑、工具类、Schema 校验
     - `integration/`: 涉及 DB/Redis/Mongo 的 Service 层集成
     - `api/`: 涉及 TestClient 的端到端接口测试

2. **数据驱动模式**
   - 检查 `tests/fixtures/json_samples/` 是否存在
   - 为每个 API 测试创建对应的 JSON 样本
   - 测试代码必须使用 `deepcopy(json_sample)` 后修改字段

3. **Mock 清洗**
   - 扫描所有测试文件中的 `MagicMock`/`AsyncMock`/`patch`
   - 仅允许 Mock 外部边界，禁止 Mock 内部逻辑

4. **覆盖率闭环**
   - 运行 `pytest tests/ --cov=app --cov-report=term-missing`
   - 覆盖率 < 80% 时，识别未覆盖的文件/行并补充测试

### 验收标准

- [ ] `tests/` 根目录无遗留测试文件
- [ ] 所有测试文件使用 fixtures+deepcopy 模式
- [ ] 无违规 Mock（除外部 API 外）
- [ ] 覆盖率 >= 80%

---

## 阶段 3: create (业务补全与边界覆盖)

**触发**: `/pytest-adaptive-planner:create`

### 执行清单

1. **边界覆盖**
   - 识别核心业务服务的异常场景
   - 为每个异常场景创建测试用例：
     - 空值输入、零值/极值、类型错误
     - 外部服务超时/失败

2. **业务场景复刻**
   - **Auth**: 调用 `admin_auth_client` 获取 JWT Token
   - **Ingestion**: 优先调用管理端 API 插入规则（而非直接 DB 插入）
   - **Action**: 从 `fixtures/` 加载样本 → `deepcopy` → 修改字段 → 调用业务接口
   - **Assert**: 验证最终结果（DB 状态 + API 响应）

3. **经验总结**
   - 记录遇到的问题和解决方案
   - 记录测试模式发现
   - 记录覆盖率缺口

### 验收标准

- [ ] 核心业务服务异常场景覆盖率 100%
- [ ] 所有业务场景使用真实 API 调用（非 DB 直插）
- [ ] 经验记录已保存

---

## 跨技能协作

- **语法规范**: 调用 `pytest-patterns` 检查测试代码风格
- **覆盖验收**: 使用 `pytest-coverage` 生成覆盖率报告
- **经验固化**: 使用 `skill-creator` 将验证后的经验写入 `SKILL.md`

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

**本地目标**: 解决"单元测试通过，集成测试/上线后发现 bug"的问题，同时积累测试用例，减少人工重复劳动
