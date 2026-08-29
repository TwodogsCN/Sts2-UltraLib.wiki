# UltraLib Error Trainer

[English](Error-Trainer) · [中文](Error-Trainer.zh-CN)

**`Base/ErrorTrainer`** is UltraLib's **random Error-content generation system**: it assembles random combinations of "condition + effect" keys into Error Cards with randomized effects, stitched card art, garbled titles/descriptions, and randomized type/rarity/cost. The same key system is designed to be reused later for Error Relics and Error Powers.

---

## 1. Directory layout

```
Base/ErrorTrainer/
├─ ErrorTag.cs              # Scope tags (Card / Relic / Power)
├─ ErrorCombo.cs            # Key combo (1~5 keys + save serialization)
├─ ErrorKey.cs              # Single key (condition + effect + per-card value + fixed card)
├─ ErrorRegistry.cs         # Condition/effect registry (indexed by Id)
├─ ErrorComboGenerator.cs   # Random combo generator (filtered by Tag + fixed-card pick)
├─ IErrorCondition.cs       # Condition contract (evaluation + value range + draw-trigger flag)
├─ IErrorEffect.cs          # Effect contract (execution + value range + CardPlay passthrough)
├─ IAutoPlayCardEffect.cs   # Marker: auto-play a FIXED card of a declared type
├─ IGenerateCardEffect.cs   # Marker: GENERATE a FIXED card into hand (custom pick via SelectFixedCardId)
├─ ErrorCard/               # Error Card specifics
│  ├─ ErrorCardModel.cs     # Card model (CustomPortrait, generated texts, save fields)
│  ├─ ErrorCardFactory.cs   # Generation entry (combat / out-of-combat overloads)
│  ├─ ErrorArtGenerator.cs  # Stitched card art (cut point + 4 regions + hue shift)
│  ├─ ErrorTextGenerator.cs # Garbled title/description generation
│  ├─ ErrorTextPatch.cs     # Description display hook (BaseLib DescriptionOverrides)
│  └─ ErrorComboVar.cs      # Dynamic var binding the combo to a card
└─ Samples/
   ├─ Conditions/           # Built-in sample conditions
   └─ Effects/              # Built-in sample effects (one sealed class per file)
```

## 2. Key system (conditions + effects)

Each Error Card carries **1~5 independent keys**. Every key is a condition + effect pair, evaluated and executed independently:

```
key = (condition, effect)
  condition.MatchesWithValue(player, card, value)  →  effect.ApplyWithValue(ctx, player, card, value, cardPlay)
```

- A `null` condition is always satisfied.
- **Event conditions** implement `TriggersOnDraw => true` to fire the effect the moment the card is drawn (via the `AfterCardDrawn` hook) instead of on play. Draw-triggered keys execute with `cardPlay == null`.

## 3. Built-in conditions (5)

| Id | Behavior | Value range |
|----|----------|-------------|
| `always_true` | Always satisfied | — |
| `hp_below` | Player HP ratio ≤ value | 0.25~0.75 |
| `energy_below` | Player energy ≤ value | 0~3 |
| `when_drawn` | Fires immediately on draw (`TriggersOnDraw`) | — |
| `lose_hp` | Cost-type: lose HP (value) first, then always satisfied | 1~8 |

## 4. Built-in effects (45)

**Damage / attack**
| Id | Effect | Range |
|----|--------|-------|
| `damage_random` | Damage a random enemy | 3~15 |
| `attack_random` | Attack a random enemy (with animation) | 3~30 |
| `attack_all` | Attack ALL enemies | 3~30 |
| `osty_damage_all` | Osty deals damage to ALL enemies (skips if Osty missing) | 1~40 |

**Defense / HP / energy**
| Id | Effect | Range |
|----|--------|-------|
| `block_gain` | Gain block | 4~18 |
| `heal` | Heal | 1~10 |
| `gain_max_hp` | Gain max HP | 1~7 |
| `lose_hp_effect` | Lose HP | 1~5 |
| `gain_energy` | Gain energy | 1~5 |
| `exhaust_hand` | Exhaust hand cards | 1~3 |

