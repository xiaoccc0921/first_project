# Strong Lensing Tutorial (强引力透镜教学项目)

> **仅供教学使用 (For educational purposes only)。**
> 本项目为从零实现的简化教学代码, 未经科研级验证。
> 实际研究请使用 [lenstronomy](https://github.com/lenstronomy/lenstronomy)、
> [PyAutoLens](https://github.com/Jammy2211/PyAutoLens)、glafic 等成熟工具。

一个自洽的强引力透镜入门项目: 从透镜方程的物理出发, 逐步搭建
**质量建模 → 解透镜方程 → 模拟观测 → 贝叶斯参数反演** 的完整流水线,
全部代码加起来不到 1000 行, 每个函数都有解释"为什么"的中文文档。

## 学习路线

按编号顺序运行 `tutorials/` 下的脚本(每个脚本可整体运行, 也可在
VS Code 中按 `# %%` 单元逐块执行):

| 教程 | 内容 | 核心概念 |
|------|------|----------|
| `01_lensing_basics.py` | 强透镜入门 | 透镜方程、爱因斯坦半径、SIS 解析解、双像→爱因斯坦环 |
| `02_lens_modeling.py` | 透镜建模 | SIE + 外剪切、临界线/焦散线、quad/double/single 像构型、宇称 |
| `03_bayesian_inference.py` | 参数反演与贝叶斯分析 | 闭环测试、Metropolis-Hastings、emcee、收敛诊断、corner 图、参数简并、多种子无偏性检验 |

## 项目结构

```
strong-lensing-tutorial/
├── slt/                  # 教学包 (按学习顺序排列的 5 个模块)
│   ├── cosmology.py      #   宇宙学距离 (第一性原理数值积分)
│   ├── profiles.py       #   质量模型: SIS / SIE(Kormann 1994) / 外剪切
│   ├── raytrace.py       #   解透镜方程: 找像、雅可比、放大率、临界线
│   ├── simulate.py       #   正向模拟带噪声的像位置
│   └── inference.py      #   似然 + 先验 + 自写 MH + emcee 封装
├── tutorials/            # 三个递进教程脚本
├── tests/                # 物理正确性测试 (对照解析解与自洽关系)
└── figures/              # 教程生成的图
```

## 安装与运行

```bash
pip install -r requirements.txt
python tests/test_all.py            # 先确认 13 项物理测试全部通过
python tutorials/01_lensing_basics.py
python tutorials/02_lens_modeling.py
python tutorials/03_bayesian_inference.py   # 含 MCMC, 约 2-3 分钟
```

## 设计理念

1. **物理优先**: 测试不测"代码能跑", 而测"结果符合已知物理"
   (SIS 解析解、`kappa = div(alpha)/2` 自洽性、q→1 退化极限、奇偶定理)。
2. **诚实标注近似**: 似然采用张量加权的源平面 χ²(一阶等价像平面),
   其适用条件与残余局限写在 `slt/inference.py` 文档中。
   教程 03 第 5 节演示了如何用多种子 MLE 检验揭穿一个有偏的似然——
   本项目早期版本的标量加权似然正是被这个检验否决的。
3. **闭环先行**: 任何反演流程先在已知真值的模拟数据上验证,
   再谈真实数据。

## 可扩展方向 (练习之外的进阶项目)

- 给 SIE 加核半径 (NIE), 或推广到幂律椭球 (PEMD)
- 实现时间延迟的计算 (费马势), 走向 H0 测量
- 把似然换成严格的像平面版本, 与一阶近似定量比较
- 多透镜系统的层级贝叶斯联合推断

## 许可

MIT License。引用的物理公式来自标准文献
(Kormann et al. 1994; Schneider, Ehlers & Falco 1992)。
