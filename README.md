# H10 代理模型五维验收自动化器 · 千界花园（H 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-gatekeeper/commits/main) · **千界花园 H10 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

把 PFE 五维验收表（可复现性/正确性/收敛性/实用性/对比性）做成 **CI 可执行的检查器**：任何数字孪生、AI 势函数、热学代理没过闸，不得进入优化循环或作为专利实施例。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利模板判定：可立模板 —— 「代理模型多维自动验收与数据采集互锁」的系统类模板——强调与测量/采集通道的硬件-软件联动技术特征（避免智力规则风险）

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 代理模型五维验收自动化器 |
| 所属体系 | 千界花园 H10 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 35 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `examples/` `gatekeeper/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `gatekeeper/` | 五维验收检查包（可复现性/正确性/收敛性/实用性/对比性） |
| `examples/` | `pass_example` / `fail_example` 两份验收配置 |
| `tools/` | 对抗自测：全过必须过、全拦必须拦 |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 对抗自测（与 CI 一致）
python3 tools/selftest.py

# 对一份配置直接出五维判定
python3 gatekeeper/checks.py examples/pass_example/config.json
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-fcf](https://github.com/YIMENGLAOSHI/garden-fcf) | FCF schema |
| [garden-vo2](https://github.com/YIMENGLAOSHI/garden-vo2) | 验收对象 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)

---

**跨线连接层**：[映射表](https://github.com/YIMENGLAOSHI/garden-crosswalk) · [领域模板](https://github.com/YIMENGLAOSHI/garden-templates) · [端到端演示](https://github.com/YIMENGLAOSHI/garden-demo) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)
