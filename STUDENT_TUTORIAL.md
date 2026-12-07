# Urban AI 云端实践：学员从零复现教程

> 适用课程：郑老师山西 Urban AI 教师培训实践部分  
> 运行平台：CNB 云原生开发（WebIDE）  
> 核心文件：`notebooks/01_Urban_AI_完整实践.ipynb`  
> 建议用时：完整复现约 90–120 分钟；含练习与讨论约 2–3 小时

---

## 0. 本教程将完成什么

你将从零开始完成两个 Urban AI 小实验：

1. **城市呼吸节律**：分析共享单车一天中的流量变化，并计算站点“潮汐指数”；
2. **城市公平温度**：比较不同社区公共服务请求的响应时长；
3. **AI Coding**：把分析代码封装为函数，通过测试检查代码是否可靠；
4. **结果输出**：生成数据表、统计结果和 4 张图表。

完成后，仓库中将出现：

```text
data/
├── citibike_teaching_sample.csv
└── nyc311_teaching_sample.csv

figures/
├── citibike_hourly_rhythm.png
├── station_tidal_index.png
├── community_response_difference.png
└── complaint_type_composition.png

outputs/
├── citibike_clean.csv
├── station_tidal_index.csv
├── nyc311_clean.csv
├── community_service_summary.csv
└── complaint_type_composition.csv
```

> 重要：本课程使用结构仿真的教学数据，只用于演示研究方法，不能作为真实城市结论。

---

## 1. 课前准备

### 1.1 你需要准备

- 一台可以联网的电脑；
- Chrome、Edge 等现代浏览器；
- 一个已经登录的 CNB 账号；
- 课程仓库访问权限；
- 由授课老师提供的 CNB 课程仓库访问链接；

### 1.2 你不需要准备

- 不需要在个人电脑安装 Python；
- 不需要安装 Anaconda；
- 不需要配置本地 Jupyter；
- 不需要下载真实城市数据；
- 不需要购买 GPU。

Python 与课程依赖将在 CNB 工作区中通过仓库自带脚本统一配置；不需要在个人电脑上安装任何开发环境。

---

## 2. 认识四个基本概念

| 概念 | 本课程中的含义 |
|---|---|
| Repository / 仓库 | 保存课程代码、Notebook、教程和输出文件的项目空间 |
| Workspace / 工作区 | CNB 为你临时启动的一台云端开发电脑 |
| Notebook | 由 Markdown 说明和 Python 代码单元格组成的实验文档 |
| Kernel / 内核 | 真正执行 Notebook 代码的 Python 进程 |

遇到问题时，先判断是：

- 仓库没有打开；
- 工作区没有启动；
- Notebook 没有选择 Kernel；
- 某个代码单元格没有执行。

---

## 3. 打开 CNB 课程仓库

1. 点击授课老师提供的 CNB 课程仓库链接；

2. 确认当前分支是 `main`；
3. 仓库首页应能看到：

   ```text
   START_HERE.md
   .ide/
   .vscode/
   notebooks/
   scripts/
   scripts/setup_environment.sh
   .cnb.yml
   README.md
   requirements.txt
   ```

4. 如果看不到这些文件，请检查是否打开了正确仓库，或者联系授课老师开通权限。

---

## 4. 启动 CNB 云原生开发环境

1. 在仓库页面右上角点击 **云原生开发**；
2. 选择 **WebIDE**；
3. 等待工作区创建完成；
4. 页面打开后，你会看到一个类似 VS Code 的界面。

> **重要说明：** CNB 工作区有时只预装 `uv`，不一定直接提供 `python` 命令。因此，本课程不假设系统已经有 Python，而是通过仓库中的 `scripts/setup_environment.sh` 统一创建 Python 3.12 环境。

### 4.1 WebIDE 界面说明

- 左侧文件图标：查看仓库文件；
- 中间编辑区：打开 Notebook、Markdown 和代码；
- 顶部菜单：新建终端、运行代码；
- 底部终端：输入环境和验证命令；
- Notebook 右上角：选择 Kernel 和运行方式。

---

## 5. 从零配置 Python 3.12 环境

### 5.1 打开终端

