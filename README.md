# 独眼鲸 / One-Eyed Whale

![Side-top view 侧顶视图](image/侧顶视图.png)
![Top view 顶视图](image/顶视图.png)
![Front view 正视图](image/正视图.png)
![Side view 侧视图](image/侧视图.png)

## 如果你偏好中文：[CN](#readmecn)<br>If you prefer English: [EN](#readmeen)

---

## README(CN)

第一次做飞机设计，欢迎帮忙改进<br>
1m翼展双发前拉<br>
暂未打印试飞<br>

### 飞机总体参数

| 项目 | 参数值 |
| --- | --- |
| 翼展 | 1058 mm |
| 机长 | 767 mm |
| 翼面积 | 0.177 m²（含副翼） |
| 展弦比 | 6.35 |
| MAC（平均气动弦长） | 172.5 mm |
| 推荐重心 | 翼根前缘后50–58 mm |

### 材料与BOM

#### 打印配置推荐

推荐PETG,ABS/ASA<br>
电机座3层壁50%螺旋体填充<br>
电机座后段机翼2层壁3%自适应立方体/2%侧向向晶格填充<br>
其余单层壁3%自适应立方体/2%侧向向晶格填充<br>
可试对一些关键结构做加强<br>

#### 碳杆/碳管

| 部位 | 长度（可以短1-2mm，但不要过长） | 截面尺寸 | 数量 | 备注 |
| --- | --- | --- | --- | --- |
| 连接机身和尾翼 | 384mm | 10mm*10mm方形 | 1 | 按照“尾碳管.step”模型打孔加工，内径<8mm*8mm |
| 主翼梁 | 509mm | 圆形直径10mm | 1 | 碳管内径建议小于8mm |
| 机翼加强碳管 | 270mm | 圆形直径4mm | 2 | |
| 副翼连接/加强碳管 | 365mm | 圆形直径3mm | 2 | |
| 垂尾碳管 | 63mm | 2mm | 1 | |
| 平尾碳管 | 145mm | 2mm | 2 | |

#### 螺栓与紧固件

螺栓/紧固件规格与位置如下（数据取自模型）。**表中所有长度均为螺栓头下方的螺杆长度，不含螺栓头厚度。** 原始实测长度已向上取整并归并成少量常用标准规格，方便采购（共11种规格）；归并后个别位置会比CAD实际夹层略长、螺栓露出稍多。模型头部尺寸：M3 Ø5.6 mm，薄头1.0 mm（29颗）或厚头3.0 mm（10颗：8颗电机螺栓 + 2颗尾梁固定螺栓）；M2 Ø4.2 × 0.8 mm。模型未包含平垫圈和弹簧垫圈。

**推荐采购清单（标准长度，向上取整）**

| 规格 | 数量 | 覆盖的实测头下杆长（mm） |
| --- | --- | --- |
| M3×14 | 9 | 13.0–14.0 |
| M3×18 | 4 | 15.5–17.5 |
| M3×22 | 10 | 18.5–21.5 |
| M3×25 | 6 | 22.5–25.0 |
| M3×30 | 4 | 25.5 |
| M3×35 | 2 | 32.5 |
| M3×40 | 4 | 35.5–39.5 |
| M2×10 | 11 | 7.5–10.0 |
| M2×12 | 17 | 10.4–12.0 |
| M2×16 | 4 | 12.5–15.5 |
| M2×25 | 1 | 20.4 |
| 自攻M2×8 | 10 | 8 |
| 自攻M2×6 | 4 | 6 |

合计：M3 螺栓 39 颗 + M2 螺钉 33 颗 = 72 颗，共 11 种长度规格。新增的2颗电池底座前后段连接螺钉实测头下杆长为12.0 mm，归入M2×12规格。若想进一步减少规格，可把 M3×25 并入 M3×30（这6处会多露出2.5–7.5 mm）；M2×25 仅用于1处20.4 mm位置（M2×22更贴合但不如M2×25常见）。

