# 动态效果系统架构分析

## 概述

本文档分析了当前功法、装备、外挂系统的实现架构，并设计了一个通过添加标签、控制属性、生成脚本来实现更动态效果的扩展架构。目标是为外挂等系统提供强制让其他人死亡、变成性奴、强制修改别人的目标、性别等高级动态效果能力。

## 现有系统分析

### 1. 系统架构概览

#### 主要目录结构
- **功法系统**: `src/classes/technique.py`, `static/game_configs/technique.csv`
- **装备系统**: `src/classes/items/item.py`, `static/game_configs/weapon.csv`, `auxiliary.csv`
- **外挂系统**: `src/classes/goldfinger.py`, `static/game_configs/goldfinger.csv`
- **效果系统**: `src/classes/effect/` 目录

#### 效果来源优先级
1. 宗门 (Sect)
2. 功法 (Technique)
3. 灵根 (Root)
4. 特质 (Persona)
5. 兵器 (Weapon)
6. 辅助装备 (Auxiliary)
7. 灵兽 (Spirit Animal)
8. 天地灵机 (Phenomenon)
9. 丹药 (Elixir)
10. 外挂 (Goldfinger)

### 2. 现有效果类型

#### 战斗相关
- `extra_battle_strength_points`: 额外战斗力点数
- `extra_max_hp`: 额外最大生命值
- `damage_reduction`: 伤害减免
- `realm_suppression_bonus`: 境界压制加成

#### 修炼相关
- `extra_respire_exp`: 额外吐纳经验
- `extra_breakthrough_success_rate`: 额外突破成功率
- `respire_duration_reduction`: 吐纳时长缩减

#### 采集相关
- `extra_harvest_materials`: 额外采集材料数量
- `extra_hunt_materials`: 额外狩猎材料数量

#### 特殊权限
- `legal_actions`: 合法动作列表（如 "DevourPeople": 吞噬生灵）

### 3. 配置格式支持

#### 基础格式
```json
{extra_battle_strength_points: 3}
```

#### 条件效果
```json
[{when: 'avatar.weapon.type == WeaponType.SWORD', extra_battle_strength_points: 3}]
```

#### 动态表达式
```json
{extra_battle_strength_points: 'avatar.weapon.special_data.get("souls", 0) * 0.1'}
```

### 4. 效果合并规则
- **列表类型**: 取并集（去重）
- **数值类型**: 累加
- **其他类型**: 后者覆盖前者
- **动态表达式**: 实时计算

### 5. 现有系统的优点

1. **统一的效果系统**: 所有系统通过统一接口实现功能
2. **动态表达式支持**: 支持 `eval()` 表达式和条件判断
3. **灵活的配置**: 支持条件效果、动态值计算
4. **模块化设计**: 通过混合类和注册表实现高度模块化
5. **数据驱动**: 配置与代码分离，便于修改和扩展

### 6. 现有系统的局限性

1. **效果类型有限**: 主要是数值加成和权限控制
2. **缺乏脚本能力**: 无法执行复杂的逻辑操作
3. **标签系统简单**: 现有的 MetricTag 主要用于追踪，不是动态效果控制
4. **无法影响他人**: 效果只能作用于自身，无法强制影响其他角色
5. **缺乏状态控制**: 无法修改角色的状态、目标、性别等属性

## 新的动态效果架构设计

### 1. 架构设计目标

1. **扩展性**: 支持复杂动态效果，如强制死亡、奴役、属性修改
2. **安全性**: 安全的脚本执行环境，防止恶意代码
3. **兼容性**: 保持与现有系统的向后兼容
4. **性能**: 高效的脚本执行和效果计算
5. **平衡性**: 通过代价、冷却、抵抗机制保持游戏平衡

### 2. 三层扩展架构

#### 第一层：效果类型扩展
在现有 `ALL_EFFECTS` 基础上，新增以下几类效果：

**控制类效果**:
- `force_death_target`: 强制目标死亡
- `force_enslave_target`: 强制奴役目标
- `force_change_gender`: 强制改变性别
- `force_change_goal`: 强制改变目标
- `apply_tag_to_target`: 为目标添加标签
- `remove_tag_from_target`: 移除目标标签

**脚本类效果**:
- `execute_script`: 执行自定义脚本
- `trigger_event`: 触发特定事件
- `modify_world_state`: 修改世界状态

**标签系统增强**:
- `dynamic_tag_effects`: 基于标签的动态效果
- `tag_condition_effects`: 标签条件效果

#### 第二层：脚本执行引擎
创建 `ScriptEngine` 类，支持：
- 安全的 Python 代码执行（沙箱环境）
- 预定义 API 函数（如 `kill_target()`, `enslave_target()`）
- 异步脚本执行
- 脚本结果反馈

