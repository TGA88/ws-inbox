> STATUS · improve-overlay: ⬜ · sent-to-ws: ⬜    ← ⬜pending / ✅done / —N/A · ครบทั้ง 2 → ย้าย `_archive_done/`

# RETRO — generated/ drift หลังแก้ `areas.yml` (2026-07-30)
> ws version ที่เจอ: **v0.43.1** · F1/F3 = **generic → ws** · F2 = **project → overlay**
> จุดยิง: ไม่ใช่ ship event — เจอตอนสำรวจก่อนเริ่ม item "type fit" (§2 draft-first: เจอ friction เมื่อไร draft ได้ทันที)

## §landed-early (เงื่อนไขข้อ 2 ของ `core-retro-lifecycle §2b`)
ของที่ **landed ก่อน `/improve-overlay`** ในรอบนี้ พร้อมเหตุผล — ให้ ritual รอบหน้ารู้ว่าอะไรมาก่อนกำหนด:

| landed | ทำไมไม่รอ | ยึดอะไร |
|---|---|---|
| `PROJECT-INSTRUCTIONS` §โครง code — เปลี่ยน authority `Monorepo §4` → `Workspace-Structure-Final` | governing artifact ชี้ SSOT ที่ถูกแทนแล้ว = ปล่อยไว้คนทำงานผิดต่อ | **สัญญา** (doc ไหนชนะ) ไม่ใช่ path |
| `PROJECT-INSTRUCTIONS` §type fit — quote `areas.yml` รอบ 2 · ชื่อ type → `ws-node-app-by-domain` · เพิ่มบรรทัด Vitest | ข้อความอ้าง state ที่เปลี่ยนไปแล้ว 1 วัน · ชื่อ type เคาะแล้วใน §7.1 | ชื่อ + test runner (สัญญา) |
| `Workspace-Structure-Final §7.1` — `node-app-ports-adapters` → `ws-node-app-by-domain` | 2 ชื่อในหน้าเดียวกัน = คนอ่านต้องเดาว่าอันไหนจริง | ชื่อ |

**ไม่ landed (รอตามแผน):** rel-glob ของ `ws-node-app-by-domain` — `Workspace-Structure-Final` Open Decision #2 + §7.1 ขั้น 1-2 ระบุให้เขียนจากโครงจริง**หลัง** scaffold · เขียนตอนนี้ = ความผิดพลาดเดียวกับ `areas.yml` รอบแรก
> ⚠️ ข้อเสนอเดิมของ AI ในเซสชันนี้คือ "ซ่อม rel-glob ก่อนวันที่ 1" — **ผิด** จับได้เพราะไปอ่าน §7.1 ก่อนพิมพ์ ไม่ใช่เพราะ rule ห้าม → ดู F2 เสนอข้อ 2

## 🐞 findings (1 หัวข้อ = 1 ประเด็น · เรียงหนัก→เบา)

### F1 (main) — แก้ `apply-ws/config/**` แล้วไม่ regenerate = ทุก agent อ่าน manifest ที่ผิด **โดยไม่มีอะไรฟ้องเลย**
- **เจอจริง:** commit `5a69424` (2026-07-29) แก้ anchor `areas.yml` 4 จุด (`./`→`workspaces/node-app/` · เพิ่ม `ws-backend-test` · ตัด `apps/marketing-web/`) แล้ว **merge ผ่าน `/phase-done` จนปิด item** โดยไม่ได้รัน `generate` · 2026-07-30 ลองรัน `bootstrap.sh generate theelite-platform --check` เองแล้วได้:
  ```
  ✗ stale/hand-edited: apply-ws/generated/AGENTS.md
  ✗ stale/hand-edited: apply-ws/generated/cowork/COWORK-INSTRUCTIONS.md
  ✗ orphan generated ×4: claude/apps-marketing-web--content.md · claude/infra--baseline.md
                         codex/apps-marketing-web.md · codex/infra.md
  ✗ missing generated ×12: workspaces-node-app--* · workspaces-infrastructure--* · workspaces-backend-test--*
  ✗ generate --check ไม่ผ่าน
  ```
  → root `AGENTS.md` (ไฟล์แรกที่ resume path สั่งให้อ่าน) ยังประกาศ `ws-node-app` = **ทั้ง repo** · area `apps/marketing-web/` + `infra/` ที่ **`areas.yml` เขียนเองว่าผิด 3 ข้อ** · และ **ไม่มี** `ws-backend-test`
