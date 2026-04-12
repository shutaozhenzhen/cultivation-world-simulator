# 动态效果系统 - 技术实现细节

## 文件结构变更

### 新增文件
```
src/classes/effect/
├── script_engine.py          # 脚本执行引擎
├── target_selector.py        # 目标选择器
├── tag_system.py            # 标签系统扩展
├── advanced_effects.py       # 高级效果处理器
└── safety/                  # 安全相关
    ├── sandbox.py           # 代码沙箱
    ├── api_whitelist.py     # API白名单
    └── validator.py         # 代码验证器
```

### 修改文件
```
src/classes/effect/
├── consts.py                # 添加新效果类型定义
├── process.py              # 扩展效果处理逻辑
├── mixin.py                # 添加新效果处理方法
└── __init__.py             # 导出新模块
```

## 核心类设计

### 1. ScriptEngine (脚本引擎)

```python
class ScriptEngine:
    """安全的脚本执行引擎"""
    
    def __init__(self):
        self.sandbox = CodeSandbox()
        self.cache = LRUCache(maxsize=100)
        self.api_registry = APIRegistry()
        
    async def execute(self, script_code: str, context: dict) -> dict:
        """执行脚本并返回结果"""
        # 1. 缓存检查
        cache_key = self._generate_cache_key(script_code, context)
        if cached := self.cache.get(cache_key):
            return cached
            
        # 2. 代码验证
        if not self.sandbox.validate(script_code):
            raise ScriptValidationError("脚本验证失败")
            
        # 3. 准备执行环境
        exec_env = self._prepare_environment(context)
        
        # 4. 执行脚本
        try:
            result = await self.sandbox.execute(script_code, exec_env)
            self.cache[cache_key] = result
            return result
        except Exception as e:
            raise ScriptExecutionError(f"脚本执行失败: {e}")
    
    def _prepare_environment(self, context: dict) -> dict:
        """准备安全的执行环境"""
        env = {
            "__builtins__": self.api_registry.get_safe_builtins(),
            **self.api_registry.get_whitelisted_apis(),
            **context
        }
        return env
```

### 2. TargetSelector (目标选择器)

```python
class TargetSelector:
    """目标选择器"""
    
    SELECTOR_TYPES = {
        "self": SelfSelector,
        "random_enemy": RandomEnemySelector,
        "weakest_target": WeakestTargetSelector,
        "specific_condition": ConditionSelector,
        "all_in_range": RangeSelector
    }
    
    def select(self, selector_config: dict, source: Avatar, world: World) -> list[Avatar]:
        """根据配置选择目标"""
        selector_type = selector_config.get("type", "self")
        selector_class = self.SELECTOR_TYPES.get(selector_type)
        
        if not selector_class:
            raise ValueError(f"未知的选择器类型: {selector_type}")
            
        selector = selector_class(selector_config)
        return selector.select(source, world)
```

### 3. AdvancedEffectProcessor (高级效果处理器)

```python
class AdvancedEffectProcessor:
    """高级效果处理器"""
    
    def __init__(self, script_engine: ScriptEngine, target_selector: TargetSelector):
        self.script_engine = script_engine
        self.target_selector = target_selector
        self.tag_system = TagSystem()
        
    async def process_effect(self, effect_config: dict, source: Avatar, world: World) -> dict:
        """处理高级效果"""
        effect_type = self._get_effect_type(effect_config)
        
        if effect_type == "force_death_target":
            return await self._process_death_effect(effect_config, source, world)
        elif effect_type == "execute_script":
            return await self._process_script_effect(effect_config, source, world)
        elif effect_type == "apply_tag_to_target":
            return await self._process_tag_effect(effect_config, source, world)
        else:
            raise ValueError(f"未知的效果类型: {effect_type}")
    
    async def _process_death_effect(self, config: dict, source: Avatar, world: World) -> dict:
        """处理强制死亡效果"""
        # 1. 选择目标
        targets = self.target_selector.select(config.get("selector", {}), source, world)
        
        # 2. 检查抵抗
        results = []
        for target in targets:
            resistance = self._calculate_resistance(config, source, target)
            if random.random() > resistance:
                # 3. 执行死亡
                await target.die(cause=f"被{source.name}的{config.get('name', '效果')}杀死")
                results.append({"target": target.id, "success": True})
            else:
                # 4. 抵抗处理
                self._handle_resistance(config, source, target)
                results.append({"target": target.id, "success": False, "resisted": True})
        
        return {"effect": "force_death_target", "results": results}
```