#### 第三层：标签管理系统
扩展现有的标签系统：
- **角色标签**: `enslaved`, `mind_controlled`, `gender_changed`, `goal_modified`
- **效果标签**: `lethal`, `control`, `transformative`, `permanent`
- **条件标签**: 基于标签的条件判断

### 3. 目标选择机制

新增目标选择器，支持多种选择策略：
- `self`: 作用于自身
- `random_enemy`: 随机敌人
- `weakest_target`: 最弱目标
- `specific_condition`: 特定条件目标
- `all_in_range`: 范围内所有目标

配置示例：
```json
{
  "force_death_target": {
    "selector": "random_enemy",
    "range": 5,
    "condition": "avatar.battle_strength > target.battle_strength"
  }
}
```

### 4. 安全与平衡机制

#### 权限检查
- 某些效果需要特定权限或条件
- 基于角色属性、境界、功法等限制

#### 抵抗机制
- 目标可以抵抗控制效果
- 抵抗概率基于意志力、境界差等
- 抵抗成功触发反噬效果

#### 代价系统
- 强力效果需要付出代价
- 代价类型：生命值、灵气、寿元、气运
- 动态代价计算

#### 冷却时间
- 限制强力效果的频率
- 基于效果强度的冷却时间
- 可被其他效果减少

### 5. 配置格式扩展

在现有 JSON 效果配置基础上，支持新的语法：

#### 控制效果配置
```json
{
  "force_death_target": {
    "selector": "random_enemy",
    "range": 5,
    "cooldown": 12,
    "cost": "avatar.max_hp * 0.1",
    "resistance_formula": "target.willpower / 100"
  }
}
```

#### 脚本效果配置
```json
{
  "execute_script": """
if avatar.luck > 15:
    target.gender = 'opposite'
    target.add_tag('gender_changed')
    world.log_event(f"{avatar.name} 改变了 {target.name} 的性别")
    return {"success": True, "message": "性别改变成功"}
"""
}
```

#### 标签效果配置
```json
{
  "apply_tag_to_target": ["enslaved", "mind_controlled"],
  "tag_condition_effects": {
    "enslaved": {
      "extra_battle_strength_points": -3,
      "extra_escape_success_rate": -0.5
    }
  }
}
```

### 6. 实现路径

#### 第一阶段：基础扩展（1-2周）
1. 扩展 `src/classes/effect/consts.py` 添加新效果类型
2. 修改 `src/classes/effect/process.py` 支持新效果处理
3. 创建 `src/classes/effect/script_engine.py` 基础框架
4. 添加单元测试覆盖新效果类型

#### 第二阶段：脚本引擎（2-3周）
1. 实现安全的脚本执行环境（基于 `ast` 模块）
2. 添加预定义 API 函数库
3. 实现异步脚本执行和结果缓存
4. 集成到效果系统中

#### 第三阶段：标签系统（1-2周）
1. 扩展标签定义和存储系统
2. 实现标签条件判断逻辑
3. 添加标签相关效果处理
4. 创建标签管理界面（可选）

#### 第四阶段：目标选择（1周）
1. 实现目标选择器框架
2. 集成到效果配置中
3. 添加目标抵抗机制
4. 完善平衡性调整

### 7. 技术挑战与解决方案

#### 安全性问题
- **挑战**: 用户提供的脚本可能包含恶意代码
- **解决方案**: 
  - 使用 `ast` 模块进行代码分析
  - 白名单机制限制可访问的 API
  - 沙箱环境执行脚本
  - 脚本执行时间限制

#### 性能问题
- **挑战**: 大量脚本执行可能影响游戏性能
- **解决方案**:
  - 脚本预编译和缓存
  - LRU 缓存机制
  - 异步执行非关键脚本
  - 批量处理相似脚本

#### 存档兼容性
- **挑战**: 脚本状态需要正确序列化和反序列化
- **解决方案**:
  - 脚本状态保存为纯数据，不保存代码
  - 版本化脚本状态格式
  - 向后兼容的迁移策略

#### 平衡性问题
- **挑战**: 强力效果可能破坏游戏平衡
- **解决方案**:
  - 效果强度分级系统
  - 动态代价和冷却机制
  - 抵抗概率和反噬效果
  - 玩家反馈和平衡性测试

### 8. 示例配置

