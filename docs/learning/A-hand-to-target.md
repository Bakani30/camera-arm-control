# คู่มือ A: มือ → ใบสั่ง
สำหรับ GUNGUN · เป้า: อธิบายได้ว่ามือขยับ 5 ซม. แล้วใบสั่งเปลี่ยนเท่าไร เพราะอะไร และแก้ค่าเองได้

## บทที่ 1: กล้องเห็นมือยังไง
**อ่าน:** `camera_gestures/observation.py`
**หาให้เจอ:** ฟังก์ชัน `extract` คืนค่าอะไรบ้าง (`hand_present`, `gesture`, `landmarks` ...)

MediaPipe ให้จุดบนมือ 21 จุด แต่ละจุดมี `x, y, z`
- `x, y` เป็นสัดส่วนของภาพ 0 ถึง 1 ไม่ใช่เซนติเมตร (`x = 0.5` คือกลางภาพ)
- จุด 0 คือข้อมือ จุด 5, 9, 17 คือโคนนิ้วชี้ นิ้วกลาง นิ้วก้อย

**แหล่งหลัก:** [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) ดูรูปเลขจุด 0–20

**ลองเอง:** เปิด `.\.venv\Scripts\python.exe -m camera_gestures.app` แล้วเปิดไฟล์ `logs/<เวลา>.frames.jsonl` ล่าสุด หาช่อง `landmarks` ในบรรทัดหนึ่ง นับว่ามีกี่จุด

**คำถามท้ายบท**
1. ทำไมค่าจาก MediaPipe ยังบอกไม่ได้ว่ามือขยับกี่เซนติเมตร
2. `extract_selected` ทิ้งมือไหนบ้าง และทำไมไม่สลับไปใช้มืออีกข้างแทน

## บทที่ 2: เปลี่ยนพิกเซลเป็นเมตร
**อ่าน:** `camera_gestures/metric.py` บรรทัดแรก (docstring) และคลาส `MetricHand`

แนวคิดคือ "ของที่อยู่ไกล ดูเล็ก" ถ้ารู้ขนาดจริงของฝ่ามือ (`palm_length_m`) และรู้ว่ากล้องขยายภาพแค่ไหน (`focal_px` ได้จากการปรับเทียบ) จะคำนวณระยะจากกล้องได้:

```
ระยะห่างจากกล้อง  Z = focal_px × palm_length_m ÷ ความยาวฝ่ามือในภาพ (พิกเซล)
เลื่อนซ้ายขวา      X = (ตำแหน่งในภาพ − กลางภาพ) × Z ÷ focal_px
```
ฝ่ามือในภาพยาวขึ้น = มือเข้าใกล้กล้อง

**แหล่งหลัก:** [OpenCV camera calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) อ่านส่วน pinhole และ focal length

**แบบฝึก 2.1 (ทายก่อนรัน)** กล้อง `focal_px = 900` ฝ่ามือยาว 9 ซม. ในภาพยาว 150 พิกเซล มืออยู่ห่างกล้องกี่เมตร?
```python
from camera_gestures.metric import MetricHand, PalmMeasure
m = MetricHand(focal_px=900, palm_length_m=0.09, principal_px=(640, 360))
m.update(PalmMeasure(640, 360, 150)); print(m.z_m)
```

**แบบฝึก 2.2** ต่อจากข้อบน มือเลื่อนไปขวา 100 พิกเซลในภาพ ทายว่า `position_m` เป็นเท่าไร
```python
m.update(PalmMeasure(740, 360, 150)); print(m.position_m)
```

**แบบฝึก 2.3** มือเข้าใกล้กล้อง ฝ่ามือในภาพยาวขึ้นเป็น 180 พิกเซล ทาย `z_m` ใหม่ แล้วดูว่า `position_m` ข้อแรกเปลี่ยนไหม เพราะอะไร
```python
m.update(PalmMeasure(740, 360, 180)); print(m.z_m, m.position_m)
```

**คำถามท้ายบท**
1. ทำไมใช้ "กลางฐานฝ่ามือ" (จุด 0, 5, 9, 17) แทนข้อมือจุดเดียว
2. ถ้าใส่ `palm_length_m` ผิด 10% ระยะทุกอย่างผิดไปเท่าไร
3. `position_m` นับจากจุดไหน (ดู `pause` และ `previous`)

## บทที่ 3: จากมือไปเป็นใบสั่ง (mapping)
**อ่าน:** `camera_gestures/mapping.py` ทั้งไฟล์ เน้น `MappingConfig` และ `_move`

