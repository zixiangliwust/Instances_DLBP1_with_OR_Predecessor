# Instances_DLBP1_with_OR_Predecessor

## 1. Disassembly line balancing problem with AND/OR predecessors to minimize the station number

This project contains the instances utilized in [1], stored in the `Instances` folder. They include many benchmark cases used in published studies. Interested authors are encouraged to refer to paper [1].

## 2. Multi-objective disassembly line balancing problem

The instances utilized in [2] are stored in the `Instances_MO` folder. The objectives include the number of stations, line balance, and two additional optimization objectives. Interested authors are encouraged to refer to paper [2].

## 3. Multi-objective U-shaped disassembly line balancing problem

The U-shaped variant in [2, 3] reuses the multi-objective instances in `Instances_MO`. The U-shaped layout changes the line configuration and assignment model while retaining the same benchmark input data.

## 4. Sequence-dependent disassembly line balancing problem

The sequence-dependent instances utilized in [4] are stored in the `Instances_MO_SDLBP1` folder. They include sequence-dependent setup information and support the multi-objective formulation described in the source study.

## 5. Sequence-dependent U-shaped disassembly line balancing problem

The sequence-dependent U-shaped variant also uses the instances in `Instances_MO_SDLBP1`; the U-shaped configuration is handled by the corresponding optimization model. Interested authors are encouraged to refer to paper [4].

## 6. Profit-oriented disassembly line balancing problem with AND/OR predecessors

The profit-oriented instances utilized in [5] are stored in the `Instances_Profit_DLBPI` folder. They include workstation operating costs, startup costs, recycling values, and related profit parameters. Interested authors are encouraged to refer to paper [5].

## 7. Profit-oriented U-shaped disassembly line balancing problem with AND/OR predecessors

The profit-oriented U-shaped variant reuses the instances in `Instances_Profit_DLBPI` and applies the U-shaped line configuration. Interested authors are encouraged to refer to paper [5].

## 8. Partial disassembly line balancing considering profit and carbon emission

The instances generated in [6] are stored in the `Instances_Profit_Carbon_DLBPI` folder and are derived from the profit-oriented instances in [5]. Interested authors are encouraged to refer to papers [6, 7].

## References

[1] Zixiang Li, Zeynel Abidin Çil, Süleyman Mete, Ibrahim Kucukkoc. A fast branch, bound and remember algorithm for disassembly line balancing problem. *International Journal of Production Research*, 2020, 58(11): 3220–3234.

[2] Zixiang Li, Ibrahim Kucukkoc, Qiuhua Tang, Zikai Zhang. Models and two-phase bee algorithms for multi-objective U-shaped disassembly line balancing problem. *Optimization and Engineering*, 2023, 24: 591–622.

[3] 李涛, 李梓响, 郑晨昱, 张子凯, 张利平. 求解 U 型拆卸线平衡问题的多目标教与学优化. 组合机床与自动化加工技术, 2025, (02): 229–235.

[4] Zixiang Li, Ibrahim Kucukkoc, Zikai Zhang. Iterated local search method and mathematical model for sequence-dependent U-shaped disassembly line balancing problem. *Computers & Industrial Engineering*, 2019, 137: 106056.

[5] Zixiang Li, Mukund Nilakantan Janardhanan. Modelling and solving profit-oriented U-shaped partial disassembly line balancing problem. *Expert Systems with Applications*, 2021, 183: 115431.

[6] Wanlin Yang, Zixiang Li, Chenyu Zheng, Zikai Zhang, Liping Zhang, Qiuhua Tang. Multi-objective optimization for a partial disassembly line balancing problem considering profit and carbon emission. *Mathematics*, 2024, 12: 1218.

[7] 杨琬琳, 李梓响, 郑晨昱, 张子凯, 张利平, 唐秋华. 部分拆装线平衡问题的多目标人工蜂群算法. 组合机床与自动化加工技术, 2024, (10): 181–186+192.

The other instances for the assembly/disassembly line balancing problem in papers by our team are accessible on GitHub at [https://github.com/zixiangliwust?tab=repositories](https://github.com/zixiangliwust?tab=repositories).

---

## Document Index

- [Descriptions of instance set (DOCX)](Descriptions%20of%20instance%20set.docx) — original instance-set description
- [CHANGELOG.md](CHANGELOG.md) — version history and changelog
- [VERSION](VERSION) — current version
- [LICENSE](LICENSE) — license

**Maintainer:** IISO Team ｜ **Version:** 1.2.0 ｜ **Last Updated:** 2026-12-26
