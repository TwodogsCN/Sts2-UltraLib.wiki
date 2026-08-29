# UltraLib Error Trainer（错误内容生成体系）

[English](Error-Trainer) · [中文](Error-Trainer.zh-CN)

**`Base/ErrorTrainer`** 是 UltraLib 的**随机错误内容生成体系**：以「条件 + 效果」词条为单位，随机组合出带有随机效果、随机卡面、乱码标题/描述、随机类型、品质与费用的错误卡牌（Error Card）。同一套词条体系未来可复用于错误遗物（Error Relic）与错误能力（Error Power）。

---

## 1. 目录结构

```
Base/ErrorTrainer/
├─ ErrorTag.cs              # 作用域标签（Card / Relic / Power）
├─ ErrorCombo.cs            # 词条组合（1~5 个词条 + 存档序列化）
├─ ErrorKey.cs              # 单个词条（条件 + 效果 + 每卡随机值 + 固定牌）
├─ ErrorRegistry.cs         # 条件/效果注册表（按 Id 索引）
├─ ErrorComboGenerator.cs   # 随机组合生成器（按 Tag 过滤 + 固定牌选择）
├─ IErrorCondition.cs       # 条件接口（判定 + 值范围 + 抽到时触发标记）
├─ IErrorEffect.cs          # 效果接口（执行 + 值范围 + CardPlay 透传）
├─ IAutoPlayCardEffect.cs   # 标记接口：自动打出指定类型的固定牌
├─ IGenerateCardEffect.cs   # 标记接口：生成固定牌到手牌（SelectFixedCardId 自定义选牌）
├─ ErrorCard/               # 错误卡牌专属
│  ├─ ErrorCardModel.cs     # 卡模型（CustomPortrait、生成文本、存档字段）
│  ├─ ErrorCardFactory.cs   # 生成入口（战斗内/战斗外）
│  ├─ ErrorArtGenerator.cs  # 卡面拼贴（切分 + 区域 + 调色，种子重建）
│  ├─ ErrorTextGenerator.cs # 标题/描述乱码生成
│  ├─ ErrorTextPatch.cs     # 描述显示 Hook（BaseLib DescriptionOverrides）
│  └─ ErrorComboVar.cs      # 绑定组合的动态变量
└─ Samples/
   ├─ Conditions/           # 内置示例条件
   └─ Effects/              # 内置示例效果（每文件一个密封类）
```

## 2. 词条系统（条件 + 效果）

每张 Error Card 携带 **1~5 个独立词条**。每个词条 = 一个条件 + 一个效果，独立判定、独立执行：

```
key = (condition, effect)
  condition.MatchesWithValue(player, card, value)  →  effect.ApplyWithValue(ctx, player, card, value, cardPlay)
```

- 条件为 `null` 时恒满足。
- **事件型条件**：实现 `TriggersOnDraw => true`，卡牌被抽到瞬间（`AfterCardDrawn` Hook）立即执行效果，而非打出时；抽到时触发的词条 `cardPlay` 为 null。

## 3. 内置条件（5 个）

| Id | 行为 | 值范围 |
|----|------|--------|
| `always_true` | 恒满足 | — |
| `hp_below` | 玩家生命比例 ≤ 值 | 0.25~0.75 |
| `energy_below` | 玩家能量 ≤ 值 | 0~3 |
| `when_drawn` | 抽到时立即触发（`TriggersOnDraw`） | — |
| `lose_hp` | 代价型：先失去值点生命，随后恒满足 | 1~8 |

## 4. 内置效果（45 个）

**伤害 / 攻击**
| Id | 效果 | 范围 |
|----|------|------|
| `damage_random` | 随机敌人受到伤害 | 3~15 |
| `attack_random` | 随机敌人攻击（带动画） | 3~30 |
| `attack_all` | 全体敌人攻击 | 3~30 |
| `osty_damage_all` | 奥斯提对全体敌人伤害（Osty 缺失/死亡时跳过） | 1~40 |

**防御 / 生命 / 能量**
| Id | 效果 | 范围 |
|----|------|------|
| `block_gain` | 获得格挡 | 4~18 |
| `heal` | 治疗 | 1~10 |
| `gain_max_hp` | 最大生命 | 1~7 |
| `lose_hp_effect` | 失去生命 | 1~5 |
| `gain_energy` | 获得能量 | 1~5 |
| `exhaust_hand` | 消耗手牌 | 1~3 |

**属性（永久）**
| Id | 效果 | 范围 |
|----|------|------|
| `gain_strength` | 力量（负=失去） | -4~6 |
| `gain_dexterity` | 敏捷（负=失去） | -4~6 |
| `gain_focus` | 集中（负=失去） | -4~6 |
| `gain_thorns` | 荆棘 | 2~7 |
| `gain_orb_slot` | 充能球槽 | 1~4 |