在 WebIDE 顶部点击：

```text
Terminal → New Terminal
```

也可以使用快捷键：

```text
Ctrl + `
```

### 5.2 确认当前目录和课程文件

输入：

```bash
pwd
```

正常情况下应显示：

```text
/workspace
```

再输入：

```bash
ls -la
ls scripts
```

应能看到：

```text
.cnb.yml
notebooks/
requirements.txt
scripts/setup_environment.sh
scripts/verify_environment.py
scripts/run_full_validation.py
```

### 5.3 一键初始化环境

输入：

```bash
bash scripts/setup_environment.sh
```

该脚本会自动完成：

1. 检查 CNB 是否提供 `uv`；
2. 使用 `uv` 安装 Python 3.12；
3. 在仓库根目录创建 `.venv` 虚拟环境；
4. 安装 pandas、NumPy、Matplotlib、Jupyter 等课程依赖；
5. 注册 `Python 3.12 (Urban AI)` Notebook Kernel；
6. 运行环境自检。

第一次执行需要下载 Python 和依赖，通常会比后续执行更慢。正常结束时应看到：

```text
Urban AI environment setup completed
```

以及：

```text
Urban AI Environment Ready!
```

### 5.4 激活课程环境

输入：

```bash
source .venv/bin/activate
```

终端开头应出现：

```text
(.venv)
```

再检查 Python 版本：

```bash
which python
python --version
```

正常结果类似：

```text
/workspace/.venv/bin/python
Python 3.12.x
```

### 5.5 运行环境自检

输入：

```bash
python scripts/verify_environment.py
```

正常结果应包含：

```text
[OK] pandas
[OK] numpy
[OK] matplotlib
[OK] jupyterlab
[OK] notebook
[OK] ipykernel

