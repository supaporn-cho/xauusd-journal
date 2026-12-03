# XAUUSD Trade Journal

เว็บแอปบันทึกการเทรด XAUUSD (ไฟล์เดียว ไม่ต้อง build) แยกเป็น 2 repo:

| repo | การมองเห็น | เก็บอะไร |
|---|---|---|
| `xauusd-journal` | Public | ตัวแอป (`index.html`) เปิดผ่าน GitHub Pages — **ไม่มีข้อมูลการเทรด** |
| `xauusd-journal-data` | **Private** | `data/journal.json` บันทึกสัญญาณและไม้จริงทั้งหมด |

แอปอ่าน/เขียนข้อมูลใน repo private ผ่าน GitHub API ด้วย Token ที่เก็บในเบราว์เซอร์ของคุณเท่านั้น คนอื่นเปิดหน้าเว็บได้แต่จะเห็นหน้าว่าง

- **สัญญาณระบบ**: งาน Claude ที่รันทุก 1 ชม. เพิ่มสัญญาณ (Entry/SL/TP) และอัปเดตผล TP/SL อัตโนมัติ
- **ไม้จริงของคุณ**: กด "แก้ไข" ที่สัญญาณแล้วติ๊ก "ฉันเข้าเทรดจริง" ใส่ราคาเข้า/ออก/lot หรือกด "+ บันทึกไม้"
- สรุป Win rate, R สะสม, กำไร/ขาดทุน ($ คิด 1 lot = 100 oz), กราฟผลสะสม, ส่งออก CSV

## ติดตั้ง (ครั้งเดียว)

1. **repo ข้อมูล (private):** github.com/new → ชื่อ `xauusd-journal-data` → เลือก **Private** → Create
   อัปโหลดไฟล์จาก `xauusd-journal-data.zip` (โฟลเดอร์ `data/journal.json`)
2. **repo แอป (public):** github.com/new → ชื่อ `xauusd-journal` → Public → Create
   อัปโหลดไฟล์จาก `xauusd-journal-app.zip` (`index.html`, `README.md`)
   Settings → Pages → Deploy from a branch → `main` / `(root)` → Save
   เว็บ: `https://supaporn-cho.github.io/xauusd-journal/`
3. **Token:** Settings (บัญชี) → Developer settings → Personal access tokens → Fine-grained tokens → Generate
   - Repository access: Only select repositories → **`xauusd-journal-data` เท่านั้น**
   - Permissions → Repository → Contents: **Read and write**
   - ตั้งวันหมดอายุตามสะดวก (หมดแล้วต้องสร้างใหม่และใส่ใหม่)
4. เปิดเว็บใน **Chrome เครื่องเดียวกับที่ Claude ใช้อ่านกราฟ** → ตั้งค่า → Owner `supaporn-cho`, Repo ข้อมูล `xauusd-journal-data`, ใส่ Token → บันทึก
   ถ้าจะดูบนมือถือ ให้ใส่ Token บนมือถือด้วย

## Automation API (สำหรับงาน Claude)

```js
await TJ.ready;
TJ.hasToken();                       // true ถ้าบันทึกได้
await TJ.addSignal({ id, signalTime, tf, setup, dir, entry, sl, tp, note });  // 'added' | 'exists'
await TJ.updateSignal(id, { status: 'tp' | 'sl' | 'cancel', resultTime });     // แก้ได้เฉพาะผลสัญญาณ
TJ.list();                           // รายการทั้งหมด (รวมไม้จริงที่ผู้ใช้บันทึก)
```

วิเคราะห์ตามกฎระบบ ไม่ใช่คำแนะนำการลงทุน
