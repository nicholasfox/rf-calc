# RF Calc

Win11 可用的单文件射频换算小工具。全部离线，无依赖，双击即用。

## 使用

直接双击 `calc.html`，用 Edge / Chrome 打开即可。

想要独立窗口，可建一个快捷方式，目标填：

```
msedge --app="file:///C:/你的路径/calc.html"
```

图标、固定到任务栏都由 Windows 处理。以后若要真正的单 exe，可把同一份 HTML 套进 Tauri 2（Win11 自带 WebView2，成品约 3–6 MB），业务代码不用改。

## 五个模块

| 模块 | 内容 |
|---|---|
| 长度 | mil ↔ mm 双向，附 µm、in、cm |
| VSWR | VSWR ↔ dB(S11)/回波损耗，附 \|Γ\|、RL、失配损耗、反射功率 |
| 功率 | dBm ↔ mW 双向，附 W、dBW、50 Ω 下的 Vrms |
| 波长 | f ↔ λ 双向，附 λ₀、λ/4、λ/2、时间 ↔ 传播距离、常用介质 εr 预设 |
| 电阻 | E6 / E12 / E24 / E96 / E96+24 标准值，3 位码 / 4 位码 / RKM |

前四个模块都是“左输入、右结果”。任意一行输入后，另一行会同步更新，不需要切换方向；单位在对应行内选择一次即可。

### 符号约定

- S11 输入：**负值按 S11 解读，正值按回波损耗（RL）解读**，0 dB 为全反射。
- 例：VSWR 2.0 ⇔ S11 −9.542 dB ⇔ RL 9.542 dB。
- VSWR 只对应反射系数 S11，不能和 S21 插损直接互换。

### 波长与介电常数

公式：

```
λ = c / (f · √ε)      c = 299 792 458 m/s
```

- 同轴、带状线等**均匀介质**：填相对介电常数 `εr`。
- **微带线**：填有效介电常数 `εeff`。线宽、板厚会改变 εeff，因此会间接影响 λg；本工具不做微带线综合，只留 εeff 输入口。
- 频率单位可选 Hz / kHz / MHz / GHz；波长单位可选 m / cm / mm / µm / mil / in。
- **时间 ↔ 传播距离**：默认 `1 ns`，`d = t · c/√ε`（TEM/quasi-TEM 相速近似）；时间单位可选 ps / ns / µs，距离单位可选 mm / mil / µm / cm / in / m。两行双向：改时间得到距离，改距离也可反算时间。例如真空 1 ns = 299.792 mm，干燥空气约 299.712 mm，εr=4.2 时 1 ns = 146.284 mm。

### 介质预设

波长页提供常用均匀介质的 `εr` 预设，选中后自动切到 εr 模式并重算。预设值只是典型值，实际批次、频率、温度、湿度都会有差异；关键设计请以材料 datasheet 或实测为准。

