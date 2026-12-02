# คู่มือ B: แขนในซิม → รับใบสั่ง
สำหรับ Parkkle (ทำเป็นคู่กับ C) · เป้า: อธิบายได้ว่าใบสั่ง "ไปตรงนี้" กลายเป็นมุมข้อต่อได้ยังไง และแก้ IK หรือตัวแปลซิมเองได้
เรียงตามบทเรียนลงมือ: เริ่มที่แขน SO-101 ในซิมก่อน แล้วค่อยไปเรื่องคณิตศาสตร์และใบสั่ง

## บทที่ 1: แขน SO-101 ใน MuJoCo
**ต้องมี:** `.venv-sim` และโฟลเดอร์ `../SO-ARM100` ตามงาน BC1 ใน P015
**อ่าน:** `../SO-ARM100/Simulation/SO101/so101_new_calib.xml` หา `<body>`, `<joint>`, `<site name="gripperframe">` และ `<position>` ในส่วน `<actuator>`

แขนเป็นโซ่ 6 ข้อ: ฐาน → หมุนไหล่ (`shoulder_pan`) → ยกไหล่ (`shoulder_lift`) → ศอก (`elbow_flex`) → ข้อมือพับ (`wrist_flex`) → ข้อมือหมุน (`wrist_roll`) → ก้าม (`gripper`)

| ในไฟล์ | แปลว่า |
|---|---|
| `body` | ชิ้นส่วน มีรูปทรงและมวล ซ้อนกันเป็นโซ่ |
| `joint` | ข้อต่อระหว่างชิ้น ชื่อตรงกับ `arm_spec` ทั้ง 6 ข้อ |
| `site` `gripperframe` | จุดปลายก้าม ใช้อ่านตำแหน่ง |
| `position` (actuator) | มอเตอร์แบบสั่งมุม บอกมุมเป้าแล้วมันพยายามไปให้ถึง |

