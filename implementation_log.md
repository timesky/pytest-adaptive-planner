# pytest-adaptive-planner 技能实施经验记录

**会话 ID**: fare-test-20260408-pytest-20260409
**实施日期**: 2026-04-09
**技能版本**: v1.1

---

## 执行摘要

### 成果
- ✅ 创建完整的 pytest-adaptive-planner 技能基础设施
  - Claude Code Slash Command: `.claude/commands/pytest-adaptive-planner.md`
  - Python 执行器：`skills/pytest_adaptive_planner.py`
  - 使用文档：`docs/superpowers/skills/pytest-adaptive-planner/README.md`
  - 技能定义：`docs/superpowers/skills/pytest-adaptive-planner/SKILL.md`

- ✅ 规范化测试目录结构
  - 迁移 legacy 测试文件到标准目录
  - 建立 `unit/`, `integration/`, `api/`, `fixtures/` 四层结构

- ✅ 创建 JSON Fixtures 库
  - 4 个核心样本文件
  - 通用加载器：`conftest.py::load_json_fixture()`
  - 独立测试验证：`test_fixtures_standalone.py` (6/6 通过)

- ✅ 增强 conftest.py
  - JSON fixture loaders
  - SAVEPOINT 嵌套事务
  - 测试数据库隔离配置

- ✅ 测试规范固化
  - `tests/CLAUDE.md` v1.1
  - Fixtures-Driven-Deepcopy 模式
  - Mock 边界定义

### 测试覆盖率基线
- **当前覆盖率**: 36% (59 个测试通过)
- **失败测试**: 19 个 (需要业务代码实现)

---

## 环境配置注意事项

> **重要**: 单元测试不应修改系统软件版本。正式代码都是可执行的，测试环境配置应在 `.env.test` 中独立管理。

### 推荐配置方式

```bash
# .env.test 示例（项目本地配置，不提交）
SQLALCHEMY_DATABASE_URI=mysql+aiomysql://user:password@host:3306/flight_fare_test
MONGO_URL=mongodb://localhost:27017/test_flight_fare
REDIS_URL=redis://localhost:6379/15
```

### 依赖安装（仅限开发环境）

```bash
# 测试依赖
pip install pytest pytest-asyncio pytest-cov freezegun

# 如遇 pymongo/motor 版本不兼容，在项目虚拟环境中调整：
# pip install pymongo==4.7.3 motor==3.5.1
```

---

## JSON Fixtures 最佳实践

### 标准模式 (Fixtures-Driven-Deepcopy)

```python
import copy
import json
from pathlib import Path

@pytest.fixture
def vz_search_fixture():
    """从 fixtures 目录加载真实接口响应样本"""
    fixture_path = Path(__file__).parent / "fixtures" / "json_samples" / "vz_search_response.json"
    with open(fixture_path, "r", encoding="utf-8") as f:
        return json.load(f)

def test_search(vz_search_fixture):
    """deepcopy 后仅修改测试相关字段"""
    test_data = copy.deepcopy(vz_search_fixture)
    test_data["adult_price"] = 500  # 仅修改测试所需字段
    
    # 使用修改后的数据进行测试...
```

### 独立测试模式 (不依赖 conftest)

```python
def load_json_fixture_standalone(relative_path: str) -> dict:
    """独立加载器，不依赖 conftest"""
    current_file = Path(__file__)
    fixture_path = current_file.parent.parent / "fixtures" / "json_samples" / relative_path
    with open(fixture_path, "r", encoding="utf-8") as f:
        return json.load(f)
```

### 样本文件清单

| 文件 | 用途 |
|------|------|
| `vz_search_response.json` | VZ 航司搜索响应 |
| `api/search_request.json` | 搜索接口请求 |
| `api/search_response.json` | 搜索接口响应 |
| `api/verify_order_create_request.json` | 验价下单请求 |

---

## Mock 边界定义

### ✅ 允许 Mock 的内容 (External Only)

