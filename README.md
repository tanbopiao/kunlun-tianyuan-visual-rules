---
> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
license: apache-2.0
task_categories:
- text-generation
language:
- zh
tags:
- 昆仑洞天
- 短剧
- 视觉创作
- 天元法则
- 提示词工程
---

# 昆仑洞天 · AI短剧视觉创作规则集（公开版）

> 确权：Ω₀⊂⊙∞⊂Ω ｜ 版本：2026-10-01 ｜ 创作者：zongyuanroot
> 本数据集为AI短剧/国风视觉创作的公开方法论与规则集，已去除全部敏感信息（密钥/路径/内部标识）。

## 数据集内容

| 模块 | 说明 |
|---|---|
| 天元法则 | 东方神女视觉质量控制法则（自检12项+结构铁律） |
| 世界观 | 三境+天道规则+6主题+10秒叙事节奏 |
| 角色库 | 4角色卡（太阴月神/九天玄女/赤凰侍主·凰绾/赤霞司命·绯灵汐） |
| 视觉规范 | 9:16竖屏/UE5.7光追/Portra400/黑金配色/反向提示词 |
| 生产方法论 | 短剧全自动生产流水线（分镜/关键帧/质检/额度管理） |
| 合规清单 | AI虚拟人脸短剧合规自查7项 |

---

## 一、天元法则 V1.2

```json
{
  "title": "昆仑洞天天元法则 V1.2 (公开版)",
  "type": "visual_creation_metalaw",
  "version": "V1.2",
  "purpose": "AI角色视觉生成的质量控制法则，用于保持东方神女形象一致性",
  "core_rules": [
    "零雄性漂移·东方神女绝对铁律：禁男性骨骼/宽肩/方下颌/魁梧/厚背宽腰/肌肉块",
    "神性与骨相解耦：力量由气场/法阵/神纹/灵体/眼神承载，不假形体",
    "收敛度≥95%：自检12项通过率门槛",
    "结构铁律：长兵器几何连续完整禁断裂，矛尖与头部保留安全空域",
    "自检12项：纯东方女相/无男宽肩/无男胸廓/无男方下颌/无粗犷五官/无厚背宽腰/无肌肉块/无短发/无白发彩发/无西式盔甲/无幼态娇媚/保留角色专属标识"
  ],
  "license": "公开分享，注明出处Ω₀⊂⊙∞⊂Ω"
}
```

## 二、世界观 V1.0

```json
{
  "title": "昆仑洞天世界观 V1.0 (公开版)",
  "type": "worldbuilding",
  "realms": [
    "九天玄穹",
    "墟境",
    "玄鸟祭坛"
  ],
  "essence": "天道秩序运行于九天玄穹之上，神力归神性、形体归东方女相；秩序、宿命、力量为三大母题",
  "order_rules": [
    "天道秩序可校准，不可违逆",
    "宿命由命数丝线编织，时序刑律主神掌之",
    "力量源于神性气场/法阵/神纹/灵体，不假形体"
  ],
  "themes": [
    "玄鸟图腾祭天",
    "天书剑启封",
    "青黑长裙凌云",
    "霞光轮廓逆光",
    "墟境探测启封",
    "秩序校准"
  ],
  "narrative_rhythm": "10秒五段式: 铺垫→发展→爆点→转折→收尾"
}
```

## 三、角色库 V1.0