- **ที่แย่ที่สุด — วัดได้ในเซสชันนี้เอง:** vendor `cowork` delivery = paste ด้วยมือ → Cowork session 2026-07-30 ได้ `COWORK-INSTRUCTIONS.md` **ตัวเก่า** เป็น system prompt ⇒ AI เข้างานด้วยแผนที่ผิดตั้งแต่ token แรก และ**ไม่มีทางจับได้เอง เพราะไฟล์ที่ผิดคือไฟล์ที่ทำหน้าที่บอกว่าของจริงอยู่ไหน** (self-referential blind spot — ต่างจาก stale ธรรมดาที่ยังมี ref ให้ไปตรวจ)
- **เสนอ:** ต้องมี **จุดยิง** ไม่ใช่แค่วิธีตรวจ
  1. `/resume` รัน `generate --check` เป็นขั้นแรก (~1 วินาที) — ปัจจุบัน `core-tracking` สั่ง cross-check `git log`/graph แต่ไม่แตะ generated drift เลย
  2. **gate ที่แม่นกว่า:** commit ที่แตะ `apply-ws/config/**` หรือ `apply-ws/overlay/**` **ต้องมีไฟล์ใต้ `apply-ws/generated/**` ใน commit เดียวกัน** → เช็คใน `/phase-done` ก่อน merge (mechanical · ไม่ต้องรัน generate ก็ตรวจได้)
  3. vendor ที่ delivery เป็น **manual paste** ควรถูกยกเป็น action ที่ค้างได้ ไม่ใช่ warning ที่กลืนไปกับ log — `generate` ที่ทำให้ `cowork/COWORK-INSTRUCTIONS.md` เปลี่ยน ควรจบด้วยบรรทัดเดียวชัดๆ ว่า *"ต้อง re-paste ช่อง project Instructions"* + เสนอให้จดลง `_PROGRESS` (paste ไม่เกิด = ทุก session หลังจากนั้นผิดหมด แต่ git เขียวสนิท)
- **rule เดิมครอบเรื่องนี้แล้วไหม?** **มีครึ่งเดียว → rule เดิมล้มเหลว ไม่ใช่ของใหม่** — `core-layout.md` ตารางแถว `apply-ws/generated/` เขียนวิธีตรวจไว้ครบ (`generate <repo> --check` · "committed" · "ห้ามแก้มือ") แต่**ไม่ผูกกับจังหวะไหนของ workflow เลย** ⇒ reachable เฉพาะคนที่นึกขึ้นได้เอง · แก้ที่ `core-tracking`/`core-layout` (เพิ่มจุดยิง) ไม่ใช่เขียน rule ใหม่

### F2 (moderate) — เอกสารที่ประกาศ "แทนที่ของเดิม" ไม่มีขั้นกวาดผู้อ้างอิง → governing artifact ค้าง version
- **เจอจริง:** `Workspace-Structure-Final.md` §8 ประกาศว่าแทน `Monorepo-Architecture-Final-Design.md` §4 แล้ว แต่ `PROJECT-INSTRUCTIONS.md` §โครง code ยังชี้ **`Monorepo §4` เป็น authority** (= governing artifact ที่บังคับ agent ชี้ SSOT ผิด) · §type fit ยัง quote `areas.yml` เป็น `./ → ws-node-app` (รอบ 1) และเสนอชื่อ type `theelite-monorepo` ทั้งที่ §7.1 เคาะ `ws-node-app-by-domain` แล้ว · แถม §7.1 เองใช้ 2 ชื่อขัดกันในหน้าเดียว (หัวข้อ = `ws-node-app-by-domain` · diagram + ขั้นที่ 3 = `node-app-ports-adapters`)
  ทั้งหมดเกิดใน **commit เดียวกัน** ที่เขียน `Workspace-Structure-Final` — คือ "เขียนตัวใหม่เสร็จแล้วลืมกวาดตัวอ้างอิง" ไม่ใช่ drift ข้ามเวลา
- **เสนอ:**
  1. supersede doc = **mechanical sweep ในรอบเดียว**: `grep -rn '<ชื่อไฟล์เก่า>' docs/ apply-ws/overlay/` แล้วแก้ทุกจุด/ติดป้าย — ควรเป็นขั้นบังคับใน checklist ตอนเขียน doc ที่แทนของเดิม (ไม่ใช่ rule ใหม่ทั้งข้อ — เติมใน `core-tracking` §ปิด item หรือ skill ที่ทำ doc)
  2. **เคาะชื่อ/decision ในไฟล์ = ต้องกวาดชื่อเก่าในไฟล์นั้นให้หมดก่อน commit** — §7.1 พิสูจน์ว่า "เคาะแล้ว" กับ "ในไฟล์เหลือชื่อเดียว" เป็นสองเรื่อง · **นี่คือกลไกที่จับข้อเสนอผิดของ AI ในเซสชันนี้ได้** (ดู §landed-early): AI เชื่อ HANDOFF + areas.yml ว่า "rel-glob พังต้องซ่อมด่วน" แล้วเกือบลงมือ — สิ่งที่หยุดไว้คือการเปิด §7.1 อ่านเอง ⇒ **HANDOFF/PROJECT-INSTRUCTIONS ที่ค้าง version ทำให้ agent เสนอสิ่งที่ SSOT ห้ามไว้ตรงตัว**
