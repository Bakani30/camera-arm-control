# คู่มือ B: ใบสั่ง → แขนในซิม
สำหรับ Parkkle (ทำเป็นคู่กับ C) · เป้า: อธิบายได้ว่าใบสั่ง "ไปตรงนี้" กลายเป็นมุมข้อต่อได้ยังไง และแก้ IK หรือตัวแปลซิมเองได้

## บทที่ 1: รับใบสั่งให้ปลอดภัย
**อ่าน:** `docs/interfaces/contracts-v0.1.md` ข้อ 1, 2, 6 แล้ว `arm_contracts/messages.py` ส่วน `stop_reason` และ `Receiver`

ฝั่งแขนห้ามเชื่อใบสั่งทุกใบ `Receiver.receive` ตรวจแล้วบอกว่า "ขยับได้" (`stop = None`) หรือ "ต้องค้าง" พร้อมเหตุผล:

| `stop` | แปลว่า |
|---|---|
| `None` | ขยับได้ |
| `invalid` | ใบสั่งผิดรูปแบบ หรือเลข `seq` ไม่ใหม่กว่าใบก่อน |
| `hold` | ผู้ส่งสั่งให้ค้าง (`mode = 'hold'`) |
| `disabled` | `enabled = false` ห้ามขยับ |
| `stale` | ใบสั่งเก่าเกิน 500 ms |
| `silent` (จาก `silence_stop`) | ผู้ส่งเงียบเกิน 500 ms |

**แบบฝึก 1.1 (ทายก่อนรัน)** แต่ละบรรทัดได้ `stop` อะไร
```python
from arm_contracts.messages import EndEffectorTarget, Receiver
from arm_contracts.profiles import small_arm_profile
r = Receiver(EndEffectorTarget, small_arm_profile())
def target(seq, t_ms, enabled=True):
    return EndEffectorTarget(t_ms=t_ms, seq=seq, robot_id='small_arm', position_m=(0.25, 0, 0.12),
                             grip=0, mode='track', enabled=enabled)
print(r.receive(target(1, 0), 50).stop)
print(r.receive(target(1, 0), 60).stop)
print(r.receive(target(2, 0), 900).stop)
print(r.receive(target(3, 1000, enabled=False), 1010).stop)
print(r.silence_stop(1700))
```

**แบบฝึก 1.2** ลองสร้างใบสั่งที่ `position_m` มีแค่ 2 ตัวเลข เกิดอะไรขึ้น ทำไมดีกว่าปล่อยผ่าน

**คำถามท้ายบท**
1. ทำไมใบสั่งที่ `seq` ซ้ำต้องทิ้ง
2. ทำไมลูปควบคุมต้องเรียก `silence_stop` ทุกรอบ ไม่ใช่รอใบสั่งใบถัดไป

## บทที่ 2: ข้อต่อ และ forward kinematics (FK)
**อ่าน:** `arm_spec/small_arm_v0.json` (SO-101) ส่วน `joints` และ `arm_spec/__init__.py` ฟังก์ชัน `forward_kinematics`

แขนเป็นโซ่: ฐาน → ไหล่หมุน (`shoulder_pan`) → ไหล่ยก (`shoulder_lift`) → ศอก (`elbow_flex`) → ข้อมือพับ (`wrist_flex`) → ข้อมือหมุน (`wrist_roll`) → ก้าม (`gripper`) แต่ละข้อมีจุดหมุน (`origin_xyz`) แกนหมุน (`axis`) และช่วงมุม (`lower`, `upper`) เป็นเรเดียน

**FK** = "รู้มุมทุกข้อ → คำนวณว่าปลายก้ามอยู่ไหน" ทำได้ตรง ๆ คำตอบเดียว

**แหล่งหลัก:** [Modern Robotics](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) (Lynch & Park, อ่านฟรี) บทที่ 4 forward kinematics มีวิดีโอสั้นประกอบทุกหัวข้อ