## 效果类型定义扩展

### consts.py 扩展

```python
# 新增效果类型
FORCE_DEATH_TARGET = "force_death_target"
"""
强制目标死亡
类型: dict
配置格式:
{
    "selector": {...},      # 目标选择器配置
    "cost": "avatar.hp * 0.1",  # 代价表达式
    "cooldown": 24,         # 冷却时间（月）
    "resistance_formula": "max(0.1, 0.5 - (avatar.level - target.level) * 0.05)"
}
"""

FORCE_ENSLAVE_TARGET = "force_enslave_target"
"""
强制奴役目标
类型: dict
配置格式:
{
    "selector": {...},
    "duration": 36,         # 持续时间（月）
    "cost": "avatar.spirit * 50",
    "on_enslave": {...},    # 奴役成功时的效果
    "on_free": {...}        # 解放时的效果
}
"""

EXECUTE_SCRIPT = "execute_script"
"""
执行脚本
类型: str (脚本代码) 或 dict
配置格式:
"if avatar.luck > 15: target.gender = 'opposite'"
或
{
    "code": "...",
    "async": true,          # 是否异步执行
    "timeout": 5.0          # 超时时间（秒）
}
"""

# 更新 ALL_EFFECTS 列表
ALL_EFFECTS = [
    # ... 现有效果 ...
    
    # 控制类效果
    "force_death_target",
    "force_enslaver_target", 
    "force_change_gender",
    "force_change_goal",
    
    # 脚本类效果
    "execute_script",
    "trigger_event",
    "modify_world_state",
    
    # 标签类效果
    "apply_tag_to_target",
    "remove_tag_from_target",
    "dynamic_tag_effects",
    "tag_condition_effects",
]
```

## 配置格式详细说明

### 1. 目标选择器配置

```json
{
  "selector": {
    "type": "random_enemy",
    "range": 5,
    "max_targets": 1,
    "conditions": [
      "target.is_alive",
      "target.cultivation_progress.level <= avatar.cultivation_progress.level + 10",
      "not target.has_tag('ally')"
    ],
    "weight_formula": "1.0 / (target.battle_strength + 1)"
  }
}
```

### 2. 代价系统配置

```json
{
  "cost": {
    "type": "composite",
    "costs": [
      {
        "type": "hp_percentage",
        "value": 0.2,
        "min": 10,
        "max": 100
      },
      {
        "type": "spirit",
        "value": "avatar.max_spirit * 0.3"
      },
      {
        "type": "lifespan",
        "value": 1
      }
    ],
    "condition": "avatar.hp > 20"  # 生命值低于20时无法使用
  }
}
```

### 3. 抵抗机制配置

```json
{
  "resistance": {
    "base_probability": 0.3,
    "modifiers": [
      {
        "type": "willpower_difference",
        "formula": "(target.willpower - avatar.charisma) * 0.01"
      },
      {
        "type": "realm_difference", 
        "formula": "(target.level - avatar.level) * 0.02"
      },
      {
        "type": "tag_bonus",
        "tag": "mind_control_resistance",
        "value": 0.15
      }
    ],
    "min_probability": 0.05,
    "max_probability": 0.95
  },
  "on_resist": {
    "apply_tag_to_source": ["backlash"],
    "effects": {
      "extra_max_hp": -50,
      "extra_luck": -5
    },
    "cooldown_multiplier": 2.0
  }
}
```

## 脚本API白名单

### 基础API
```python
# 数学函数
abs, round, min, max, sum, len, range, enumerate, zip

# 类型转换
int, float, str, bool, list, dict, tuple, set

# 逻辑运算
all, any, sorted, reversed
```