- **rule เดิมครอบเรื่องนี้แล้วไหม?** ไม่มี — `core-retro-lifecycle §2b` คุม *"อย่าเขียน governing ตอน design ยังไม่นิ่ง"* แต่ไม่มีข้อคุมด้านกลับ: *"พอนิ่งแล้ว ต้องกวาดผู้อ้างอิงของเดิม"*

### F3 (minor) — `generate` ลบ orphan เอง ⇒ รันใน sandbox ไม่ได้ แต่ไม่มีลิสต์บอกว่าคำสั่งไหน native-only
- **เจอจริง:** `--check` รายงาน orphan 4 ไฟล์พร้อมข้อความ "regenerate เพื่อลบ" → แปลว่า write mode ต้อง `unlink` · Cowork sandbox ลบไฟล์ไม่ได้ (EPERM ตาม `core-git §Sandbox git quirks`) ⇒ ถ้ารันไปจะ **พังกลางทาง** หลังเขียนไฟล์ใหม่ไปแล้วบางส่วน (สถานะกึ่งกลางที่แย่กว่าไม่รัน)
- **เสนอ:** `core-git §Sandbox git quirks` (หรือ `core-adapters`) ควรมีลิสต์สั้นๆ **"ritual/คำสั่งที่ต้องรันบน native runtime เท่านั้น"** — `generate` ที่มี orphan · `git clean -fd` · `reset --hard` · `checkout <branch>` — เพื่อให้ sandbox agent **ส่งต่อตั้งแต่ต้น** ไม่ใช่ลองแล้วพัง · เสริม: `generate` ควรตรวจ writability แล้วบอกตรงๆ ว่า "ตรวจได้ แต่ apply ไม่ได้ในรันไทม์นี้"
- **rule เดิมครอบเรื่องนี้แล้วไหม?** มีวัตถุดิบครบ (`core-git` ลิสต์คำสั่งที่ EPERM ไว้แล้ว) แต่**ไม่ได้ map ไปที่ ritual ของ ws เอง** → คนอ่านต้อง infer ว่า `generate` แตะ unlink ไหม

### F4 (main) — override ใน overlay เป็น **soft** แต่ delivery ของ standards เป็น **hard** ⇒ ประกาศ "not applicable" แล้วไม่มีผลจริง
- **เจอจริง (วัดหลัง regenerate 2026-07-30):** `PROJECT-INSTRUCTIONS §override` ประกาศว่า `types/ws-node-app/testing-jest.md` = **not applicable ทั้งไฟล์** (repo ใช้ Vitest) แต่ `generate` ยังส่งมันออกมาเต็มไฟล์:
  ```
  apply-ws/generated/claude/workspaces-node-app--testing-jest.md   ← paths: [".../**/*.{test,spec}.ts", ".../test/**/*.ts"]
  .claude/rules/workspaces-node-app--testing-jest.md  🔗 ชี้ไฟล์นั้น
  ```
  เทียบ `core-adapters §delivery` ทะเบียน Claude = **"✅ hard inject บน read-path (harness ยัดเนื้อเองตอน Read ไฟล์ที่ match · ถึง built-in subagent ด้วย)"** ส่วน `PROJECT-INSTRUCTIONS` = **plain ref ที่ไม่ auto-load** (`core-manifest §standing nudge` บอกเองว่า manifest ใช้ plain-ref)
  ⇒ **hard ชนะ soft**: พอ `workspaces/node-app/` มี `*.test.ts` ใครแตะไฟล์เทสต์จะได้ Jest discipline ยัดเข้า context อัตโนมัติ ส่วนประโยค "ห้ามใช้ ไม่ applicable" อยู่ในไฟล์ที่ **ไม่ถูกโหลดให้** · ตอนนี้ยัง**หลับ**เพราะ zero-match — แต่ตัวที่ปลุกคือ scaffold ซึ่งเป็น step ถัดไปทันที
- **เสนอ:** `areas.yml` (หรือ type entry ใน overlay) ต้องมีทางประกาศ **exclude rule** ให้ `generate` ไม่ส่งไฟล์นั้นออกมาเลย — เช่น key `exclude-rules:` ต่อ area · เหตุผล: override ที่บังคับใช้ไม่ได้ = **แย่กว่าไม่มี override** (คนอ่านเชื่อว่าปิดแล้ว แต่ agent ยังได้ของเก่า และ `--check` เขียวสนิท) · ระหว่างยังไม่มีกลไก ทางเดียวที่ได้ผลจริงคือเร่ง `ws-node-app-by-domain` (ที่ไม่มี `testing-jest` ใน MINE) ให้เสร็จ **ก่อน**เขียนไฟล์เทสต์ตัวแรก — ไม่ใช่หลัง
- **rule เดิมครอบเรื่องนี้แล้วไหม?** **ครอบแบบขัดกันเอง** — `core-layout §resume path` ข้อ 3 สัญญาว่า *"overlay override generic ได้ — ต้อง mark ชัดว่า override อะไร"* แต่ `core-adapters §delivery` ไม่มีช่องให้ overlay ตัด rule ที่ standards ส่ง ⇒ สัญญาใน rule หนึ่งไม่มี mechanism รองรับใน rule อีกอัน (คนละ tier · ไม่มีใครฟ้อง)