Urban AI Environment Ready!
```

> 每次重新打开工作区，如果终端没有显示 `(.venv)`，只需再次执行 `source .venv/bin/activate`。一般不需要重复安装依赖。

---

## 6. 先在终端完成一次自动完整验收

在人工操作 Notebook 之前，先使用自动脚本确认环境和实验均能从头运行。

确认终端开头有 `(.venv)`，然后输入：

```bash
python scripts/run_full_validation.py
```

该脚本会自动：

1. 再次检查 Python 和课程依赖；
2. 从头执行完整 Notebook；
3. 生成两份教学数据；
4. 生成清洗结果和统计表；
5. 生成 4 张图；
6. 检查关键输出文件；
7. 校验关键统计数值。

成功时，终端最后会显示：

```text
========================================================================
FULL VALIDATION PASSED
========================================================================
```

还可以查看生成文件：

```bash
find data figures outputs -maxdepth 2 -type f | sort
```

自动验收会额外生成：

```text
outputs/validation_executed.ipynb
```

如果出现 `FULL VALIDATION FAILED`，先不要继续人工运行 Notebook。请保留终端最后约 30 行报错并联系授课老师。

### 6.1 自动验收参考结果

在依赖版本和随机种子保持不变时，参考检查点为：

| 检查项 | 参考结果 |
|---|---:|
| 清洗后共享单车数据 | 4,980 行 |
| 最活跃小时 | 18:00 |
| 18:00 骑行次数 | 508 次 |
| Residential_A 潮汐指数 | 31 |
| Residential_B 潮汐指数 | 31 |
| 清洗后 311 数据 | 3,988 行 |
| 响应最慢社区 | Community_D |
| Community_D 中位响应时长 | 32.19 小时 |
| 响应最快社区 | Community_A |
| Community_A 中位响应时长 | 8.18 小时 |
| 响应差异倍数 | 约 3.93 倍 |

若数值存在明显差异，请确认是否修改过代码、随机种子或高峰时段设置。

---

## 7. 打开并人工运行完整实验 Notebook

1. 在左侧文件栏展开 `notebooks/`；
2. 打开：

   ```text
   notebooks/01_Urban_AI_完整实践.ipynb
   ```

3. 等待 Notebook 完全加载；
4. 点击右上角 Kernel；
5. 选择：

   ```text
   Python 3.12 (Urban AI)
   ```

不要选择不明确的系统 `Python 3`，以免使用错误版本或缺少依赖。

如果列表中没有 `Python 3.12 (Urban AI)`：

1. 关闭并重新打开 Notebook；
2. 点击 `Select Another Kernel`；
3. 选择 `.venv/bin/python`；
4. 仍未出现时，在终端执行：

   ```bash
   .venv/bin/python -m ipykernel install \
     --user \
     --name urban-ai \
     --display-name "Python 3.12 (Urban AI)"
   ```

5. 执行命令后，重新加载 WebIDE 窗口或重新打开 Notebook。

选择 Kernel 后，点击：

```text
Restart Kernel and Run All Cells
```

运行结束后：

- 不应出现红色报错框；
- 表格与 4 张图应正常显示；
- 接近末尾的测试单元格应显示：

```text
全部最小测试通过。
```

---

## 8. 再按顺序理解并复现每一步

完成一次 `Run All` 后，建议重启 Kernel，再按章节逐个运行。

操作方法：

1. 点击 Notebook 工具栏中的 **Restart Kernel**；
2. 从第一个代码单元格开始；
3. 每次使用 `Shift + Enter` 运行当前单元格并进入下一个单元格。

---

# Part A：城市的“呼吸节律”

## 9. 环境导入与项目路径

第一个代码部分会导入：

```python
from pathlib import Path
import sys
import matplotlib
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
```

这些库分别用于：

- `Path`：管理文件路径；
- `numpy`：数值计算和模拟数据；
- `pandas`：读取、清洗和汇总表格数据；
- `matplotlib`：绘图；
- `sys`：查看 Python 版本。

随后代码会自动定位仓库根目录，并创建：

```text
data/
figures/
outputs/
```

看到以下文字说明路径准备成功：

```text
Urban AI Environment Ready!
```

---

## 10. 生成共享单车教学数据

本实验生成 5,000 条左右的 Citi Bike 风格记录，每一行代表一次骑行。

主要字段：

| 字段 | 含义 |
|---|---|
| `trip_id` | 骑行编号 |
| `start_time` | 出发时间 |
| `end_time` | 到达时间 |
| `start_station` | 出发站点 |
| `end_station` | 到达站点 |
| `duration_min` | 骑行时长（分钟） |

代码还会主动加入少量缺失值和重复行，模拟真实数据中的质量问题。

运行后，原始数据会保存到：

```text
data/citibike_teaching_sample.csv
```

---

## 11. 做数据体检

依次检查：

```python
bike_raw.shape
bike_raw.info()
bike_raw.isna().sum()
bike_raw.duplicated().sum()
```

你需要回答：

1. 数据有多少行和多少列？
2. 哪些字段存在缺失值？
3. 是否存在重复记录？
4. 时间字段是否已经是时间类型？

这一步的原则是：**先理解数据，再开始计算。**

---

## 12. 清洗与生成分析字段

代码会完成：

1. 删除重复行；
2. 删除关键字段缺失记录；
3. 把时间字符串转换为时间类型；
4. 提取日期、星期和小时；
5. 根据小时划分早高峰、晚高峰和非高峰；
6. 只保留 3–60 分钟的合理骑行。

清洗后的数据保存到：

```text
outputs/citibike_clean.csv
```

参考结果：

```text
清洗后数据形状：(4980, 10)
```

---

## 13. 计算 24 小时流量

核心代码：

```python
hourly_flow = (
    bike.groupby("hour")
    .size()
    .reindex(range(24), fill_value=0)
)
```

理解三步：

- `groupby("hour")`：按小时分组；
- `size()`：统计每组有多少次骑行；
- `reindex(range(24))`：确保 0–23 点全部出现。

参考结果：

```text
最活跃小时：18
该小时骑行次数：508
```

---

## 14. 绘制城市“呼吸曲线”

图表会显示一天 24 小时的骑行次数变化，并保存为：

```text
figures/citibike_hourly_rhythm.png
```

观察并回答：

1. 早高峰是否明显？
2. 晚高峰是否明显？
3. 早晚高峰哪个更高？
4. 这张图能够说明通勤行为吗？
5. 还需要哪些真实数据才能增强结论？

> 仅凭时间曲线不能直接证明出行目的，需要结合土地使用、站点位置、用户属性等证据。

---

## 15. 计算站点潮汐指数

本课程定义：

```text
潮汐指数 = 晚高峰到达次数 − 早高峰出发次数
```

解释：

- 指数较大：傍晚相对流入更多；
- 指数较小：早晨相对流出更多；
- 这是描述性教学指标，不代表因果关系。

结果保存为：

```text
outputs/station_tidal_index.csv
figures/station_tidal_index.png
```

参考结果：

| 站点 | 早高峰出发 | 晚高峰到达 | 潮汐指数 |
|---|---:|---:|---:|
| Residential_A | 669 | 700 | 31 |
| Residential_B | 583 | 614 | 31 |

---

# Part B：城市的“公平温度”

## 16. 生成 311 风格公共服务数据

第二个实验模拟 4,000 条左右的公共服务请求。

主要字段：

| 字段 | 含义 |
|---|---|
| `request_id` | 请求编号 |
| `community` | 社区 |
| `complaint_type` | 投诉类型 |
| `created_time` | 请求创建时间 |
| `closed_time` | 请求关闭时间 |
| `status` | 状态 |

数据保存到：

```text
data/nyc311_teaching_sample.csv
```

同样，代码会主动加入少量缺失值和重复记录。

---

## 17. 计算响应时长

核心公式：

```python
service["response_hours"] = (
    service["closed_time"] - service["created_time"]
).dt.total_seconds() / 3600
```

随后仅保留 0–168 小时的记录。

清洗后的数据保存到：

```text
outputs/nyc311_clean.csv
```

参考结果：

```text
清洗后 311 数据形状：(3988, 9)
```

---

## 18. 比较不同社区

代码会计算：

- 请求数量；
- 平均响应时长；
- 中位响应时长；
- 最大响应时长。

结果保存到：

```text
outputs/community_service_summary.csv
```

参考结果：

| 社区 | 请求数量 | 平均响应时长 | 中位响应时长 |
|---|---:|---:|---:|
| Community_D | 787 | 39.53 | 32.19 |
| Community_C | 875 | 25.69 | 21.75 |
| Community_B | 1,062 | 16.23 | 14.23 |
| Community_A | 1,264 | 10.01 | 8.18 |

为什么同时看平均值和中位数？

- 极端长时间记录会拉高平均值；
- 中位数对极端值更稳健；
- 两者同时报告更容易识别分布偏态。

---

## 19. 计算“响应差异倍数”

本课程定义：

```text
响应差异倍数 = 最大社区中位响应时长 ÷ 最小社区中位响应时长
```

参考结果：

```text
响应最慢社区：Community_D
响应最快社区：Community_A
响应时长差异倍数：3.93
```

注意：

- 这能描述样本差异；
- 不能单独证明制度性不公平；
- 还需要控制投诉类型、案件复杂度、人口规模、季节等因素。

---

## 20. 绘制社区响应差异与投诉构成

Notebook 会生成：

```text
figures/community_response_difference.png
figures/complaint_type_composition.png
```

分别回答：

1. 哪个社区中位响应时长最高？
2. 各社区投诉类型构成是否接近？
3. 响应差异是否可能由投诉类型构成造成？
4. 下一步应增加怎样的对照分析？

---

# Part C：函数、测试与 AI Coding

## 21. 将分析封装为函数

Notebook 中提供：

```python
summarize_bike_data(df)
summarize_service_data(df)
```

函数的价值：

- 避免重复复制代码；
- 明确输入和输出；
- 方便更换数据；
- 方便增加测试；
- 方便 AI 进行局部修改，而不是重写全部项目。

---

## 22. 运行最小测试

Notebook 使用 `assert` 检查：

- 数据是否为空；
- 小时是否位于 0–23；
- 潮汐指数公式是否正确；
- 响应时长是否非负；
- 关键输出文件是否生成。

成功时显示：

```text
全部最小测试通过。
```

如果断言失败，不要删除测试。应回到上游代码定位问题。

---

## 23. 完成 AI Coding 练习

### 练习 1：让 AI 解释函数

可使用提示词：

```text
请逐行解释 calculate_tidal_index 函数。
说明输入、输出、筛选条件和指标含义，不要修改代码。
```

人工核查：

- AI 是否正确理解早晚高峰？
- AI 是否正确理解 start_station 和 end_station？
- AI 是否把描述性指标误写为因果结论？

### 练习 2：修改早高峰范围

可使用提示词：

```text
将早高峰从 7–9 点改为 6–9 点。
只修改必要代码，并解释结果为什么可能发生变化。
```

修改后必须：

1. 重启 Kernel；
2. 从头运行；
3. 重新检查图表和潮汐指数；
4. 确认测试仍然通过。

### 练习 3：增加空数据测试

可使用提示词：

```text
为 summarize_service_data 增加一个空 DataFrame 测试，
要求函数收到空数据时抛出 ValueError。
```

---

## 24. 使用学生项目模板

不要直接覆盖教师完整示例。

在终端中复制模板：

```bash
cp "notebooks/02_Urban_AI_学生项目模板.ipynb" \
   "notebooks/02_Urban_AI_学生项目模板_第X组.ipynb"
