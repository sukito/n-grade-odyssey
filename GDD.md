# Game Design Document (GDD)
## N-Grade Odyssey
**เวอร์ชัน:** v0.2.1 (playable prototype + mobile D-pad)  
**แนว:** 2D Pixel Top-down RPG + Turn-based Battle (Deltarune-inspired) + Educational Math Quiz  
**เป้าผู้เล่น:** เด็ก ป.4 (และผู้ปกครองเล่นด้วยได้)  
**สถานะ implement:** ดู `STATUS.md` — overworld + battle quiz เล่นได้แล้ว (เดสก์ท็อป/มือถือ/LAN)

---

## 1. Direction Change (ทำไมเปลี่ยน)

เดิม: Ragnarok-style overworld + quiz popup ตรงๆ  
**ใหม่:** โทนภาพและจังหวะการเล่นใกล้ **Deltarune**

| ยืมจาก Deltarune | ปรับให้เป็นเกมการศึกษา |
|------------------|-------------------------|
| Overworld top-down สำรวจ | โซนวิชา / ปริศนาความรู้ |
| เข้าแบทเทิลแยกฉาก | Knowledge Encounter |
| เมนู FIGHT / ACT / ITEM / MERCY | FIGHT = โจทย์คณิต |
| (SOUL dodge — แผนต่อ) | ผิด/หมดเวลา = มอนตีตรง (v0.2) |
| กล่องข้อความ / โทนบทพูดมีตัวตน | NPC และมอนมีมุก |
| Understanding / Mercy | MERCY = หนี (ขยาย SPARE ทีหลัง) |

**ลูปแบทที่ล็อกแล้ว (สำคัญ):**
1. ผู้เล่นเลือก FIGHT  
2. ขึ้นโจทย์คณิต + เวลานับถอยหลัง  
3. **ตอบถูก → ปล่อยท่าโจมตี → ลด HP มอน** (ดาเมจมาก/น้อยตามความยากโจทย์)  
4. **ตอบผิดหรือหมดเวลา → มอนโจมตี → ผู้เล่นเสียเลือด**

---

## 2. Premise

เด็กคนหนึ่งหลุดเข้า **Dark Classroom / Numeria Dark Valley** — โลกเงาของความรู้  
“ความไม่เข้าใจ” กลายเป็นมอนสเตอร์  
แสงเดียวที่พาออกได้คือ **Understanding** (ความเข้าใจ)  
โทน: มืดนิด อบอุ่น มีอารมณ์ขัน — คล้าย Deltarune ที่เล่นได้ทุกวัย

---

## 3. Core Loop (implemented + planned)

```
Overworld (เดิน / มือถือใช้ D-pad)
   │
   ├─▶ ชนมอน ──▶ Battle Transition (flash)
   │
   └─▶ BATTLE
         ├─ MENU: FIGHT | ACT | MERCY
         ├─ FIGHT → Quiz + Timer
         │     ถูก → Attack FX + enemy HP↓ (by difficulty)
         │     ผิด/หมดเวลา → enemy attack + player HP↓
         └─ Win (enemy HP 0) / Lose (player HP 0) / Flee
```

---

## 4. Visual / Controls

### Visual
- Overworld: พื้นมืด น้ำเงิน-ม่วง, grid จาง, pixel art
- Battle: พื้นดำ ขอบขาว ข้อความเหลือง หัวใจ/FX ตัวเลข cyan
- สไปรต์: ฮีโร่ชุดขาว-น้ำเงิน, มอนดำตาแดง (จาก asset sheet)

### Controls
| แพลตฟอร์ม | เดิน | แบท |
|-----------|------|-----|
| Desktop | WASD / ลูกศร | คลิกเมนู, พิมพ์คำตอบ, Enter ส่ง |
| Mobile | **D-pad มุมล่างซ้าย** | แตะเมนู, คีย์บอร์ดนัมเบอร์ |

---

## 5. Battle numbers (v0.2 code)

| มอน | pool | max HP | atk | quiz dmg (ถูก) | timer |
|-----|------|--------|-----|----------------|--------|
| Numbling | easy | 40 | 4 | 12 | 15s |
| Fraction Wisp | medium | 60 | 6 | 20 | 12s |
| Decimal Behemoth | hard | 100 | 9 | 32 | 10s |

หมดเวลา: ดาเมจใส่ผู้เล่น ≈ atk+2

---

## 6. โซนวิชา (แผน)

| # | วิชา | โซน | สถานะ |
|---|------|------|--------|
| 1 | คณิต | Numeria Dark Valley | prototype แมพโล่ง + 5 มอน |
| 2–5 | วิทย์/ไทย/อังกฤษ/สังคม | ตามชื่อเดิมใน GDD เก่า | ยังไม่ทำ |

**Hub:** Wisdom Gate — ยังไม่ทำ

---

## 7. Level / Class (แผน — ยังไม่โค้ด)

- EXP จากชนะ, curve `100 × level`
- Class ที่ Lv.10 ผ่าน Class Trial
- Traveler → Calculator / Explorer / Wordsmith / Linguist / Historian

---

## 8. ขอบเขต

### ทำแล้ว (v0.2.1)
- Overworld เดิน + มอน + มือถือ D-pad
- แบทคณิต FIGHT/ACT/MERCY + ไทเมอร์ + ดาเมจตามความยาก
- LAN play ผ่าน static server
- Asset ครอปจากชีทเดิน/โจมตี/พอร์เทรต

### ทำต่อ (ดู STATUS.md)
- แอนิมโจมตีจริง, SOUL dodge เบา, tilemap, NPC, EXP, เซฟ, เสียง, โซนอื่น

---

## 9. Success criteria ปัจจุบัน

1. เปิดเกมแล้วรู้สึกแนว Undertale/Deltarune ภายใน ~10 วินาที  
2. มือถือเดินด้วย D-pad ได้  
3. ครบ 1 แบท: เมนู → โจทย์ → ถูก/ผิด → ชนะหรือแพ้ โดยไม่ค้าง  
4. โจทย์ยังเป็นคณิต ป.4-ish และยากขึ้นตามชนิดมอน  