| 紧固件 | 采购规格（头下杆长，mm） | 头部 Ø × 高（mm） | 数量 | 连接位置 |
| --- | --- | --- | --- | --- |
| M3 螺栓 | ×14 | 5.6 × 3.0 | 8 | 电机–电机座/电机座顶盖，每侧4颗 |
| M3 螺栓 | ×30 (4颗), ×22 (2颗) | 5.6 × 1.0 | 6 | 翼根–翼中1搭接接头，每侧3颗 |
| M3 螺栓 | ×35 (2颗), ×25 (2颗) | 5.6 × 1.0 | 4 | 电机座–翼中1，每侧2颗 |
| M3 螺栓 | ×25 (2颗), ×22 (2颗) | 5.6 × 1.0 | 4 | 翼中1–翼中2搭接接头，每侧2颗 |
| M3 螺栓 | ×22 | 5.6 × 1.0 | 4 | 翼中2–翼梢搭接接头，每侧2颗 |
| M3 螺栓 | ×18 (3颗), ×22 (2颗), ×40 (2颗) | 5.6 × 1.0 | 7 | 翼根–机身：2颗沿Y向穿过左右翼根，2颗机身两侧竖向，1颗中央前部，1颗翼根尾缘，1颗机翼固定板 |
| M3 螺栓 | ×25 | 5.6 × 3.0 | 2 | 尾碳管–机头后（尾梁固定，前后各1颗） |
| M3 螺栓 | ×40 | 5.6 × 1.0 | 2 | 尾碳管–尾翼圆管（前后各1颗） |
| M3 螺栓 | ×14 (1颗), ×18 (1颗) | 5.6 × 1.0 | 2 | 电池底座–机身底部（1颗），机头前–电池底座（1颗） |
| M2 螺钉 | ×10 | 4.2 × 0.8 | 4 | 图传底座–机头底部/电池底座 |
| M2 螺钉 | ×12 | 4.2 × 0.8 | 2 | 机头前内部固定（无M2螺母预留） |
| M2 螺钉 | ×12 (2颗), ×10 (1颗) | 4.2 × 0.8 | 3 | 舱盖/舱盖顶–机头中 |
| M2 螺钉 | ×10 | 4.2 × 0.8 | 4 | 飞控底座（60×40）–电池底座/机身 |
| M2 螺钉 | ×12 | 4.2 × 0.8 | 2 | 电池底座前段–电池底座后段拼接处（左右各1颗，沿机身纵向） |
| M2 螺钉 | ×12 | 4.2 × 0.8 | 4 | 副翼舵机摇臂–连杆–副翼，每侧2颗 |
| M2 螺钉 | ×10 | 4.2 × 0.8 | 2 | 垂尾翼梢–垂尾（会多露出约1–2.5 mm） |
| M2 螺钉 | ×16 | 4.2 × 0.8 | 4 | 平尾–尾翼圆管，每侧2颗 |
| M2 螺钉 | ×12 | 4.2 × 0.8 | 2 | 垂尾–尾翼圆管 |
| M2 螺钉 | ×12 | 4.2 × 0.8 | 2 | 尾翼圆管上的方向舵摇臂/连杆（前）与方向舵（后） |
| M2 螺钉 | ×12 | 4.2 × 0.8 | 2 | 升降舵共轴连接件–升降舵/尾翼圆管 |
| M2 螺钉 | ×25 (1颗), ×12 (1颗) | 4.2 × 0.8 | 2 | 升降舵连接件与升降舵舵机摇臂 |
| M3 螺母（螺母预留） | — | 预留孔 Ø8 × 6，内径 3.2 | 39 | 每颗M3螺栓位置均有1个螺母预留 |
| M2 螺母 | — | Ø4.8 × 3，内径 2.2 | 31 | 除机头前2颗螺钉外，每颗M2螺钉均配1个螺母预留（含电池底座前后段拼接处2颗） |

**重量估算与材料建议**（按CAD实体体积计算，含螺栓头）

| 紧固件 | 数量 | CAD体积 | 碳钢 | 304不锈钢 | 钛合金 | 铝合金 |
| --- | --- | --- | --- | --- | --- | --- |
| M3 螺栓 | 39 | 8.19 cm³ | 64.3 g | 65.0 g | 36.3 g | 22.1 g |
| M2 螺钉 | 33 | 1.75 cm³ | 13.8 g | 13.9 g | 7.8 g | 4.7 g |
| **螺栓/螺钉合计** | **72** | **9.94 cm³** | **约78 g** | **约79 g** | **约44 g** | **约27 g** |

