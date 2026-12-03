# AgentScripts ↔ Runtime Dependency Map

**Last Updated:** 2026-11-30

## ข้อสรุป

- พบ `AgentScripts` 18 ไฟล์; ไม่มีไฟล์ใดอยู่ใน `Assembly-CSharp*.csproj`
- ไม่มี `[MenuItem]`, `InitializeOnLoad`, `DidReloadScripts` หรือ `ExecuteAlways` trigger ใน `AgentScripts`
- ดังนั้น AgentScripts จะทำงานเมื่อเครื่องมือภายนอกเรียก `Class.Method` เท่านั้น และไม่ทำงานเมื่อเปิด Unity/เข้า Play Mode โดยอัตโนมัติ
- ความสัมพันธ์เชิงตรงเกิดจาก AgentScripts อ้างถึง runtime types ใน `Assets`; เครื่องมือเหล่านี้จัด layout, wire serialized field, import sprite, เปิด scene, simulate click หรือทดสอบ flow

## Dependency by agent utility

| Agent script | Runtime types referenced | Public entry methods | Files/assets operated on |
|---|---|---|---|
| `AgentScripts/BuildUIPrefabs.cs` | `CharacterHandPanel`, `DispatchActionPanel`, `LogMessagePanel`, `SkillTriggerPanel`, `UnitIconView`, `UnitRosterView` | `All()` | `Assets/V2/Prefabs/ScoutIcon.prefab` |
| `AgentScripts/DelayCallProbe.cs` | — | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/DelayCallProbe2.cs` | — | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/DemoCoreItems.cs` | `CoreItemKind`, `CoreItemVariant`, `RunResources`, `StatusBarView` | `Empty()`, `BoxOnly()`, `Won()`, `WonYellow()` | In-memory / scene hierarchy |
| `AgentScripts/DemoCrystalReveal.cs` | `CoreItemKind`, `CoreItemVariant`, `CrystalRevealView`, `RunResources`, `StatusBarView` | `OpenOrange()`, `OpenYellow()` | In-memory / scene hierarchy |
| `AgentScripts/DemoPips.cs` | `MapNodeView`, `UnitRosterView` | `CaveSelected()`, `Report()` | In-memory / scene hierarchy |
| `AgentScripts/DemoState.cs` | `InventoryItemType`, `RunResources`, `SkillFlowController`, `SkillTriggerPanel`, `UnitManager`, `UnitRosterView`, `UnitState` | `CookQueued()` | In-memory / scene hierarchy |
| `AgentScripts/ImportIconSprites.cs` | — | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/Scratch.cs` | — | — | In-memory / scene hierarchy |
| `AgentScripts/ScratchUpdate.cs` | — | — | In-memory / scene hierarchy |
| `AgentScripts/SizeCoreItemIcons.cs` | — | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/TestPolish.cs` | `AudioDirector`, `BaseWorkController`, `CharacterHandPanel`, `CoreItemKind`, `DayManager`, `FogGaugeView`, `GatherDispatchController`, `GatherMapController`, `GatherResolver`, `GatherResultTier`, `GatherZone`, `GatherZoneConfig`, `GatherZoneDatabase`, `HelpPanelView`, `HoverHighlight`, `HudTooltipContent`, `InventoryItemType`, `LootAmount`, `MapNodeView`, `OptionsPanelView`, `RedFogOverlay`, `RightClickCancel`, `RunLog`, `RunOutcome`, `RunResources`, `RunResultView`, `SelectionMode`, `SkillFlowController`, `SkillTriggerPanel`, `StatusBarView`, `UnitCharacter`, `UnitIconView`, `UnitManager`, `UnitRosterView`, `UnitState`, `WorkshopMode` | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/TestTutorial.cs` | `DayManager`, `DiceRollView`, `DispatchActionPanel`, `GatherMapController`, `GatherResolver`, `GatherResultTier`, `GatherZone`, `NewGamePromptView`, `RightClickCancel`, `RunStats`, `SaveSystem`, `SceneFlow`, `SkillTriggerPanel`, `TutorialDirector`, `TutorialOverlay`, `UnitRosterView` | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/TestUiRedesign.cs` | `AudioDirector`, `BaseWorkController`, `CharacterHandPanel`, `CoreItemKind`, `CoreItemVariant`, `CrystalRevealView`, `DayManager`, `DiceRollView`, `DispatchActionPanel`, `EndDayTrigger`, `GameAudioLibrary`, `GatherDispatchController`, `GatherDispatchResult`, `GatherMapController`, `GatherResolver`, `GatherResultTier`, `GatherZone`, `GatherZoneConfig`, `HelpPanelView`, `HudTooltip`, `HudTooltipContent`, `HudTooltipTrigger`, `HudTopBar`, `InventoryItemType`, `LogKind`, `LogMessagePanel`, `MapNodeView`, `RightClickCancel`, `RunLog`, `RunOutcome`, `RunResources`, `RunResultView`, `SelectionMode`, `SkillFlowController`, `SkillKind`, `SkillTriggerPanel`, `StatusBarView`, `TraitPolarity`, `UiClickKind`, `UiClickSound`, `UiFactory`, `UiPalette`, `UnitCharacter`, `UnitIconView`, `UnitManager`, `UnitRosterView`, `UnitState`, `UnitTalent`, `WarningView`, `WorkshopMode`, `ZoneAptitude` | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/WireApPips.cs` | `UnitIconView` | `Run()` | `Assets/V2/Prefabs/ScoutIcon.prefab` |
| `AgentScripts/WireCoreItemArt.cs` | `StatusBarView` | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/WireCrystalReveal.cs` | `CrystalRevealView`, `StatusBarView` | `Run()` | In-memory / scene hierarchy |
| `AgentScripts/WireSkillPanel.cs` | `CharacterHandPanel`, `DispatchActionPanel`, `SkillFlowController`, `SkillTriggerPanel`, `UnitRosterView`, `WarningView` | `Apply()` | `Assets/V2/Prefabs/UI/SkillTriggerPanel.prefab` |