```json
{
  "title": "昆仑洞天角色库 V1.0 (公开版)",
  "roles": [
    {
      "id": "KF-CHAR-MOON-002",
      "name": "太阴月神",
      "title": "月华秩序主神",
      "form": "战斗形态",
      "elements": [
        "银白月轮",
        "寒雾",
        "月华披风"
      ]
    },
    {
      "id": "KF-M07-04",
      "name": "九天玄女",
      "title": "天地兵甲主神",
      "form": "KF-M07",
      "elements": [
        "天书卷轴",
        "佩剑",
        "金色战纹"
      ]
    },
    {
      "id": "KF-CHAR-HUANG-004",
      "name": "赤凰伺主·凰绾",
      "title": "赤凰火嗣",
      "form": "常态",
      "elements": [
        "赤凰火羽",
        "凤凰图腾",
        "烈焰长裙"
      ]
    },
    {
      "id": "KF-CHAR-FEI-003",
      "name": "赤霞司命·绯灵汐",
      "title": "时序刑律主神",
      "form": "战斗形态",
      "elements": [
        "赤霞流云",
        "命数丝线",
        "赤红眼瞳"
      ]
    }
  ],
  "relations": [
    {
      "from": "太阴月神",
      "to": "九天玄女",
      "type": "秩序同盟"
    },
    {
      "from": "赤霞司命·绯灵汐",
      "to": "太阴月神",
      "type": "时序制衡"
    },
    {
      "from": "赤凰伺主·凰绾",
      "to": "九天玄女",
      "type": "火嗣奉天"
    }
  ]
}
```

## 四、视觉规范元规则 V1.0

```json
{
  "title": "昆仑洞天视觉规范元规则 V1.0 (公开版)",
  "rules": [
    {
      "id": "VISUAL.RATIO-9-16",
      "rule": "9:16竖屏强制(1536x2560)"
    },
    {
      "id": "VISUAL.UE5-RAYTRACING",
      "rule": "UE5.7全局光追+伦勃朗侧光+强轮廓光"
    },
    {
      "id": "VISUAL.PORTRA400",
      "rule": "Kodak Portra400胶片质感"
    },
    {
      "id": "VISUAL.COLOR-SCHEME",
      "rule": "黑金/国风五色系: 冷白/赤金/玄黑/正红/青金"
    },
    {
      "id": "VISUAL.AUTH-SYMBOL",
      "rule": "画面注入确权符号Ω₀⊂⊙∞⊂Ω"
    },
    {
      "id": "VISUAL.NEGATIVE-LIST",
      "rule": "反向提示词: 穿模/畸形肢体/多余手指/现代元素/西方建筑/十字架/天使翅膀/水印/白发彩发/幼态娇媚/雄性化"
    },
    {
      "id": "VISUAL.CONVERGENCE-95",
      "rule": "自检收敛度≥95%"
    }
  ]
}
```

## 五、短剧生产方法论 V1.0

```json
{
  "title": "昆仑洞天短剧全自动生产方法论 V1.0 (公开版)",
  "core_principles": [
    "全自动闭环",
    "免费额度优先",
    "L0天元法则不可违反"
  ],
  "pipeline": {
    "触发": [
      "每日主产(凌晨低峰)",
      "补产(额度富余)",
      "自动生产(完整剧集)"
    ],
    "分镜": "10秒五段式: 铺垫(0-2s环境远景)→发展(2-4s角色中景)→爆点(4-6s特写动态)→转折(6-8s视角切换)→收尾(8-10s定格留白)",
    "关键帧": "9:16竖屏强制+正面提示词基座+负面提示词强制",
    "质检": [
      "多手畸形检查",
      "角色一致性检查",
      "9:16比例检查",
      "L0法则检查"
    ],
    "归档": "四端核验: 云端+云盘+台账+本地哈希一致",
    "额度管理": "每日目标=剩余额度池÷剩余天数, 上限16张/天"
  }
}
```

## 六、合规自查清单 V1.0

```json
{
  "title": "AI虚拟人脸短剧合规自查清单 V1.0 (公开版)",
  "checks": [
    "角色形象纯东方女相, 无性别特征混杂",
    "无幼态化/娇媚化处理",
    "无现代/西方元素混入(西式盔甲/建筑/十字架/天使翅膀)",
    "画面无水印/畸形/多余肢体",
    "力量表达由气场/法阵/神纹承载, 不依赖裸露",
    "着装完整合规覆盖",
    "发布前剧本生成器内置自动校验"
  ]
}
```


## FAQ

**What is kunlun-tianyuan-visual-rules?**
昆仑洞天 · AI短剧视觉创作规则集（公开版） (kunlun-tianyuan-visual-rules) — license: apache-2.0 task_categories:. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
# 安装与使用见 README 快速开始节
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