计算密度：碳钢 7.85 g/cm³、304不锈钢 7.93 g/cm³、钛合金 4.43 g/cm³、铝合金 2.70 g/cm³。碳钢单颗平均重量：M3螺栓约 1.65 g，M2螺钉约 0.42 g（铝合金约为其 1/3）。

**推荐购买铝合金螺栓和螺钉**（优先 7075-T6，6061-T6 也可以且更容易买到）。铝合金重量约为钢的 1/3：全部螺栓/螺钉从碳钢的约 78 g 降到约 27 g，可减重约 51 g；对 1 m 翼展飞机强度足够，也有利于减轻尾部重量。注意铝合金螺纹较软：不要过度拧紧，建议加少量螺纹胶（如乐泰243）防松；经常拆装的部位（舱盖、舵机舱盖、电池底座等）可多备几颗。

**螺母重量提示**：上表只统计螺栓/螺钉（含头部）；模型里的 39 个“螺母预留”只是打印件上的预留孔，不是螺母。若另计螺母：M3螺母 39 颗碳钢约 16–20 g、铝合金约 6 g；M2螺母 31 颗碳钢约 4–6 g、铝合金约 1–2 g。按铝合金螺栓+螺母，整机紧固件总重按约 35–40 g 预留；若用碳钢/不锈钢则约 95–105 g（含垫片和略长规格可按约 100 g 预留）。

### 动力

设计最大容纳8寸桨。<br>
AI推荐的配置如下，可作参考

| 电机尺寸 | KV值 | 桨叶尺寸 | 电池 |
| --- | --- | --- | --- |
| 2216 | 1000 | 8×4 | 6S |
| 2207 | 1400 | 7×4 | 6S |
| 2306 | 2200 | 6×4 | 6S |
| 2212 | 1400 | 8×4 | 4S |
| 2212 | 2200 | 8×4 | 3S |

电调最大容纳电流不低于45A

### 舵机

舵机舱适配MG90S金属齿舵机<br>
![MG90S](image/MG90S.png)

### 开源协议

- 本项目中的硬件设计文件（包括 STEP、STL、3MF 等三维模型文件及设计文件）采用 [CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W-2.0)](LICENSE) 授权。
- README 文档、图片及其他说明性内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 授权。
- 你可以自由使用、修改、打印和商用本项目，但分发修改后的设计文件时需遵守 CERN-OHL-W-2.0 的相同方式共享要求，并保留署名。
- 注意：本设计为航模，尚未经过打印试飞验证；使用和飞行风险由使用者自行承担。模型中若包含第三方零件（如 MG90S 舵机等）的建模，其相关权利归原权利人所有。

---

## README(EN)

My first aircraft design — feedback and suggestions for improvement are welcome.<br>
1 m wingspan, twin tractor configuration<br>
Not yet printed or flight-tested<br>

### General Specifications

| Item | Value |
| --- | --- |
| Wingspan | 1058 mm |
| Length | 767 mm |
| Wing area | 0.177 m² (incl. ailerons) |
| Aspect ratio | 6.35 |
| MAC (Mean Aerodynamic Chord) | 172.5 mm |
| Recommended CG | 50–58 mm behind the wing-root leading edge |

### Materials & BOM

#### Recommended Print Settings

Recommended filament: PETG, ABS/ASA<br>
Motor mount: 3 walls, 50% gyroid infill<br>
Wing section behind the motor mount: 2 walls, 3% Adaptive Cubic / 2% lattice infill<br>
All other parts: single wall, 3% Adaptive Cubic / 2% lattice infill<br>
You can try reinforcing some key structures<br>
<br>

#### Carbon Rods / Tubes

| Part | Length (1–2 mm shorter is OK, but do not go too long) | Cross-section | Qty | Notes |
| --- | --- | --- | --- | --- |
| Fuselage-to-tail boom | 384 mm | 10 × 10 mm square | 1 | Drill/machine according to the "尾碳管.step" model; inner diameter < 8 × 8 mm |
| Main wing spar | 509 mm | Round, Ø10 mm | 1 | Recommended carbon tube inner diameter < 8 mm |
| Wing reinforcement carbon tube | 270 mm | Round, Ø4 mm | 2 | |
| Aileron link / reinforcement carbon tube | 365 mm | Round, Ø3 mm | 2 | |
| Vertical tail carbon tube | 63 mm | Ø2 mm | 1 | |
| Horizontal tail carbon tube | 145 mm | Ø2 mm | 2 | |