| 分组 | 材料 | εr | 条件 / 备注 | 来源 |
|---|---|---:|---|---|
| 基础 | 真空 | 1 | 定义值 | SI 定义 |
| 基础 | 干燥空气 | 1.000536 | 20°C，1 atm，无 CO₂ | IUPAC 1981 |
| 通用 | PTFE（未填充） | 2.1 | 60 Hz–2 GHz | DuPont PTFE 手册 |
| 通用 | FEP | 2.1 | 1 MHz | DuPont / Crest |
| 通用 | PFA | 2.1 | 1 MHz | DuPont / Crest |
| 通用 | FR4（通用） | 4.4 | 常见 4.2–4.8，随树脂/玻纤/频率变化 | 行业常用值 |
| 通用 | FR4（Isola 370HR） | 4.04 | 2 GHz；10 GHz 为 3.92 | Isola 370HR datasheet |
| Rogers PTFE | RT/duroid 5880 | 2.20 | process / design 均约 2.20 @10 GHz | Rogers RT/duroid |
| Rogers PTFE | RT/duroid 5870 | 2.33 | process / design 均约 2.33 @10 GHz | Rogers RT/duroid |
| Rogers PTFE | RT/duroid 5880LZ | 2.00 | process / design 均约 2.00 @10 GHz | Rogers RT/duroid |
| Rogers PTFE | RT/duroid 6006 | 6.15 | process 6.15 / design 6.45 @10 GHz | Rogers RT/duroid |
| Rogers PTFE | RT/duroid 6010.2LM | 10.2 | process 10.2 / design 10.7 @10 GHz | Rogers RT/duroid |
| Rogers PTFE | RO3003 | 3.00 | process / design 3.00 @10 GHz | Rogers RO3000 |
| Rogers PTFE | RO3035 | 3.50 | process 3.50 / design 3.60 @10 GHz | Rogers RO3000 |
| Rogers PTFE | RO3006 | 6.15 | process 6.15 / design 6.50 @10 GHz | Rogers RO3000 |
| Rogers PTFE | RO3010 | 10.2 | process 10.2 / design 11.2 @10 GHz | Rogers RO3000 |
| Rogers 碳氢 | RO4003C | 3.38 | process 3.38 / design 3.55 @10 GHz | Rogers RO4000 |
| Rogers 碳氢 | RO4350B | 3.48 | process 3.48 / design 3.66 @10 GHz | Rogers RO4000 |
| Rogers 碳氢 | RO4835 | 3.48 | process 3.48 / design 3.66 @10 GHz | Rogers RO4835 |
| Rogers 碳氢 | RO4730G3 | 3.00 | process 3.00 / design 2.98 @10 GHz | Rogers RO4700 |
| Rogers 碳氢 | RO4725JXR | 2.55 | process 2.55 / design 2.64 @10 GHz | Rogers RO4700 |

说明：

- Rogers 预设填入的是 datasheet 的 **process Dk @10 GHz**，可理解为材料本身的 εr。括注的 **design Dk** 更接近微带线设计值；真正做微带线时应使用 εeff（或按板厂建议的 design Dk）。
- FR4 没有统一值。通用 4.4 只适合快速估算；有明确板材时选 Isola 370HR 或按板厂 datasheet 自定义。
- 空气的 εr 会随气压、湿度和温度变化；1.000536 是 20°C、1 atm、干燥无 CO₂ 的参考值。
- FEP / PFA 的 2.1 是 1 MHz 典型值，射频下变化很小。

数据来源：

- IUPAC, *Recommended reference materials for realization of physicochemical properties. Section: Permittivity*, 1981. <https://doi.org/10.1351/pac198153101847>
- DuPont, *Teflon PTFE Properties Handbook* (H-37051-3). <http://hep.ucsb.edu/LZ/ptfe_handbook.pdf>
- DuPont / Crest Coating, *Electrical Properties of Teflon Coatings*. <https://www.crestcoating.com/pdfs/Electrical-Properties-of-Teflon-Coatings.pdf>
- Isola, *370HR Laminate and Prepreg Data Sheet*. <https://www.isola-group.com/wp-content/uploads/data-sheets/370hr.pdf>
- Rogers, *RO4000 Series RO4003C / RO4350B Data Sheet*. <https://www.rogerscorp.com/-/media/project/rogerscorp/documents/advanced-electronics-solutions/english/data-sheets/ro4000-laminates-ro4003c-and-ro4350b---data-sheet.pdf>
- Rogers, *RO3000 Series RO3003 / RO3006 / RO3010 / RO3035 Data Sheet*. <https://www.rogerscorp.com/-/media/project/rogerscorp/documents/advanced-electronics-solutions/english/data-sheets/ro3000-laminate-data-sheet-ro3003----ro3006----ro3010----ro3035.pdf>
- Rogers, *RT/duroid 6006 Data Sheet*. <https://www.rogerscorp.com/-/media/project/rogerscorp/documents/advanced-electronics-solutions/english/data-sheets/rt-duroid-6006-laminate-data-sheet.pdf>
- Rogers, *RT/duroid 6010.2LM Data Sheet*. <https://www.rogerscorp.com/-/media/project/rogerscorp/documents/advanced-electronics-solutions/english/data-sheets/rt-duroid-60102lm-laminate-data-sheet.pdf>
- Rogers, *RT/duroid 5870 / 5880 Data Sheet*. <https://www.rogerscorp.com/-/media/project/rogerscorp/documents/advanced-electronics-solutions/english/data-sheets/rt-duroid-5870---5880-data-sheet.pdf>
- Rogers, *RT/duroid 5880LZ Laminates* (product page). <https://www.rogerscorp.com/advanced-electronics-solutions/rt-duroid-laminates/rt-duroid-5880lz-laminates>
- Rogers, *RO4835 Laminate Data Sheet*. <https://www.rogerscorp.com/-/media/project/rogerscorp/documents/advanced-electronics-solutions/english/data-sheets/ro4835-laminate-data-sheet.pdf>
- Rogers, *RO4725JXR / RO4730G3 Data Sheet*. <https://www.rogerscorp.com/-/media/project/rogerscorp/documents/advanced-electronics-solutions/english/data-sheets/ro4725jxr-ro4730g3-antenna-grade-laminates-data-sheet.pdf>
- Rogers, *High Frequency Electronics Product Selector Guide*. <https://www.rogerscorp.com/-/media/project/rogerscorp/documents/advanced-electronics-solutions/english/product-selection-guides/high-frequency-electronics-product-selector-guide.pdf>

