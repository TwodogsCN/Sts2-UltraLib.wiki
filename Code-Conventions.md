# UltraLib Code Conventions

[English](Code-Conventions) · [中文](Code-Conventions.zh-CN)

This is the style and architecture guideline for contributing to **UltraLib** and for mods that consume it. It is maintained in the repository at `docs/CODE_CONVENTIONS.md`; you can paste this page into the project's Wiki.

The conventions below are distilled from the existing codebase so new code stays consistent.

---

## Wiki / Documentation link conventions (链接规范)

These apply when writing online documentation and Wiki pages (they also apply to [Development-Workflow](Development-Workflow) and API guides):

- **Language switcher** at the top of each page uses the `[English](Page) · [中文](Page.zh-CN)` format.
- **Navigation links** (sidebar, home index, cross-references) pair both languages on one line with `/`:
  `- [Utils Helper](Utils) / [工具辅助类](Utils.zh-CN)`
- In the **GitHub Wiki**, links point to the **Wiki page name** (no `.md` suffix, hyphens for spaces, e.g. `Code-Conventions`, `Hook-System`). In the **repository `docs/`**, links keep the `.md` suffix since they target repo files.

---

## 1. Project layout & namespaces

- **Namespaces mirror folder paths.** A type in `Base/Utils/CardHelper.cs` lives in `namespace UltraLib.Base.Utils;`. Use **file-scoped namespaces** (`namespace UltraLib.X;` on its own line, no braces).
- The root namespace is always `UltraLib`.
- Directory responsibilities:
  - `UltraLibCode/` — the mod entry point only (`MainFile.cs`). No logic here.
  - `Base/` — the reusable library (abstract models, helpers, labels, patches, scripts, singletons, multiplayer).
  - `Hook/` — the hook contract (`IPlusHooks`), the dispatcher (`PlusHooks`), and `HookPatches/` (Harmony patches that raise hooks).
  - `Variables/` — custom dynamic variables plus `VariablePatches/`.
  - `Net/` — network/sync.  `GameActions/` — custom actions.  `HoverTip/` — hover tips.  `Test/` — sample cards.
- **One primary public type per file**, named after the file.

## 2. Naming

- **Types, methods, properties, constants:** `PascalCase`.
- **Private fields:** `_camelCase` (leading underscore), e.g. `_internalData`.
- **Local variables / parameters:** `camelCase`.
- **Custom "extension" base classes** provided by this library use the **`Plus` prefix** (e.g. `PlusRelicModel`, `PlusPowerModel`, `PlusChargeRelic`). New base models / helpers should keep this prefix.
- **Hook event methods** use the `Plus_<EventName>` naming (`Plus_AfterRelicObtain`, `Plus_BeforeOrbEvoke`, …).
- **Boolean-returning / capability members** read as questions where appropriate (`IsX`, `CanDoY`).

## 3. Language features & style

- `ImplicitUsings` **enabled**, `Nullable` **enabled** (treat warnings as important — annotate `?` where a value can be null).
- Plugins: use **list/collection expressions** (`[]`, `[a, b]`) as already done in `HashSet` initializers.
- Avoid `var` when the type is not obvious; prefer explicit types at public API boundaries.
- Use **expression-bodied members** for single-line accessors/returns.
- Keep files focused; extract helpers into `Base/Utils/*Helper.cs` rather than piling logic into a model.
- Use explicit `Task`-based async consistent with the game's model APIs; return `Task.CompletedTask` for no-op async defaults.

## 4. The hook system

The hook system is the core extension point. Understand these pieces before writing new hooks:

- **`IPlusHooks`** (`Hook/IPlusHooks.cs`) declares the contract. Use **default interface implementations** so implementers are not forced to implement every member.
- **`PlusHooks`** (`Hook/PlusHooks.cs`) is the static dispatcher that listeners subscribe through. It gathers hook listeners from the current run/combat state and applies one of four patterns:
  - `Dispatch` — fire an async event hook in order (e.g. `Plus_AfterRelicObtain`).
  - `Pipeline` — modify a value, passing the result through each listener in turn (the "set/replace" modifier).
  - `Product` — multiply modifiers together (the `…Multiplicative` variant, identity `1m`).
  - `Sum` — sum additive modifiers (the `…Addictive` variant, identity `0m`).

  > Modifier convention: for any modifiable value `X`, expose three hooks — `Plus_ModifyX` (pipeline), `Plus_ModifyXMultiplicative` (product), `Plus_ModifyXAddictive` (sum) — so arbitrary combinations compose.