#### Bolts & Fasteners

Bolt and screw sizes and locations (from the CAD model). **All lengths are under-head shank lengths — head thickness is NOT included.** Measured lengths have been rounded up and merged into a small set of common standard lengths for easy purchasing (11 specs in total); bolts may protrude slightly more than the CAD stack at the merged locations. Modelled heads: M3 Ø5.6 mm, 1.0 mm low-profile (29 pcs) or 3.0 mm tall (10 pcs: 8 motor bolts + 2 tail-boom mounting bolts); M2 Ø4.2 × 0.8 mm. Washers and spring washers are not modelled.

**Recommended purchase list (standard lengths, rounded up)**

| Size | Qty | Covers measured under-head lengths (mm) |
| --- | --- | --- |
| M3×14 | 9 | 13.0–14.0 |
| M3×18 | 4 | 15.5–17.5 |
| M3×22 | 10 | 18.5–21.5 |
| M3×25 | 6 | 22.5–25.0 |
| M3×30 | 4 | 25.5 |
| M3×35 | 2 | 32.5 |
| M3×40 | 4 | 35.5–39.5 |
| M2×10 | 11 | 7.5–10.0 |
| M2×12 | 17 | 10.4–12.0 |
| M2×16 | 4 | 12.5–15.5 |
| M2×25 | 1 | 20.4 |
| Self-tapping M2×8 | 10 | 8 |
| Self-tapping M2×6 | 4 | 6 |

Total: 39 M3 bolts + 33 M2 screws = 72 pcs in 11 length specs. The two new battery-tray joint screws measure 12.0 mm under-head and fall into the M2×12 spec. If you want even fewer specs, M3×25 can be merged into M3×30 (adds 2.5–7.5 mm protrusion at those 6 locations); M2×25 is needed for a single 20.4 mm location (M2×22 fits closer but is less common).

| Fastener | Purchase size (under-head length, mm) | Head Ø × h (mm) | Qty | Connection / location |
| --- | --- | --- | --- | --- |
| M3 bolt | ×14 | 5.6 × 3.0 | 8 | Motor–motor mount / mount cover, 4 per side |
| M3 bolt | ×30 (4), ×22 (2) | 5.6 × 1.0 | 6 | Wing root–mid-wing 1 overlap joint, 3 per side |
| M3 bolt | ×35 (2), ×25 (2) | 5.6 × 1.0 | 4 | Motor mount–mid-wing 1, 2 per side |
| M3 bolt | ×25 (2), ×22 (2) | 5.6 × 1.0 | 4 | Mid-wing 1–mid-wing 2 overlap joint, 2 per side |
| M3 bolt | ×22 | 5.6 × 1.0 | 4 | Mid-wing 2–wingtip overlap joint, 2 per side |
| M3 bolt | ×18 (3), ×22 (2), ×40 (2) | 5.6 × 1.0 | 7 | Wing root–fuselage: 2 along Y across both wing roots, 2 vertical at fuselage sides, 1 centre front, 1 at wing-root trailing edge, 1 for the wing fixing plate |
| M3 bolt | ×25 | 5.6 × 3.0 | 2 | Tail carbon tube–rear fuselage (tail boom mounting, front and rear) |
| M3 bolt | ×40 | 5.6 × 1.0 | 2 | Tail carbon tube–printed tail boom tube, fore and aft |
| M3 bolt | ×14 (1), ×18 (1) | 5.6 × 1.0 | 2 | Battery tray–fuselage bottom (1), nose cone–battery tray (1) |
| M2 screw | ×10 | 4.2 × 0.8 | 4 | VTX mount–nose bottom / battery tray |
| M2 screw | ×12 | 4.2 × 0.8 | 2 | Nose cone internal fixing (no M2 nut pocket modelled) |
| M2 screw | ×12 (2), ×10 (1) | 4.2 × 0.8 | 3 | Canopy / canopy top–mid-nose |
| M2 screw | ×10 | 4.2 × 0.8 | 4 | Flight controller mount (60×40)–battery tray / fuselage |
| M2 screw | ×12 | 4.2 × 0.8 | 2 | Battery tray front–rear joint (1 per side, along the fuselage) |
| M2 screw | ×12 | 4.2 × 0.8 | 4 | Aileron servo arm–pushrod–aileron, 2 per side |
| M2 screw | ×10 | 4.2 × 0.8 | 2 | Vertical fin tip–vertical fin (will protrude ~1–2.5 mm more) |
| M2 screw | ×16 | 4.2 × 0.8 | 4 | Horizontal stabiliser–tail boom tube, 2 per side |
| M2 screw | ×12 | 4.2 × 0.8 | 2 | Vertical fin–tail boom tube |
| M2 screw | ×12 | 4.2 × 0.8 | 2 | Rudder servo arm / pushrod (front) and rudder (rear) on the tail boom |
| M2 screw | ×12 | 4.2 × 0.8 | 2 | Elevator coaxial linkage–elevator / tail boom tube |
| M2 screw | ×25 (1), ×12 (1) | 4.2 × 0.8 | 2 | Elevator linkage and elevator servo arm |
| M3 nut (nut pocket) | — | pocket Ø8 × 6, ID 3.2 | 39 | One nut pocket at every M3 bolt location |
| M2 nut | — | Ø4.8 × 3, ID 2.2 | 31 | At every M2 screw except the 2 nose-front screws (including the 2 at the battery-tray front–rear joint) |