### 游戏API
```python
# 角色操作
avatar.get_attribute(name)
avatar.set_attribute(name, value)
avatar.add_tag(tag, duration=None)
avatar.remove_tag(tag)
avatar.has_tag(tag)
avatar.get_tags()

# 目标操作  
target.die(cause="")
target.change_gender(new_gender)
target.change_goal(new_goal)
target.enslave_to(master, duration)
target.free_from_slavery()

# 世界操作
world.log_event(description)
world.get_avatar_by_id(id)
world.get_avatars_in_range(x, y, radius)
world.get_current_time()
```

### 工具函数
```python
# 随机数
random.random()      # 0-1随机数
random.randint(a, b) # 整数随机数
random.choice(list)  # 随机选择

# 字符串处理
f"字符串{变量}"      # f-string
str.format()
str.join()

# 字典列表操作
dict.get(key, default)
list.append(item)
list.extend(items)
```

## 效果处理流程

### 1. 效果解析流程
```
原始配置 → load_effect_from_str() → 解析为dict/list
         ↓
条件评估 → _evaluate_conditional_effect() → 过滤满足条件的effect
         ↓
动态值评估 → _evaluate_values() → 计算表达式
         ↓
效果合并 → _merge_effects() → 合并多来源效果
         ↓
高级效果处理 → AdvancedEffectProcessor.process() → 执行控制/脚本效果
```

### 2. 脚本执行流程
```
脚本代码 → 代码验证 → AST分析 + 白名单检查
         ↓
环境准备 → 注入安全API + 上下文变量
         ↓
执行脚本 → 沙箱执行 + 超时控制
         ↓
结果处理 → 结果验证 + 缓存
         ↓
效果应用 → 根据结果修改游戏状态
```

## 性能优化策略

### 1. 缓存策略
```python
class EffectCache:
    """效果缓存"""
    
    def __init__(self):
        # 脚本编译缓存
        self.compiled_scripts = LRUCache(maxsize=50)
        # 脚本结果缓存  
        self.script_results = LRUCache(maxsize=100)
        # 目标选择缓存
        self.target_selections = LRUCache(maxsize=200)
        
    def get_script_key(self, code: str, context_hash: str) -> str:
        """生成脚本缓存键"""
        return f"script:{hash(code)}:{context_hash}"
        
    def get_selection_key(self, config: dict, source_id: str) -> str:
        """生成选择缓存键"""
        return f"select:{hash(json.dumps(config))}:{source_id}"
```

### 2. 批量处理
```python
async def batch_process_effects(effects: list[dict], source: Avatar, world: World):
    """批量处理效果"""
    # 按类型分组
    grouped = defaultdict(list)
    for effect in effects:
        effect_type = get_effect_type(effect)
        grouped[effect_type].append(effect)
    
    # 并行处理同类型效果
    tasks = []
    for effect_type, effect_list in grouped.items():
        if effect_type in PARALLEL_TYPES:
            task = asyncio.create_task(
                process_effect_type_batch(effect_type, effect_list, source, world)
            )
            tasks.append(task)
    
    # 等待所有任务完成
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return merge_results(results)
```

### 3. 懒加载
```python
class LazyEffectEvaluator:
    """懒加载效果评估器"""
    
    def __init__(self, effect_config: dict):
        self.config = effect_config
        self._evaluated = False
        self._result = None
        
    @property
    def result(self):
        if not self._evaluated:
            self._result = self._evaluate()
            self._evaluated = True
        return self._result
    
    def _evaluate(self):
        """实际评估效果"""
        # 只有在需要时才计算
        return evaluate_effect(self.config)
```

## 安全实现细节

### 1. 代码沙箱
```python
class CodeSandbox:
    """代码沙箱"""
    
    def __init__(self):
        self.validator = ASTValidator()
        self.restricted_nodes = {
            ast.Import, ast.ImportFrom,  # 禁止导入
            ast.ClassDef, ast.FunctionDef,  # 禁止定义类/函数
            ast.Lambda,  # 禁止lambda
            ast.Global, ast.Nonlocal,  # 禁止全局/非局部
            ast.Assert,  # 禁止assert
            ast.Delete,  # 禁止del
        }
    
    def validate(self, code: str) -> bool:
        """验证代码安全性"""
        try:
            tree = ast.parse(code)
            return self.validator.validate(tree)
        except SyntaxError:
            return False
    
    async def execute(self, code: str, env: dict) -> Any:
        """在沙箱中执行代码"""
        # 编译代码
        compiled = compile(code, '<script>', 'exec')
        
        # 创建限制环境
        restricted_env = self._create_restricted_env(env)
        
        # 设置超时
        try:
            return await asyncio.wait_for(
                self._execute_in_thread(compiled, restricted_env),
                timeout=5.0
            )
        except asyncio.TimeoutError:
            raise ScriptTimeoutError("脚本执行超时")
```