**临时（本回合，回合结束失去/回补）**
| Id | 效果 | 范围 |
|----|------|------|
| `gain_temp_strength` | 临时力量（负=失去） | -5~15 |
| `gain_temp_dexterity` | 临时敏捷 | 1~15 |
| `gain_temp_focus` | 临时集中（负=失去） | -5~15 |

**下回合生效**
| Id | 效果 | 范围 |
|----|------|------|
| `block_next_turn` | 下回合格挡 | 1~20 |
| `draw_next_turn` | 下回合抽牌 | 1~5 |
| `energy_next_turn` | 下回合能量 | 1~5 |
| `star_next_turn` | 下回合辉星 | 1~10 |

**敌人负面（随机单个 / 全体）**
| Id | 效果 | 范围 |
|----|------|------|
| `poison_random` / `poison_all` | 中毒 | 1~20 / 1~15 |
| `doom_random` / `doom_all` | 灾厄 | 1~40 / 1~30 |
| `vulnerable_random` / `vulnerable_all` | 易伤 | 1~7 / 1~5 |
| `weak_random` / `weak_all` | 虚弱 | 1~7 / 1~5 |

**生成类（牌 / 药水）**
| Id | 效果 | 范围 |
|----|------|------|
| `generate_token_card` | 从 Token 卡池选定<b>固定</b>牌生成到手牌 | 1~7 |
| `generate_unlocked_card` | 从已解锁卡池选定<b>固定</b>牌生成到手牌 | 1~3 |
| `add_random_cards_to_hand` | 随机已解锁牌加入手牌（每次触发重新随机） | 1~7 |
| `shuffle_copy_to_discard` | 本卡 1~N 张复制品洗入弃牌堆 | 1~5 |
| `draw` | 抽牌 | 1~3 |
| `summon` | 召唤 | 2~20 |
| `channel_orb` | 充能 | 1~4 |
| `use_random_potion` | 随机生成药水并<b>直接使用</b>（直接调用药水最终效果，不入槽） | 1~3 |

**固定牌自动打出（标记接口 IAutoPlayCardEffect）**
| Id | 效果 |
|----|------|
| `autoplay_attack` / `autoplay_skill` / `autoplay_power` | 生成时按类型选定固定牌，触发时自动打出同一张（自动选目标） |

**其他**
| Id | 效果 | 范围 |
|----|------|------|
| `forge` | 铸造（升级） | 1~40 |
| `gain_stars` | 获得辉星 | 1~10 |
| `gain_potion` | 获得随机药水（进药水槽） | — |

## 5. 值随机化与取整约定

- **值范围声明在条件/效果上**（`ValueRange => (min, max)`），**随机值存放在卡牌词条上**（`ErrorKey.ConditionValue` / `ErrorKey.EffectValue`）——同一条件/效果在不同卡上可有不同值，且随存档保存。
- 值在生成时由 `player.PlayerRng.Rewards` 抽取。
- **取整约定（必须）**：任何应用到游戏数值（power 层数、张数等）的值必须先 `Math.Round(value ?? default, MidpointRounding.AwayFromZero)` 取整：
  - 临时 power（`TemporaryXxxPower` 系）首次应用时，游戏内部 `SetAmount((int)amount)` 截断层数，而 `AfterPowerAmountChanged` 广播携带未截断的小数值——小数时「变化量 != 当前层数」判定误触发，内部属性（集中/力量/敏捷）被<b>第二次</b>同步，新应用即双倍。整数层数不会触发（游戏卡全用整数）。
  - 普通 power 的小数层数会被静默截断，显示与词条值不一致。

- **权重（1~100）**：条件/效果声明 `Weight`（默认 50，0 = 不参与随机）。生成器对每个词条按权重加权抽取（概率 = 权重 / 剩余池权重和），池内不重复、耗尽后循环。

## 6. 条件实现（IErrorCondition）

```csharp
public sealed class HpBelowFractionCondition : IErrorCondition
{
    public string Id => "hp_below";
    public IReadOnlySet<ErrorTag> Tag => new HashSet<ErrorTag> { ErrorTag.Card };
    public (decimal Min, decimal Max)? ValueRange => (0.25m, 0.75m);
    public bool TriggersOnDraw => false;   // 事件型条件改为 true

    public bool MatchesWithValue(Player player, CardModel card, decimal? value)
    {
        // 用词条随机值判定；value 可能为 null（无值条件）
        return player.Creature != null && (player.Creature.HpRatio ?? 0m) <= (value ?? 0.5m);
    }
}
```

