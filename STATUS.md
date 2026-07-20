# N-Grade Odyssey — สถานะโปรเจกต์ (อัปเดตล่าสุด)

**อัปเดต:** 2026-07-20  
**โฟลเดอร์:** `~/Workspace/myidea/n-grade-odyssey`  
**เล่น:** `python3 -m http.server 8765 --bind 0.0.0.0` แล้วเปิด  
- เครื่องนี้: http://127.0.0.1:8765/  
- LAN: http://&lt;IP-Mac&gt;:8765/ (เช่น `192.168.1.35`)

---

## ทิศทางเกม (ล็อกแล้ว)

| หัวข้อ | รายละเอียด |
|--------|------------|
| แนว | 2D pixel top-down + แบทแบบ Deltarune-inspired |
| การต่อสู้ | **ไม่ใช่** bullet-hell หลัก — ตอบโจทย์คณิตก่อน |
| ตอบถูก | ปล่อยท่าโจมตี + ลด HP มอน (ดาเมจตามความยากโจทย์) |
| ตอบผิด / หมดเวลา | มอนโจมตี + ผู้เล่นเสียเลือด |
| กลุ่มเป้าหมาย | เด็ก ป.4 (คณิตโซนแรก) |
| อาร์ต | สไปรต์ฮีโร่ผมน้ำตาลชุดขาว-น้ำเงิน + มอนดำตาแดง + พลังเลข cyan |

เอกสารออกแบบเต็ม: **`GDD.md`** (v0.2 Deltarune direction)

---

## เล่นได้แล้ว (v0.2 prototype)

### Overworld
- [x] แมพ Crystal Academy (widescreen) + กล้องตามตัวละคร
- [x] โลก 1920×1080 / มุมมอง 960×540 (16:9) — แผนที่เลื่อนเมื่อเดิน
- [x] สไปรต์ผู้เล่น+มอน **×2**
- [x] เดิน WASD / ลูกศร
- [x] **D-pad มือถือ** มุมล่างซ้าย (แสดงเสมอ, ซ่อนตอนแบท)
- [x] **มอนสเตอร์เดินลาดตระเวน** ซ้าย-ขวา + walk anim 4 เฟรม
- [x] ชนมอน → flash เข้าแบท
- [x] i-frames หลังจบแบท (กันชนซ้ำทันที)
- [x] HUD: HP / WINS / จำนวนศัตรู (ติดกล้อง)
- [x] เคลียร์มอนหมด → ZONE CLEAR

### Battle (คณิต = FIGHT)
- [x] UI แนว **Deltarune stage**: พื้นดำ + กริดม่วง, ฮีโร่ซ้าย / มอนขวา
- [x] แบท **ซ้อนเฉพาะกรอบเกม** (ไม่เต็ม browser / ไม่ล้นแผนที่)
- [x] ใช้ battle set art: `assets/battle/hero_*`, `monster_*`, `fx_beam`
- [x] แถบล่าง: nameplate HP + enemy HP + เมนู FIGHT/ACT/MERCY + dialog
- [x] FIGHT → **โจทย์เด้ง dialog กลางจอ** + นับถอยหลัง
- [x] ถูก → hero attack pose + beam FX + ดาเมจมอน
- [x] ผิด / หมดเวลา → มอนตี + เสีย HP
- [x] ACT / MERCY
- [x] พาร์ตี้ 1 คน (HERO)
- [x] ชนะ/แพ้ ปิดแบท กลับ overworld

### ดาเมจตามความยาก

| ระดับ | มอน | ดาเมจผู้เล่น | เวลา (วิ) |
|------|-----|-------------|----------|
| ง่าย | Numbling | 12 | 15 |
| กลาง | Fraction Wisp | 20 | 12 |
| ยาก | Decimal Behemoth | 32 | 10 |

พูลโจทย์: บวก/ลบ/คูณ/หาร/เศษส่วนง่าย/ทศนิยม (ป.4-ish)

### มือถือ / LAN
- [x] D-pad สัมผัส
- [x] viewport กันซูม, touch-action
- [x] server bind `0.0.0.0` เข้าจากเครื่องอื่นใน LAN ได้
- [x] แบทเลื่อน/พิมพ์บนมือถือได้