**แบบฝึก 2.1** มุมทุกข้อเป็น 0 ปลายก้าม SO-101 อยู่ไหน ทายทิศก่อน (หน้า? สูง?)
```python
from arm_spec import load_spec, forward_kinematics
so101 = load_spec('arm_spec/small_arm_v0.json')
print([j.name for j in so101.joints])
print(forward_kinematics(so101, {}))
```

**แบบฝึก 2.2** หมุนไหล่ `shoulder_pan` 30° ทายว่า x, y, z ตัวไหนเปลี่ยน ตัวไหนไม่เปลี่ยน
```python
import math
print(forward_kinematics(so101, {'shoulder_pan': math.radians(30)}))
```

**แบบฝึก 2.3** `known_points` คือคู่ "มุม → ตำแหน่ง" ที่ถูกแน่นอน ใช้เป็นเฉลยของ IK ในบทที่ 4
```python
from arm_contracts.scripted import known_points
for pose, t in known_points(so101): print(pose, t.position_m)
```

**คำถามท้ายบท**
1. หน่วยของมุมในโค้ดคืออะไร ทำไมไม่ใช้องศา
2. แกน x, y, z ของฐานแขนชี้ทางไหน (ดูภาษากลางข้อ 1)

## บทที่ 3: แขน SO-101 ใน MuJoCo
**ต้องมี:** `.venv-sim` และโฟลเดอร์ `../SO-ARM100` ตามงาน BC1 ใน P015
**อ่าน:** `../SO-ARM100/Simulation/SO101/so101_new_calib.xml` หา `<body>`, `<joint>`, `<site name="gripperframe">` และ `<position>` ในส่วน `<actuator>`

| ในไฟล์ | แปลว่า |
|---|---|
| `body` | ชิ้นส่วน มีรูปทรงและมวล ซ้อนกันเป็นโซ่ |
| `joint` | ข้อต่อระหว่างชิ้น ชื่อตรงกับ `arm_spec` ทั้ง 6 ข้อ |
| `site` `gripperframe` | จุดปลายก้าม ใช้อ่านตำแหน่ง |
| `position` (actuator) | มอเตอร์แบบสั่งมุม บอกมุมเป้าแล้วมันพยายามไปให้ถึง |