### 2. AST验证器
```python
class ASTValidator(ast.NodeVisitor):
    """AST节点验证器"""
    
    def __init__(self):
        self.whitelist = APIChecker.get_whitelist()
        self.errors = []
    
    def visit_Call(self, node):
        """检查函数调用"""
        # 检查是否调用了白名单外的函数
        if isinstance(node.func, ast.Name):
            func_name = node.func.id
            if func_name not in self.whitelist:
                self.errors.append(f"禁止调用函数: {func_name}")
        
        self.generic_visit(node)
    
    def visit_Attribute(self, node):
        """检查属性访问"""
        # 检查属性访问链
        full_path = self._get_attribute_path(node)
        if not self._is_attribute_allowed(full_path):
            self.errors.append(f"禁止访问属性: {full_path}")
        
        self.generic_visit(node)
    
    def validate(self, tree) -> bool:
        """验证AST树"""
        self.errors.clear()
        self.visit(tree)
        return len(self.errors) == 0
```

## 测试策略

### 1. 单元测试
```python
class TestAdvancedEffects(unittest.TestCase):
    
    def test_force_death_effect(self):
        """测试强制死亡效果"""
        config = {
            "force_death_target": {
                "selector": {"type": "self"},
                "cost": "avatar.hp * 0.1"
            }
        }
        
        processor = AdvancedEffectProcessor()
        result = asyncio.run(processor.process_effect(config, avatar, world))
        
        self.assertTrue(result["success"])
        self.assertFalse(avatar.is_alive)
    
    def test_script_effect_safety(self):
        """测试脚本效果安全性"""
        malicious_code = """
import os
os.system('rm -rf /')
"""
        
        with self.assertRaises(ScriptValidationError):
            script_engine.execute(malicious_code, {})
```

### 2. 集成测试
```python
class TestEffectIntegration:
    
    async def test_complete_effect_chain(self):
        """测试完整的效果链"""
        # 1. 创建角色和外挂
        avatar = create_avatar()
        goldfinger = Goldfinger(
            effects=[{
                "force_enslave_target": {
                    "selector": {"type": "random_enemy", "range": 3},
                    "duration": 12
                }
            }]
        )
        avatar.goldfinger = goldfinger
        
        # 2. 选择目标
        target = create_enemy_avatar()
        
        # 3. 应用效果
        result = await avatar.apply_effects()
        
        # 4. 验证结果
        assert target.has_tag("enslaved")
        assert target.master_id == avatar.id
```

### 3. 性能测试
```python
class TestEffectPerformance:
    
    def test_script_execution_performance(self):
        """测试脚本执行性能"""
        script_engine = ScriptEngine()
        
        # 测试100次脚本执行
        start_time = time.time()
        for i in range(100):
            script_engine.execute("avatar.hp + target.hp", context)
        end_time = time.time()
        
        avg_time = (end_time - start_time) / 100
        assert avg_time < 0.01  # 平均执行时间小于10ms
```

## 部署与监控

### 1. 监控指标
```python
class EffectMetrics:
    """效果系统监控指标"""
    
    metrics = {
        "script_execution_time": Gauge("effect_script_execution_seconds", "脚本执行时间"),
        "effect_success_rate": Counter("effect_success_total", "效果成功次数"),
        "effect_resist_rate": Counter("effect_resist_total", "效果抵抗次数"),
        "cache_hit_rate": Gauge("effect_cache_hit_ratio", "缓存命中率"),
        "error_count": Counter("effect_errors_total", "错误次数"),
    }
    
    @classmethod
    def record_script_execution(cls, duration: float):
        cls.metrics["script_execution_time"].set(duration)
    
    @classmethod
    def record_effect_result(cls, success: bool, resisted: bool):
        if success:
            cls.metrics["effect_success_rate"].inc()
        if resisted:
            cls.metrics["effect_resist_rate"].inc()
```

