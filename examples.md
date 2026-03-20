# 料号解析技能 - 使用示例

## 快速开始

### 1. 单个料号解析

```bash
cd /Users/mac/.openclaw/workspace/skills/part-number-parser
python parser.py PRN256M8V00HK8DA_12K
```

**输出：**
```
================================================================================
料号解析报告
================================================================================
原始料号：PRN256M8V00HK8DA_12K

【解析结果】
  产品类型        : DDR3 颗粒
  品牌            : 镁光 (Micron)
  容量            : 256MB
  制程            : -
  位宽            : X8
  球位            : 132 球
  良率/等级        : 98% 良率
  频率            : 1600MHz
  叠层            : 1 层

================================================================================
【标准格式输出】
================================================================================
DDR3 颗粒，镁光 (Micron),256MB,-,X8,132 球，98% 良率，1600MHz,1 层
================================================================================
```

---

### 2. 在 Python 代码中使用

```python
from parser import PartNumberParser

# 创建解析器
parser = PartNumberParser()

# 解析单个料号
result = parser.parse("PRN256M8V00HK8DA_12K")

# 获取标准格式
standard_format = result['标准格式']
print(standard_format)
# 输出：DDR3 颗粒，镁光 (Micron),256MB,-,X8,132 球，98% 良率，1600MHz,1 层

# 获取详细结果
print(result['解析结果']['品牌'])  # 镁光 (Micron)
print(result['解析结果']['容量'])  # 256MB
print(result['解析结果']['频率'])  # 1600MHz
```

---

### 3. 批量解析

创建输入文件 `input.txt`：
```
PRN256M8V00HK8DA_12K
FBM1G16M11AD8TB-PG
SUM1G16Z42BD8TB-PG
```

运行批量解析：
```bash
python parser.py --batch input.txt --output results.csv
```

**输出 CSV 格式：**
```csv
原始料号，产品类型，品牌，容量，制程，位宽，球位，良率/等级，频率，叠层
PRN256M8V00HK8DA_12K,DDR3 颗粒，镁光 (Micron),256MB,-,X8,132 球，98% 良率，1600MHz,1 层
FBM1G16M11AD8TB-PG,NAND FLASH 颗粒，镁光 (Micron),128MB,25nm,X8,272 球，96% 良率，-,1 层
SUM1G16Z42BD8TB-PG,DDR4 颗粒，镁光 (Micron),2GB,-,X8,252 球，98% 良率，3200MHz,1 层
```

---

## 典型料号示例

### 示例 1：DDR3 颗粒（镁光）

**料号：** `PRN256M8V00HK8DA_12K`

**解析：**
```
DDR3 颗粒，镁光 (Micron),256MB,-,X8,132 球，98% 良率，1600MHz,1 层
```

**详细说明：**
- PRN = 98% 良率镁光
- 256M8 = 256MB 容量（256×8÷8）
- V00H = DDR3 晶圆，512MB
- K8 = X8 位宽
- 12K = 1600MHz 频率

---

### 示例 2：NAND FLASH 颗粒（镁光）

**料号：** `FBM1G16M11AD8TB-PG`

**解析：**
```
NAND FLASH 颗粒，镁光 (Micron),128MB,25nm,X8,272 球，96% 良率，-,1 层
```

**详细说明：**
- FBM = 镁光 NAND FLASH 颗粒
- 1G16 = 128MB 容量（1×16÷8）
- M11A = 1GB 晶圆容量
- PG = 96% 良率

---

### 示例 3：DDR4 颗粒（镁光）

**料号：** `SUM1G16Z42BD8TB-PG`

**解析：**
```
DDR4 颗粒，镁光 (Micron),2GB,-,X8,252 球，98% 良率，3200MHz,1 层
```

**详细说明：**
- SUM = 镁光 DDR 颗粒
- 1G16 = 2GB 容量
- Z42B = DDR4 晶圆
- PG = 98% 良率
- Z42 = 3200MHz 频率

---

### 示例 4：NAND FLASH 晶圆（镁光）

**料号：** `MT29F1G08ABCDW`

**解析：**
```
NAND FLASH 晶圆，镁光 (Micron),1GB,25nm,X8,-,100% 良率，-,1 层
```

**详细说明：**
- MT29 = 镁光
- F1G0 = 1GB 晶圆容量
- 无容量字符串 = 晶圆产品

---

## 规则验证

### 验证步骤

1. **品牌识别验证**
   ```python
   assert result['解析结果']['品牌'] == '镁光 (Micron)'
   assert result['解析结果']['品牌代码'] == 'PRN'
   ```

2. **容量计算验证**
   ```python
   assert result['解析结果']['容量'] == '256MB'
   assert result['解析结果']['容量计算'] == '256 × 8 ÷ 8 = 256.0M'
   ```

3. **频率换算验证**
   ```python
   assert result['解析结果']['频率'] == '1600MHz'
   ```

---

## 输出格式

### 标准格式（9 字段）

```
产品类型，品牌，容量，制程（如有），位宽，球位，良率/等级，频率（xxxMHz）,叠层
```

### JSON 格式

```json
{
  "原始料号": "PRN256M8V00HK8DA_12K",
  "解析结果": {
    "产品类型": "DDR3 颗粒",
    "品牌": "镁光 (Micron)",
    "容量": "256MB",
    "制程": "-",
    "位宽": "X8",
    "球位": "132 球",
    "良率/等级": "98% 良率",
    "频率": "1600MHz",
    "叠层": "1 层"
  },
  "标准格式": "DDR3 颗粒，镁光 (Micron),256MB,-,X8,132 球，98% 良率，1600MHz,1 层"
}
```

---

## 常见问题

### Q1: 如何添加新品牌规则？

编辑 `parser.py` 中的 `BRAND_RULES` 字典：

```python
BRAND_RULES = {
    'NEW': {'name': '新品牌', 'grade': '98% 良率', 'type': 'NAND FLASH 颗粒'},
    # ... 其他规则
}
```

### Q2: 如何更新频率规则？

编辑 `parser.py` 中的 `FREQUENCY_RULES` 字典：

```python
FREQUENCY_RULES = {
    'NEWK': '2000MHz',  # 添加新规则
    # ... 其他规则
}
```

### Q3: 解析结果不准确怎么办？

1. 检查料号格式是否正确
2. 对照原始版 Excel 规则验证
3. 查看 `料号验证报告-PRN256M8V00HK8DA_12K.md` 了解验证步骤

---

## 相关文件

| 文件 | 路径 |
|------|------|
| 技能定义 | `/Users/mac/.openclaw/workspace/skills/part-number-parser/SKILL.md` |
| 解析引擎 | `/Users/mac/.openclaw/workspace/skills/part-number-parser/parser.py` |
| 规则文档 | `/Users/mac/.openclaw/workspace/料号解析规则文档.md` |
| 验证报告 | `/Users/mac/.openclaw/workspace/料号验证报告-PRN256M8V00HK8DA_12K.md` |
| 频率换算报告 | `/Users/mac/.openclaw/workspace/频率换算专项报告-PRN256M8V00HK8DA_12K.md` |

---

**文档更新时间：** 2026-03-11 17:48 (Asia/Shanghai)
