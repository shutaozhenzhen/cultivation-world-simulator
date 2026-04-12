# 修仙世界模拟器内容生成系统分析文档

*生成日期: 2026-04-12*
*分析范围: 静态配置系统 + 动态生成系统 + 世界观修改系统*

## 一、静态内容系统（CSV配置）

### 1.1 数据来源与结构
- **位置**: `static/game_configs/*.csv`
- **格式**: CSV文件，包含ID、名称、描述、效果等字段
- **加载时机**: 游戏启动时加载到内存全局索引
- **主要数据表**:

| 文件 | 条目数 | 内容 | ID范围 | 关键字段 |
|------|--------|------|--------|----------|
| `sect.csv` | 14 | 宗门信息 | 1-14 | id, name, desc, alignment, effects |
| `technique.csv` | ~55 | 功法信息 | 1-55 | id, name, desc, attribute, grade, effects |
| `weapon.csv` | ~30 | 兵器信息 | 101-130 | id, name, desc, weapon_type, realm, effects |
| `auxiliary.csv` | ~20 | 辅助装备 | 201-220 | id, name, desc, realm, effects |
| `city_region.csv` | 7 | 城市区域 | - | id, name, desc |
| `normal_region.csv` | ~20 | 普通区域 | - | id, name, desc |
| `cultivate_region.csv` | ~20 | 修炼区域 | - | id, name, desc |

### 1.2 内存索引结构
```python
# 全局索引（src/classes/ 下各模块）
sects_by_id: dict[int, Sect]           # ID → 宗门对象
sects_by_name: dict[str, Sect]         # 名称 → 宗门对象
techniques_by_id: dict[int, Technique] # ID → 功法对象
techniques_by_name: dict[str, Technique] # 名称 → 功法对象
weapons_by_id: dict[int, Weapon]       # ID → 兵器对象
weapons_by_name: dict[str, Weapon]     # 名称 → 兵器对象
auxiliaries_by_id: dict[int, Auxiliary] # ID → 辅助装备对象
auxiliaries_by_name: dict[str, Auxiliary] # 名称 → 辅助装备对象
```

### 1.3 世界观修改机制
- **修改时机**: 游戏开局时一次性应用（`src/server/init_flow.py`）
- **修改范围**: 只修改`name`和`desc`字段，不修改效果、数值等核心属性
- **快照保存**: `world_lore_snapshot`保存修改状态（`src/classes/world_lore_snapshot.py`）
- **存档集成**: 快照随存档保存，读档时重新应用
- **模板系统**: 使用`static/locales/*/templates/world_lore_*.txt`模板

### 1.4 当前实现问题
1. **Token消耗大**: 所有CSV数据作为prompt输入给LLM
2. **响应可能截断**: JSON响应可能被LLM截断，导致解析失败
3. **初始化时间长**: 需要等待所有LLM调用完成（3个并行任务）
4. **资源浪费**: 很多修改可能永远不会被玩家看到

## 二、动态内容生成系统（LLM驱动）

### 2.1 自主创作系统
- **位置**: `src/systems/autonomous_custom_content_service.py`
- **触发概率**: 每月0.1%（`autonomous_creation_probability: 0.001`）
- **生成内容**: 功法（technique）、兵器（weapon）、辅助装备（auxiliary）三选一
- **调用阶段**: 模拟器第13阶段（`phase_autonomous_custom_creation`）
- **调用位置**: `src/sim/simulator_engine/phases/world.py:114`

### 2.2 生成流程
```mermaid
graph TD
    A[每月检查触发] --> B{概率0.1%?}
    B -->|是| C[随机选择类别]
    B -->|否| Z[结束]
    C --> D[构建用户提示词]
    D --> E[调用LLM生成草稿]
    E --> F[验证并创建实际物品]
    F --> G[注册到自定义内容注册表]
    G --> H[应用到角色]
    H --> I[生成事件日志]
    I --> J[可选:生成小故事]
```

