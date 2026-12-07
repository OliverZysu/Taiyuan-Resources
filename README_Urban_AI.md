# Urban AI Jupyter Notebook 使用说明

本教学包用于“Urban AI × 城市问题研究”课程的第 5–8 课时，围绕两条研究主线完成一次完整的数据研究流程：

1. **城市呼吸节律**：分析共享单车在一天中的出行高峰与站点潮汐现象；
2. **城市公平温度**：比较不同社区的公共服务请求数量与响应时长差异。

Notebook 将带领学生完成：

```text
提出研究问题
    ↓
准备和检查数据
    ↓
清洗数据
    ↓
描述统计
    ↓
可视化
    ↓
构造简单指标
    ↓
函数模块化
    ↓
输出研究结论
```

> **重要说明：** Notebook 中的数据是结构仿真的教学样例，仅用于演示研究方法，不能作为真实纽约城市研究结论。

---

## 1. 文件说明

建议将以下文件放在同一个文件夹中：

```text
Urban_AI_Coding/
├── README_Urban_AI_Jupyter.md
├── Urban_AI_从头到尾完整示例.ipynb
├── Urban_AI_从头到尾完整示例_已运行.ipynb
└── Urban_AI_从头到尾完整代码.py
```

各文件用途如下：

| 文件 | 用途 |
|---|---|
| `Urban_AI_从头到尾完整示例.ipynb` | 推荐使用的标准 Notebook，可从头运行 |
| `Urban_AI_从头到尾完整示例_已运行.ipynb` | 已保留运行结果，适合快速查看代码、表格和图表 |
| `Urban_AI_从头到尾完整代码.py` | 纯 Python 复制粘贴版，可作为代码备份 |
| `README_Urban_AI_Jupyter.md` | 本使用说明 |

---

## 2. 本地环境要求

推荐环境：

- Python 3.10–3.13
- Jupyter Notebook 或 JupyterLab
- pandas
- numpy
- matplotlib

Notebook 的第一个代码单元格会检查并尝试安装缺少的依赖库。

也可以在命令行中手动安装：

```bash
python -m pip install jupyter pandas numpy matplotlib
```

Windows 用户也可以使用：

```bash
py -m pip install jupyter pandas numpy matplotlib
```

---

## 3. 如何启动 Jupyter Notebook

### 方法一：在命令行启动

先进入 Notebook 所在文件夹：

```bash
cd 你的文件夹路径
```

例如：

```bash
cd D:\Urban_AI_Coding
```

然后运行：

```bash
jupyter notebook
```

浏览器通常会自动打开：

```text
http://localhost:8888/tree
```

找到并打开：

```text
Urban_AI_从头到尾完整示例.ipynb
```

### 方法二：使用 Anaconda Navigator

1. 打开 Anaconda Navigator；
2. 找到 Jupyter Notebook；
3. 点击 `Launch`；
4. 进入 Notebook 所在文件夹；
5. 打开 `.ipynb` 文件。

---

## 4. 推荐运行方式

打开 Notebook 后，推荐一次性从头运行：

```text
Kernel
→ Restart Kernel and Run All Cells
```

不同 Jupyter 版本中，该选项也可能显示为：

```text
Kernel
→ Restart & Run All
```

单独运行一个单元格时：

```text
Shift + Enter
```

常用快捷键：

| 操作 | 快捷键 |
|---|---|
| 运行当前单元格并进入下一个 | `Shift + Enter` |
| 运行当前单元格但停留原处 | `Ctrl + Enter` |
| 在下方新建单元格 | `B` |
| 在上方新建单元格 | `A` |
| 删除单元格 | 连按两次 `D` |
| 切换为 Markdown | `M` |
| 切换为代码 | `Y` |

使用 `A/B/M/Y/D` 前，需要先按 `Esc` 进入命令模式。

---

## 5. 第一次运行时的依赖安装

若出现：

```text
ModuleNotFoundError: No module named 'pandas'
```

在新代码单元格中运行：

```python
%pip install pandas numpy matplotlib
```

安装完成后点击：

```text
Kernel
→ Restart Kernel
```

然后重新从第一个代码单元格运行。

若 `%pip` 仍无法解决，可以运行：

```python
import sys

!{sys.executable} -m pip install --upgrade pip
!{sys.executable} -m pip install pandas numpy matplotlib
```

安装后仍需重启 Kernel。

---

## 6. Notebook 内容结构

### Part 0：环境检查

