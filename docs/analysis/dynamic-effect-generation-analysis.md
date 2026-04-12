# 动态效果生成系统分析文档

*生成日期: 2026-04-12*
*分析范围: 当前效果系统 + AI生成动态效果的可行性*

## 一、当前效果系统架构分析

### 1.1 效果系统层次结构
```
效果系统 (src/classes/effect/)
├── consts.py              # 效果常量定义 (50+种效果)
├── meta.py               # 效果元数据 (数值范围、参考值)
├── desc.py               # 效果描述 (国际化)
├── process.py            # 效果处理 (解析、评估、合并)
├── mixin.py              # 效果混合类 (动态值评估)
└── __init__.py           # 公共接口导出
```

### 1.2 效果类型分类
| 类别 | 示例效果 | 数值类型 | 动态支持 |
|------|----------|----------|----------|
| **战斗类** | `extra_battle_strength_points` | int | ✅ 条件效果 |
| **修炼类** | `extra_respire_exp` | int/float | ✅ 动态计算 |
| **生存类** | `extra_max_hp` | int | ✅ 表达式 |
| **探索类** | `extra_observation_radius` | int | ✅ 条件效果 |
| **生产类** | `extra_harvest_materials` | int | ⚠️ 静态为主 |
| **经济类** | `extra_item_sell_price_multiplier` | float | ⚠️ 静态为主 |

### 1.3 已实现的动态效果功能

#### 1.3.1 条件效果系统
- **位置**: `src/classes/effect/process.py:_evaluate_conditional_effect`
- **语法支持**:
  ```json
  // 单个条件效果
  {
    "extra_battle_strength_points": 2,
    "when": "avatar.weapon.type == WeaponType.SWORD"
  }
  
  // 多个条件效果数组
  [
    {
      "extra_battle_strength_points": 3,
      "when": "avatar.alignment == Alignment.RIGHTEOUS"
    },
    {
      "extra_max_hp": 50,
      "when": "avatar.cultivation_progress.realm.level >= 3"
    }
  ]
  ```

#### 1.3.2 动态值评估系统
- **位置**: `src/classes/effect/mixin.py:_evaluate_values`
- **语法支持**:
  ```json
  // 显式 eval 表达式
  {
    "extra_max_hp": "eval(avatar.cultivation_progress.realm.level * 20)"
  }
  
  // 隐式 avatar. 表达式
  {
    "extra_respire_exp": "avatar.cultivation_progress.realm.level * 10"
  }
  ```

#### 1.3.3 安全执行上下文
```python
# src/classes/effect/process.py 中的安全上下文
safe_context = {
    "__builtins__": {},
    "avatar": avatar,                    # 受限的avatar对象
    "WeaponType": WeaponType,            # 武器类型枚举
    "Realm": Realm,                      # 境界枚举  
    "Alignment": Alignment,              # 阵营枚举
    # 安全函数
    "any": any, "all": all, "len": len,
    "set": set, "list": list, "max": max, "min": min,
}
```

### 1.4 当前限制分析

#### 1.4.1 LLM生成限制
从 `static/locales/*/templates/custom_content.txt`:
```
3. 不允许使用 when、_desc、eval(...)、avatar.xxx、special_data、legal_actions。
```

**这意味着**:
- LLM生成的内容只能使用静态数值效果
- 禁止使用条件逻辑和动态表达式
- 限制了效果设计的复杂性和创意性

#### 1.4.2 效果类型限制
- **预定义效果集**: `ALL_EFFECTS` 包含约50种固定效果
- **不允许新效果**: 不能创建新的效果键
- **数值类型限制**: 只能是 `int`, `float`, `bool` 类型

## 二、AI生成动态效果的可行性分析

### 2.1 技术可行性评估

#### ✅ **基础设施完备**
1. **条件效果评估器**: 已实现 `_evaluate_conditional_effect`
2. **动态值计算器**: 已实现 `_evaluate_values`
3. **安全沙箱系统**: 已实现受限的 `eval` 环境
4. **效果合并逻辑**: 已实现 `_merge_effects`

#### ✅ **模板系统可扩展**
1. **模板位置**: `static/locales/*/templates/`
2. **模板变量**: 支持动态注入上下文信息
3. **输出格式**: 已支持JSON解析