### 2.3 自定义内容注册表
- **位置**: `src/classes/custom_content.py`
- **ID分配策略**:
  ```
  功法（technique）: 900001+
  兵器（weapon）: 910001+ 
  辅助装备（auxiliary）: 920001+
  外挂（goldfinger）: 930001+
  ```
- **核心功能**:
  - `allocate_id()`: 分配唯一ID
  - `register_*()`: 注册到全局索引
  - `to_save_dict()`: 序列化存档
  - `load_from_dict()`: 反序列化读档
  - `reset()`: 清理所有自定义内容

### 2.4 LLM集成细节
- **模板**: `static/locales/*/templates/custom_content.txt`
- **参考数据**: 提供8个同类物品作为参考（`build_reference_items_text()`）
- **效果系统**: 支持50+种游戏效果（`extra_battle_strength_points`等）
- **验证机制**: 效果键值验证、数值类型检查（`validate_custom_effects()`）
- **服务调用**: `src/server/services/custom_content_service.py`

## 三、世界观修改系统深度分析

### 3.1 当前实现架构
```python
# src/classes/world_lore.py
class WorldLoreManager:
    async def apply_world_lore(self, lore_text: str) -> None:
        tasks = [
            self._create_task("map", "world_lore_map.txt", ...),    # 区域修改
            self._create_task("sect", "world_lore_sect.txt", ...),  # 宗门修改  
            self._create_task("item", "world_lore_item.txt", ...),  # 物品修改
        ]
        await asyncio.gather(*tasks)  # 并行执行
```

### 3.2 数据规模估算
| 类别 | 条目数 | 平均描述长度 | 总字符数 | 备注 |
|------|--------|--------------|----------|------|
| 宗门 | 14 | 200字 | ~2,800 | 描述较详细 |
| 功法 | 55 | 50字 | ~2,750 | 基础描述 |
| 兵器 | 30 | 50字 | ~1,500 | 基础描述 |
| 辅助装备 | 20 | 50字 | ~1,000 | 基础描述 |
| 城市区域 | 7 | 100字 | ~700 | 中等描述 |
| 普通区域 | 20 | 100字 | ~2,000 | 中等描述 |
| 修炼区域 | 20 | 100字 | ~2,000 | 中等描述 |
| **总计** | **166** | - | **~12,750** | 不含CSV元数据 |

### 3.3 模板系统分析
- **world_lore_map.txt**: 修改区域信息（城市、普通、修炼区域）
- **world_lore_sect.txt**: 修改宗门及宗门区域信息
- **world_lore_item.txt**: 修改功法、兵器、辅助装备信息
- **输出格式**: 统一JSON格式，包含`thinking`分析和修改字典

## 四、静态与动态系统对比分析

### 4.1 架构对比表
| 维度 | 静态系统 | 动态系统 |
|------|----------|----------|
| **数据来源** | CSV配置文件 | LLM实时生成 |
| **ID范围** | 1-99999 | 900000+ |
| **修改时机** | 开局时一次性 | 游戏过程中按需 |
| **世界观集成** | 开局时批量修改 | 生成时考虑世界观 |
| **性能影响** | 初始化时一次性 | 运行时零星调用 |
| **存档需求** | 需要快照保存 | 需要序列化自定义内容 |
| **一致性** | 全局一致 | 按需生成，可能不一致 |
| **可预测性** | 完全可预测 | 有一定随机性 |

### 4.2 内容生命周期对比
```
静态内容生命周期:
CSV加载 → 内存对象 → [开局世界观修改] → 游戏使用 → 存档快照 → 读档恢复
      ↓
    ID范围: 1-99999

动态内容生命周期:
LLM生成 → 注册表注册 → 游戏使用 → 存档序列化 → 读档反序列化
      ↓
    ID范围: 900000+
```

