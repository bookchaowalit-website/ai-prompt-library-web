# 01 — Business process (As-Is / To-Be)

ai-prompt-library-web (Prompt Workbench) คือชั้นเก็บสูตร prompt ที่ทำงานในเบราว์เซอร์ล้วน: มี recipe ตัวอย่าง 4 อัน ผู้ใช้ (solo builder หรือผู้เยี่ยมชม portfolio) กรอง ค้น แก้ ก๊อปปี้ เพิ่ม และลบได้ โดยเก็บใน localStorage ของเครื่องตัวเองเท่านั้น

Last reviewed: 2026-11-28 · commit `4ffb3e5`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart TD
  OPEN["เปิดหน้าเว็บ"] --> SSR["server render + first paint ใช้ SEED 4 recipe"]
  SSR --> LOAD["อ่าน localStorage prompt-workbench-v2 (useSyncExternalStore)"]
  LOAD --> VALID{"parseRecipes ผ่าน?"}
  VALID -->|"entry เสีย"| SKIP["ข้าม entry นั้น ไม่ crash"]
  VALID -->|"ผ่าน"| LIST["รายการ recipe"]
  SKIP --> LIST
  LOAD -.->|"storage ถูกบล็อก (private mode)"| MEM["ใช้ค่าในหน่วยความจำ ไม่เก็บข้ามรอบ"]
  MEM --> LIST
  LIST --> FILTER["กรอง stage/area + ค้นข้อความ (filterRecipes)"]
  FILTER --> EDIT["เปิด recipe: แก้ (draft ผูกกับ recipe) / บันทึก revision / copy"]
  EDIT -->|"Save"| WRITE["เขียน localStorage"]
  LIST --> ADD["Add recipe (ต้องมีชื่อ+instruction) / Remove พร้อม Undo"]
  ADD --> WRITE
  EDIT -->|"Copy"| CLIP["navigator.clipboard.writeText"]
  MCP["POST /api/mcp: get_all, get_by_id, search"] --> SEEDONLY["ตอบจาก SEED เท่านั้น (ไม่เห็นข้อมูลในเบราว์เซอร์)"]
```

Sources: `app/page.tsx`, `lib/prompts.ts`, `lib/local-store.ts`, `app/api/mcp/route.ts`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด/เอกสาร:

- ไม่มี backend/ฐานข้อมูล ไม่เรียกโมเดล; `{{...}}` เป็นข้อความธรรมดา
- `/api/mcp` เป็น JSON-RPC แบบ stateless: error ทุกชนิด (รวม method/tool ไม่รู้จัก) ตอบ HTTP 400 พร้อม code JSON-RPC
- error ฝั่งเว็บและ server ไป Sentry เมื่อมี `NEXT_PUBLIC_SENTRY_DSN` (`lib/sentry.ts`); `PRODUCT.md` ว่าตั้งบน Vercel แล้ว แต่ใช้ได้เมื่อ deploy ครั้งถัดไป [ต้องยืนยัน]
- ข้อจำกัดที่บันทึกไว้ใน `PRODUCT.md` §Known limits (focus หลัง Undo, ตำแหน่ง Undo, Undo เปิด recipe ที่ถูกกรองซ่อน) เป็น app ที่ freeze ไม่แก้

## To-Be

ไม่มี To-Be ที่เขียนไว้

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel Git link ชี้ repo ชื่อเก่า push `main` จึงไม่ deploy (deploy ด้วย CLI เท่านั้น) → owner เชื่อม Vercel Git กับ repo นี้ | todo | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9) |
| G2 | ไม่มี To-Be ของกระบวนการ → owner กำหนด (หรือยืนยันว่าแอปนี้คงขอบเขตปัจจุบัน) | decide | owner | ไม่มีใน `PRODUCT.md` / `docs/` |

## Open questions

- production ตามหลัง `main` อยู่เท่าไร (PRODUCT.md: ไม่มี Sentry, MCP route เก่า) [ต้องยืนยัน]
