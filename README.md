# One-Eyed Whale / 独眼鲸

My first aircraft design — feedback and suggestions for improvement are welcome.<br>
1 m wingspan, twin tractor configuration<br>
Not yet printed or flight-tested<br>

第一次做飞机设计，欢迎帮忙改进<br>
1m翼展双发前拉<br>
暂未打印试飞<br>
![Side-top view 侧顶视图](image/侧顶视图.png)
![Top view 顶视图](image/顶视图.png)
![Front view 正视图](image/正视图.png)
![Side view 侧视图](image/侧视图.png)


## General Specifications / 飞机总体参数

| Item | Value |
| --- | --- |
| Wingspan | 1058 mm |
| Length | 767 mm |
| Wing area | 0.177 m² (incl. ailerons) |
| Aspect ratio | 6.35 |
| MAC (Mean Aerodynamic Chord) | 172.5 mm |
| Recommended CG | 50–58 mm behind the wing-root leading edge |

| 项目 | 参数值 |
| --- | --- |
| 翼展 | 1058 mm |
| 机长 | 767 mm |
| 翼面积 | 0.177 m²（含副翼） |
| 展弦比 | 6.35 |
| MAC（平均气动弦长） | 172.5 mm |
| 推荐重心 | 翼根前缘后50–58 mm |

## Materials & BOM / 材料与BOM

### Recommended Print Settings / 打印配置推荐

Recommended filament: PETG, ABS/ASA<br>
Motor mount: 3 walls, 50% gyroid infill<br>
Wing section behind the motor mount: 2 walls, 3% Adaptive Cubic / 2% lattice infill<br>
All other parts: single wall, 3% Adaptive Cubic / 2% lattice infill<br>
<br>
You can try reinforcing some key structures<br>
推荐PETG,ABS/ASA<br>

电机座3层壁50%螺旋体填充<br>
电机座后段机翼2层壁3%自适应立方体/2%侧向向晶格填充<br>
其余单层壁3%自适应立方体/2%侧向向晶格填充<br>
可试对一些关键结构做加强<br>

### Carbon Rods / Tubes / 碳杆/碳管

| Part | Length (1–2 mm shorter is OK, but do not go too long) | Cross-section | Qty | Notes |
| --- | --- | --- | --- | --- |
| Fuselage-to-tail boom | 384 mm | 10 × 10 mm square | 1 | Drill/machine according to the "尾碳管.step" model; inner diameter < 8 × 8 mm |
| Main wing spar | 509 mm | Round, Ø10 mm | 1 | Recommended carbon tube inner diameter < 8 mm |
| Wing reinforcement carbon tube | 270 mm | Round, Ø4 mm | 2 | |
| Aileron link / reinforcement carbon tube | 365 mm | Round, Ø3 mm | 2 | |
| Vertical tail carbon tube | 63 mm | Ø2 mm | 1 | |
| Horizontal tail carbon tube | 145 mm | Ø2 mm | 2 | |

| 部位 | 长度（可以短1-2mm，但不要过长） | 截面尺寸 | 数量 | 备注 |
| --- | --- | --- | --- | --- |
| 连接机身和尾翼 | 384mm | 10mm*10mm方形 | 1 | 按照“尾碳管.step”模型打孔加工，内径<8mm*8mm |
| 主翼梁 | 509mm | 圆形直径10mm | 1 | 碳管内径建议小于8mm |
| 机翼加强碳管 | 270mm | 圆形直径4mm | 2 | |
| 副翼连接/加强碳管 | 365mm | 圆形直径3mm | 2 | |
| 垂尾碳管 | 63mm | 2mm | 1 | |
| 平尾碳管 | 145mm | 2mm | 2 | |

## Propulsion / 动力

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

## Servos / 舵机

Servo bays fit MG90S metal-gear servos.<br>
舵机舱适配MG90S金属齿舵机<br>
![MG90S](image/MG90S.png)