**Stats (permanent)**
| Id | Effect | Range |
|----|--------|-------|
| `gain_strength` | Strength (negative = lose) | -4~6 |
| `gain_dexterity` | Dexterity (negative = lose) | -4~6 |
| `gain_focus` | Focus (negative = lose) | -4~6 |
| `gain_thorns` | Thorns | 2~7 |
| `gain_orb_slot` | Orb slots | 1~4 |

**Temporary (this turn, lost/refunded at turn end)**
| Id | Effect | Range |
|----|--------|-------|
| `gain_temp_strength` | Temporary strength (negative = lose) | -5~15 |
| `gain_temp_dexterity` | Temporary dexterity | 1~15 |
| `gain_temp_focus` | Temporary focus (negative = lose) | -5~15 |

**Next-turn**
| Id | Effect | Range |
|----|--------|-------|
| `block_next_turn` | Block at start of next turn | 1~20 |
| `draw_next_turn` | Draw at start of next turn | 1~5 |
| `energy_next_turn` | Energy at start of next turn | 1~5 |
| `star_next_turn` | Stars at start of next turn | 1~10 |

**Enemy debuffs (random enemy / all)**
| Id | Effect | Range |
|----|--------|-------|
| `poison_random` / `poison_all` | Poison | 1~20 / 1~15 |
| `doom_random` / `doom_all` | Doom | 1~40 / 1~30 |
| `vulnerable_random` / `vulnerable_all` | Vulnerable | 1~7 / 1~5 |
| `weak_random` / `weak_all` | Weak | 1~7 / 1~5 |

**Card / potion generation**
| Id | Effect | Range |
|----|--------|-------|
| `generate_token_card` | GENERATE a fixed card from the **Token pool** into hand | 1~7 |
| `generate_unlocked_card` | GENERATE a fixed unlocked card (character + colorless pools) into hand | 1~3 |
| `add_random_cards_to_hand` | Add RANDOM unlocked cards to hand (re-rolled each trigger) | 1~7 |
| `shuffle_copy_to_discard` | Shuffle 1~5 copies of THIS card into the discard pile | 1~5 |
| `draw` | Draw cards | 1~3 |
| `summon` | Summon | 2~20 |
| `channel_orb` | Channel orbs | 1~4 |
| `use_random_potion` | Create and immediately USE random potions (calls the potion final effect directly) | 1~3 |

**Fixed-card auto-play (marker interface)**
| Id | Effect | Range |
|----|--------|-------|
| `autoplay_attack` / `autoplay_skill` / `autoplay_power` | Auto-play one FIXED attack/skill/power card on trigger | — |

**Other**
| Id | Effect | Range |
|----|--------|-------|
| `forge` | Forge (upgrade) | 1~40 |
| `gain_stars` | Gain stars | 1~10 |
| `gain_potion` | Procure a random potion (into the potion slot) | — |

## 5. Per-card value randomization

- **The range is declared on the condition/effect** (`ValueRange => (min, max)`); **the random value is stored on the card's key** (`ErrorKey.ConditionValue` / `ErrorKey.EffectValue`) — the same condition/effect can hold different values on different cards, and values are saved with the run.
- Values are rolled at generation from `player.PlayerRng.Rewards` (card-reward RNG slot).
- **Round before applying (取整约定)**: any value applied to game numbers MUST be rounded first with `Math.Round(value ?? default, MidpointRounding.AwayFromZero)`:
  - Temporary powers (`TemporaryXxxPower` family) apply a fresh instance via `SetAmount((int)amount)` (truncating) while the `AfterPowerAmountChanged` broadcast carries the un-truncated decimal — a fractional amount makes the `amount != base.Amount` guard misfire and the inner stat (Focus / Strength / Dexterity) is synced a **second** time (fresh application doubles). Integer amounts never hit this.
  - Regular powers silently truncate fractional stacks, so displayed stacks would differ from the key's value.
- **RNG slots by semantics**: combat-time randomness inside effects (random targets, hit counts, …) MUST use `player.RunState.Rng.CombatCardSelection` (or another `RunState.Rng.CombatXxx` slot) — **NOT** `player.PlayerRng.Rewards` (the CardReward RNG), which is reserved for card-reward-style generation (combo generation, fixed-card picking). Matching the game's own slots keeps save / multiplayer determinism.