**แหล่งหลัก:** [MuJoCo Overview](https://mujoco.readthedocs.io/en/stable/overview.html) และ [Python bindings](https://mujoco.readthedocs.io/en/stable/python.html)

**แบบฝึก 3.1** เปิด Python ของ `.venv-sim` (Windows: `.\.venv-sim\Scripts\python.exe`)
```python
import mujoco
m = mujoco.MjModel.from_xml_path('../SO-ARM100/Simulation/SO101/scene.xml')
d = mujoco.MjData(m)
print([m.joint(i).name for i in range(m.njnt)])
mujoco.mj_forward(m, d)
print(d.site('gripperframe').xpos)
```
เทียบกับแบบฝึก 2.1 ตัวเลขควรใกล้กัน ถ้าต่าง จดส่วนต่างไว้ อาจเป็นเพราะฐานแขนในซิมไม่ได้อยู่ที่จุดเดียวกับ `robot_base` หรือจุดปลายก้ามนิยามต่างกัน **อย่าแก้ให้ตรงเอง** ให้คุยกับ C ก่อน

**แบบฝึก 3.2** ตั้งมุมข้อต่อเหมือนท่าที่สองของ `known_points` แล้วเทียบตำแหน่ง
```python
import math
for name, deg in [('shoulder_pan', 25), ('shoulder_lift', -15), ('elbow_flex', 35), ('wrist_flex', 40)]:
    d.joint(name).qpos[0] = math.radians(deg)
mujoco.mj_forward(m, d)
print(d.site('gripperframe').xpos)
```
`mj_forward` = คำนวณตำแหน่งทุกชิ้นจากมุมปัจจุบัน (FK ของ MuJoCo) ยังไม่จำลองแรง

**คำถามท้ายบท**
1. `mj_forward` กับ `mj_step` ต่างกันยังไง
2. ตั้ง `qpos` ตรง ๆ กับสั่งผ่าน actuator (`d.ctrl`) ต่างกันยังไง แบบไหนเหมือนแขนจริงกว่า

## บทที่ 4: inverse kinematics (IK)
**IK** = กลับด้านของ FK: "อยากให้ปลายก้ามไปตรงนี้ → ต้องตั้งมุมเท่าไร" ยากกว่าเพราะคำตอบอาจมีหลายชุด หรือไม่มีเลย (ไกลเกินเอื้อม)

**แหล่งหลัก:** Modern Robotics บทที่ 5 (Jacobian) และบทที่ 6 (inverse kinematics แบบตัวเลข)

**วิธีที่แนะนำให้เริ่ม (คุมตำแหน่งอย่างเดียว):** ขยับทีละนิดเข้าหาเป้า
```
ทำซ้ำ:
    error = เป้าหมาย − ตำแหน่งปลายก้ามตอนนี้          (3 ตัวเลข)
    ถ้า |error| < 1 มม. → จบ
    J = Jacobian ของปลายก้าม                           (3 × จำนวนข้อ: ข้อไหนหมุนนิด ปลายขยับเท่าไร)
    Δมุม = J^T (J J^T + λ² I)^-1 × error              (damped least squares, λ กันระเบิดตอนแขนเหยียดสุด)
    มุม = มุม + Δมุม แล้วตัดให้อยู่ในช่วงมุมของข้อ
```
MuJoCo คำนวณ J ให้: `mujoco.mj_jacSite(m, d, jacp, None, m.site('gripperframe').id)` โดย `jacp = numpy.zeros((3, m.nv))`

**แบบฝึก 4.1** เขียนฟังก์ชัน `solve_ik(m, d, target_xyz)` ตามขั้นข้างบน (Parkkle พิมพ์ C นั่งคู่)
**แบบฝึก 4.2** ทดสอบ: เอาตำแหน่งจาก `known_points` เป็นเป้า IK ต้องพาปลายก้ามไปถึงภายใน 1 มม. (มุมที่ได้อาจไม่ตรงกับท่าในเฉลย ก็ไม่ผิด ทำไม?)
**แบบฝึก 4.3** สั่งเป้าที่ไกลเกินเอื้อม เช่น `(1.0, 0, 0.1)` โค้ดต้องไม่ค้างไม่ระเบิด และบอกได้ว่าไปไม่ถึง (ในภาษากลาง คือ `ik_ok = false`)
**แบบฝึก 4.4** เล่น `circle.jsonl` ทีละใบสั่ง ส่งเข้า IK แล้วดูในหน้าต่าง MuJoCo ว่าปลายก้ามวาดวงกลม

**คำถามท้ายบท**
1. ทำไมเป้าเดียวมีมุมได้หลายชุด
2. λ ใหญ่ไป หรือเล็กไป เกิดอะไรขึ้น
3. แขน 5 แกน ทำไมคุมได้ทั้งตำแหน่งแต่หมุนปลายก้ามไม่ได้ทุกทิศ

## บทที่ 5: ตัวแปลซิม
**อ่าน:** ภาษากลางข้อ 3 (`JointCommand`) และข้อ 4 (`RobotState`)

ตัวแปลซิมคือกล่องที่: รับ `JointCommand` → ตรวจด้วย `Receiver` → ถ้าขยับได้ ใส่มุมลง `d.ctrl` → `mj_step` → ส่ง `RobotState` กลับ (`state_source = 'sim'`) ถ้าต้องค้าง ให้คงมุมเดิมไว้
**กติกาสำคัญ:** โค้ดส่วนอื่นห้ามเรียก MuJoCo ตรง ต้องคุยผ่านกล่องนี้เท่านั้น วันหน้าจะได้เปลี่ยนเป็นแขนจริงโดยเปลี่ยนแค่กล่องนี้

**คำถามท้ายบท**
1. ถ้าวันหนึ่งมีแขนจริง ส่วนไหนต้องเขียนใหม่ ส่วนไหนไม่ต้องแตะ
2. `RobotState` ต่างจาก `JointCommand` ยังไง ทำไมต้องส่งกลับ
