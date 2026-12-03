# Script Dependency Map

**Last Updated:** 2026-11-30

เอกสารนี้สรุป script topology ของ Unity project และตอบว่า script แต่ละกลุ่มถูกเรียกใช้จาก C#, Unity scene/prefab หรือ tooling อย่างไร

## Scope

- Runtime/editor scripts under `Assets`: 102 ไฟล์
- External automation/test scripts under `AgentScripts`: 18 ไฟล์
- ไม่พบโฟลเดอร์ชื่อ `Scirpts`; โฟลเดอร์ที่มีจริงคือ `Scripts` ใต้ `Assets/Day`, `Assets/V2`, `Assets/Night/NPC` และโฟลเดอร์ automation ชื่อ `AgentScripts` (ส่วน Night combat อยู่ใต้ `Assets/Night/VS`)
- `Assets/Scripts` ที่ root ของ Unity project ไม่มีไฟล์ `.cs`; การวิเคราะห์จึงครอบคลุม script ทุกตำแหน่งจริงใน `Assets` เพื่อไม่ตกหล่น
- รายละเอียดรายไฟล์และ call-site อยู่ใน [Script Inventory](../scripts/README.md)
- ความสัมพันธ์ระหว่าง AgentScripts กับ runtime อยู่ใน [AgentScripts ↔ Runtime Dependency Map](re-agent-runtime-links.md)

## Subsystems found

### V2: title → tutorial/core run

- `MainMenuController` เป็น UI entry point ของ MainMenu และเรียก `SceneFlow.NewGameFromMenu`, `Continue`, options และ `Quit`
- หลัง New Game เข้า Core แล้ว `RunBootstrap` เรียก `NewGamePromptView`; ปุ่ม tutorial ของ prompt จึงเรียก `SceneFlow.NewTutorial`
- `SceneFlow` โหลด `MainMenu`, `Tutorial` และ `Core`; ใช้ `SaveSystem` สำหรับ continue/new game state
- `RunBootstrap` เป็น scene initializer (execution order 1000) สำหรับ `Core`; สร้าง HUD/audio/dice, consume save และ restore `DayManager`, `RunResources`, `UnitManager`, `RunStats`
- `DayManager` ควบคุม end-day, feeding, starvation, AP refresh, win/loss และ save checkpoint
- `GatherMapController` + `GatherDispatchController` + `GatherResolver` เชื่อมการเลือก node, dispatch unit, resolve outcome และ update resources/state
- `SkillFlowController`, `SkillTriggerPanel`, `DispatchActionPanel`, `CharacterHandPanel` เป็น action/UI orchestration layer
- UI views ส่วนใหญ่ถูก Unity lifecycle หรือ serialized `Button.onClick` เรียกใช้ จึงต้องตรวจ scene binding ร่วมกับ C# caller

### Day: ShipDay → Night

- `GameManager` เป็น singleton/DontDestroyOnLoad bridge ของ `CrewManager`, `ResourceManager`, `MissionManager`, `TimeManager` และ UI controllers
- `ShipDaySceneBootstrap` เชื่อม scene objects/prefabs เข้า `GameManager` แล้วเรียก initialization หลัง scene พร้อม
- `PlayerController` ส่งแผน/mission; `MissionManager` จัด worker queue และ `TimeManager` ขับ day clock
- end day: `TimeManager.OnDayEnded` → `GameManager.HandleDayEnded` → summary UI → `SceneManager.LoadScene("Night")`
- ระบบนี้อยู่คนละ flow กับ V2 และใช้ type `GameManager` แบบ Day โดยไม่มี source dependency ข้ามไป V2

### Night: wave combat and NPC generation

- `NightGameManager` จัด game-over/retry ของ Night scene
- wave path: `WaveManager`/`EnemySpawner` → `EnemyMove`/`EnemyHealth` และ `EnemyManager`
- placement path: `UnitPlacement`/`PlacementPoint`/`UnitSlot` → `PlayerUnit`/`Turret`/health classes
- `NPCGenerator` + `NPCData` เป็น subsystem แยกสำหรับ NPC
- ไม่พบ direct dependency จาก Day/V2 ไปยัง Night C# โดยใช้ type โดยตรง; coupling หลักคือชื่อ scene จาก Day `GameManager` และ scene wiring

## Scene entry and transition map

| From | To | Trigger | Owner |
|---|---|---|---|
| MainMenu | Core | New Game/Continue | `SceneFlow` |
| Core goal prompt | Tutorial | Tutorial button on goal card | `RunBootstrap` / `NewGamePromptView` → `SceneFlow.NewTutorial` |
| Tutorial | Core | Tutorial completion | `TutorialDirector` → `SceneFlow.NewGame` |
| Core | MainMenu | Result/menu | `RunResultView` / `HudTopBar` → `SceneFlow` |
| ShipDay | Night | Day summary continue | Day `GameManager` |
| Night | ShipDay | Return path must be verified from scene wiring/remaining script references | No direct C# transition found |

## Relationship between the two folders

- `Assets` เป็น production/runtime/editor source ที่ Unity compile และ scene/prefab อ้างอิงผ่าน GUID
- `AgentScripts` เป็น source ภายนอกสำหรับ editor automation, demos, wiring และ regression checks; Unity project ไม่ compile โฟลเดอร์นี้
- AgentScripts **เกี่ยวข้องกับ Assets** โดยอ้าง type เช่น `DayManager`, `UnitManager`, `RunResources`, `MapNodeView`, `UiFactory`, `TutorialDirector`
- AgentScripts สามารถเพิ่ม/แก้ GameObject, prefab, scene, serialized fields หรือเรียก runtime method ผ่าน reflection และ `Button.onClick`; ผลลัพธ์ของ AgentScripts จึงถูกเก็บใน assets ในขณะที่ตัว AgentScripts เองไม่เป็น runtime dependency
- ไม่มี direct dependency กลับจาก `Assets` ไปหา `AgentScripts`

## Refactor cautions

1. เปลี่ยนชื่อ class/public method ใน `Assets` ต้องตรวจ call site ใน `AgentScripts` แม้ compiler จะไม่เตือน เพราะ AgentScripts อยู่นอก `.csproj`
2. MonoBehaviour ที่ไม่มี C# caller อาจถูกผูกกับ scene/prefab หรือ UnityEvent; อย่าลบจากข้อมูล compiler-only
3. `SceneFlow` คุม V2 scene flow ส่วน Day `GameManager` คุม ShipDay/Night; ทั้งสองชั้นไม่ได้เป็น unified scene manager
4. Singleton globals (`Instance`) สร้าง coupling ระหว่าง UI/controller/system; inventory จะแสดงไฟล์ที่อ้างอิงจริง
5. มีการใช้ reflection บางจุดใน AgentScripts เพื่อเรียก private methods ทำให้ rename private method อาจทำ tooling พังโดยไม่ compile fail