### 4.3 系统交互关系图
```mermaid
graph TB
    subgraph "静态系统"
        A[CSV配置文件] --> B[全局索引加载]
        B --> C[游戏运行时使用]
        C --> D[世界观批量修改]
        D --> E[快照保存]
        E --> F[存档文件]
    end
    
    subgraph "动态系统" 
        G[LLM服务] --> H[自定义内容生成]
        H --> I[注册表注册]
        I --> J[游戏运行时使用]
        J --> K[序列化存档]
        K --> F
    end
    
    subgraph "世界观系统"
        L[用户输入世界观] --> M[WorldLoreManager]
        M --> D
        M -.->|按需集成| H
    end
    
    F --> N[读档恢复]
    N --> O[静态快照恢复]
    N --> P[动态内容反序列化]
```

## 五、按需世界观修改方案设计

### 5.1 问题分析与目标
**当前问题**:
1. Token消耗过大（~12K字符/次）
2. 初始化等待时间长
3. 很多修改不会被实际使用
4. JSON响应可能被截断

**设计目标**:
1. 减少80%以上的Token使用
2. 将初始化时间减少到1/3
3. 保持修改质量一致性
4. 支持渐进式加载

### 5.2 混合策略设计
```python
# 分层处理策略
1. 关键条目预修改（20%）- 开局时立即修改
   - 所有宗门（14个）
   - 主要区域（10个）
   - 核心功法（10个）

2. 次要条目按需修改（60%）- 首次使用时修改
   - 剩余功法（45个）
   - 兵器装备（50个）
   - 次要区域（40个）

3. 边缘条目忽略修改（20%）- 可能不需要
   - 材料、植物等非叙事内容
```

### 5.3 技术实现方案

#### 方案A：动态生成时集成（最小改动）
```python
# 修改现有的动态生成流程
# 文件: src/server/services/custom_content_service.py

async def generate_custom_content_draft_with_lore(
    category: CustomCategory, 
    realm: Realm | None, 
    user_prompt: str,
    world_lore_text: str = ""
) -> dict[str, Any]:
    """集成世界观的动态内容生成"""
    
    # 基础提示词
    prompt = str(user_prompt or "").strip()
    
    # 集成世界观（如果提供）
    if world_lore_text:
        prompt = f"{prompt}\n\n世界观背景（请在设计时考虑此背景）:\n{world_lore_text}"
    
    # 原有生成逻辑
    return await generate_custom_content_draft(category, realm, prompt)
```

#### 方案B：按需修改现有内容（推荐）
```python
# 新文件: src/systems/lazy_world_lore_modifier.py

class LazyWorldLoreModifier:
    """按需世界观修改管理器"""
    
    def __init__(self, world_lore_text: str):
        self.world_lore_text = world_lore_text
        self.modified_cache: dict[str, dict] = {}  # 缓存已修改项
        self.pending_modifications: dict[str, asyncio.Task] = {}  # 进行中的修改任务
        
    async def get_modified_item(self, item_id: int, item_type: str) -> dict:
        """获取修改后的物品属性"""
        cache_key = f"{item_type}_{item_id}"
        
        # 1. 检查缓存
        if cache_key in self.modified_cache:
            return self.modified_cache[cache_key]
        
        # 2. 检查是否正在修改中
        if cache_key in self.pending_modifications:
            return await self.pending_modifications[cache_key]
        
        # 3. 创建新的修改任务
        task = asyncio.create_task(
            self._generate_single_modification(item_id, item_type)
        )
        self.pending_modifications[cache_key] = task
        
        try:
            modification = await task
            self.modified_cache[cache_key] = modification
            return modification
        finally:
            self.pending_modifications.pop(cache_key, None)
    
    async def _generate_single_modification(self, item_id: int, item_type: str) -> dict:
        """为单个物品生成修改"""
        # 获取物品原始信息
        item_info = self._get_item_info(item_id, item_type)
        
        # 构建提示词
        prompt = f"""
        世界观背景：{self.world_lore_text}
        
        需要修改的{item_type}原始信息：
        {item_info}
        
        请根据世界观修改这个{item_type}的name和desc。
        要求：
        1. 保持原有风格和定位
        2. 与世界观逻辑一致
        3. 描述控制在100-150字
        
        返回JSON格式：{{"name": "新名称", "desc": "新描述"}}
        """
        
        # 调用LLM（使用小模型或快速模式）
        return await call_llm_json(prompt, mode=LLMMode.FAST)
```

