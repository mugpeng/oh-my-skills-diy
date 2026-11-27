# FusionSyn 示例

下文路径相对于 `fusionsyn_worktree2`。当前工作轮次、资源、阈值和权限以仓库的 `AGENTS.md`、正式评测协议和该轮预登记为准。

## 接到现有轮次

| 需要确认 | 读取位置 |
|---|---|
| 工作线、算力机、输入同步、可修改范围 | `AGENTS.md` |
| 主问题、父版本、预算、晋级和止损条件 | `optimize/<轮次>/README.md` |
| 单次尝试的配方、机器、输出路径和状态 | 本轮 `experiments.tsv`、实际运行配置和产物 |
| 同口径分数和当时的判定 | 本轮 `reports/`、`optimize/Output/<轮次>/summary.csv`，重复尝试按已有规范记入 `attempts.csv` |
| 竞争对照和正式面板 | `Output/full/internal/`、`Output/full/external/`，以及可核对的逐格评分产物 |
| 已测试的路线和常见陷阱 | `optimize/archive/insight.md`、`optimize/before1125/` |

开发期按预登记的 setting 和 seed 选择配对，主看同 seed 的 capped Loewe 验证 RMSE 差。对照分别保留当前 FusionSyn 父臂和相同口径的独立竞争方法。多个 setting 沿用同一冻结配方做正式验收。外测按该次 run 的训练划分分层，同一队列和层级在共同样本上比较，同时记录各自覆盖。历次参与开发选型的队列按其用途解释。消融选组件实际起作用的 setting，以最终冻结父臂为对照。

逐格检查实际 commit、recipe 和数据摘要。`complete.json` 对应训练完成，评分还需确认相应 split 的结果和预测产物。配对前核验样本键与标签、复算 capped RMSE，确认候选与对照的训练预算可比。训练中断的权重可按本轮规则用于有标注的诊断；正式晋级看协议要求的完整证据。收分、配对和正式晋级使用仓库已有入口。

## 历史回放

### 20k 快筛可以回答什么

同一批验证键上，20k 训练权重下 FS3 与 MatchMaker 的 RMSE 差为 0.0518，换成全量训练权重后差距为 0.9268。看到快筛接近时，只结算开发筛选。若晋级目标是追上全量对照，下一笔预算用在少量全量验证配对。用同一轨迹比较训练时长时，截至更晚轮次的最佳验证分数自然只会持平或改善，预算升级仍需预定的配对改善幅度与复核条件。

出处见 `optimize/before1125/01_判据与决策规则.md`。

### 从误差分解挑选改动

1127 第三轮在回放可用父权重后观察到，相对 MatchMaker 的额外 MSE 中，扣除细胞主效应后的药对内误差在两个 seed 都占主要部分。候选因此采用等宽替换，保留交互向量前半部分的乘积差，把后半部分换为逐药位移均值，保持参数形状、监督和训练预算。判定看两个 seed 的总 RMSE 与目标误差分量是否均比父臂改善，同时保留与同 seed MatchMaker 的差值。

若早期权重回放只够触发开发筛选，沿用这个证据级别；若候选只胜父臂，先对齐预算并确认增量，再决定是否扩格。同一检查点上的路径置零可以指示模型是否使用该条路径，正式的组件贡献仍要通过同背景移除重训回答。

出处见 `optimize/1127_1st/reports/006_drugpair_validation_error.md` 和 `optimize/1127_3rd/README.md`。

### 训练和评分各自完成

历史 watcher 曾把根目录的验证预测当作已完成 test 评分。遇到这类状态时，保留训练完成记录，把 test 标为待评分，核查 test 产物实际所属 split，再决定是否能结算。另一轮的 watcher 等待无关任务，并在下游出错后仍可打印结束消息。就绪配对可先结算，正式晋级继续等齐本轮约定的覆盖。下游失败进入账本，由产物和退出状态确认结果。

出处见 `optimize/before1125/04_工程与执行教训.md` 和 `optimize/archive/before1125/1125_1st/scripts/settle_repair_pairs_when_ready.sh`。