#### 强力外挂：死亡凝视
```json
{
  "name": "死亡凝视",
  "rarity": "SSR",
  "effects": [{
    "force_death_target": {
      "selector": "weakest_enemy_in_range",
      "range": 5,
      "cooldown": 24,
      "cost": "avatar.max_hp * 0.2",
      "condition": "avatar.cultivation_progress.level >= 30",
      "resistance_formula": "max(0.1, 0.5 - (avatar.level - target.level) * 0.05)"
    }
  }],
  "story_prompt": "若角色拥有'死亡凝视'外挂，请描写其目光所及之处生命凋零的恐怖场景。"
}
```

#### 控制功法：摄魂大法
```json
{
  "name": "摄魂大法",
  "technique_root": "DARK",
  "grade": "UPPER",
  "effects": [{
    "force_enslave_target": {
      "selector": "random_weaker_target",
      "range": 3,
      "duration": 36,
      "cost": "avatar.spirit * 50",
      "resistance_check": "target.willpower < avatar.charisma * 2",
      "on_resist": {
        "apply_tag_to_self": ["backlash"],
        "extra_max_hp": -100
      }
    }
  }, {
    "tag_condition_effects": {
      "enslaved": {
        "extra_battle_strength_points": -5,
        "legal_actions": ["FollowMaster", "ObeyCommand"]
      }
    }
  }]
}
```

#### 脚本效果：因果篡改
```json
{
  "name": "因果篡改",
  "effects": [{
    "execute_script": """
# 安全API调用示例
def modify_causality(avatar, target, world):
    if avatar.luck > 20 and target.luck < 10:
        # 修改目标性别
        old_gender = target.gender
        target.gender = 'female' if target.gender == 'male' else 'male'
        target.add_tag('gender_changed')
        
        # 修改目标目标
        if hasattr(target, 'current_goal'):
            target.current_goal = f"侍奉{avatar.name}"
            target.add_tag('goal_modified')
        
        # 记录事件
        event_desc = f"{avatar.name} 使用因果篡改，将 {target.name} 的性别从 {old_gender} 改为 {target.gender}"
        world.log_event(event_desc)
        
        return {
            "success": True,
            "message": event_desc,
            "tags_applied": ["gender_changed", "goal_modified"]
        }
    else:
        return {
            "success": False,
            "message": "因果之力不足，篡改失败",
            "backlash": True
        }

result = modify_causality(avatar, target, world)
return result
"""
  }]
}
```

### 9. 迁移策略

#### 向后兼容性
1. 现有效果配置完全兼容，无需修改
2. 新效果类型作为扩展，不影响现有功能
3. 旧存档可以安全加载，新效果按默认值处理

#### 渐进式迁移
1. 第一阶段只添加效果类型定义，不实现功能
2. 逐步实现各个组件，分阶段测试
3. 提供配置开关，可选择性启用新特性

#### 测试策略
1. **单元测试**: 覆盖新效果类型、脚本引擎、标签系统
2. **集成测试**: 验证脚本执行、目标选择、效果合并
3. **平衡性测试**: 确保新效果不会破坏游戏平衡
4. **性能测试**: 验证脚本执行性能影响
5. **兼容性测试**: 确保旧功能正常工作

### 10. 预期收益

#### 对游戏玩法
1. **更丰富的效果**: 支持死亡、控制、变形等高级效果
2. **更动态的交互**: 角色间可以产生复杂的影响关系
3. **更深的策略性**: 玩家需要权衡强力效果的代价和风险
4. **更强的叙事能力**: 脚本效果可以生成复杂的故事事件

#### 对开发维护
1. **更好的扩展性**: 新效果类型可以通过配置添加
2. **更高的灵活性**: 脚本系统提供无限的可能性
3. **更清晰的架构**: 三层设计分离关注点
4. **更安全的执行**: 沙箱环境保障系统安全

#### 对玩家体验
1. **更震撼的效果**: 强力外挂和功法带来震撼体验
2. **更个性化的玩法**: 玩家可以创造独特的角色构建
3. **更深的沉浸感**: 动态效果增强游戏世界的真实感
4. **更强的成就感**: 掌握强力效果带来成就感

## 结论

通过三层扩展架构，我们可以在保持现有系统兼容性的前提下，为功法、装备、外挂系统添加强大的动态效果能力。这个架构不仅解决了当前系统的局限性，还为未来的扩展提供了坚实的基础。

关键成功因素：
1. **安全性第一**: 确保脚本执行环境的安全
2. **渐进式实施**: 分阶段实现，降低风险
3. **平衡性设计**: 通过代价、冷却、抵抗机制保持平衡
4. **玩家为中心**: 以增强玩家体验为目标

这个架构设计将为游戏带来革命性的变化，使功法、装备、外挂不再只是简单的数值组合，而是真正能够影响游戏世界和角色命运的强大工具。