#### 方案C：预计算+按需扩展（最复杂但最优）
```python
# 混合方案：开局预计算 + 运行时按需扩展

class HybridWorldLoreManager:
    """混合世界观管理器"""
    
    async def apply_world_lore(self, lore_text: str) -> None:
        # 阶段1: 预计算关键修改（低token）
        change_summary = await self._compute_change_summary(lore_text)
        # 返回: {"key_sects": [1,3,5], "key_techniques": [10,15], ...}
        
        # 阶段2: 立即修改关键条目
        await self._apply_key_changes(change_summary, lore_text)
        
        # 阶段3: 注册按需修改处理器
        self.lazy_modifiers = {
            'sect': LazySectModifier(lore_text, change_summary),
            'technique': LazyTechniqueModifier(lore_text, change_summary),
            'region': LazyRegionModifier(lore_text, change_summary),
        }
    
    async def _compute_change_summary(self, lore_text: str) -> dict:
        """计算需要修改的关键条目（低token消耗）"""
        prompt = f"""
        世界观：{lore_text}
        
        请分析这个世界观中，哪些条目最需要修改？
        返回JSON格式：{{
            "key_sects": [1, 3, 5],      # 最相关的宗门ID（最多5个）
            "key_techniques": [10, 15],  # 最相关的功法ID（最多10个）
            "key_regions": [101, 205]    # 最相关的区域ID（最多10个）
        }}
        
        选择标准：
        1. 与世界观主题直接相关
        2. 玩家可能早期接触
        3. 对游戏叙事影响大
        """
        return await call_llm_json(prompt, mode=LLMMode.FAST)
```

### 5.4 集成到现有系统

#### 5.4.1 物品获取逻辑修改
```python
# 修改现有的物品获取函数
def get_sect_with_lore(sect_id: int, world) -> Sect:
    """获取宗门（集成世界观修改）"""
    sect = sects_by_id.get(sect_id)
    if not sect:
        return None
    
    # 检查是否有世界观修改
    if world.world_lore.text and world.lore_manager:
        modified = world.lore_manager.get_modified_sect(sect_id)
        if modified:
            # 返回修改后的副本（不修改原对象）
            return sect.copy_with_modifications(modified)
    
    return sect
```

#### 5.4.2 动态生成集成
```python
# 修改自主创作系统
# src/systems/autonomous_custom_content_service.py

class AutonomousCustomContentService:
    @classmethod
    async def try_create_events(cls, avatar: Avatar, world) -> list[Event]:
        # ... 原有逻辑
        
        # 集成世界观到生成过程
        user_prompt = cls._build_user_prompt(avatar, category)
        
        # 添加世界观上下文
        if world.world_lore.text:
            user_prompt = f"{user_prompt}\n\n世界观背景：{world.world_lore.text}"
        
        # ... 后续生成逻辑
```

### 5.5 性能优化策略