检查：

- 当前 Python 路径；
- Python 版本；
- pandas、numpy、matplotlib 是否已安装；
- 创建课程项目目录。

### Part A：城市呼吸节律

Notebook 会自动生成 Citi Bike 风格的教学数据，并完成：

1. 查看字段与数据结构；
2. 检查缺失值和重复记录；
3. 转换时间字段；
4. 提取日期、小时和高峰时段；
5. 统计每小时骑行数量；
6. 绘制城市 24 小时出行曲线；
7. 计算站点潮汐指数；
8. 比较不同站点的早晚高峰流动模式。

教学潮汐指数定义为：

```text
潮汐指数
=
晚高峰到达数量
-
早高峰出发数量
```

该指标仅用于课堂演示，不代表正式城市交通指标。

### Part B：城市公平温度

Notebook 会自动生成 NYC 311 风格的教学数据，并完成：

1. 查看服务请求数据；
2. 删除缺失值和重复记录；
3. 计算公共服务响应时长；
4. 比较不同社区的投诉数量；
5. 比较平均和中位响应时长；
6. 构造简单的社区响应差异指标；
7. 可视化不同社区的响应时长；
8. 比较不同投诉类型的构成差异。

### Part C：函数模块化

将重复的数据分析流程封装为函数，例如：

```python
def calculate_tidal_index(df):
    ...
```

学生需要理解：

- `def`：定义函数；
- 参数：函数需要接收的数据；
- `return`：函数返回的结果；
- 调用函数：对新数据重复使用相同分析流程。

### Part D：代码测试

使用 `assert` 检查：

- 数据是否为空；
- 小时是否位于 0–23；
- 潮汐指数是否计算正确；
- 响应时长是否出现负数。

### Part E：研究结论

Notebook 会根据计算结果生成一段初步研究摘要。

学生仍需人工判断：

- 结果是否回答了研究问题；
- 是否还有其他解释；
- 数据是否足以支持结论；
- 是否把相关关系误写成因果关系。

### Part F：AI Coding

课程可以让学生使用 AI：

- 解释代码；
- 查找报错；
- 重构重复代码；
- 生成函数；
- 修改图表；
- 协助描述分析结果。

但必须经过：

```text
提出明确问题
→ AI 生成建议
→ 阅读代码
→ 实际运行
→ 检查输出
→ 最小修改
→ 使用测试验证
```

---

## 7. 运行后自动生成的文件

Notebook 会在当前文件夹中创建：

```text
data/
figures/
outputs/
```

### `data/`

包含自动生成的教学原始数据：

```text
citibike_teaching_sample.csv
nyc311_teaching_sample.csv
```

### `figures/`

包含图表：

```text
citibike_hourly_rhythm.png
station_tidal_index.png
community_response_difference.png
complaint_type_composition.png
```

这些图片可以直接插入课程 PPT 或学生项目汇报。

### `outputs/`

包含清洗数据和汇总结果：

```text
citibike_clean.csv
station_tidal_index.csv
nyc311_clean.csv
community_service_summary.csv
complaint_type_composition.csv
```

---

## 8. 如何保存 Notebook

Jupyter 通常会自动保存，也可以手动点击：

```text
File
→ Save Notebook
```

快捷键：

```text
Ctrl + S
```

建议学生在开始修改前另存一份：

```text
File
→ Save Notebook As
```

例如：

```text
Urban_AI_小组1.ipynb
```

---

## 9. 如何导出 Notebook

可以导出为 HTML：

```text
File
→ Save and Export Notebook As
→ HTML
```

也可以导出为 PDF，但本地 PDF 导出可能需要额外安装 LaTeX。课堂提交更推荐：

- `.ipynb`
- `.html`
- 关键图表 `.png`
- 研究汇报 `.pptx`

---

## 10. 常见报错

### 10.1 `ModuleNotFoundError`

原因：缺少依赖库。

解决：

```python
%pip install pandas numpy matplotlib
```

然后重启 Kernel。

### 10.2 `NameError`

例如：

```text
NameError: name 'bike' is not defined
```

原因：定义 `bike` 的上游代码单元格没有运行。

解决：

```text
Kernel
→ Restart Kernel and Run All Cells
```

### 10.3 `FileNotFoundError`

如果未来替换为真实 CSV，可能出现：

```text
FileNotFoundError
```

请检查：