#### ✅ **效果描述系统**
1. **国际化支持**: `get_effect_desc()` 多语言
2. **文本格式化**: `format_effects_to_text()`
3. **元数据管理**: `EffectPromptMeta` 数值指导

### 2.2 安全性考虑

#### 当前安全措施:
1. **受限的 `__builtins__`**: 清空内置函数
2. **属性白名单**: 只允许访问特定avatar属性
3. **表达式过滤**: 禁止危险函数 (`eval`, `exec`, `compile`)
4. **异常处理**: 评估失败时安全降级

#### 需要增强的安全措施:
1. **递归深度限制**: 防止无限递归
2. **执行时间限制**: 防止长时间计算
3. **内存使用限制**: 防止内存耗尽
4. **访问权限细化**: 更细粒度的属性控制

### 2.3 平衡性考虑

#### 当前数值指导系统:
```python
# src/classes/effect/meta.py 中的数值参考
EFFECT_PROMPT_META = {
    "extra_battle_strength_points": EffectPromptMeta(
        value_type="int",
        example=3,
        references=_refs(
            ("small", "1 to 2"),      # 相当于提升1-2个小境界
            ("medium", "3 to 5"),     # 相当于提升半个大境界  
            ("large", "8+")           # 相当于提升一个大境界
        ),
    ),
    # ... 其他效果
}
```

#### 动态效果平衡挑战:
1. **条件叠加**: 多个条件同时满足时的效果叠加
2. **数值增长曲线**: 动态表达式的数值增长控制
3. **效果冲突**: 相互冲突的效果如何处理
4. **境界相关性**: 效果随境界增长的合理性

## 三、实现方案设计

### 3.1 方案对比

| 方案 | 复杂度 | 安全性 | 创意性 | 实施时间 |
|------|--------|--------|--------|----------|
| **A: 条件效果扩展** | 低 | 高 | 中 | 1-2周 |
| **B: 动态表达式** | 中 | 中 | 高 | 2-3周 |
| **C: 效果脚本语言** | 高 | 低 | 很高 | 4-6周 |

### 3.2 方案A：条件效果扩展（推荐）

#### 3.2.1 模板修改
```txt
# 修改 custom_content.txt，允许条件效果
允许使用的效果格式：
1. 静态数值: {"extra_battle_strength_points": 3}
2. 条件效果: {"extra_battle_strength_points": 5, "when": "avatar.weapon.type == 'SWORD'"}
3. 条件数组: [{"effect1": value1, "when": "condition1"}, {...}]

条件语法限制：
- 变量: avatar.weapon.type, avatar.cultivation_progress.realm, avatar.alignment
- 比较: ==, !=, >, <, >=, <=
- 逻辑: and, or, not
- 函数: any(), all(), len()
```

#### 3.2.2 验证逻辑
```python
def validate_conditional_effect(effect: dict) -> bool:
    """验证条件效果的安全性"""
    allowed_vars = {
        "avatar.weapon.type",
        "avatar.cultivation_progress.realm", 
        "avatar.alignment",
        "avatar.sect.id"
    }
    
    allowed_operators = {"==", "!=", ">", "<", ">=", "<="}
    allowed_functions = {"any", "all", "len", "max", "min"}
    
    # 解析when表达式，检查安全性
    # ...
```

### 3.3 方案B：动态表达式支持

#### 3.3.1 表达式语言设计
```python
# 简化的表达式语法
Expression Grammar:
value ::= number | "avatar." attribute | function_call
attribute ::= "weapon.type" | "cultivation_progress.realm" | "alignment"
function_call ::= function_name "(" arguments ")"
arguments ::= value ("," value)*

# 示例表达式
"avatar.cultivation_progress.realm.level * 10"
"min(avatar.weapon.proficiency * 0.5, 20)"
"avatar.alignment == 'RIGHTEOUS' ? 15 : 5"
```

#### 3.3.2 安全评估器
```python
class SafeExpressionEvaluator:
    """安全表达式评估器"""
    
    def __init__(self):
        self.allowed_functions = {
            "min": min, "max": max, "abs": abs, "round": round,
            "int": int, "float": float, "bool": bool
        }
        
        self.allowed_attributes = {
            "weapon.type", "weapon.proficiency",
            "cultivation_progress.realm", "cultivation_progress.realm.level",
            "alignment", "sect.id"
        }
    
    def evaluate(self, expression: str, avatar) -> Any:
        """安全评估表达式"""
        # 1. 语法解析
        ast = self.parse(expression)
        
        # 2. 安全检查
        self.validate_ast(ast)
        
        # 3. 编译执行
        return self.execute_ast(ast, avatar)
```