## ✅ เวิร์ก (keep — pattern ที่ควร codify ถ้า recur)
- **อ่าน SSOT ก่อนพิมพ์ แม้จะ "รู้แล้ว" จาก HANDOFF** — HANDOFF + `areas.yml` + `PROJECT-INSTRUCTIONS` ทั้ง 3 ไฟล์ชี้ตรงกันว่า rel-glob พัง (จริง) แต่ **ไม่มีไฟล์ไหนบอกว่าห้ามซ่อมตอนนี้** ข้อห้ามอยู่ใน `Workspace-Structure-Final` Open Decision #2 ที่เดียว ⇒ pattern: **ก่อนลงมือกับ item ที่ tracker เขียนสั้นๆ ให้เปิด doc ต้นทางของ item นั้นก่อนเสมอ** (tracker สรุปว่า *ทำอะไร* ไม่ได้สรุปว่า *ห้ามทำเมื่อไร*) — recur ครั้งที่ 2 แล้ว (ครั้งแรก: `areas.yml` รอบ 1 ตั้ง anchor ผิดเพราะไม่เปิด §rule-scope map)
- **`--check` ที่พิมพ์ glob จริงออกมาทุกบรรทัด** ทำให้เทียบกับตัวเลขใน `Workspace-Structure §6` ได้ทันทีโดยไม่ต้องเดา — greenfield warning ที่ยังอ่านออก (ต่อจาก RETRO รอบก่อน)

## action items (ติด axis tag ให้ split 2 แกนเป็น mechanical)
- [ ] **(→ ws · `/ship-retro-external`)** F1 — เพิ่มจุดยิงให้ `generated/` drift: `/resume` รัน `--check` · `/phase-done` เช็ค "แตะ `config/`+`overlay/` แล้วมี `generated/` ใน commit เดียวกันไหม" · manual-paste vendor ต้องยกเป็น action ที่ค้างได้
- [ ] **(→ ws · `/ship-retro-external`)** F2 — เพิ่มขั้น sweep ผู้อ้างอิงตอน supersede doc + กวาดชื่อเก่าในไฟล์ก่อน commit ตอนเคาะชื่อ
- [ ] **(→ ws · `/ship-retro-external`)** F3 — ลิสต์ "native-only ritual" ใน `core-git §Sandbox git quirks` + ให้ `generate` บอกเองเมื่อ apply ไม่ได้ในรันไทม์นั้น
- [ ] **(→ ws · `/ship-retro-external`)** F4 — ต้องมีกลไก exclude rule ให้ overlay ตัด delivery ของ standards ได้จริง (soft override ชน hard inject) · คู่กับแก้ถ้อยคำ `core-layout §resume path` ข้อ 3 ที่สัญญาเกินกลไก
- [ ] **(→ `_PROGRESS`)** F4 — `ws-node-app-by-domain` ต้องเสร็จ **ก่อน**เขียนไฟล์เทสต์ตัวแรกใน `workspaces/node-app/` ไม่ใช่ "สัปดาห์ที่ 2" ตามที่ HANDOFF ตารางเคาะไว้ (Jest rule จะถูก inject ทันทีที่มี `*.test.ts`) → ต้องให้ owner เคาะลำดับใหม่
- [ ] **(→ overlay · `/improve-overlay`)** F2 — landed แล้ว 3 จุด (ดู §landed-early) · ต้อง review ย้อนว่าถ้อยคำที่ลงไปเป็น "สัญญา" จริงทุกจุด ไม่มี snapshot ปลอมปน
- [ ] **(→ `_PROGRESS`)** regenerate `apply-ws/generated/` + ลบ orphan 4 ไฟล์ — **native runtime เท่านั้น** (F3) → owner: SUPAWUT THOMAS via Claude Code · เสร็จแล้ว **re-paste `COWORK-INSTRUCTIONS.md` ลงช่อง project Instructions**
- [ ] **(→ `_PROGRESS`/`BACKLOG`)** ตั้ง inbox repo ก่อน ship (`apply-ws/config/retro-inbox.yml` ยังเป็น stub) — ค้างมาจาก RETRO `20260729T132939Z` · ตอนนี้มี 3+2 finding รอส่ง = เริ่มคุ้มที่จะตั้ง