| 类型 | 示例 |
|------|------|
| 外部 HTTP API | `BaiduClient`, 淘宝 API, 航司接口 |
| 数据库连接 | 当测试不涉及 DB 时 Mock `db.execute()` |
| 第三方 SDK | 短信服务、邮件服务客户端 |

### ❌ 禁止 Mock 的内容 (Internal Logic)

| 类型 | 示例 |
|------|------|
| 内部 services 方法 | `public_services.verify_create_order()` |
| 业务逻辑函数 | 价格计算、状态转换函数 |
| 工具类方法 | `CipherUtils.aes_encrypt()` |

**原则**: 即便在 Unit 测试中，也必须运行真实内部逻辑，防止测试失效。

---

## 失败测试分类

### 1. 缺失业务功能 (需要实现)
- `test_verify_real_time_code_contains_utc_completion` - UTC 字段补全逻辑
- `test_verify_real_time_code_structure` - verify_real_time 遍历结构
- `test_fare_limit_filter.py` - limit_hours 过滤逻辑

### 2. 模型定义缺失
- `test_airport_model_definition` - Airport 模型
- `test_fare_rule_limit_hours_field` - FareRule.limit_hours 字段
- `test_airport_unique_constraint` - Airport 唯一性约束

### 3. Mock 配置问题
- `test_fare_change_dedup_logic.py` - Redis Mock 配置
- `test_base_data_service.py` - 数据库 Mock 配置

### 4. Schema 验证
- `test_fetch_ssr_schema_fix.py` - fetch_ssr 字段验证 (3/4 通过)
- `test_fare_rule_batch_update_min_retain_quantity.py` - 批量更新逻辑

---

## pytest-adaptive-planner 三阶段执行清单

### 阶段 1: Setup ✅
- [x] 规范化目录结构
- [x] 创建 JSON fixtures 库
- [x] 增强 conftest.py
- [x] 固化测试规范

### 阶段 2: Refactor (进行中)
- [ ] 迁移存量测试到标准目录
- [ ] 清洗过度 Mock
- [ ] 修复环境配置问题

### 阶段 3: Create (待开始)
- [ ] 实现 UTC 字段补全功能
- [ ] 实现 limit_hours 过滤逻辑
- [ ] 补充边界条件测试
- [ ] 业务逻辑复刻测试

---

## 常用执行指令

```bash
# 全量测试 (CI/发布前)
pytest tests/

# 快速验证 (开发中)
pytest tests/unit/

# 排除失败测试
pytest tests/unit/ --ignore=tests/unit/schemas/ \
  --ignore=tests/unit/test_airport_model.py \
  --ignore=tests/unit/test_base_data_service.py \
  --ignore=tests/unit/test_fare_change_dedup_logic.py \
  --ignore=tests/unit/test_utc_precompute.py \
  --ignore=tests/unit/test_verify_real_time_utc.py \
  --ignore=tests/unit/test_fare_limit_filter.py

# 覆盖率检查
pytest tests/ --cov=app --cov-report=term-missing

# 覆盖率 HTML 报告
pytest tests/ --cov=app --cov-report=html:coverage_report

# 单用例调试
pytest tests/unit/test_fixtures_standalone.py -vv -s
```

---

## 技能优化建议

### 1. 增强环境检查
```python
async def setup(self):
    # 新增：环境依赖检查
    self.check_python_version(min_version=(3, 8))
    self.check_required_packages(['pytest', 'pytest-asyncio', 'freezegun'])
    self.check_database_connection()
    self.check_redis_connection()
```

### 2. 自动化失败分类
```python
def classify_failures(results):
    """自动分类失败测试"""
    categories = {
        'missing_feature': [],
        'mock_issue': [],
        'environment_issue': [],
        'schema_issue': []
    }
    for test in results.failed:
        if 'ImportError' in test.error or 'ModuleNotFoundError' in test.error:
            categories['environment_issue'].append(test)
        elif 'AssertionError' in test.error and 'code_contains' in test.name:
            categories['missing_feature'].append(test)
        # ... 更多分类规则
    return categories
```

