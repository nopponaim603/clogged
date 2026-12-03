# Reverse Engineering — Knowledge Base

**Last Updated:** 2026-11-30

ชุดเอกสารถอดโครงสร้าง Unity script และตำแหน่งที่ถูกเรียกใช้จาก source, scene/prefab และ automation tooling

## โครงสร้างเอกสาร

| หมวด | ไฟล์ | สถานะ |
|---|---|---|
| Architecture / script map | [re-script-map.md](architecture/re-script-map.md) | 🟢 Done |
| AgentScripts vs runtime | [re-agent-runtime-links.md](architecture/re-agent-runtime-links.md) | 🟢 Done |
| Script inventory & call sites | [README.md](scripts/README.md) | 🟢 Done |

## วิธีใช้

- ก่อน refactor: ดู script ใน inventory → ตรวจ scene/prefab binding, runtime caller และ known method call
- ก่อนรัน AgentScripts: ดู dependency map ว่า utility อ้าง runtime type ไหน
- ก่อนเปลี่ยน scene flow: ดู architecture map เพื่อแยก V2 flow ออกจาก Day/Night legacy flow
