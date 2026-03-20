# Part Number Parser - 料号解析技能

> 基于原始版 Excel 规则的存储芯片料号自动解析引擎

## 🚀 快速开始

### 安装

无需安装，直接使用：

```bash
cd /Users/mac/.openclaw/workspace/skills/part-number-parser
```

### 使用

**解析单个料号：**
```bash
python parser.py PRN256M8V00HK8DA_12K
```

**输出：**
```
DDR3 颗粒，镁光 (Micron),256MB,-,X8,132 球，98% 良率，1600MHz,1 层
```

---

## 📋 标准输出格式

**9 字段格式：**
```
产品类型，品牌，容量，制程（如有），位宽，球位，良率/等级，频率（xxxMHz）,叠层
```

---

## 📁 文件结构

```
part-number-parser/
├── README.md           # 本文件
├── SKILL.md            # 技能定义
├── parser.py           # Python 解析引擎
└── examples.md         # 使用示例
```

---

## 🔧 功能特性

- ✅ 支持 NAND FLASH 晶圆/颗粒解析
- ✅ 支持 DDR3/DDR4/DDR5 颗粒解析
- ✅ 基于原始版 Excel 规则（40 列详细规则）
- ✅ 自动频率换算（12K→1600MHz）
- ✅ 9 字段标准格式输出
- ✅ 批量解析支持
- ✅ JSON 格式导出

---

## 📊 支持品牌

- 镁光 (Micron)
- SPECTEK（镁光第二品牌）
- 三星 (SAMSUNG)
- 海力士 (Hynix)
- 东芝 (Toshiba)
- 英特尔 (Intel)
- 闪迪 (SanDisk)
- 其他 112+ 品牌

---

## 💡 示例

### 示例 1：DDR3 颗粒
```bash
python parser.py PRN256M8V00HK8DA_12K
```
输出：`DDR3 颗粒，镁光 (Micron),256MB,-,X8,132 球，98% 良率，1600MHz,1 层`

### 示例 2：NAND FLASH 颗粒
```bash
python parser.py FBM1G16M11AD8TB-PG
```
输出：`NAND FLASH 颗粒，镁光 (Micron),128MB,25nm,X8,272 球，96% 良率，-,1 层`

---

## 📖 文档

- **技能定义：** `SKILL.md`
- **使用示例：** `examples.md`
- **规则文档：** `/Users/mac/.openclaw/workspace/料号解析规则文档.md`
- **验证报告：** `/Users/mac/.openclaw/workspace/料号验证报告-PRN256M8V00HK8DA_12K.md`

---

## ⚙️ 规则来源

- **主规则：** 料号公式规则原始版.xlsx（40 列详细规则）
- **品牌库：** 料号公式规则 - 工作表 1_1---25d8.csv（119 个品牌）
- **验证：** 6 项验证步骤 100% 通过

---

## 📝 版本

- **版本：** v1.0
- **日期：** 2026-03-11
- **规则版本：** 原始版 Excel v1.0

---

**技能创建时间：** 2026-03-11 17:48 (Asia/Shanghai)
