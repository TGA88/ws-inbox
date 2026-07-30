> STATUS · improve-overlay: —N/A · sent-to-ws: ⬜    ← ⬜pending / ✅done / —N/A · ครบทั้ง 2 → ย้าย `_archive_done/`

# RETRO — bootstrap-work-standards บน theelite-platform  (2026-07-29)
> ws version ที่เจอ: **v0.43.1** (tarball adopter) · ทั้ง 2 finding เป็น **generic** → ปลายทาง = ws

## 🐞 findings (1 หัวข้อ = 1 ประเด็น · เรียงหนัก→เบา)

### F1 (main) — `bootstrap.sh link` ตัดสิน vendor ด้วย `grep -qw <ค่าย>` ทั้งไฟล์ → คอมเมนต์ใน template ทำให้เปิด surface ที่ไม่ได้ประกาศ
- **เจอจริง:** ตั้ง `apply-ws/config/vendors.yml` เป็น `vendors: [claude, codex, cowork]` (ก๊อปจาก `templates/vendors.example.yml` ตามที่ SKILL สั่ง แล้วแก้บรรทัดสุดท้าย) แล้วรัน `link` — มันยังสร้าง `.github/prompts/*.prompt.md` ครบทุกตัว
  สาเหตุ: `scripts/bootstrap.sh` (v0.43.1) บรรทัด ~94
  `[ -f "$vf" ] && { grep -qw <ค่าย> "$vf" || want_prompts=0; }`
  → **grep ทั้งไฟล์** ไม่ได้ parse บรรทัด `^vendors:` · ตัว template เองมีชื่อค่ายนั้นในคอมเมนต์ถึง 3 บรรทัด (บรรทัด 3 · 7 · 12) ⇒ **ก๊อป template ตามคู่มือแล้วตัดค่ายออก = ไม่มีผลเลย** (opt-out พังโดย default path ที่เอกสารสอนเอง)
  ที่แย่กว่า: **fail แบบเงียบและดูเหมือนสำเร็จ** — `link` พิมพ์ `✔ .github/prompts/...` ออกมาเป็นความสำเร็จ คนอ่านไม่มีทางรู้ว่าขัดกับ config ที่เพิ่งตั้ง
- **เสนอ:** ให้ `link` ใช้ parser เดียวกับ `generate` (บรรทัด ~231–235 ที่ทำถูกอยู่แล้ว — `grep -E '^vendors:' | sed 's/^vendors:[[:space:]]*\[//; s/\].*$//; s/,/ /g'` แล้ว `has_vendor`) — **ยกขึ้นเป็นฟังก์ชัน shared ตัวเดียว ใช้ทั้ง `link`/`generate`/`overlay-reconcile`** (ตอนนี้ 2 คำสั่งอ่าน config เดียวกันด้วยกติกาคนละแบบ = แหล่ง drift)
  เสริม (ถ้าคุ้ม): `link` ที่เจอ surface ค้างของค่ายที่ **ไม่ได้ประกาศ** ควรเก็บกวาดให้ (แบบที่ `generate` ทำกับ dangling codex symlink บรรทัด ~258–262) — ตอนนี้ `link` สร้างอย่างเดียว ไม่เคยลบ ⇒ เปลี่ยน vendors แล้ว surface เก่าค้างตลอดไปจนกว่าจะมีคนลบมือ
- **rule เดิมครอบเรื่องนี้แล้วไหม?** **มีแล้ว และถูกละเมิด** — `core-adapters.md §delivery` เขียนชัดว่า *"adopter เลือกค่ายได้ · `vendors: [claude]` = ไม่สร้าง (single-vendor opt-out)"* ⇒ นี่ไม่ใช่ gap ของกติกา แต่เป็น **implementation ไม่ตรงกติกา** → แก้ที่ `scripts/bootstrap.sh` ไม่ใช่เพิ่ม rule ใหม่

### F2 (moderate) — `templates/vendors.example.yml` เป็นกับดักของ F1 โดยตรง
- **เจอจริง:** workaround เดียวที่ใช้ได้ตอนนี้คือ **ห้ามให้ชื่อค่ายโผล่ในคอมเมนต์ของไฟล์ config ตัวเอง** — ซึ่งกลับหัวกับหน้าที่ของ template ที่ต้องอธิบายว่าแต่ละค่ายคืออะไร (repo นี้ต้องเขียนคำเตือนไว้ในหัว `vendors.yml` ว่าห้ามพิมพ์คำนี้ — เป็นหนี้ที่ต้องจำ ไม่ใช่ของที่ควรมี)
- **เสนอ:** พอ F1 ถูกแก้ คอมเมนต์จะไม่มีผลอีกต่อไป → คืน template ให้อธิบายได้เต็มที่ · ระหว่างยังไม่แก้ ควรมีบรรทัดเตือนในตัว template เอง
- **rule เดิมครอบเรื่องนี้แล้วไหม?** ไม่มี — เป็นผลพวงของ F1

## ✅ เวิร์ก (keep — pattern ที่ควร codify ถ้า recur)
- **probe ก่อนเชื่อ**: ก่อนตั้ง areas จริง เอา `generate` ไปรันบน repo จำลองใน scratchpad ก่อน (areas ว่าง → ยืนยันว่า "ต้องมี ≥1 area" · vendors มี codex + area `./` → ยืนยันว่า **ไม่ชน** root `AGENTS.md` เพราะ area repo-wide ถูกข้ามจาก per-area delivery) — อ่านโค้ด `bootstrap.sh` แล้วเดาว่าจะชน แต่ probe บอกว่าไม่ชน · ต้นทุนต่ำมาก กัน false alarm ได้จริง
- **greenfield warning ที่อ่านออก**: ข้อความ `[zero-match] … repo เพิ่งเริ่ม/ยังไม่มีไฟล์จริง = ปล่อยได้` กับ `area dir ยังไม่มี — ข้าม symlink` บอกทั้งอาการและว่าควรทำยังไงต่อ ทำให้ bootstrap repo เปล่าไม่ต้องเดา

## action items (ติด axis tag ให้ split 2 แกนเป็น mechanical)
- [ ] **(→ ws · `/ship-retro-external`)** F1 — `link` ต้อง parse บรรทัด `vendors:` (shared parser กับ `generate`) ไม่ใช่ grep ทั้งไฟล์
- [ ] **(→ ws · `/ship-retro-external`)** F2 — คืนคอมเมนต์เต็มใน `templates/vendors.example.yml` หลัง F1 ถูกแก้
- [ ] **(→ `_PROGRESS`/`BACKLOG`)** ตั้ง inbox repo ก่อน ship (ตอนนี้ `apply-ws/config/retro-inbox.yml` ยังเป็น stub) — owner: SUPAWUT THOMAS