- **Selection weight (1~100)**: conditions/effects declare `Weight` (default 50, 0 = never picked). The generator picks per key by weighted sampling (probability = weight / remaining-pool weight sum), keeping each pool unique until exhausted (then it resets, allowing repeats).

## 6. Implementing a condition

Implement `IErrorCondition`:

```csharp
public sealed class MyCondition : IErrorCondition
{
    public string Id => "my_condition";
    public IReadOnlySet<ErrorTag> Tag => new HashSet<ErrorTag> { ErrorTag.Card };
    public (decimal Min, decimal Max)? ValueRange => (0m, 3m);   // per-card value

    // State-based check (called on play):
    public bool MatchesWithValue(Player player, CardModel card, decimal? value)
        => player?.Creature?.CurrentEnergy() <= (value ?? 1m);

    // Event-style: set true to fire immediately on draw (no state check);
    // draw-time calls then bypass MatchesWithValue.
    public bool TriggersOnDraw => false;
}
```

## 7. Implementing an effect

### 7.1 Regular effect (`IErrorEffect`)

```csharp
public sealed class MyEffect : IErrorEffect
{
    public string Id => "my_effect";                                  // unique, lowercase_with_underscores
    public IReadOnlySet<ErrorTag> Tag => new HashSet<ErrorTag> { ErrorTag.Card };
    public (decimal Min, decimal Max)? ValueRange => (2m, 9m);

    public Task Apply(PlayerChoiceContext ctx, Player player, CardModel card, CardPlay cardPlay)
        => ApplyWithValue(ctx, player, card, null, cardPlay);

    public async Task ApplyWithValue(PlayerChoiceContext ctx, Player player, CardModel card, decimal? value, CardPlay cardPlay)
    {
        int amount = (int)Math.Round(value ?? 1m, MidpointRounding.AwayFromZero);  // ALWAYS round
        // e.g. await PowerHelper.Apply<SomePower>(ctx, player.Creature, amount, player.Creature, card);
    }
}
```

- CardPlay may be **null** when triggered on draw — do not dereference it unconditionally.
- Register once at mod init: `ErrorRegistry.RegisterEffect(new MyEffect());`.

### 7.2 Marker: auto-play a fixed card (`IAutoPlayCardEffect`)

Auto-plays **the same fixed card** (picked at generation, `ErrorKey.FixedCardId`) every trigger, via `CardHelper.AutoPlay` (auto target). No `Apply` logic needed — `ErrorKey` routes the branch:

```csharp
public sealed class AutoPlayAttackEffect : IAutoPlayCardEffect
{
    public string Id => "autoplay_attack";
    public IReadOnlySet<ErrorTag> Tag => new HashSet<ErrorTag> { ErrorTag.Card };
    public CardType CardType => CardType.Attack;    // pool filter at generation

    public Task Apply(PlayerChoiceContext c, Player p, CardModel card, CardPlay cp) => Task.CompletedTask;
    public Task ApplyWithValue(PlayerChoiceContext c, Player p, CardModel card, decimal? v, CardPlay cp) => Task.CompletedTask;
}
```

### 7.3 Marker: generate a fixed card into hand (`IGenerateCardEffect`)

Generates **the same fixed card** (bound at generation) into hand every trigger (count = key value). Default picker: **random card from the Token card pool, Attack/Skill/Power only**. Customize the pick by overriding `SelectFixedCardId` (return `null` to fall back to the default):

```csharp
public sealed class GenerateUnlockedCardEffect : IGenerateCardEffect
{
    public string Id => "generate_unlocked_card";
    public IReadOnlySet<ErrorTag> Tag => new HashSet<ErrorTag> { ErrorTag.Card };
    public (decimal Min, decimal Max)? ValueRange => (1m, 3m);

    // Pick from the player's unlocked character pools + colorless pool (any type):
    public string? SelectFixedCardId(Player? player, Rng rng)
    {
        if (player == null) return null;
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

    public Task Apply(PlayerChoiceContext c, Player p, CardModel card, CardPlay cp) => Task.CompletedTask;
    public Task ApplyWithValue(PlayerChoiceContext c, Player p, CardModel card, decimal? v, CardPlay cp) => Task.CompletedTask;
}
```

