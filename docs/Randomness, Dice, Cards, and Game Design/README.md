# Randomness, Dice, Cards, and Game Design

**Version:** 1.0 | **Last Updated:** 2026-12-14

ชุดเอกสารอ้างอิงสำหรับออกแบบความสุ่มในเกม ครอบคลุมหลักการออกแบบ การเลือกการกระจายตัว และการเปรียบเทียบวิธีทอยลูกเต๋า

## ลำดับการอ่าน

1. [Randomness in Game](./Randomness_in_Game.md) — ภาพรวมของความสุ่ม ลูกเต๋า ไพ่ Input/Output Randomness และผลต่อความรู้สึกของผู้เล่น
2. [Distributions in Game](./Distributions_in_Game.md) — การกระจายตัวแบบต่าง ๆ Expected Value, Variance และตัวอย่างการใช้งานในเกม
   1. เพื่อนำไปปรับใช้กับระบบ การันตี การสุ่ม ตามยอดที่กำหนดไว้
3. [Drop vs Multiple Rolls](./Drop_vs_MultipleRolls/Comparison_Drop_vs_MultipleRolls.md) — เปรียบเทียบตัวเลข แนวโน้ม และกราฟของวิธี Drop กับการทอยซ้ำ
   1. เพื่อนำไปปรับใช้กับระบบ Random ให้มีผลที่คาดหวังได้มากขึ้น

## เอกสารที่เกี่ยวข้อง

- [Randomness in clogged](../wiki/development/randomness.md) — การใช้งาน Randomness จริงในโครงการ Seed, Save และแนวทางทดสอบ
- [Project Index](../index.md)
- [Project Wiki](../wiki/wiki.md)

## สาระสำคัญ

- เลือกความสุ่มจากประสบการณ์ที่ต้องการสร้าง ไม่ใช่จากค่าเฉลี่ยเพียงอย่างเดียว
- พิจารณา Agency ของผู้เล่นและผลกระทบจากผลลัพธ์ที่น่าสงสารติดต่อกัน
- ใช้ Distribution และวิธีทอยที่เหมาะกับความเสถียร ความผันผวน และความรู้สึกควบคุมได้ของระบบ
- อ้างอิงกราฟประกอบเมื่อเปรียบเทียบ Drop กับ Multiple Rolls