### 3. 覆盖率缺口分析
```python
def analyze_coverage_gaps(coverage_report):
    """分析覆盖率缺口并生成测试建议"""
    gaps = []
    for file, (executed, total, lines) in coverage_report.items():
        if total - executed > 10:  # 超过 10 行未覆盖
            gaps.append({
                'file': file,
                'uncovered_lines': lines,
                'suggested_tests': generate_test_suggestions(file, lines)
            })
    return gaps
```

### 4. Fixtures-Driven 模板生成
```python
def generate_fixture_template(api_response):
    """根据 API 响应自动生成 fixture 模板"""
    template = {
        'fixture_name': f'{api_response["site_code"]}_response',
        'file_path': f'fixtures/json_samples/{api_response["site_code"]}_response.json',
        'required_fields': list(api_response.keys()),
        'optional_fields': identify_optional_fields(api_response)
    }
    return template
```

---

## 下一步行动

1. **修复环境配置** ✅ - 已完成
2. **实现 UTC 字段补全** - 任务 #8
3. **修复模型定义** - 任务 #9
4. **修复 Mock 配置** - 任务 #10
5. **运行完整测试套件** - 目标覆盖率 >80%
6. **使用 skill-creator 优化技能** - 待人工确认

---

## 附录：完整测试执行结果

```
=========================== short test summary info ============================
FAILED tests/unit/schemas/test_fare_rule_batch_update_min_retain_quantity.py::TestFareRuleBatchUpdateMinRetainQuantity::test_batch_update_float_mode_min_retain_quantity_not_supported
FAILED tests/unit/schemas/test_fetch_ssr_schema_fix.py::TestFetchSSRSchemaFix::test_app_task_info_fetch_ssr_optional
FAILED tests/unit/schemas/test_fetch_ssr_schema_fix.py::TestFetchSSRSchemaFix::test_different_fetch_ssr_values
FAILED tests/unit/schemas/test_fetch_ssr_schema_fix.py::TestFetchSSRSchemaFix::test_backward_compatibility
FAILED tests/unit/test_airport_model.py::test_airport_model_definition
FAILED tests/unit/test_airport_model.py::test_fare_rule_limit_hours_field
FAILED tests/unit/test_airport_model.py::test_airport_unique_constraint
FAILED tests/unit/test_base_data_service.py::TestAirportBulkImport::test_airport_bulk_insert_or_update
FAILED tests/unit/test_base_data_service.py::TestAirportBulkImport::test_airport_bulk_update_duplicate
FAILED tests/unit/test_fare_change_dedup_logic.py::TestFareChangeDeduplicationLogic::test_redis_exists_and_set_nx_logic
FAILED tests/unit/test_fare_change_dedup_logic.py::TestFareChangeDeduplicationLogic::test_task_already_exists
FAILED tests/unit/test_fare_change_dedup_logic.py::TestFareChangeDeduplicationLogic::test_concurrent_set_failure
FAILED tests/unit/test_fare_limit_filter.py::TestFareLimitFilter::test_append_fare_rule_exceeds_limit_hours
FAILED tests/unit/test_fare_limit_filter.py::TestFareLimitFilter::test_append_fare_rule_missing_utc_dep_datetime_with_limit
FAILED tests/unit/test_utc_precompute.py::TestGetAirportTimezoneOffset::test_get_airport_timezone_offset_from_airport_model
FAILED tests/unit/test_utc_precompute.py::TestGetAirportTimezoneOffset::test_get_airport_timezone_offset_not_found
FAILED tests/unit/test_utc_precompute.py::TestGetAirportTimezoneOffset::test_get_airport_timezone_offset_exception
FAILED tests/unit/test_verify_real_time_utc.py::TestVerifyRealTimeUtcFieldCompletion::test_verify_real_time_code_contains_utc_completion
FAILED tests/unit/test_verify_real_time_utc.py::TestVerifyRealTimeUtcFieldCompletion::test_verify_real_time_code_structure
================= 19 failed, 114 passed, 49 warnings in 0.85s ==================
```