```

将 `第X组` 改为你的组号，例如：

```bash
cp "notebooks/02_Urban_AI_学生项目模板.ipynb" \
   "notebooks/02_Urban_AI_学生项目模板_第3组.ipynb"
```

然后在左侧文件栏打开新文件。

> **协作注意：**
>
> - 每位学员或每个小组应使用自己的 CNB 工作区；
> - 不要直接修改并提交教师主示例；
> - 除非授课老师明确要求，不要向 `main` 分支执行 `git push`；
> - 课堂结束时优先通过 `Download` 下载本组 Notebook、图表和 CSV。

模板要求填写：

1. Research Question；
2. Hypothesis；
3. Data Source；
4. Data Cleaning；
5. Baseline；
6. Improved Analysis；
7. Core Figure；
8. Tests；
9. Findings；
10. Limitations；
11. AI Coding Record。

---

## 25. 保存和导出你的结果

### 25.1 保存 Notebook

使用：

```text
Ctrl + S
```

### 25.2 下载单个 Notebook

在左侧文件栏：

1. 右键你的 `.ipynb` 文件；
2. 选择 `Download`；
3. 保存到本地电脑。

### 25.3 下载图表或 CSV

在左侧展开 `figures/` 或 `outputs/`：

1. 右键目标文件；
2. 选择 `Download`。

### 25.4 提交要求建议

每组至少提交：

- 1 个已运行的 `.ipynb`；
- 1 张核心图；
- 1 份核心结果 CSV；
- 3 句话：事实、解释、局限。

---

## 26. 完成检查表

### 环境

- [ ] 已进入正确 CNB 仓库和 `main` 分支；
- [ ] 已启动 WebIDE；
- [ ] 已执行 `bash scripts/setup_environment.sh`；
- [ ] 已执行 `source .venv/bin/activate`；
- [ ] `python --version` 显示 Python 3.12；
- [ ] `python scripts/verify_environment.py` 通过；
- [ ] Kernel 为 `Python 3.12 (Urban AI)`。

### 实验

- [ ] `python scripts/run_full_validation.py` 显示 `FULL VALIDATION PASSED`；
- [ ] 完整 Notebook 无红色错误；
- [ ] 看到“全部最小测试通过”；
- [ ] `data/` 中有 2 个教学 CSV；
- [ ] `figures/` 中有 4 张 PNG；
- [ ] `outputs/` 中有 5 个核心 CSV；
- [ ] `outputs/validation_executed.ipynb` 已生成；
- [ ] 能解释潮汐指数；
- [ ] 能解释为什么差异不等于因果。

### 练习

- [ ] 已复制学生项目模板，没有覆盖教师示例；
- [ ] 完成至少一次参数修改；
- [ ] 修改后重启 Kernel 并从头运行；
- [ ] 测试仍然通过；
- [ ] 记录使用 AI 的 Prompt、人工修改和验证方法；
- [ ] 已下载本组 Notebook、核心图和结果 CSV。

---

# 常见问题

## 27. 终端提示 `python: command not found`

这是本课程在部分 CNB 工作区中可能遇到的正常情况。不要自行安装 Anaconda，也不要逐个安装依赖。

执行：

```bash
bash scripts/setup_environment.sh
source .venv/bin/activate
python --version
```

正常应显示 Python 3.12。

---

## 28. 终端提示 `uv: command not found`

环境初始化脚本依赖 CNB 中的 `uv`。先执行：

```bash
uv --version
```

如果系统仍提示找不到 `uv`，请停止操作并联系授课老师，不要自行修改系统环境。

---

## 29. Notebook 没有运行按钮

确认打开的是：

```text
.ipynb
```

而不是 `.py` 或 `.md` 文件。

---

## 30. 找不到 `Python 3.12 (Urban AI)` Kernel

先执行：

```bash
source .venv/bin/activate
python scripts/verify_environment.py
```

然后重新注册 Kernel：

```bash
python -m ipykernel install \
  --user \
  --name urban-ai \
  --display-name "Python 3.12 (Urban AI)"