- 文件是否放在正确文件夹；
- 文件名是否完全一致；
- Windows 路径中的反斜杠是否正确；
- 是否从 Notebook 所在项目根目录启动 Jupyter。

推荐写法：

```python
from pathlib import Path

data_path = Path("data") / "example.csv"
df = pd.read_csv(data_path)
```

### 10.4 图表中文乱码

本 Notebook 默认使用英文标题，以避免不同电脑的中文字体问题。

如需使用中文标题，可先尝试：

```python
import matplotlib.pyplot as plt

plt.rcParams["font.sans-serif"] = [
    "Microsoft YaHei",
    "SimHei",
    "Arial Unicode MS"
]
plt.rcParams["axes.unicode_minus"] = False
```

不同电脑可用字体不同，若仍乱码，建议保留英文图表标题。

### 10.5 Notebook 一直显示 `[*]`

`[*]` 表示代码仍在运行。

若长时间没有结束：

```text
Kernel
→ Interrupt Kernel
```

仍无法恢复时：

```text
Kernel
→ Restart Kernel
```

---

## 11. 替换为真实数据时的要求

正式研究项目应记录：

- 数据来源；
- 下载链接；
- 下载日期；
- 时间范围；
- 空间范围；
- 数据字段；
- 筛选规则；
- 缺失值处理方式；
- 异常值处理方式；
- 数据局限性。

推荐在 Notebook 开头加入：

```markdown
## Data Source

- Dataset:
- Source:
- Download Date:
- Time Range:
- Geographic Scope:
- Unit of Observation:
```

真实公开数据可使用课程大纲中的：

- Citi Bike System Data；
- NYC 311 Service Requests；
- OpenStreetMap / Overpass API；
- OpenAQ。

---

## 12. 学生项目提交建议

每组最终提交：

```text
1. 一个可从头运行的 .ipynb 文件
2. 一张最重要的研究图表
3. 一个结果汇总 CSV
4. 一份 5–8 页的汇报 PPT
5. 一段 150–300 字的研究摘要
6. 一段数据与方法局限性说明
7. AI Coding 使用记录
```

研究摘要建议包含：

```text
研究问题
→ 使用的数据
→ 分析方法
→ 最主要发现
→ 研究局限
```

---

## 13. 课堂使用建议

### 第5课时：环境与数据加载

完成：

- 打开 Notebook；
- 运行第一个单元格；
- 检查 Python 环境；
- 查看 `DataFrame.head()`；
- 理解“一行数据代表什么”。

### 第6课时：数据清洗

完成：

- 缺失值检查；
- 重复值处理；
- 时间格式转换；
- 行筛选和列选择；
- `groupby` 汇总；
- 导出清洗后的 CSV。

### 第7课时：可视化

完成：

- 折线图；
- 柱状图；
- 图表标题和坐标轴；
- 用 2–3 句话描述图表发现。

### 第8课时：模块化与 AI Coding

完成：

- 编写一个函数；
- 使用循环或函数复用代码；
- 保存结果；
- 使用 AI 解释或重构代码；
- 使用 `assert` 验证结果；
- 实现“一键运行”。

---

## 14. 研究规范提醒

1. 不要把教学模拟数据写成真实城市事实；
2. 不要只看平均值，也要关注中位数和分布；
3. 不要因为两个变量同时变化，就直接得出因果结论；
4. 图表必须有标题、坐标轴和单位；
5. 修改代码后应重新从头运行；
6. 使用 AI 生成代码时，应保留提示词和人工修改记录；
7. 结论必须与实际输出一致；
8. 无法解释的代码不应直接用于最终汇报。

---

## 15. 最终检查清单

提交前确认：

- [ ] Notebook 可以从头运行；
- [ ] 没有红色报错；
- [ ] 数据来源已说明；
- [ ] 清洗步骤已记录；
- [ ] 至少包含一张有效图表；
- [ ] 图表标题和坐标轴完整；
- [ ] 核心指标有定义；
- [ ] 研究结论有数据支持；
- [ ] 写明了研究局限；
- [ ] AI Coding 内容经过人工验证；
- [ ] 输出文件已经保存；
- [ ] 没有把教学模拟结果当作真实事实。

---

## 课程定位

本 Notebook 对应 Urban AI 课程的技术实践部分，目标不是让学生一次性掌握全部 Python，而是让学生理解：

> Python、数据分析和 AI Coding 都是研究城市问题的工具。真正重要的是提出清晰问题、使用合适数据、进行可验证分析，并用准确的方式表达结论。