### 3.4 方案C：效果脚本语言

#### 3.4.1 脚本语言设计
```python
# 效果脚本示例
effect_script = """
# 剑修专属效果
if avatar.weapon.type == "SWORD":
    extra_battle_strength_points = avatar.weapon.proficiency * 0.2
    
# 境界成长效果  
if avatar.cultivation_progress.realm >= "Foundation":
    extra_max_hp = 100 + (avatar.cultivation_progress.realm.level - 3) * 50
    
# 阵营效果
match avatar.alignment:
    case "RIGHTEOUS":
        extra_fortune_probability = 0.01
    case "EVIL":
        extra_plunder_multiplier = 1.5
"""
```

#### 3.4.2 脚本编译器
```python
class EffectScriptCompiler:
    """效果脚本编译器"""
    
    def compile(self, script: str) -> dict:
        """编译脚本为效果配置"""
        # 1. 词法分析
        tokens = self.lex(script)
        
        # 2. 语法分析
        ast = self.parse(tokens)
        
        # 3. 语义分析
        self.validate_semantics(ast)
        
        # 4. 代码生成
        return self.generate_effects(ast)
```

## 四、实施路线图

### 阶段1：安全性增强（1周）
1. **增强安全沙箱**
   - 添加递归深度限制
   - 添加执行超时机制
   - 细化属性访问控制

2. **审计日志系统**
   - 记录所有动态效果执行
   - 监控异常和错误
   - 性能指标收集

### 阶段2：模板扩展（1周）
1. **修改现有模板**
   - 允许 `when` 条件效果
   - 添加条件语法文档
   - 更新示例和指导

2. **创建新模板**
   - `dynamic_effects.txt` 专门模板
   - 效果设计指导文档
   - 平衡性检查规则

### 阶段3：LLM训练与集成（2周）
1. **提示词工程**
   - 设计动态效果生成提示词
   - 添加数值平衡指导
   - 创建效果设计示例库

2. **LLM微调**
   - 训练效果设计专用模型
   - 平衡性约束学习
   - 风格一致性训练

### 阶段4：测试与优化（1周）
1. **单元测试**
   - 安全性测试
   - 功能测试
   - 边界条件测试

2. **平衡性测试**
   - 数值平衡分析
   - 游戏性测试
   - 玩家反馈收集

3. **性能测试**
   - 执行性能基准
   - 内存使用分析
   - 并发压力测试

## 五、风险评估与缓解

### 5.1 技术风险矩阵
| 风险 | 概率 | 影响 | 缓解措施 | 监控指标 |
|------|------|------|----------|----------|
| 代码注入 | 低 | 高 | 严格沙箱、白名单、代码审查 | 安全异常次数 |
| 性能下降 | 中 | 中 | 缓存、懒评估、复杂度限制 | 平均执行时间 |
| 内存泄漏 | 低 | 高 | 内存限制、定期清理、监控 | 内存使用量 |
| 平衡破坏 | 高 | 高 | 数值范围限制、审核流程 | 效果强度分布 |

### 5.2 游戏设计风险
| 风险 | 症状 | 缓解措施 | 测试方案 |
|------|------|----------|----------|
| 效果过于复杂 | 玩家难以理解 | 效果描述系统、简化设计 | 可用性测试 |
| 数值不平衡 | 某些效果过强 | 数值范围限制、自动平衡 | 平衡性测试 |
| 风格不一致 | 效果不符合世界观 | 风格指南、人工审核 | 一致性评审 |
| 滥用漏洞 | 玩家利用漏洞 | 漏洞奖励计划、快速修复 | 安全测试 |

### 5.3 兼容性考虑
1. **向后兼容**: 确保旧存档能正常加载新效果
2. **向前兼容**: 设计可扩展的效果格式
3. **多版本兼容**: 支持不同游戏版本的效果
4. **模组兼容**: 为模组作者提供API

## 六、预期收益与评估标准