#### 5.5.1 智能缓存设计
```python
class SmartLoreCache:
    """智能世界观修改缓存"""
    
    def __init__(self, max_size: int = 100):
        self.cache: OrderedDict[str, dict] = OrderedDict()
        self.max_size = max_size
        self.hit_count: dict[str, int] = {}
        
    def get(self, key: str) -> Optional[dict]:
        """获取缓存项，更新访问频率"""
        if key in self.cache:
            # 更新访问频率
            self.hit_count[key] = self.hit_count.get(key, 0) + 1
            # 移动到最近使用位置
            self.cache.move_to_end(key)
            return self.cache[key]
        return None
    
    def put(self, key: str, value: dict):
        """添加缓存项，执行LRU清理"""
        if len(self.cache) >= self.max_size:
            # 移除最不常用的项
            oldest = next(iter(self.cache))
            self.cache.pop(oldest)
            self.hit_count.pop(oldest, None)
        
        self.cache[key] = value
        self.hit_count[key] = 0
```

#### 5.5.2 批量处理优化
```python
async def batch_modify_related_items(item_ids: list[int], item_type: str, lore_text: str):
    """批量修改相关物品（减少LLM调用次数）"""
    
    # 分组处理（每5个一组）
    batch_size = 5
    batches = [item_ids[i:i+batch_size] for i in range(0, len(item_ids), batch_size)]
    
    all_modifications = {}
    
    for batch in batches:
        # 构建批量提示词
        batch_info = self._get_batch_item_info(batch, item_type)
        prompt = f"""
        世界观：{lore_text}
        
        需要批量修改的{item_type}列表：
        {batch_info}
        
        请为每个物品生成修改后的name和desc。
        返回JSON格式：{{
            "1": {{"name": "...", "desc": "..."}},
            "2": {{"name": "...", "desc": "..."}}
        }}
        """
        
        modifications = await call_llm_json(prompt)
        all_modifications.update(modifications)
    
    return all_modifications
```

#### 5.5.3 预测性预加载
```python
class PredictivePreloader:
    """预测性预加载管理器"""
    
    def predict_upcoming_items(self, avatar: Avatar, world) -> list[tuple[str, int]]:
        """预测接下来可能需要的物品"""
        predictions = []
        
        # 1. 基于当前位置预测区域
        current_region = world.map.get_region(avatar.position)
        if current_region:
            # 预测相邻区域
            adjacent_regions = world.map.get_adjacent_regions(current_region.id)
            predictions.extend([('region', r.id) for r in adjacent_regions])
        
        # 2. 基于宗门预测功法
        if avatar.sect:
            sect_techniques = get_sect_techniques(avatar.sect.id)
            predictions.extend([('technique', t.id) for t in sect_techniques[:3]])
        
        # 3. 基于装备预测相关物品
        if avatar.weapon:
            # 预测同类型兵器
            same_type_weapons = get_weapons_by_type(avatar.weapon.weapon_type)
            predictions.extend([('weapon', w.id) for w in same_type_weapons[:2]])
        
        return predictions
    
    async def preload_predictions(self, predictions: list[tuple[str, int]], lore_manager):
        """预加载预测的物品修改"""
        tasks = []
        for item_type, item_id in predictions:
            # 异步预加载（不阻塞）
            task = asyncio.create_task(
                lore_manager.get_modified_item(item_id, item_type)
            )
            tasks.append(task)
        
        # 不等待完成，后台运行
        asyncio.gather(*tasks, return_exceptions=True)
```

### 5.6 实施路线图

#### 阶段1：基础框架（1-2周）
1. 创建按需修改管理器接口（`LazyWorldLoreModifier`）
2. 实现基础缓存机制（`SmartLoreCache`）
3. 集成到现有物品获取逻辑
4. 基础测试用例

#### 阶段2：关键条目优化（1周）
1. 识别并预修改关键条目（前20%）
2. 实现按需修改处理器
3. 添加监控和日志系统
4. 性能基准测试

#### 阶段3：完整集成（1-2周）
1. 集成到动态生成系统
2. 实现存档/读档支持
3. 添加配置选项（缓存大小、预加载开关等）
4. 端到端测试

#### 阶段4：高级功能（可选，1-2周）
1. 预测性预加载系统
2. 用户行为分析优化
3. 自适应缓存策略
4. A/B测试框架

