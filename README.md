# 鲲鹏 S3 · OpenFOAM 应用优化（已归档）

鲲鹏 HPC 挑战赛 S3 赛题「OpenFOAM simpleFoam 性能优化」的调研与实现存档。未参赛、未上机、没有任何平台成绩：因求职面试时间冲突主动放弃 S3，精力转向 CPU 算子级优化（见 [kunpeng-s2-conv](https://github.com/holtwood-arena/kunpeng-s2-conv)）。保留价值是完整的赛题拆解、可修改范围分析、7 个候选优化的宏开关实现与 A/B 协议，可作「HPC 应用级优化」的调研样本。

重要边界：本仓所有结论都来自静态源码分析，未经编译、未经实测，任何性能推断都不构成已验证事实。

## 赛题事实

- 目标源码：官方 OpenFOAM v2606（`OpenFOAM-v2606.tgz`，SHA256 `2a1310e3…72294d`，内部 commit `481094fd`）
- 算例：官方 DrivAer 21M，500 步，576 核；成绩取最后一条 `ExecutionTime / 500`
- 正确性：`Time = 500`，最终残差全部 < 5e-3
- 约束：只能改 `.C` 文件，`simpleFoam.C` 和所有 `.H` 必须与官方逐字节一致；提交物只有源码，≤ 30 MB
- 提交机制：把改写的 `.C` 编进可执行文件，用 `-Wl,--export-dynamic` 覆盖 `libOpenFOAM.so` 的同名符号

## 目录

```
src/          可组装为 simpleFoam-submission 的源码（.H 保持官方原文，改写的是 matrices/ 下的 .C）
reference/    官方原文副本，仅用于 diff 复核
scripts/      assemble / check / selftest / diff
docs/         赛题事实、范围、候选优化、基线协议、面试讲法
submission/   assemble.sh 生成的提交目录（不入库）
```

## 快速开始

```bash
# 1. 组装某个 A/B 档位（不编译）
./scripts/assemble.sh baseline     # 或 p1 / p1p2 / p1p2p3p4 / diag / p5 / all

# 2. 静态检查
./scripts/check_submission.sh

# 3. 看源码相对官方的差异
./scripts/diff_sources.sh

# 4. 到目标机器后（先 source 官方环境）
cd submission/simpleFoam-submission
wclean && wmake -j 16
```

注意不要在 `src/` 里直接 `wmake`：`src/Make/options.in` 是模板，必须先用 `assemble.sh` 生成提交目录。

## 编译期开关

所有改动默认关闭，`assemble.sh` 通过 `-D` 打开，便于 A/B 归因：

| 宏 | 作用 |
|---|---|
| `KUNPENG_SYMMETRIC` | 对称矩阵只读一份系数 |
| `KUNPENG_GS_OVERLAP` | Gauss-Seidel 前缀扫描与接口交换重叠 |
| `KUNPENG_REUSE_RESIDUAL` | `smoothSolver` 复用 residual 缓冲 |
| `KUNPENG_GAMG_RESIDUAL` | GAMG 外层用 fused residual 少一遍遍历 |
| `KUNPENG_GAMG_COARSEST_CELLS` | GAMG 粗层每 rank 最少 cell 数（默认 10） |
| `KUNPENG_GAMG_MERGE_LEVELS` | pair 聚合合并层数（默认 1） |

前四个是语义保持的实现优化；后两个会改变收敛路径，必须单独 A/B。详见 `docs/`。