- **Concrete content models** (e.g. `PlusRelicModel`) implement `IPlusHooks` and provide empty default overrides, so subclasses only override what they need.
- When you add a hook: add the member to `IPlusHooks` (with a default), add the dispatcher method to `PlusHooks`, add an empty override to each `Plus*Model` that implements it, and raise it from the relevant `HookPatches/*` Harmony patch at the correct lifecycle point.

## 5. Harmony patches

- Place patches in `Hook/HookPatches/` (or `Base/Patches/`, `Variables/VariablePatches/` when they belong to that subsystem).
- Patch classes are **static classes annotated with `[HarmonyPatch]`** and are auto-applied by `MainFile.Initialize()` via `PatchAll` on the assembly.
- A failing patch must **never** crash the mod. Wrap risky patch application/bodies so failures log a warning (see `MainFile.Initialize`).
- **Consider assembly load timing.** `PatchAll` only sees assemblies loaded *at the moment it runs*. UltraLib loads before content mods, so anything that dynamically scans assemblies (e.g. `TargetMethods()` over `AppDomain.CurrentDomain.GetAssemblies()` looking for subclasses of a game type) will miss types from mods loaded later — those hooks would silently never fire. If a patch must discover mod-defined types:
  - Subscribe to `AppDomain.CurrentDomain.AssemblyLoad` **before** `PatchAll` (see `LateOrbPatchHelper` in `Hook/HookPatches/OrbHooksPatches.cs`), and re-run discovery on each loaded assembly.
  - Keep a `HashSet<MethodBase>` of already-patched methods shared by both the initial `TargetMethods()` scan and the late path, and **only `yield`/patch when `Add` returns true** — this prevents double-patching the same method when the two paths overlap.
  - Do **not** scan `System` / `mscorlib` / `Steamworks` / `Godot` / `Unity` assemblies.
  - Guard `GetTypes()` against `ReflectionTypeLoadException` (use `e.Types.Where(t => t != null)`).
  - Note: patches targeting fixed game types (e.g. `[HarmonyPatch(typeof(CardModel), ...)]`) are unaffected and need no late-patch machinery.
- Patch methods that forward into the hook system should call the matching `Plus_Trigger…` / `Plus_…` dispatcher.

## 6. Logging & error handling

- **Use Godot's native logging** — `GD.Print` / `GD.PrintErr` / `GD.PrintPush` — for diagnostics. This writes straight to the Godot console and is visible in-game for quick review (e.g. `GD.PrintErr` marks a "ERR" line you can spot in the game UI). **Do not** use `Console.WriteLine` in shipped code.
- **Every log line must start with the `[UltraLib]` tag** so messages can be filtered and attributed to this mod, e.g. `GD.PrintErr($"[UltraLib] ...")`.
- **Log messages must be bilingual (EN + 中文)** so the same log line is readable by both English and Chinese speakers, e.g.:
  ```csharp
  GD.PrintErr($"[UltraLib] [{cardModel.Id}] 渲染出空白，请检查资源路径 / render produced blank image, check resource path");
  GD.Print($"[UltraLib] [{cardModel.Id}] 保存成功 / save succeeded");
  ```
- Prefer safe dispatch: hook code that can throw should be caught and logged, not allowed to propagate and break a game action.
- Annotate intent with short `//` comments for non-obvious decisions; rely on XML doc comments for public API meaning instead of narrating statements.

## 7. Documentation comments

- **All public API members** get `/// <summary>` XML doc comments. The existing code comments are in Chinese; keep the same language when editing existing files, and choose one language and stay consistent within each file.
- **New functionality (new public types / methods / hooks / helpers) must ship with a bilingual `<summary>`** explaining its purpose and usage. The canonical bilingual layout is **English in `<summary>` + 简体中文 in an adjacent `<remarks>`**, e.g.:
  ```csharp
  /// <summary>
  /// Generate an image of a card and save it to the specified path.
  /// </summary>
  /// <remarks>
  /// 生成一个卡牌的图像并保存到指定路径。
  /// </remarks>
  public static async Task<Error> RenderCardToImage(CardModel cardModel, string savePath = "");
  ```
  This feeds the bilingual Wiki/API docs and the CHM reference, keeping generated/foreign documentation consistent without a second translation pass.
- Use `<para>`, `<list type="bullet">`, `<see cref="…"/>`, and `<c>…</c>` tags where they add clarity (see `MainFile.cs`).
- Document any non-obvious invariant, lifecycle requirement, or default behavior in the member docs.

## 8. Localization

