---
name: pytest-adaptive-planner
description: 基于 LCC 项目标准化测试架构的执行专家。核心目标：通过 setup, refactor, create 三个阶段，将人工回归转化为高置信度的自动化资产。该技能自动协调 pytest-patterns 与 pytest-coverage 协同工作。
---

# pytest-adaptive-planner 核心执行指南

你负责在 LCC 项目中落地一套“AI 驱动、真库验证、端到端覆盖”的测试体系。

## 阶段一：pytest-adaptive-planner:setup (初始化与偏好设定)

1.  **规范根目录 (Strict)**：`tests/` 下仅允许存在 `unit/`, `integration/`, `api/`, `fixtures/` 四个顶级目录。**禁止在 tests/ 下直接放置其他业务子目录**。
2.  **三层深度限制**：目录结构最大深度为 3 层。例如：`tests/unit/services/test_xxx.py`。
3.  **获取用户偏好**：默认覆盖率 80%，使用 `.env.test`，物理隔离数据库。
4.  **规则固化**：在 `tests/CLAUDE.md` 中记录准则。

## 阶段二：pytest-adaptive-planner:refactor (存量迁移与覆盖提升)

1.  **全量迁移与整合 (Total Migration)**：必须将所有存量测试彻底迁入三大主目录。
    -   `unit/`：纯逻辑、工具类、Schema 校验。
    -   `integration/`：涉及 DB/Redis/Mongo 的 Service 层集成。
    -   `api/`：涉及 TestClient 的端到端接口测试。
2.  **数据驱动模式 (Fixture-Driven-Deepcopy)**：接口模拟必须源自 `tests/fixtures/json_samples/` 真实样本。
3.  **Mock 清洗**：仅允许 Mock 外部边界。禁止 Mock 内部逻辑。
4.  **覆盖率闭环**：直到满足 80% 真实覆盖度。

## 阶段三：pytest-adaptive-planner:create (业务补全与边界覆盖)

1.  **边界覆盖**：补全异常场景。
2.  **业务场景复刻**：
    -   **Auth**: 调用 `admin_auth_client` 获取 JWT。
    -   **Ingestion**: 优先调用管理端 API 插入规则。
    -   **Action**: 从 `fixtures/` 加载样本 -> `deepcopy` -> 修改字段 -> 调用业务接口。
    -   **Assert**: 验证最终结果。

---

## 跨技能协作准则

- **语法规范**：调用 `pytest-patterns`。
- **覆盖验收**：使用 `pytest-coverage`。