**Weight estimate & material recommendation** (from CAD solid volumes; heads included)

| Fastener | Qty | CAD volume | Carbon steel | 304 stainless | Titanium | Aluminum alloy |
| --- | --- | --- | --- | --- | --- | --- |
| M3 bolts | 39 | 8.19 cm³ | 64.3 g | 65.0 g | 36.3 g | 22.1 g |
| M2 screws | 33 | 1.75 cm³ | 13.8 g | 13.9 g | 7.8 g | 4.7 g |
| **Bolts/screws total** | **72** | **9.94 cm³** | **~78 g** | **~79 g** | **~44 g** | **~27 g** |

Assumptions: density steel 7.85 g/cm³, 304 stainless 7.93 g/cm³, titanium 4.43 g/cm³, aluminum alloy 2.70 g/cm³. Average mass per piece in steel: M3 bolt ≈ 1.65 g, M2 screw ≈ 0.42 g (aluminum is about one third of that).

**Recommended purchase: aluminum alloy bolts and screws** (7075-T6 preferred; 6061-T6 is fine and easier to find). They weigh about one third of steel: all bolts/screws drop from ~78 g (steel) to ~27 g (aluminum), saving ~51 g. This is strong enough for a 1 m aircraft and also reduces weight at the tail. Note that aluminum threads are softer than steel: do not over-tighten, use a little threadlocker (e.g. Loctite 243), and keep a few spare screws for frequently removed parts (canopy, servo covers, battery tray).

**Nut weight note**: The table above counts bolts/screws only (heads included); the 39 "nut pockets" in the model are pockets in printed parts, not real nuts. If nuts are counted separately: 39 M3 nuts ≈ 16–20 g in steel or ≈ 6 g in aluminum; 31 M2 nuts ≈ 4–6 g in steel or ≈ 1–2 g in aluminum. Budget about 35–40 g for all fasteners if using aluminum alloy bolts and nuts; with carbon/stainless steel budget about 95–105 g (≈100 g allows for washers and slightly longer standard screws).

### Propulsion

Designed to accommodate propellers up to 8 inches.<br>
AI-recommended configurations for reference:<br>

| Motor size | KV | Prop size | Battery |
| --- | --- | --- | --- |
| 2216 | 1000 | 8×4 | 6S |
| 2207 | 1400 | 7×4 | 6S |
| 2306 | 2200 | 6×4 | 6S |
| 2212 | 1400 | 8×4 | 4S |
| 2212 | 2200 | 8×4 | 3S |
ESC continuous current rating should be at least 45 A.<br>

### Servos

Servo bays fit MG90S metal-gear servos.<br>
![MG90S](image/MG90S.png)

### License

- Hardware design files in this repository (including STEP, STL, and 3MF models and design documentation) are licensed under the [CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W-2.0)](LICENSE).
- The README, images, and other documentation are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- You are free to use, modify, print, and commercially use this design, provided that modified design files are shared under the same licence as required by CERN-OHL-W-2.0 and attribution is preserved.
- Note: this is an RC aircraft design that has not yet been printed or flight-tested; use and flight are at your own risk. Any third-party parts referenced or modelled (e.g. MG90S servos) remain subject to their respective rights.