### 5.7 监控与调试

#### 5.7.1 监控指标
```python
class LoreModificationMetrics:
    """世界观修改监控指标"""
    
    def __init__(self):
        self.llm_calls = 0
        self.cache_hits = 0
        self.cache_misses = 0
        self.avg_response_time = 0.0
        self.modification_counts = defaultdict(int)
        
    def log_llm_call(self, duration: float):
        self.llm_calls += 1
        # 更新平均响应时间
        self.avg_response_time = (
            (self.avg_response_time * (self.llm_calls - 1) + duration) / self.llm_calls
        )
    
    def log_cache_hit(self):
        self.cache_hits += 1
    
    def log_cache_miss(self):
        self.cache_misses += 1
    
    def log_modification(self, item_type: str):
        self.modification_counts[item_type] += 1
    
    def get_cache_hit_rate(self) -> float:
        total = self.cache_hits + self.cache_misses
        return self.cache_hits / total if total > 0 else 0.0
```

#### 5.7.2 调试工具
```python
def debug_lore_modifications(world) -> dict:
    """调试世界观修改状态"""
    if not hasattr(world, 'lore_manager'):
        return {"error": "No lore manager found"}
    
    manager = world.lore_manager
    return {
        "world_lore_text": world.world_lore.text[:100] + "..." if world.world_lore.text else "",
        "cache_size": len(manager.cache) if hasattr(manager, 'cache') else 0,
        "pending_tasks": len(manager.pending_modifications) if hasattr(manager, 'pending_modifications') else 0,
        "modification_counts": manager.metrics.modification_counts if hasattr(manager, 'metrics') else {},
        "cache_hit_rate": manager.metrics.get_cache_hit_rate() if hasattr(manager, 'metrics') else 0.0,
        "avg_response_time": manager.metrics.avg_response_time if hasattr(manager, 'metrics') else 0.0,
    }
```

## 六、风险评估与缓解策略

### 6.1 技术风险矩阵
| 风险 | 概率 | 影响 | 缓解措施 | 监控指标 |
|------|------|------|----------|----------|
| LLM响应延迟 | 中 | 中 | 异步处理、超时机制、降级方案 | 平均响应时间、超时率 |
| JSON解析失败 | 低 | 中 | 增强解析器、重试逻辑、本地修复 | 解析失败率、重试次数 |
| 缓存不一致 | 低 | 高 | 版本控制、校验机制、定期清理 | 缓存一致性检查 |
| 内存泄漏 | 低 | 高 | 内存监控、自动清理、大小限制 | 内存使用量、缓存项数 |
| 并发冲突 | 中 | 低 | 锁机制、任务去重、幂等设计 | 并发冲突次数 |

### 6.2 用户体验风险
| 风险 | 症状 | 缓解措施 | 测试方案 |
|------|------|----------|----------|
| 首次访问延迟 | 物品加载慢 | 进度提示、后台预加载、占位符 | 加载时间测试 |
| 修改不一致 | 风格不统一 | 统一风格指南、LLM约束、后处理 | 人工审核样本 |
| 性能抖动 | 游戏卡顿 | 平滑处理、资源限制、优先级调度 | 帧率监控 |
| 内容重复 | 相似修改多 | 去重算法、多样性约束 | 相似度分析 |

### 6.3 兼容性考虑
1. **向后兼容**: 确保旧存档能正常加载，新增字段可选
2. **向前兼容**: 设计可扩展的修改格式，版本号控制
3. **配置兼容**: 支持不同LLM模型的token限制，自适应调整
4. **多语言兼容**: 保持i18n支持，模板系统兼容

### 6.4 回滚策略
1. **功能开关**: 配置项控制按需修改的启用/禁用
2. **渐进式发布**: 先在小范围测试，逐步扩大
3. **A/B测试**: 对比新旧方案的效果
4. **快速回滚**: 一键切换回原有批量修改方案