### 2. 日志记录
```python
class EffectLogger:
    """效果系统日志记录器"""
    
    logger = logging.getLogger("effect_system")
    
    @classmethod
    def log_effect_application(cls, effect_type: str, source: Avatar, target: Avatar, result: dict):
        """记录效果应用日志"""
        cls.logger.info(
            "效果应用: type=%s, source=%s, target=%s, result=%s",
            effect_type, source.id, target.id, result
        )
    
    @classmethod
    def log_script_execution(cls, code: str, context: dict, result: Any, error: Exception = None):
        """记录脚本执行日志"""
        if error:
            cls.logger.error(
                "脚本执行错误: code=%s, error=%s",
                code[:100], str(error)
            )
        else:
            cls.logger.debug(
                "脚本执行成功: code=%s, result=%s",
                code[:100], result
            )
```

## 故障排除指南

### 常见问题

#### 1. 脚本执行失败
**症状**: `ScriptExecutionError` 或 `ScriptValidationError`
**解决**:
- 检查脚本语法是否正确
- 验证使用的API是否在白名单中
- 检查脚本执行时间是否超时

#### 2. 效果不生效
**症状**: 配置了效果但没有作用
**解决**:
- 检查效果配置格式是否正确
- 验证条件表达式是否满足
- 检查目标选择器是否选择了有效目标
- 查看抵抗机制是否生效

#### 3. 性能问题
**症状**: 游戏卡顿，FPS下降
**解决**:
- 检查是否有大量脚本同时执行
- 验证缓存命中率是否正常
- 检查是否有无限循环脚本
- 考虑增加脚本执行超时时间

### 调试工具
```python
def debug_effect_application(effect_config: dict, avatar: Avatar):
    """调试效果应用"""
    print("=== 效果调试 ===")
    print(f"效果配置: {json.dumps(effect_config, indent=2)}")
    print(f"角色状态: {avatar.get_status_summary()}")
    
    # 逐步执行效果处理
    parsed = load_effect_from_str(effect_config)
    print(f"解析结果: {parsed}")
    
    evaluated = _evaluate_conditional_effect(parsed, avatar)
    print(f"条件评估: {evaluated}")
    
    final = avatar._evaluate_values(evaluated)
    print(f"最终效果: {final}")
```

## 版本迁移指南

### 从旧版本迁移

#### 1. 数据迁移
```python
def migrate_old_effects(old_data: dict) -> dict:
    """迁移旧版本效果数据"""
    new_data = {}
    
    for key, value in old_data.items():
        if key == "effects":
            # 转换旧格式效果
            new_data[key] = convert_effect_format(value)
        elif key == "tags":
            # 迁移标签系统
            new_data[key] = migrate_tags(value)
        else:
            new_data[key] = value
    
    return new_data
```

#### 2. 配置迁移
```python
def migrate_config_files():
    """迁移配置文件"""
    # 迁移功法配置
    migrate_csv_file("static/game_configs/technique.csv", 
                     effect_column="effects",
                     migration_func=migrate_technique_effects)
    
    # 迁移外挂配置
    migrate_csv_file("static/game_configs/goldfinger.csv",
                     effect_column="effects", 
                     migration_func=migrate_goldfinger_effects)
```

## 总结

这个技术实现方案提供了完整的动态效果系统架构，包括：

1. **安全的脚本执行引擎**：沙箱环境 + AST验证
2. **灵活的目标选择器**：多种选择策略 + 条件过滤
3. **强大的效果类型**：控制、脚本、标签三类效果
4. **完善的平衡机制**：代价、冷却、抵抗系统
5. **优秀的性能优化**：缓存、批量处理、懒加载
6. **全面的监控调试**：指标监控 + 日志记录 + 调试工具

通过这个架构，可以实现外挂强制他人死亡、奴役、修改属性等高级动态效果，同时保证系统的安全性、性能和游戏平衡性。