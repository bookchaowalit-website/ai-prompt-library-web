# 01 — Business process (As-Is / To-Be)

ai-prompt-library-web (Prompt Workbench) คือชั้นเก็บสูตร prompt ที่ทำงานในเบราว์เซอร์ล้วน: มี recipe ตัวอย่าง 4 อัน ผู้ใช้ (solo builder หรือผู้เยี่ยมชม portfolio) กรอง ค้น แก้ ก๊อปปี้ เพิ่ม และลบได้ โดยเก็บใน localStorage ของเครื่องตัวเองเท่านั้น

Last reviewed: 2026-11-28 · commit `4ffb3e5`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart TD
  OPEN["เปิดหน้าเว็บ"] --> SSR["server render + first paint ใช้ SEED 4 recipe"]
  SSR --> LOAD["อ่าน localStorage prompt-workbench-v2 (useSyncExternalStore)"]
  LOAD --> VALID{"parseRecipes: มีคีย์, เป็น JSON และเป็น array?"}
  VALID -->|"ไม่ (ไม่มีคีย์ / ไม่ใช่ JSON / ไม่ใช่ array)"| SEEDALL["ใช้ SEED ทั้งชุด"]
  VALID -->|"ใช่"| SKIP["กรองทีละ entry: ข้าม entry เสีย ไม่ crash"]
  SEEDALL --> LIST["รายการ recipe"]
  SKIP --> LIST
  LOAD -.->|"storage ถูกบล็อก (private mode)"| MEM["ใช้ค่าในหน่วยความจำ ไม่เก็บข้ามรอบ"]
  MEM --> LIST
  LIST --> FILTER["กรอง stage/area + ค้นข้อความ (filterRecipes)"]
  FILTER --> EDIT["เปิด recipe: แก้ (draft ผูกกับ recipe) / บันทึก revision / copy"]
  EDIT -->|"Save"| WRITE["เขียน localStorage"]
  WRITE -.->|"setItem ล้ม (พื้นที่เต็ม/ถูกบล็อก)"| MEM2["เก็บในหน่วยความจำเท่านั้น: หายเมื่อโหลดหน้าใหม่ แม้ UI แจ้งว่าบันทึกแล้ว"]
  LIST --> ADD["Add recipe (ต้องมีชื่อ+instruction) / Remove พร้อม Undo"]
  ADD --> WRITE
  EDIT -->|"Copy"| CLIP["navigator.clipboard.writeText"]
  MCP["POST /api/mcp (JSON-RPC: initialize, tools/list, tools/call; เครื่องมือ get_all, get_by_id, search เรียกผ่าน tools/call + params.name)"] --> SEEDONLY["ตอบจาก SEED เท่านั้น (ไม่เห็นข้อมูลในเบราว์เซอร์)"]
```

Sources: `app/page.tsx`, `lib/prompts.ts`, `lib/local-store.ts`, `app/api/mcp/route.ts`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด/เอกสาร:

- ไม่มี backend/ฐานข้อมูล ไม่เรียกโมเดล (ข้อยกเว้น: รายงาน error ไป Sentry ตามด้านล่าง); `{{...}}` เป็นข้อความธรรมดา
- `/api/mcp` เป็น JSON-RPC แบบ stateless รองรับเฉพาะ `initialize`, `tools/list`, `tools/call`: error ทุกชนิด (รวม method/tool ไม่รู้จัก) ตอบ HTTP 400 พร้อม code JSON-RPC
- error ฝั่งเว็บและ server ไป Sentry เมื่อมี `NEXT_PUBLIC_SENTRY_DSN` (`lib/sentry.ts`); `PRODUCT.md` ว่าตั้งบน Vercel แล้ว [ต้องยืนยัน]
- CI (`ci.yml`) ไม่มีขั้น deploy; deploy แยกต่างหาก: Vercel project `bookchaowalit-prompt-library-frontend` มี Git link ไป GitHub repo นี้ production branch `main` จึง push เข้า `main` แล้ว deploy (ตรวจผ่าน Vercel API 2026-11-28, ดู G1); production ตอนนี้ = `main` HEAD 3559c6f ซึ่ง deploy ล่าสุดทำผ่าน Vercel CLI
- ข้อจำกัดที่บันทึกไว้ใน `PRODUCT.md` §Known limits (focus หลัง Undo, ตำแหน่ง Undo, Undo เปิด recipe ที่ถูกกรองซ่อน) เป็น app ที่ freeze ไม่แก้

## To-Be

ไม่มี To-Be ที่เขียนไว้

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel Git link ชี้ repo ชื่อเก่า push `main` จึงไม่ deploy (deploy ด้วย CLI เท่านั้น) → owner เชื่อม Vercel Git กับ repo นี้ | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9); Vercel API 2026-11-28: project `bookchaowalit-prompt-library-frontend` Git link → `bookchaowalit-website/ai-prompt-library-web`, production branch `main` |
| G2 | ไม่มี To-Be ของกระบวนการ → owner กำหนด (หรือยืนยันว่าแอปนี้คงขอบเขตปัจจุบัน) | decide | owner | ไม่มีใน `PRODUCT.md` / `docs/` |

## Open questions

- ไม่มีคำถามค้างเรื่อง production ตามหลัง `main`: production = `main` HEAD 3559c6f (ตรวจ 2026-11-28)