- `MatchesWithValue` 只做<b>判定</b>，不得有副作用；「代价型」条件（如 `lose_hp`：先扣血再恒满足）在判定内执行代价。
- 需要「抽到时立即触发」的条件返回 `TriggersOnDraw => true`，并保证**打出时判定恒为 false**（避免重复触发）。

## 7. 效果实现（三类）

### 7.1 普通效果（IErrorEffect）

```csharp
public sealed class GainBlockEffect : IErrorEffect
{
    public string Id => "block_gain";
    public IReadOnlySet<ErrorTag> Tag => new HashSet<ErrorTag> { ErrorTag.Card };
    public (decimal Min, decimal Max)? ValueRange => (4m, 18m);

    public Task Apply(PlayerChoiceContext ctx, Player player, CardModel card, CardPlay cardPlay)
        => ApplyWithValue(ctx, player, card, null, cardPlay);

    public async Task ApplyWithValue(PlayerChoiceContext ctx, Player player, CardModel card, decimal? value, CardPlay cardPlay)
    {
        if (player?.Creature == null) return;
        int v = (int)Math.Round(value ?? 5m, MidpointRounding.AwayFromZero);  // 必须取整
        await CreatureHelper.GainBlock(ctx, player.Creature, v, player.Creature, card, cardPlay);
    }
}
```

### 7.2 标记接口：自动打出固定牌（IAutoPlayCardEffect）

组合生成时按 `CardType` 从全卡池随机选定一张固定牌绑定到词条（`FixedCardId`，随存档保存）；每次触发都自动打出<b>同一张</b>牌（自动选目标）。**无需实现 Apply 逻辑**——触发分支在 `ErrorKey.AutoPlayFixedCard`：

```csharp
public sealed class AutoPlayAttackEffect : IAutoPlayCardEffect
{
    public string Id => "autoplay_attack";
    public IReadOnlySet<ErrorTag> Tag => new HashSet<ErrorTag> { ErrorTag.Card };
    public CardType CardType => CardType.Attack;   // Attack / Skill / Power
    public Task Apply(...) => Task.CompletedTask;   // 空实现
    public Task ApplyWithValue(...) => Task.CompletedTask;
}
```

### 7.3 标记接口：生成固定牌到手牌（IGenerateCardEffect）

每次触发把生成时选定的<b>同一张</b>固定牌生成 1~N 张到手牌。**无需实现 Apply 逻辑**——触发分支在 `ErrorKey.GenerateCardsToHand`。选牌规则分两档：

- **默认（Token 池）**：`ErrorComboGenerator` 从 Token 卡池随机选一张，且<b>只接受 Attack / Skill / Power 三类</b>——排除 Status / Curse / Quest / None 占位卡，并排除 Error Card 自身（防词条生成词条）。
- **自定义选牌**：覆写 `SelectFixedCardId(player, rng)`，返回要绑定的固定牌 Id；返回 null 回退到默认 Token 池。随机源参数是 CardReward RNG（`player.PlayerRng.Rewards`）：

```csharp
public sealed class GenerateUnlockedCardEffect : IGenerateCardEffect
{
    public string Id => "generate_unlocked_card";
    public IReadOnlySet<ErrorTag> Tag => new HashSet<ErrorTag> { ErrorTag.Card };
    public (decimal Min, decimal Max)? ValueRange => (1m, 3m);

    public string? SelectFixedCardId(Player? player, Rng rng)
    {
        if (player == null) return null;   // 回退默认 Token 池

        // 角色卡池 + 无色卡池，取已解锁卡（借用游戏 CardReward 规则）
        List<CardPoolModel> pools = player.UnlockState.CharacterCardPools.ToList();
        pools.AddRange(player.UnlockState.CardPools.Where(p => p is ColorlessCardPool));

        var candidates = pools
            .SelectMany(p => p.GetUnlockedCards(player.UnlockState, player.RunState.CardMultiplayerConstraint))
            .Where(c => c is not ErrorCardModel)
            .Distinct()
            .ToList();
        if (candidates.Count == 0) return null;
        return candidates[rng.NextInt(0, candidates.Count)].Id.Entry;
    }

    public Task Apply(...) => Task.CompletedTask;   // 空实现
    public Task ApplyWithValue(...) => Task.CompletedTask;
}
```

## 8. 固定牌选择机制（生成器侧）

`ErrorComboGenerator.GenerateRandom` 对每个词条按效果类型选择固定牌：

```csharp
FixedCardId = effect is IAutoPlayCardEffect autoPlay
    ? PickFixedCardId(autoPlay.CardType, rng)          // 按类型全卡池
    : effect is IGenerateCardEffect generate
        ? generate.SelectFixedCardId(player, rng) ?? PickTokenCardId(rng)  // 自定义 ?? 默认 Token 池
        : null,
```

