# Codex Config Guard

[English](README.md) | ไทย

ระบบตรวจไวยากรณ์และกู้คืน `config.toml` ของ Codex บน Windows อัตโนมัติ โดยไม่ต้องเปิด Codex ก่อน
ไฟล์เป้าหมายคือ `%CODEX_HOME%\config.toml` หากตั้งตัวแปรไว้ มิฉะนั้นใช้ `%USERPROFILE%\.codex\config.toml`

## ติดตั้งแบบง่าย

ต้องมี Windows 10/11 และ [Python 3.11 ขึ้นไป](https://www.python.org/downloads/windows/) ใช้ตัวติดตั้งมาตรฐานและติ๊ก *Add python.exe to PATH* เครื่องมือต้องใช้ทั้ง `python.exe` และ `pythonw.exe` ที่อยู่โฟลเดอร์เดียวกัน

1. ดาวน์โหลด: กด **Code → Download ZIP** บนหน้า GitHub แล้วแตกไฟล์ไว้ในที่ถาวร เช่น `Documents\Codex Config Guard`
   (หรือ `git clone https://github.com/OkayOkay101/codex-config-guard.git`)
2. ดับเบิลคลิก **`Install.cmd`** — ตรวจ config ปัจจุบัน สำรองชุดแรก แล้วลงทะเบียน Task Scheduler ให้ทำงานทุกครั้งที่ล็อกอิน (ไม่ต้องใช้สิทธิ์ผู้ดูแลระบบ)
3. ดับเบิลคลิก **`Status.cmd`** เพื่อตรวจว่าทำงานแล้ว

> อย่าย้ายโฟลเดอร์หลังติดตั้ง หากย้ายให้รัน `Install.cmd` ใหม่
> config ปัจจุบันต้องเป็น TOML ที่ถูกต้องก่อนติดตั้ง มิฉะนั้นจะไม่ลงทะเบียนงาน

## ใช้งาน

| ทางลัด | คำสั่ง PowerShell (ในโฟลเดอร์เครื่องมือ) | หน้าที่ |
|---|---|---|
| `Status.cmd` | `.\Guard.ps1 status` | ตรวจไฟล์จริง จำนวนสำเนา และ heartbeat |
| — | `.\Guard.ps1 check` | ตรวจไวยากรณ์อย่างเดียว |
| ลากไฟล์ใส่ `Apply-Draft.cmd` | `.\Guard.ps1 apply C:\path\draft.toml` | ตรวจไฟล์ร่าง สำรอง แล้วแทนที่แบบ atomic |
| `Restore.cmd` | `.\Guard.ps1 restore` | คืนสำเนาล่าสุดที่ผ่านการตรวจ |

`apply` รักษา bytes ความคิดเห็น และรูปแบบขึ้นบรรทัดเดิม ระบบตรวจไฟล์ร่างก่อนเขียนอะไรทั้งสิ้น อย่าใช้ไฟล์ config จริงเป็นไฟล์ร่าง เพราะเครื่องมือไม่ได้ตรวจกรณีนี้

`restore` จะไม่ย้อนรุ่นถ้าไฟล์ปัจจุบันตรงกับสำเนาล่าสุดอยู่แล้ว ในกรณีนั้นระบบจะเขียนข้อมูลเดิมซ้ำ บันทึกเหตุการณ์ `restored` และแสดง tray balloon

**รหัสออก (exit code)** คำสั่ง `check` และ `status` จะออกด้วย `0` เมื่อไฟล์จริงเป็น TOML ที่ถูกต้อง และออกด้วย `2` เมื่อไม่ถูกต้อง คำสั่ง `apply` และ `restore` ออกด้วย `0` เมื่อสำเร็จ หากเกิดข้อผิดพลาดจะออกด้วย `2` และพิมพ์ `{"ok": false, "error": "..."}` พร้อมรหัสสั้น ๆ เช่น `no_valid_backup` หรือ `config_changed`

ตัวเฝ้าดูใช้ `pythonw` (ไม่มีหน้าต่างคอนโซล) ตรวจทุก 2 วินาที และรอไฟล์นิ่งอย่างน้อย 3 วินาทีก่อนสำรองหรือกู้คืน

## ตรวจสอบการติดตั้ง

```powershell
.\Verify-Installation.ps1
```

สคริปต์จะหยุดงาน *Codex Config Guard* (รอไม่เกิน 20 วินาที) เริ่มใหม่ แล้วรอ heartbeat จากโปรเซสใหม่ไม่เกิน 60 วินาที จากนั้นพิมพ์รายงาน JSON ประกอบด้วยสถานะงาน trigger ตอนล็อกอิน ระดับสิทธิ์ process ID ใหม่ และสถานะไฟล์ config จริง สคริปต์จะล้มเหลวหาก config จริงไม่ถูกต้อง การเริ่มงานใหม่ทำให้ตัวเฝ้าดูหยุดชั่วครู่ แต่สคริปต์ไม่แก้ `config.toml`

## การเขียนพาธ Windows ใน TOML

```toml
command = 'C:\Program Files\nodejs\node.exe'   # literal string ไม่ต้อง escape
```

หากใช้เครื่องหมายคำพูดคู่ ต้อง escape backslash (`\\`) ตัวแก้ไขที่รองรับ schema เพิ่มบรรทัดนี้ในไฟล์ร่างได้:

```toml
#:schema https://developers.openai.com/codex/config-schema.json
```

## ข้อมูลที่เก็บและความปลอดภัย

- `state/backups/` สำเนาที่ผ่านล่าสุด 20 รุ่น พร้อม SHA-256
- `state/quarantine/` ไฟล์เสียก่อนกู้คืน ไม่ลบอัตโนมัติ
- `state/events.jsonl` เวลา UTC ชนิดเหตุการณ์ hash และตำแหน่งผิดพลาด **ไม่มีเนื้อหา config** หมุน log เมื่อเกิน 2 MB ชื่อเหตุการณ์อยู่ใน [สถาปัตยกรรม](docs/ARCHITECTURE.th.md#บันทึกเหตุการณ์-event-log)
- `state/` จำกัดสิทธิ์เฉพาะผู้ใช้ที่ติดตั้ง SYSTEM และ Administrators เพราะสำเนาอาจมี API key หรือ token
- `state/`, `work/` และ `runtime.json` อยู่ใน `.gitignore` — **ห้ามแชร์หรือ commit โฟลเดอร์ `state/`**
- เครื่องมือไม่ติดต่อเครือข่าย ไม่แก้ชื่อโมเดล นโยบายสิทธิ์ หรือการตั้งค่า MCP

## จัดการงานเบื้องหลัง / ถอนการติดตั้ง

```powershell
Get-ScheduledTaskInfo -TaskName 'Codex Config Guard'
Stop-ScheduledTask    -TaskName 'Codex Config Guard'
Start-ScheduledTask   -TaskName 'Codex Config Guard'
Unregister-ScheduledTask -TaskName 'Codex Config Guard' -Confirm:$false   # ถอนการติดตั้ง
```

หลังถอนงาน หากยังต้องการสำเนาเดิม ให้เก็บ `state/backups/` ไว้ก่อนลบโฟลเดอร์

## ข้อจำกัด

- TOML ที่ถูกไวยากรณ์อาจยังมีค่าที่ Codex ไม่รองรับ
- เมื่อโปรแกรมอื่นเขียน config ตรง ๆ มีช่วงสั้น ๆ ก่อนกู้คืนที่ Codex อาจอ่านไฟล์เสียได้ ใช้ `apply` เพื่อตรวจก่อนแตะไฟล์จริง
- หากสำเนาทุกชุดเสีย จะไม่เขียนค่าเริ่มต้นทับ และตัวเฝ้าดูทำงานเฉพาะช่วงที่ผู้ใช้ล็อกอิน
- การแจ้งเตือนเป็น tray balloon ซึ่ง Windows อาจซ่อน ตรวจ `status` หรือ log ได้เสมอ

## แก้ปัญหาที่พบบ่อย

| ข้อความหรืออาการ | ความหมาย | สิ่งที่ควรทำ |
|---|---|---|
| `pythonw.exe is required for an invisible watcher.` | ไม่พบ `pythonw.exe` ในโฟลเดอร์เดียวกับ `python.exe` | ติดตั้ง Python ใหม่ด้วยตัวติดตั้งมาตรฐาน แล้วรัน `Install.cmd` อีกครั้ง |
| `Python 3.11+ with tomllib is required.` | Python ที่อยู่ใน PATH เก่ากว่า 3.11 | ติดตั้ง Python 3.11 ขึ้นไป แล้วรัน `Install.cmd` อีกครั้ง |
| `Initial config validation/backup failed. Task was not installed.` | `config.toml` ปัจจุบันไม่ใช่ TOML ที่ถูกต้อง | รัน `.\Guard.ps1 check` แก้บรรทัดและคอลัมน์ที่ระบุ แล้วรัน `Install.cmd` อีกครั้ง |
| `An unrelated scheduled task already uses this name. It was not changed.` | มีงานอื่นใช้ชื่อ *Codex Config Guard* อยู่ | เปลี่ยนชื่อหรือลบงานนั้น แล้วรัน `Install.cmd` อีกครั้ง |
| `status` แสดง `"heartbeat_recent": false` | ตัวเฝ้าดูไม่ได้ทำงาน | รัน `Verify-Installation.ps1` หรือ `Start-ScheduledTask` ตามตัวอย่างด้านบน |
| `no_valid_backup` | ไม่มีสำเนาใดผ่านการตรวจ และไม่มีการเขียนทับ | ดูใน `state/quarantine/` แก้ `config.toml` ด้วยมือ แล้วรัน `check` |
| `config_changed` | ไฟล์เปลี่ยนระหว่างที่เครื่องมือทำงาน | บันทึกงานในโปรแกรมแก้ไข รอสักครู่ แล้วรันคำสั่งอีกครั้ง |

## เอกสารเพิ่มเติม

- [สถาปัตยกรรมและลำดับการทำงาน](docs/ARCHITECTURE.th.md) · [Architecture (English)](docs/ARCHITECTURE.md)
- อ้างอิงการตั้งค่า Codex: https://learn.chatgpt.com/docs/config-file/config-reference

## เครื่องมือแนะนำ: Codex Sidebar Repair

หากปัญหาคือ **โปรเจกต์หรือการจัดกลุ่มแชตหายจาก sidebar ของ Codex desktop** (ข้อมูลยังอยู่ในฐานข้อมูล) แนะนำ
[Swih/codex-sidebar-repair](https://github.com/Swih/codex-sidebar-repair) — เครื่องมือกู้คืนแบบไม่เป็นทางการบน Windows (MIT License)

- ใช้ Node.js 24 ขึ้นไป ไม่มี dependency ไม่ต้องใช้สิทธิ์ผู้ดูแลระบบ
- `node repair-sidebar.cjs` ดูตัวอย่างโดยไม่แก้ไฟล์; ซ่อมจริงด้วย `--apply` หลังปิด Codex ทั้งหมด
- อาศัยรูปแบบข้อมูลภายในที่อาจเปลี่ยนตามเวอร์ชัน

Config Guard ดูแลไฟล์ตั้งค่า ส่วน Sidebar Repair ดูแลสถานะ sidebar ใช้ร่วมกันได้

## ทดสอบ

```powershell
python -m unittest discover -v
```

การทดสอบใช้ไฟล์จำลองใน `work/` ไม่แตะ config จริง

## สัญญาอนุญาต

[MIT No Attribution (MIT-0)](LICENSE) — นำไปใช้ แก้ไข และเผยแพร่ต่อได้อิสระ ทั้งเชิงพาณิชย์และไม่ใช่ โดยไม่ต้องคงข้อความลิขสิทธิ์