## 8. Fixed-card pick mechanism

The combo generator (`ErrorComboGenerator.GenerateRandom`) decides `ErrorKey.FixedCardId` per key:

```
effect is IAutoPlayCardEffect autoPlay → pick by autoPlay.CardType from all cards (excl. Error Cards)
effect is IGenerateCardEffect generate → generate.SelectFixedCardId(player, rng) ?? default
default (null)                            → PickTokenCardId: Token card pool, Attack/Skill/Power ONLY,
                                            excluding Error Cards themselves (they live in the Token pool too)
```

Rules encoded in `PickTokenCardId`:
- Only `CardType.Attack / Skill / Power` are accepted — Status / Curse / Quest / None placeholder cards are excluded.
- `ErrorCardModel` is excluded to prevent a key generating another Error Card (self-copy).
- Uses the same `player.PlayerRng.Rewards` (card-reward RNG) as combo generation for save consistency.

## 9. Persistence mechanism (持久化机制)

Everything is saved through the game's `[SavedProperty]` system on the **mutable** card instance and rebuilt in `AfterDeserialized()`:

| Field | Contents |
|-------|----------|
| `ErrorComboSaveData` | Serialized keys — one `;`-separated segment per key: `condId\|effId\|condVal\|effVal\|fixedCardId` (decimal values use InvariantCulture; empty segments stay compatible with old saves) |
| `ArtSeed` | Seed for rebuilding the stitched art (`ErrorCardFactory.RebuildArt` is seed-driven) |
| `GeneratedTitle` / `GeneratedDescription` | Garbled texts |
| `SavedCardType` | Randomized type (Attack / Skill / Power, stored as int) |
| `SavedRarity` | Randomized rarity (Common / Uncommon / Rare, stored as int) |
| `SavedCost` | Randomized base cost (0~3) |

Restore chain (`ErrorCardModel.AfterDeserialized`, in order):
1. `ErrorComboSaveData` → `ErrorCombo.FromSaveString` re-resolves condition/effect **by registry Id** (`ErrorRegistry.GetCondition/GetEffect`; unknown ids become empty keys so old saves never crash) → `BindCombo` re-attaches the `ErrorComboVar`.
2. `ArtSeed` → rebuild the portrait from the same seed (identical art).
3. `SavedCardType` / `SavedCost` → re-apply `SetCardType` + `EnergyCost.SetCustomBaseCost` (same as generation).

**Rules learned (do not break):**
- **Do NOT use `SaveIfNotPropertyDefault` on `CardModel` subclasses** — its `Activator.CreateInstance` default-value probe re-triggers ModelDb registration and throws. Use plain `[SavedProperty]` (always-save) and guarantee values exist on mutable instances (the game only serializes mutable cards).
- The combo is attached as a `DynamicVar` (`ErrorComboVar` bound into `DynamicVars._vars` via reflection — same technique as `CardHelper.AddReturnVar`), but its save payload lives in the `[SavedProperty]` string, not inside the dynamic var set.
- `FromSaveString` must stay **tolerant**: missing fields, unregistered ids, and invalid decimals all degrade to empty/null instead of throwing.

## 10. Trigger flow

- **On play**: `ErrorCardModel.OnPlay` → `combo.Apply(ctx, player, card, cardPlay)` → each key: condition → effect (`cardPlay` passthrough; marker-interface effects route to `AutoPlayFixedCard` / `GenerateCardsToHand`).
- **On draw**: `ErrorCardModel.AfterCardDrawn` hook → draw-triggered keys execute immediately (`cardPlay` is `null`).
- **Game events** (`BeforeCardPlayed`, `AfterCardPlayed`, `AfterCardPlayedLate`) are forwarded to each key's condition/effect hooks.

## 11. Entry points

```csharp
// In combat (also attaches the generated portrait):
CardModel card = ErrorCardFactory.CreateRandomErrorCard(player, combatState);

// Out of combat (rewards, events, relics):
CardModel card = ErrorCardFactory.CreateRandomErrorCard(player);

// Register built-in samples (called in MainFile.Initialize):
ErrorCardSamples.RegisterAll();
```