## 七、预期收益与评估标准

### 7.1 性能改进目标
| 指标 | 当前 | 目标 | 测量方法 |
|------|------|------|----------|
| Token使用量 | ~12K/次 | ~2K/次（减少83%） | LLM调用日志 |
| 初始化时间 | 3-5秒 | 1-2秒（减少60%） | 时间戳记录 |
| 内存占用 | 中等 | 增加<10% | 内存监控 |
| 缓存命中率 | 0% | >70% | 缓存统计 |

### 7.2 用户体验目标
1. **初始化更快**: 玩家等待时间减少60%以上
2. **响应更及时**: 按需修改平均延迟<500ms
3. **内容更相关**: 修改质量评分>4/5（人工评估）
4. **一致性保持**: 风格一致性评分>4/5

### 7.3 技术债务控制
1. **代码复杂度**: 新增代码<1000行
2. **测试覆盖率**: >80%的新增代码
3. **文档完整性**: 所有公共API有文档
4. **维护成本**: 新增维护工作量<2小时/月

## 八、附录

### 8.1 相关文件路径
```
静态系统:
- static/game_configs/*.csv                    # 配置文件
- src/classes/core/sect.py                     # 宗门类
- src/classes/technique.py                     # 功法类  
- src/classes/items/weapon.py                  # 兵器类
- src/classes/items/auxiliary.py               # 辅助装备类

动态系统:
- src/systems/autonomous_custom_content_service.py  # 自主创作
- src/classes/custom_content.py                # 自定义内容注册表
- src/server/services/custom_content_service.py # 内容生成服务

世界观系统:
- src/classes/world_lore.py                    # 世界观管理器
- src/classes/world_lore_snapshot.py           # 世界观快照
- static/locales/*/templates/world_lore_*.txt  # 模板文件

模拟器集成:
- src/sim/simulator_engine/phases/world.py     # 阶段调用
- src/sim/simulator_engine/simulator.py        # 模拟器主循环
```

### 8.2 关键配置项
```yaml
# 建议新增配置项
world_lore:
  lazy_modification_enabled: true      # 启用按需修改
  preload_key_items: true             # 预加载关键条目
  cache_size: 100                     # 缓存大小
  batch_size: 5                       # 批量处理大小
  preload_predictions: true           # 启用预测性预加载
  max_concurrent_llm_calls: 3         # 最大并发LLM调用
  timeout_seconds: 30                 # LLM调用超时
  fallback_to_original: true          # 失败时回退到原始内容
```

### 8.3 测试用例示例
```python
@pytest.mark.asyncio
async def test_lazy_world_lore_modifier():
    """测试按需世界观修改器"""
    lore_text = "这是一个宗门林立、正邪对峙的修仙世界。"
    modifier = LazyWorldLoreModifier(lore_text)
    
    # 测试缓存功能
    modification1 = await modifier.get_modified_item(1, "sect")
    modification2 = await modifier.get_modified_item(1, "sect")
    
    # 应该从缓存获取
    assert modification1 == modification2
    
    # 测试修改内容格式
    assert "name" in modification1
    assert "desc" in modification1
    assert isinstance(modification1["name"], str)
    assert isinstance(modification1["desc"], str)
    
    # 测试并发安全
    tasks = [modifier.get_modified_item(i, "sect") for i in range(1, 6)]
    results = await asyncio.gather(*tasks)
    assert len(results) == 5
```

### 8.4 部署检查清单
- [ ] 代码审查通过
- [ ] 单元测试通过率>90%
- [ ] 集成测试通过
- [ ] 性能测试达标
- [ ] 文档更新完成
- [ ] 配置项文档化
- [ ] 回滚方案验证
- [ ] 监控告警配置
- [ ] 用户通知准备（如需要）

---

*文档版本: 1.0*
*最后更新: 2026-04-12*
*维护者: AI Assistant*