```

关闭并重新打开 Notebook。必要时重新加载 WebIDE 窗口。

---

## 31. 出现 `ModuleNotFoundError`

先确认已经激活课程环境：

```bash
source .venv/bin/activate
which python
```

输出路径应位于：

```text
/workspace/.venv/bin/python
```

然后统一重装课程依赖：

```bash
uv pip install --python .venv/bin/python -r requirements.txt
python scripts/verify_environment.py
```

不要逐个猜测并安装包。

---

## 32. 出现 `FileNotFoundError`

确认：

- 当前目录是 `/workspace`；
- `requirements.txt` 位于仓库根目录；
- `notebooks/` 没有被移动或改名；
- 没有把仓库再套入额外子文件夹；
- 没有使用个人电脑的绝对路径。

可以执行：

```bash
pwd
ls -la
```

进行检查。

---

## 33. 自动验收显示 `FULL VALIDATION FAILED`

不要删除测试，也不要继续打包结果。

请：

1. 保留终端最后约 30 行输出；
2. 确认终端开头有 `(.venv)`；
3. 再次执行：

   ```bash
   python scripts/verify_environment.py
   ```

4. 将报错信息提供给授课老师。

---

## 34. 单元格一直显示 `[*]`

1. 点击 `Interrupt Kernel`；
2. 若仍不能恢复，点击 `Restart Kernel`；
3. 确认 Kernel 为 `Python 3.12 (Urban AI)`；
4. 从第一个单元格重新运行。

---

## 35. 图表没有显示

确认前面已经执行：

```python
%matplotlib inline
```

然后重新运行绘图单元格。

也可以检查 `figures/` 中是否已经生成 PNG 文件。

---

## 36. 结果与参考值不同

按顺序检查：

1. 是否修改过随机种子 `np.random.seed(42)`；
2. 是否改过高峰时间范围；
3. 是否跳过清洗单元格；
4. 是否只运行了部分单元格；
5. 是否在旧变量状态下继续执行；
6. 是否选择了错误的 Kernel；
7. 是否重启 Kernel 后从头运行。

最稳妥的恢复方式：

```text
Restart Kernel → Run All Cells
```

也可以重新执行：

```bash
python scripts/run_full_validation.py
```

---

## 37. 最终研究表达模板

完成实验后，用以下格式进行汇报：

> **事实：** 图表或统计表中直接观察到什么？  
> **解释：** 哪些机制可能造成这一现象？  
> **局限：** 当前数据和方法不能证明什么？  
> **下一步：** 还需要增加什么数据、对照或模型？

示例：

> 教学数据中晚高峰骑行量高于其他时段，18:00 达到峰值。该现象可能与下班通勤有关，但模拟数据没有真实出行目的，因此不能据此证明所有骑行都属于通勤。下一步应结合站点土地使用、工作日/周末和真实 OD 数据进一步验证。

---

## 38. 一句话原则

> **代码运行成功，只能证明流程能够执行；只有研究问题、数据、指标、对照和解释都合理，才能形成可信结论。**
