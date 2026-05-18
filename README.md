# circuit-analyze

硬件原理图分析 Claude Code Skill —— 上传电路图截图，AI 自动识别拓扑、元件和连接关系，分类每个元件的功能角色，计算关键参数，给出工程加固建议。

## 覆盖范围

模拟电路 · 数字电路 · 电源电路 · 混合信号电路

## 安装

### 前置条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) 已安装
- 图片分析需要支持视觉的模型（Claude Opus/Sonnet）

### 安装步骤

```bash
# 1. 克隆仓库
git clone <your-repo-url>
cd circuit-analyze

# 2. 将 skill 安装到 Claude Code
# Windows:
xcopy /E skills "%USERPROFILE%\.claude\skills\"

# macOS/Linux:
cp -r skills/* ~/.claude/skills/
```

### 权限配置

在 `~/.claude/settings.local.json` 中添加：

```json
{
  "permissions": {
    "allow": [
      "Skill(circuit-analyze)",
      "Skill(circuit-analyze:*)"
    ]
  }
}
```

## 使用

```
分析电路 <原理图图片路径>
```

触发词：`分析电路` / `电路分析` / `看看这个电路` / `analyze circuit`

### 工作流

```
上传原理图
  → Phase 1: 视觉识别（元件/连接/拓扑）
  → Phase 2: 三层输出（连接表 + 解读 + 网表）
  → Phase 3: 元件角色分类（8类，教学核心）
  → Phase 4: 关键参数计算（基于网表）
  → Phase 5: 工程加固检查（生产化补完）
  → Phase 6: 结构化报告
```

### 三层输出设计

| 层 | 受众 | 用途 |
|----|------|------|
| Layer 1: 功能块连接表 | 初学者 | 可读的电路连接，按功能分组 |
| Layer 2: 自然语言解读 | 初学者 | 3-5句话讲清电路意图 |
| Layer 3: SPICE 网表 | 从业者 | 内部数据模型，用于参数计算；可选导出 `.cir` |

## 支持的多图模式

- **单图**: 独立分析
- **批量**: 一次传多张图，逐张分析 + 板级汇总
- **连续**: 分次上传同项目多页，维护跨页上下文

## 示例

```
用户: 分析电路 C:\schematics\buck-converter.png

AI:
  🔍 Buck DC-DC 转换器 — 24V→5V
  📐 连接表: ...
  🔧 元件角色: 18个元件，6种角色
  📊 关键参数: VOUT=5.0V, 纹波<50mV
  🛡️ 工程加固: 缺输出过压保护、缺输入保险丝
```

## License

[CC BY-NC-ND 4.0](LICENSE) — 署名-非商业-禁止演绎