**แหล่งหลัก:** [MuJoCo Overview](https://mujoco.readthedocs.io/en/stable/overview.html) และ [Python bindings](https://mujoco.readthedocs.io/en/stable/python.html)

**แบบฝึก 1.1** เปิดแขนในหน้าต่าง เลื่อนแถบในแผง Control ทีละตัว จดว่าแถบไหนขยับส่วนไหน ทิศไหน
```powershell
.\.venv-sim\Scripts\python.exe -m mujoco.viewer --mjcf=..\SO-ARM100\Simulation\SO101\scene.xml
```

**แบบฝึก 1.2** เปิด Python ของ `.venv-sim` (Windows: `.\.venv-sim\Scripts\python.exe`) ทายก่อนว่าท่าเริ่มต้น ปลายก้ามอยู่หน้าฐานกี่ ซม. สูงกี่ ซม.
```python
import mujoco, math
m = mujoco.MjModel.from_xml_path('../SO-ARM100/Simulation/SO101/scene.xml')
d = mujoco.MjData(m)
print([m.joint(i).name for i in range(m.njnt)])
mujoco.mj_forward(m, d)
print(d.site('gripperframe').xpos)
```
`m` คือแบบแปลนของแขน ไม่เปลี่ยน · `d` คือสภาพตอนนี้ (มุม ความเร็ว แรง)

**คำถามท้ายบท**
1. `body`, `joint`, `site`, `actuator` คืออะไร
2. `m` กับ `d` ต่างกันยังไง

## บทที่ 2: สั่งแขน และ forward kinematics (FK)
สั่งได้สองแบบ:

| แบบ | คำสั่ง | เป็นยังไง |
|---|---|---|
| ตั้งท่าตรง ๆ | `d.joint(...).qpos` แล้ว `mj_forward` | เสกท่าทันที เวลาไม่เดิน |
| สั่งมอเตอร์ | `d.actuator(...).ctrl` แล้ว `mj_step` ซ้ำ ๆ | มอเตอร์ค่อย ๆ หมุนไป มีแรง มีน้ำหนัก เหมือนแขนจริง |

แบบแรกคือ **FK** = "รู้มุมทุกข้อ → รู้ว่าปลายก้ามอยู่ไหน" มีคำตอบเดียวเสมอ

**แหล่งหลัก:** [Modern Robotics](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) (Lynch & Park, อ่านฟรี) บทที่ 4 forward kinematics มีวิดีโอสั้นทุกหัวข้อ

**แบบฝึก 2.1** หมุนไหล่ 30° ทายว่า x, y, z ตัวไหนเปลี่ยน แขนไปซ้าย (y บวก) หรือขวา (y ลบ)
```python
d.joint('shoulder_pan').qpos[0] = math.radians(30)
mujoco.mj_forward(m, d)
print(d.site('gripperframe').xpos)
```

**แบบฝึก 2.2** สั่งมอเตอร์ศอก 35° ดูแขนขยับในหน้าต่าง ทายว่าจะได้ 35° พอดีไหม
```python
import mujoco.viewer, time
d = mujoco.MjData(m)
with mujoco.viewer.launch_passive(m, d) as viewer:
    d.actuator('elbow_flex').ctrl[0] = math.radians(35)
    start = time.time()
    while viewer.is_running() and time.time() - start < 5:
        mujoco.mj_step(m, d)
        viewer.sync()
        time.sleep(m.opt.timestep)
    print(math.degrees(d.joint('elbow_flex').qpos[0]), d.site('gripperframe').xpos)
```

**แบบฝึก 2.3** อ่านค่าอื่นจากแขนในลูปของ 2.2: ความเร็ว `d.joint(name).qvel[0]` · แรงมอเตอร์ `d.actuator(name).force[0]` · ลองสั่งมุมเกินช่วงที่ข้อทำได้ แล้วดูว่าเกิดอะไร

**คำถามท้ายบท**
1. `mj_forward` กับ `mj_step` ต่างกันยังไง
2. สั่งด้วย `qpos` กับ `ctrl` ต่างกันยังไง แบบไหนเหมือนแขนจริงกว่า
3. หน่วยของมุมในโค้ดคืออะไร ทำไมไม่ใช้องศา
4. แกน x, y, z ของฐานแขนชี้ทางไหน (ดูภาษากลางข้อ 1)

## บทที่ 3: ซิมตรงกับตัวเลขของทีมไหม
**อ่าน:** `arm_spec/small_arm_v0.json` (สเปก SO-101 ของทีม) ส่วน `joints` และ `arm_spec/__init__.py` ฟังก์ชัน `forward_kinematics`

ทีมคำนวณ FK ของ SO-101 ไว้เองแล้ว และมี `known_points` คือคู่ "มุม → ตำแหน่ง" ที่ถูกแน่นอน ใช้เป็นเฉลย ถ้าซิมกับเฉลยไม่ตรงกัน IK ที่เขียนต่อจะผิดทั้งหมดโดยไม่รู้ตัว

**แบบฝึก 3.1** ใช้ Python ปกติ (`.\.venv\Scripts\python.exe`)
```python
from arm_spec import load_spec, forward_kinematics
from arm_contracts.scripted import known_points
so101 = load_spec('arm_spec/small_arm_v0.json')
print(forward_kinematics(so101, {}))
for pose, t in known_points(so101): print(pose, t.position_m)
```

**แบบฝึก 3.2** ตั้งท่าทั้ง 3 จาก `known_points` ในซิมด้วย `qpos` + `mj_forward` จดตำแหน่งเทียบกับเฉลยเป็นมิลลิเมตร ถ้าต่างเกิน 5 มม. **อย่าแก้ให้ตรงเอง** คุยกับ C ก่อน (อาจเป็นเพราะฐานแขนในซิมไม่ได้อยู่ที่ `robot_base` หรือจุดปลายก้ามนิยามต่างกัน)

**แบบฝึก 3.3** เปลี่ยนสิ่งที่ทำใน 3.2 ให้เป็นโค้ดถาวร `arm_sim/so101.py` + `tests/test_arm_sim.py` ที่ข้ามเองเมื่อไม่มี MuJoCo แล้วเปิด PR `b/so101-check` (รายละเอียดอยู่ในบทเรียนลงมือ B-01)

**คำถามท้ายบท**
1. ทำไมต้องเช็กซิมกับ spec ก่อนเขียน IK
2. ทำไมเทสต์ที่ใช้ MuJoCo ต้องข้ามเองเมื่อเครื่องไม่มี MuJoCo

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
**แบบฝึก 4.4** อ่าน `circle.jsonl` ทีละใบสั่ง ส่งตำแหน่งเข้า IK แล้วดูในหน้าต่าง MuJoCo ว่าปลายก้ามวาดวงกลม

**คำถามท้ายบท**
1. ทำไมเป้าเดียวมีมุมได้หลายชุด
2. λ ใหญ่ไป หรือเล็กไป เกิดอะไรขึ้น
3. แขน 5 แกน ทำไมคุมได้ทั้งตำแหน่งแต่หมุนปลายก้ามไม่ได้ทุกทิศ

## บทที่ 5: รับใบสั่งให้ปลอดภัย
**อ่าน:** `docs/interfaces/contracts-v0.1.md` ข้อ 1, 2, 6 แล้ว `arm_contracts/messages.py` ส่วน `stop_reason` และ `Receiver`

ก่อนเอาใบสั่งจากกล้องเข้า IK ฝั่งแขนห้ามเชื่อใบสั่งทุกใบ `Receiver.receive` ตรวจแล้วบอกว่า "ขยับได้" (`stop = None`) หรือ "ต้องค้าง" พร้อมเหตุผล:

| `stop` | แปลว่า |
|---|---|
| `None` | ขยับได้ |
| `invalid` | ใบสั่งผิดรูปแบบ หรือเลข `seq` ไม่ใหม่กว่าใบก่อน |
| `hold` | ผู้ส่งสั่งให้ค้าง (`mode = 'hold'`) |
| `disabled` | `enabled = false` ห้ามขยับ |
| `stale` | ใบสั่งเก่าเกิน 500 ms |
| `silent` (จาก `silence_stop`) | ผู้ส่งเงียบเกิน 500 ms |

**แบบฝึก 5.1 (ทายก่อนรัน)** ใช้ Python ปกติ แต่ละบรรทัดได้ `stop` อะไร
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

**แบบฝึก 5.2** ลองสร้างใบสั่งที่ `position_m` มีแค่ 2 ตัวเลข เกิดอะไรขึ้น ทำไมดีกว่าปล่อยผ่าน

**คำถามท้ายบท**
1. ทำไมใบสั่งที่ `seq` ซ้ำต้องทิ้ง
2. ทำไมลูปควบคุมต้องเรียก `silence_stop` ทุกรอบ ไม่ใช่รอใบสั่งใบถัดไป

## บทที่ 6: ตัวแปลซิม
**อ่าน:** ภาษากลางข้อ 3 (`JointCommand`) และข้อ 4 (`RobotState`)

ตัวแปลซิมคือกล่องที่: รับ `JointCommand` → ตรวจด้วย `Receiver` → ถ้าขยับได้ ใส่มุมลง `d.ctrl` → `mj_step` → ส่ง `RobotState` กลับ (`state_source = 'sim'`) ถ้าต้องค้าง ให้คงมุมเดิมไว้
ขีดจำกัดข้อต่อมีให้ใช้แล้วใน `arm_spec`: `soft_range` และ `gate_problems`
**กติกาสำคัญ:** โค้ดส่วนอื่นห้ามเรียก MuJoCo ตรง ต้องคุยผ่านกล่องนี้เท่านั้น วันหน้าจะได้เปลี่ยนเป็นแขนจริงโดยเปลี่ยนแค่กล่องนี้

**คำถามท้ายบท**
1. ถ้าวันหนึ่งมีแขนจริง ส่วนไหนต้องเขียนใหม่ ส่วนไหนไม่ต้องแตะ
2. `RobotState` ต่างจาก `JointCommand` ยังไง ทำไมต้องส่งกลับ
