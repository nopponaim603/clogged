# รายงานผลงานของเอกราช (25-30 พฤศจิกายน 2026)

**Version:** 1.0 | **Last Updated:** 2026-12-03  
**Owner:** เอกราช สถานสถิตย์ (เอก / EikiSawa)  
**Git Author:** Eakkarat Satansathit `<shigure.ab@gmail.com>`  
**Scope:** 5 commits in `main`, from 2026-11-25 to 2026-11-30

## สรุปภาพรวม

เอกราชปรับปรุงเอกสารเกม Unity V2 เพิ่มโครงสร้างฉาก prototype และจัดทำเอกสารถอดโครงสร้าง script ของ Unity งานเหล่านี้ทำให้เห็นความเชื่อมโยงระหว่าง Google Doc A 0.2, GDD ปัจจุบัน และ implementation ของ V2 ชัดขึ้น

5 commits เปลี่ยนแปลงไฟล์เฉพาะ 21 ไฟล์ รวม 1,582 บรรทัดที่เพิ่มและ 69 บรรทัดที่ลบ เนื้อหาประกอบด้วยเอกสาร ข้อมูล Unity scene และไฟล์ `.meta` ไม่มีหลักฐานว่ามีการเพิ่มระบบ runtime C# ใหม่หรือทดสอบ Play Mode

## ผลงานที่ดำเนินการ

### 1. ปรับ GDD และเทียบสเปกต้นทาง

- ปรับเอกสาร concept, mechanics, narrative, art direction, audio direction และดัชนีเอกสารให้สอดคล้องกับ Unity V2
- เพิ่ม [05-source-alignment.md](../../gdd/05-source-alignment.md) เพื่อเทียบ Google Doc A 0.2 กับกติกา Unity V2
- เพิ่ม [Game Loop.drawio](../../gdd/Game%20Loop.drawio) สำหรับแผนภาพ game loop
- แยกกติกาที่ตกลงแล้ว ประเด็นที่รอตัดสินใจ และจุดที่ implementation ยังไม่ตรงสเปก โดยช่องว่างหลักคือ Hard Success threshold ซึ่ง GDD ใช้ `SV / 2` แต่ Unity ยังคงใช้ค่าอื่น
- ปรับรายการแหล่งอ้างอิงใน [google-drive-index.md](../../wiki/google-drive-index.md)

### 2. จัดโครงสร้าง Unity prototype scene

- เพิ่มโฟลเดอร์ `Assets/Prototypes` พร้อม Unity asset metadata
- เพิ่ม `GameMechanicSandbox`, โฟลเดอร์ scene และโฟลเดอร์ scripts พร้อมไฟล์ metadata
- เพิ่ม [GameMechanicPrototype.unity](../../../Unity-Projects/Assets/Prototypes/GameMechanicSandbox/Scenes/GameMechanicPrototype.unity) และไฟล์ `.meta`
- ฉากมี Main Camera, Directional Light, Cube และ Box GameObject 2 ตัว ซึ่งเป็นโครงสำหรับทดลองกลไก ยังไม่มีหลักฐานว่า prototype มี gameplay behavior ที่สมบูรณ์

### 3. จัดทำเอกสาร reverse engineering ของ Unity

- เพิ่ม [ฐานความรู้ Reverse Engineering](../../wiki/reverse-engineering/README.md)
- เพิ่ม [แผนผัง script dependency](../../wiki/reverse-engineering/architecture/re-script-map.md) สำหรับ flow V2, Day และ Night
- เพิ่ม [แผนผัง AgentScripts และ runtime dependency](../../wiki/reverse-engineering/architecture/re-agent-runtime-links.md)
- เพิ่ม [script inventory](../../wiki/reverse-engineering/scripts/README.md) พร้อม call site ของ runtime, editor และ automation
- เชื่อมฐานความรู้จาก [docs/index.md](../../index.md) และ [wiki.md](../../wiki/wiki.md)

เอกสารระบุว่ามี script 102 ไฟล์ใต้ `Assets` และ 18 ไฟล์ใต้ `AgentScripts` นอกจากนี้ยังระบุความเสี่ยงของ scene flow และ refactor เช่น automation script ที่อ้าง runtime type แต่ไม่ปรากฏในไฟล์ Unity C# project

## ประวัติ commit

| Date | Commit | Scope |
|---|---|---|
| 2026-11-25 | `6159998` | Added GDD source alignment and the draw.io game-loop diagram |
| 2026-11-25 | `c956c5b` | Clarified mechanics, narrative, art, audio, and source-alignment details |
| 2026-11-25 | `943cdd4` | Added the prototype sandbox scene and Unity folder metadata |
| 2026-11-25 | `8ec0e45` | Added root metadata for the Prototypes asset folder |
| 2026-11-30 | `51d591d` | Added reverse-engineering documentation and refined the prototype scene |

## สถานะงาน

| Workstream | Status | Evidence |
|---|---|---|
| GDD และการเทียบ A 0.2 | Done | มีการปรับ GDD, ตาราง source alignment และ game-loop diagram |
| โครง asset ของ Unity prototype | Done as a scene shell | มีฉาก prototype และไฟล์ `.meta` ที่คู่กัน |
| เอกสาร script และ dependency | Done | มี reverse-engineering hub, script map, dependency map และ inventory |
| Prototype gameplay implementation | Not evidenced | 5 commits ไม่มี runtime C# behavior ใหม่ |
| Unity build หรือ Play Mode verification | Not evidenced | Commits ไม่มีผลการ build หรือผลการทดสอบ |

## งานที่ควรทำต่อ

1. แก้ Hard Success threshold ตาม [source alignment](../../gdd/05-source-alignment.md) แล้วเพิ่มผลทดสอบ
2. ตัดสินใจประเด็น A 0.2 ที่ยังเปิดอยู่ ได้แก่ Core Item drops, trait stacking, คำเรียก permanent status และเงื่อนไขแพ้เพิ่มเติมของ V2
3. ตรวจเส้นทางกลับจาก Night ไป ShipDay ใน scene wiring เพราะ script map ไม่พบ C# transition โดยตรง
4. เพิ่มกลไกจริงใน `GameMechanicPrototype.unity` แล้วบันทึกหลักฐาน build และ Play Mode

## เอกสารที่เกี่ยวข้อง

- [Report backlog](../05-report-backlog.md)
- [Unity V2 source alignment](../../gdd/05-source-alignment.md)
- [Reverse-engineering knowledge base](../../wiki/reverse-engineering/README.md)
- [Team roster](../team.md)