- 随机源统一为 `player.PlayerRng.Rewards`（CardReward RNG，与组合生成同源，保证存档/联机一致）。
- 效果内<b>战斗选择类随机</b>（随机目标等）用 `player.RunState.Rng.CombatCardSelection`；<b>战斗生成类</b>用 `RunState.Rng.CombatXxxGeneration`。

## 9. 持久化机制（存档 / 读档）

### 9.1 卡牌字段（[SavedProperty]）

Error Card 的所有随机数据都通过 `[SavedProperty]` 属性随存档保存，读档后在 `AfterDeserialized()` 重建：

| 字段 | 内容 |
|------|------|
| `ErrorComboSaveData` | 词条序列化字符串（见 9.2） |
| `ArtSeed` | 卡面重建种子（同种子重建完全一致的拼贴卡面） |
| `GeneratedTitle` / `GeneratedDescription` | 乱码标题/描述（直接恢复，无需重建） |
| `SavedCardType` | 随机化的卡牌类型（Attack/Skill/Power，int） |
| `SavedRarity` | 随机化的卡牌品质（Common/Uncommon/Rare，int） |
| `SavedCost` | 随机化的基础费用（0~3） |

### 9.2 词条序列化格式

`ErrorCombo.ToSaveString()` 每个词条输出 `condId|effId|condVal|effVal|fixedCardId`，词条间用 `;` 连接；读档 `FromSaveString` 按 Id 从 `ErrorRegistry` 找回条件/效果，`InvariantCulture` 解析数值，注册表缺失的词条以空词条占位（避免读档崩溃），旧档缺段解析为空（兼容）。

### 9.3 读档恢复链（AfterDeserialized）

```csharp
protected override void AfterDeserialized()
{
    base.AfterDeserialized();
    if (!string.IsNullOrEmpty(ErrorComboSaveData))
        BindCombo(ErrorCombo.FromSaveString(ErrorComboSaveData));   // 重建词条（动态变量 ErrorComboVar）
    if (ArtSeed.HasValue)
        ErrorCardFactory.RebuildArt(this, ArtSeed.Value);           // 重建卡面
    if (SavedCardType.HasValue)
        this.SetCardType((CardType)SavedCardType.Value);            // 恢复类型
    if (SavedCost.HasValue)
        EnergyCost.SetCustomBaseCost(SavedCost.Value);              // 恢复费用
}
```

### 9.4 陷阱与规则

- **不要用 `SaveIfNotPropertyDefault`**：其内部 `Activator.CreateInstance(声明类型)` 取默认值时会对 CardModel 子类重新触发 ModelDb 注册并抛异常。用普通 `[SavedProperty]`（AlwaysSave），并保证 mutable 实例上必有值（canonical 实例不存档）。
- `[SavedProperty]` 只作用于 mutable 实例（`ToSerializable` 要求 mutable）；组合绑定通过反射写入 `DynamicVars._vars`（`ErrorComboVar`），与 `CardHelper.AddReturnVar` 同模式。
- 注册表（`ErrorRegistry`）是读档重建的前提：条件/效果必须注册（`RegisterAll()`），否则对应词条读档后为空占位。

## 10. 触发链路

- **打出时**：`ErrorCardModel.OnPlay` → `combo.Apply(ctx, player, card, cardPlay)` → 逐词条：条件 → 效果（CardPlay 透传）。
- **抽到时**：`ErrorCardModel.AfterCardDrawn` Hook → 抽到时词条（`TriggersOnDraw`）立即执行（CardPlay 为 null）。
- **自动打出固定牌**：`IAutoPlayCardEffect` 词条触发时 `ErrorKey.AutoPlayFixedCard` 用 `CardHelper.AutoPlay`（自动选目标）打出同一张固定牌；失败被捕获并打印，不破坏外层动作状态机。
- **生成固定牌**：`IGenerateCardEffect` 词条触发时 `ErrorKey.GenerateCardsToHand` 创建带 Owner 的实例逐张加入手牌（数量取词条值，至少 1 张）。

## 11. 生成入口

```csharp
// 战斗内（同时生成卡面/文本/随机类型、品质与费用）：
CardModel card = ErrorCardFactory.CreateRandomErrorCard(player, combatState);

// 战斗外（奖励、事件、遗物）：
CardModel card = ErrorCardFactory.CreateRandomErrorCard(player);

// 模组初始化时注册内置示例词条（MainFile.Initialize 已调用）：
ErrorCardSamples.RegisterAll();
```