## Runtime scripts called by agent utilities

| Runtime type | Agent consumers | Resulting relationship |
|---|---|---|---|
| `AudioDirector` (`Assets/V2/Scripts/System/AudioDirector.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `BaseWorkController` (`Assets/V2/Scripts/Controllers/BaseWorkController.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `CharacterHandPanel` (`Assets/V2/Scripts/UI/CharacterHandPanel.cs`) | `AgentScripts/BuildUIPrefabs.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireSkillPanel.cs` | Agent utility directly references/manipulates runtime behavior. |
| `CoreItemKind` (`Assets/V2/Scripts/CoreItemKind.cs`) | `AgentScripts/DemoCoreItems.cs`, `AgentScripts/DemoCrystalReveal.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `CoreItemVariant` (`Assets/V2/Scripts/CoreItemKind.cs`) | `AgentScripts/DemoCoreItems.cs`, `AgentScripts/DemoCrystalReveal.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `CrystalRevealView` (`Assets/V2/Scripts/UI/CrystalRevealView.cs`) | `AgentScripts/DemoCrystalReveal.cs`, `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireCrystalReveal.cs` | Agent utility directly references/manipulates runtime behavior. |
| `DayManager` (`Assets/V2/Scripts/Controllers/DayManager.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `DiceRollView` (`Assets/V2/Scripts/DiceRollView.cs`) | `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `DispatchActionPanel` (`Assets/V2/Scripts/UI/DispatchActionPanel.cs`) | `AgentScripts/BuildUIPrefabs.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireSkillPanel.cs` | Agent utility directly references/manipulates runtime behavior. |
| `EndDayTrigger` (`Assets/V2/Scripts/UI/EndDayTrigger.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `FogGaugeView` (`Assets/V2/Scripts/UI/FogGaugeView.cs`) | `AgentScripts/TestPolish.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GameAudioLibrary` (`Assets/V2/Scripts/System/GameAudioLibrary.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GatherDispatchController` (`Assets/V2/Scripts/Controllers/GatherDispatchController.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GatherDispatchResult` (`Assets/V2/Scripts/Controllers/GatherDispatchController.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GatherMapController` (`Assets/V2/Scripts/Controllers/GatherMapController.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GatherResolver` (`Assets/V2/Scripts/System/GatherResolver.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GatherResultTier` (`Assets/V2/Scripts/System/GatherResolver.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GatherZone` (`Assets/V2/Scripts/Entities/GatherZoneData.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GatherZoneConfig` (`Assets/V2/Scripts/Entities/GatherZoneData.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `GatherZoneDatabase` (`Assets/V2/Scripts/System/GatherZoneDatabase.cs`) | `AgentScripts/TestPolish.cs` | Agent utility directly references/manipulates runtime behavior. |
| `HelpPanelView` (`Assets/V2/Scripts/UI/HelpPanelView.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `HoverHighlight` (`Assets/V2/Scripts/UI/HoverHighlight.cs`) | `AgentScripts/TestPolish.cs` | Agent utility directly references/manipulates runtime behavior. |
| `HudTooltip` (`Assets/V2/Scripts/UI/HudTooltip.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `HudTooltipContent` (`Assets/V2/Scripts/UI/HudTooltip.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `HudTooltipTrigger` (`Assets/V2/Scripts/UI/HudTooltipTrigger.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `HudTopBar` (`Assets/V2/Scripts/UI/HudTopBar.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `InventoryItemType` (`Assets/V2/Scripts/System/RunResources.cs`) | `AgentScripts/DemoState.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `LogKind` (`Assets/V2/Scripts/System/RunLog.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `LogMessagePanel` (`Assets/V2/Scripts/UI/LogMessagePanel.cs`) | `AgentScripts/BuildUIPrefabs.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `LootAmount` (`Assets/V2/Scripts/Entities/GatherZoneData.cs`) | `AgentScripts/TestPolish.cs` | Agent utility directly references/manipulates runtime behavior. |
| `MapNodeView` (`Assets/V2/Scripts/UI/MapNodeView.cs`) | `AgentScripts/DemoPips.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `NewGamePromptView` (`Assets/V2/Scripts/UI/NewGamePromptView.cs`) | `AgentScripts/TestTutorial.cs` | Agent utility directly references/manipulates runtime behavior. |
| `OptionsPanelView` (`Assets/V2/Scripts/UI/OptionsPanelView.cs`) | `AgentScripts/TestPolish.cs` | Agent utility directly references/manipulates runtime behavior. |
| `RedFogOverlay` (`Assets/V2/Scripts/UI/RedFogOverlay.cs`) | `AgentScripts/TestPolish.cs` | Agent utility directly references/manipulates runtime behavior. |
| `RightClickCancel` (`Assets/V2/Scripts/UI/RightClickCancel.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `RunLog` (`Assets/V2/Scripts/System/RunLog.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `RunOutcome` (`Assets/V2/Scripts/Controllers/DayManager.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `RunResources` (`Assets/V2/Scripts/System/RunResources.cs`) | `AgentScripts/DemoCoreItems.cs`, `AgentScripts/DemoCrystalReveal.cs`, `AgentScripts/DemoState.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `RunResultView` (`Assets/V2/Scripts/UI/RunResultView.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `RunStats` (`Assets/V2/Scripts/System/RunStats.cs`) | `AgentScripts/TestTutorial.cs` | Agent utility directly references/manipulates runtime behavior. |
| `SaveSystem` (`Assets/V2/Scripts/System/SaveSystem.cs`) | `AgentScripts/TestTutorial.cs` | Agent utility directly references/manipulates runtime behavior. |
| `SceneFlow` (`Assets/V2/Scripts/System/SceneFlow.cs`) | `AgentScripts/TestTutorial.cs` | Agent utility directly references/manipulates runtime behavior. |
| `SelectionMode` (`Assets/V2/Scripts/UI/CharacterHandPanel.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `SkillFlowController` (`Assets/V2/Scripts/UI/SkillFlowController.cs`) | `AgentScripts/DemoState.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireSkillPanel.cs` | Agent utility directly references/manipulates runtime behavior. |
| `SkillKind` (`Assets/V2/Scripts/UI/SkillTriggerPanel.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `SkillTriggerPanel` (`Assets/V2/Scripts/UI/SkillTriggerPanel.cs`) | `AgentScripts/BuildUIPrefabs.cs`, `AgentScripts/DemoState.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireSkillPanel.cs` | Agent utility directly references/manipulates runtime behavior. |
| `StatusBarView` (`Assets/V2/Scripts/UI/StatusBarView.cs`) | `AgentScripts/DemoCoreItems.cs`, `AgentScripts/DemoCrystalReveal.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireCoreItemArt.cs`, `AgentScripts/WireCrystalReveal.cs` | Agent utility directly references/manipulates runtime behavior. |
| `TraitPolarity` (`Assets/V2/Scripts/Entities/UnitCharacter.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `TutorialDirector` (`Assets/V2/Scripts/UI/TutorialDirector.cs`) | `AgentScripts/TestTutorial.cs` | Agent utility directly references/manipulates runtime behavior. |
| `TutorialOverlay` (`Assets/V2/Scripts/UI/TutorialOverlay.cs`) | `AgentScripts/TestTutorial.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UiClickKind` (`Assets/V2/Scripts/UI/UiClickKind.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UiClickSound` (`Assets/V2/Scripts/UI/UiClickSound.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UiFactory` (`Assets/V2/Scripts/UI/UiFactory.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UiPalette` (`Assets/V2/Scripts/UI/UiPalette.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UnitCharacter` (`Assets/V2/Scripts/Entities/UnitCharacter.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UnitIconView` (`Assets/V2/Scripts/UI/UnitIconView.cs`) | `AgentScripts/BuildUIPrefabs.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireApPips.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UnitManager` (`Assets/V2/Scripts/System/UnitManager.cs`) | `AgentScripts/DemoState.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UnitRosterView` (`Assets/V2/Scripts/UI/UnitRosterView.cs`) | `AgentScripts/BuildUIPrefabs.cs`, `AgentScripts/DemoPips.cs`, `AgentScripts/DemoState.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestTutorial.cs`, `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireSkillPanel.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UnitState` (`Assets/V2/Scripts/Entities/UnitCharacter.cs`) | `AgentScripts/DemoState.cs`, `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `UnitTalent` (`Assets/V2/Scripts/Entities/UnitCharacter.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `WarningView` (`Assets/V2/Scripts/UI/WarningView.cs`) | `AgentScripts/TestUiRedesign.cs`, `AgentScripts/WireSkillPanel.cs` | Agent utility directly references/manipulates runtime behavior. |
| `WorkshopMode` (`Assets/V2/Scripts/WorkshopMode.cs`) | `AgentScripts/TestPolish.cs`, `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |
| `ZoneAptitude` (`Assets/V2/Scripts/Entities/UnitCharacter.cs`) | `AgentScripts/TestUiRedesign.cs` | Agent utility directly references/manipulates runtime behavior. |