สิ่งที่ mapping ทำ เรียงตามลำดับ:
1. **จุดเริ่ม:** กด C แล้วปลายแขนเริ่มที่ `start_m = (0.25, 0, 0.12)` (หน้าฐาน 25 ซม. สูง 12 ซม.)
2. **หมุนแกน:** กล้องกับแขนหันคนละทาง มือไปขวา → ปลายแขนไปทางขวาของแขน (แกน y ติดลบ) มือขึ้น → ปลายแขนขึ้น มือเข้าหากล้อง → ปลายแขนไปข้างหน้า
3. **ย่อขนาด (gain):** ซ้ายขวาและขึ้นลงคูณ `0.5` เข้าออกคูณ `0.2`
4. **กันสั่น:** ตัวกรอง `Ema` ทำให้ค่าเปลี่ยนนุ่มขึ้น และแกนเข้าออกมี `depth_deadband_m` ขยับไม่ถึง 1.5 ซม. ไม่นับ
5. **กรอบ:** ห้ามออกนอก `box_min_m` ถึง `box_max_m`
6. **เพดานความเร็ว:** ปลายแขนไปได้ไม่เกิน `max_speed_mps` (0.25 ม./วินาที)
7. **มือหาย / ไม่ได้กด C:** ส่ง `mode = 'hold'` ปลายแขนค้างที่เดิม
8. **กำมือ / แบมือ:** รหัส `10` → `grip = 1` (ปิด) รหัส `01` → `grip = 0` (เปิด)

**แบบฝึก 3.1** ปิดตัวกรองเพื่อให้เห็นตัวเลขตรง ๆ ทายผลแต่ละบรรทัดก่อนรัน
```python
from camera_gestures.mapping import RelativeMapper, MappingConfig
mp = RelativeMapper(MappingConfig(tau_lateral_ms=0, tau_depth_ms=0))
print(mp.update(True, (0, 0), 0.5, True, '01', 0))          # เริ่ม
print(mp.update(True, (0.05, 0), 0.5, True, '01', 100))     # มือไปขวา 5 ซม.
print(mp.update(True, (0.05, -0.04), 0.5, True, '10', 200)) # มือขึ้น 4 ซม. และกำมือ
print(mp.update(True, (0.05, -0.04), 0.4, True, '10', 300)) # มือเข้าหากล้อง 10 ซม.
print(mp.update(False, (0.05, -0.04), 0.4, True, '10', 400))# กด Space
```
อาร์กิวเมนต์คือ `update(armed, position_m, z_m, active, code, now_ms)`

**แบบฝึก 3.2** เปลี่ยน `gain_lateral` เป็น `1.0` แล้วรันบรรทัดที่สองใหม่ ผลเปลี่ยนยังไง

**แบบฝึก 3.3** บรรทัดที่สองเว้นเวลา 100 ms ถ้าเปลี่ยนเป็น 50 ms ผลเปลี่ยนไหม เพราะอะไร (ใบ้: เพดานความเร็ว)

**คำถามท้ายบท**
1. ทำไมมือไปขวาแล้ว y ติดลบ
2. ทำไมแกนเข้าออกใช้ gain น้อยกว่าและมี deadband
3. ทำไมมือหายแล้วต้องค้างที่เดิม ไม่ใช่วิ่งต่อด้วยความเร็วเดิม

## บทที่ 4: เขียนใบสั่งออกไป
**อ่าน:** `camera_gestures/mapping_session.py` ฟังก์ชัน `_target` และ `step`

ทุกเฟรม `step` เอาผล mapping ไปห่อเป็น `EndEffectorTarget` (ใบสั่ง) ส่งให้แขนจำลอง และเขียนลงไฟล์ `logs/<เวลา>.ee_target.jsonl`

**ลองเอง (ต้องปรับเทียบกล้องก่อน ตามงาน A1 ใน P015)**
```powershell
.\.venv\Scripts\python.exe -m camera_gestures.app --mapping relative --calibration logs/camera_calibration.json --palm-length-m 0.09
```
กด C เริ่ม Space พัก R กลับจุดเริ่ม ดูจุดบนหน้าต่าง mock arm เปิดไฟล์ `.ee_target.jsonl` ที่ได้ เทียบกับไฟล์ `circle.jsonl` ว่าหน้าตาเหมือนกันไหม

**คำถามท้ายบท**
1. ใบสั่งจากมือจริงกับใบสั่งจากสคริปต์วงกลม ต่างกันที่ช่องไหน
2. ถ้าฝั่ง B ได้ใบสั่งที่ `enabled = false` ต้องทำอะไร

## บทที่ 5: แก้เองครั้งแรก
เลือกค่าหนึ่งใน `MappingConfig` (เช่น `gain_lateral`, `depth_deadband_m`, `max_speed_mps`) เปลี่ยน ลองกับกล้อง จดผลก่อนและหลัง แล้วรันเทสต์:
```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```
ถ้าเทสต์ตัวไหนพัง อ่านว่ามันตรวจอะไร แล้วตัดสินว่าเทสต์ถูกหรือค่าใหม่ถูก เปิด PR จาก branch `a/<ชื่องาน>` เขียนใน PR ว่าเปลี่ยนอะไร เห็นผลอะไร

## ต่อจากนี้ (ช่วง 1)
filter แบบ One Euro แทน `Ema` · หยุดทันทีเมื่อมือหาย · freeze ตอนเปลี่ยนท่า · bubble (ช่วง 2) อ่านเหตุผลใน `docs/roadmap.md` ข้อ 5