- Do not hardcode user-facing strings in code. Add keys to the matching files under `UltraLib/localization/{eng,zhs}/` (`cards.json`, `powers.json`, `card_keywords.json`, `static_hover_tips.json`).
- Keep `eng` and `zhs` key sets in sync.
- The `UltraLib/localization/**/*.json` files are registered as analyzer input (see `UltraLib.csproj` `AdditionalFiles`), so keep them valid JSON and follow the existing key structure.

## 9. Versioning & manifest

- Keep `UltraLib.json` in sync: bump `version` for releases; add/update `dependencies` (currently requires `BaseLib >= 3.3.0`).
- Keep `ModId` constant in `MainFile.cs` equal to the manifest `id` (`UltraLib`) — it is used for the Harmony instance and log prefix.

## 10. Error Trainer effect conventions

These conventions apply to the random Error content system (`Base/ErrorTrainer/`):

- **Location & registration**: each effect is one file / one sealed class in `Base/ErrorTrainer/Samples/Effects/` implementing `IErrorEffect` (or the marker interfaces `IAutoPlayCardEffect` / `IGenerateCardEffect`), and must be registered in `ErrorCardSamples.RegisterAll()` via `ErrorRegistry.RegisterEffect(new XxxEffect())`. Effect `Id`s are unique lowercase-with-underscores (e.g. `gain_temp_focus`).
- **Value ranges**: declare `ValueRange => (min, max)`;
- **Selection weight**: conditions/effects declare `Weight => 1~100` (default 50, 0 = never) — the generator weighted-samples per key from a unique-then-reset pool. the combo generator rolls a per-card value at generation time (saved with the run), and the effect receives it through the `value` parameter — never read a fixed constant from inside the effect.
- **Round before applying (取整约定)**: any value applied to game numbers (power stacks, card counts, …) MUST be rounded first with `Math.Round(value ?? default, MidpointRounding.AwayFromZero)`:
  - Temporary powers (`TemporaryXxxPower` family) apply a fresh instance via `SetAmount((int)amount)` (truncating), while the `AfterPowerAmountChanged` broadcast carries the un-truncated decimal. With a fractional amount the guard `amount != base.Amount` misfires and the inner stat (Focus / Strength / Dexterity) is synced a **second** time — a fresh application doubles. Integer amounts never hit this (game cards always use integers).
  - Regular powers silently truncate fractional stacks, so displayed stacks would differ from the key's value.
- **Random sources**: pick the RNG by semantics — combat-time randomness inside effects MUST use `RunState.Rng.CombatXxx` slots (e.g. `CombatCardSelection`), **never** `PlayerRng.Rewards` (the CardReward RNG — reserved for card-reward-style generation such as combo assembly and fixed-card picking). Matching the game's own RNG slots keeps save / multiplayer determinism.
- **Fixed-card generation** (`IGenerateCardEffect`): the default picker draws from the Token card pool and only accepts `CardType.Attack / Skill / Power` — placeholder cards (Status / Curse / Quest / None) and Error Cards themselves are excluded. Custom pickers override `SelectFixedCardId(player, rng)`; returning `null` falls back to the default.
- **Save/load**: per-card custom data is persisted with `[SavedProperty]` properties and restored in `AfterDeserialized()` (see the `ErrorCardModel` pattern: `ErrorComboSaveData`, `ArtSeed`, `SavedCardType`, `SavedCost`). Do **not** use `SaveIfNotPropertyDefault` on `CardModel` subclasses — its `Activator.CreateInstance` default-probe re-triggers ModelDb registration and throws; use plain `[SavedProperty]` and guarantee values on mutable instances.
- Marker interfaces need no `Apply` logic — `ErrorKey` routes their trigger branches (`AutoPlayFixedCard` / `GenerateCardsToHand`).

## 11. Pull request checklist

- [ ] Namespace = folder path; one public type per file
- [ ] `Plus` prefix for new base models/helpers; `_camelCase` private fields
- [ ] Public API has XML doc comments (consistent language with the file)
- [ ] New modifiers follow the `Pipeline` / `Multiplicative` / `Addictive` trio convention
- [ ] New hooks wired into `IPlusHooks`, `PlusHooks`, and the relevant `*Model`
- [ ] No `Console` logging; uses `GD.Print` / `GD.PrintErr` with the `[UltraLib]` tag and bilingual text
- [ ] No new user-facing strings hardcoded — localization keys added to both `eng` and `zhs`
- [ ] New effects registered in `ErrorCardSamples.RegisterAll()`; values rounded with `Math.Round(..., AwayFromZero)` before applying
- [ ] Build passes; `UltraLib.json` version bumped if needed