### 6.1 技术收益
| 指标 | 当前 | 目标 | 测量方法 |
|------|------|------|----------|
| 效果多样性 | 50种静态效果 | 1000+动态组合 | 效果组合统计 |
| 创意表达 | 有限 | 丰富 | 设计师满意度 |
| 代码复用 | 低 | 高 | 组件复用率 |
| 维护成本 | 中 | 低 | 每月维护时间 |

### 6.2 游戏体验收益
1. **个性化增强**: 每个角色有独特的效果组合
2. **策略深度**: 基于条件的效果增加策略选择
3. **沉浸感**: 效果与角色背景更贴合
4. **重玩价值**: 每次游戏都有新的效果组合

### 6.3 评估标准
1. **安全性**: 零安全漏洞报告
2. **性能**: 动态效果评估时间 < 10ms
3. **平衡性**: 效果强度分布符合预期曲线
4. **玩家满意度**: >80%玩家喜欢动态效果系统

## 七、附录

### 7.1 相关代码文件
```
核心效果系统:
- src/classes/effect/consts.py              # 效果常量定义
- src/classes/effect/meta.py               # 效果元数据
- src/classes/effect/process.py            # 效果处理逻辑
- src/classes/effect/mixin.py              # 动态评估混合类

模板系统:
- static/locales/*/templates/custom_content.txt  # 自定义内容模板
- static/locales/*/templates/world_lore_*.txt    # 世界观模板

LLM集成:
- src/server/services/custom_content_service.py  # 内容生成服务
- src/utils/llm/client.py                       # LLM客户端
- src/utils/llm/parser.py                       # JSON解析器
```

### 7.2 配置项建议
```yaml
# 建议新增配置项
dynamic_effects:
  enabled: true                    # 启用动态效果
  max_expression_depth: 3          # 最大表达式嵌套深度
  max_execution_time_ms: 100       # 最大执行时间
  allowed_functions:               # 允许的函数列表
    - min
    - max  
    - abs
    - round
  allowed_attributes:              # 允许访问的属性
    - weapon.type
    - weapon.proficiency
    - cultivation_progress.realm
    - alignment
  validation_strict: true          # 严格验证模式
  cache_enabled: true              # 启用缓存
  cache_ttl_seconds: 3600          # 缓存有效期
```

### 7.3 测试用例示例
```python
@pytest.mark.asyncio
async def test_dynamic_effect_generation():
    """测试动态效果生成"""
    
    # 测试条件效果
    conditional_effect = {
        "extra_battle_strength_points": 5,
        "when": "avatar.weapon.type == 'SWORD'"
    }
    
    # 测试动态值效果
    dynamic_value_effect = {
        "extra_max_hp": "eval(avatar.cultivation_progress.realm.level * 20)"
    }
    
    # 测试效果数组
    effect_array = [
        {
            "extra_battle_strength_points": 3,
            "when": "avatar.alignment == 'RIGHTEOUS'"
        },
        {
            "extra_plunder_multiplier": 1.5,
            "when": "avatar.alignment == 'EVIL'"
        }
    ]
    
    # 验证安全性
    assert validate_effect(conditional_effect) == True
    assert validate_effect(dynamic_value_effect) == True
    assert validate_effect_array(effect_array) == True
    
    # 测试实际效果
    avatar = create_test_avatar(weapon_type="SWORD", alignment="RIGHTEOUS")
    result = evaluate_effects(avatar, effect_array)
    
    assert "extra_battle_strength_points" in result
    assert result["extra_battle_strength_points"] == 3
```

### 7.4 部署检查清单
- [ ] 安全性审查通过
- [ ] 单元测试覆盖率 > 90%
- [ ] 集成测试通过
- [ ] 性能测试达标
- [ ] 平衡性测试完成
- [ ] 文档更新完成
- [ ] 配置项文档化
- [ ] 回滚方案验证
- [ ] 监控告警配置
- [ ] 用户通知准备

---

*文档版本: 1.0*
*最后更新: 2026-04-12*
*维护者: AI Assistant*

**关键结论**: 当前系统已具备动态效果的基础设施，通过扩展模板和增强安全性，可以实现AI生成动态效果。推荐采用**渐进式方案**，先从条件效果开始，再逐步支持动态表达式。