### 标准电阻值

数值按 IEC 60063 的十倍频序列生成，每个十倍频只存一组基准值，范围覆盖 1 Ω – 10 MΩ（末段含 10 MΩ）：

| 系列 | 每十倍频数量 | 默认标记 |
|---|---:|---|
| E6 | 6 | 3 位码 |
| E12 | 12 | 3 位码 |
| E24 | 24 | 3 位码 |
| E96 | 96 | 4 位码 |
| E96+24 | 114（E96 ∪ E24） | 4 位码 |

标记规则：

- **3 位码**：2 位有效数字 + 1 位 10 的幂；只适用于 E6/E12/E24。E96 中无法精确表示的值显示 `—`。
- **4 位码**：3 位有效数字 + 1 位 10 的幂；E96 全部可用。
- **RKM**：用 `R` / `K` / `M` 代替小数点。
- 小于 10 Ω 的 3 位码、小于 100 Ω 的 4 位码用 `R` 表示小数点。

示例：

| 阻值 | 3 位码 | 4 位码 | RKM |
|---|---|---|---|
| 4.7 Ω | `4R7` | `4R70` | `4R7` |
| 47 Ω | `470` | `47R0` | `47R` |
| 100 Ω | `101` | `1000` | `100R` |
| 1 kΩ | `102` | `1001` | `1K0` |
| 4.7 kΩ | `472` | `4701` | `4K7` |
| 4.75 kΩ | — | `4751` | `4K75` |
| 47 kΩ | `473` | `4702` | `47K` |
| 49.9 kΩ | — | `4992` | `49K9` |
| 100 kΩ | `104` | `1003` | `100K` |
| 1 MΩ | `105` | `1004` | `1M0` |
| 10 MΩ | `106` | `1005` | `10M` |

点击卡片复制“阻值 + 标记码”。系列、范围和标记方式会记住；切换系列时标记方式自动切到该系列的默认值。

参考：ROHM《公称电阻值一览》No.67AN063C（IEC 60063 / IEC 60062）及 Bourns 标准值表；`E96+24` 即 E96 ∪ E24。

## 精度与边界

- 默认显示 6 位有效数字，内部保留双精度。
- VSWR = 1 → S11 = −∞ dB（理想匹配）；S11 = 0 dB → VSWR = ∞（全反射）。
- 长度不能为负；mW、频率、波长、时间、距离、介电常数必须大于 0。
- 输入支持科学计数法（如 `2.4e9`）和 Unicode 负号。
- 结果点击即可复制；主题、页签和最近输入会保存在 localStorage。

## 参考值

```
1 mil = 0.0254 mm
VSWR 2.0 → -9.54243 dB
30 dBm = 1000 mW
2.4 GHz, εr=4.2 → λ = 60.9516 mm
1 ns, εr=4.2 → 146.284 mm
47 kΩ → 3 位码 473；100 Ω → 4 位码 1000；4.75 kΩ → 4751
```