---

## ไฟล์สำคัญ

```
n-grade-odyssey/
├── index.html          ← เกมหลัก (Phaser 3 + battle overlay)
├── GDD.md              ← ออกแบบ
├── STATUS.md           ← ไฟล์นี้ (ความคืบหน้า / ต่อคิว)
├── assets/
│   ├── player.png              idle 32×32
│   ├── player_walk.png         walk 4 เฟรม (เกมใช้)
│   ├── player_walk6.png        walk 6 เฟรม (สำรอง)
│   ├── player_attack.png       ชีทโจมตี 6 เฟรม (ยังไม่ผูกแอนิมในแบทเต็ม)
│   ├── map_numeria.png         ฉาก overworld (Crystal Academy)
│   ├── numbling.png / fraction_wisp.png / decimal_behemoth.png  (idle/battle)
│   ├── numbling_walk.png / fraction_wisp_walk.png / decimal_behemoth_walk.png  (overworld 4-frame)
│   ├── portrait_player.png / portrait_monster.png
│   ├── monster_anim.png
│   ├── cut_walk/               ครอปดิบชุดเดิน
│   ├── cut_battle/             ครอปดิบชุดโจมตี+FX (ถ้ามี)
│   └── _old_backup/            สไปรต์เก่า
└── .gitignore
```

---

## คิวทำต่อ (เมื่อตื่นมาลุย)

### ลำดับแนะนำ
1. **แอนิมโจมตีในแบท** — ใช้ `player_attack.png` / เฟรมจาก `cut_battle` ตอนตอบถูก (ตอนนี้มีแค่ FX ข้อความ + แฟลชมอน)
2. **SOUL dodge (ทางเลือก)** — กล่องหัวใจหลบช่วงมอนโจมตี แบบ DR เบาๆ
3. **ไทล์แมพจริง** — แทนพื้น grid เปล่า (academy / valley tiles)
4. **NPC + บทพูดสั้น** — ครูเลขา / tutorial โจทย์แรก
5. **EXP / Wisdom Coin / เลเวล** ตาม GDD
6. **เซฟเกม** localStorage
7. **แยกโจทย์ตามชนิดมอนให้ตรงหลักสูตร** มากขึ้น + ตัวเลือกหลายข้อ (นอกเหนือพิมพ์)
8. **เสียง** SFX เดิน / ถูก / ผิด / เข้าแบท
9. **PWA / เต็มจอมือถือ** + ปุ่ม FIGHT ใหญ่ขึ้นบนจอเล็ก
10. โซน 2–5 (วิทย์ ไทย อังกฤษ สังคม)

### บั๊ก / หนามที่รู้
- Walk ชีทเป็นมุมด้านข้างเป็นหลัก — ยังไม่แยก 4 ทิศ
- `player_attack.png` ยังไม่เล่นเป็น spritesheet ในฉากแบท
- โจทย์เศษส่วนรับทั้ง `a/b` และทศนิยม — ควรเทสต์บนมือถือจริง
- HP overworld กับ HP ในแบทยังแยกกัน (แบทรีเซ็ต 20 ทุกไฟต์)
- Server ต้องรันเองทุกครั้ง (ยังไม่มี deploy)

---

## วิธีรันเร็ว

```bash
cd ~/Workspace/myidea/n-grade-odyssey
python3 -m http.server 8765 --bind 0.0.0.0
# เปิด http://127.0.0.1:8765/
# มือถือวงเดียว: http://$(ipconfig getifaddr en0):8765/
```

---

## บันทึกสั้นสำหรับเซสชันหน้า

> Prototype เดิน + ชนมอน + แบทคณิตแนว Deltarune ใช้ได้แล้ว ทั้งเดสก์ท็อปและมือถือ (D-pad)  
> ศิลป์ฮีโร่/มอนจาก asset sheet ที่ครอปใส่ `assets/` แล้ว  
> งานถัดไปที่คุ้มสุด: ผูกแอนิมโจมตีตอนตอบถูก + แมพ/NPC เล็กน้อย

หลับฝันดี — ไว้มาลุยต่อ 👊
