# Hanasuki — Local Agent Architecture Notes

Hanasuki 是一个面向消费级显卡的本地 Agent 架构设计，重点探索检索记忆、上下文装配、工具调用校验和资源受限推理。

> 当前仓库是**设计说明与研究路线图**，尚未包含可运行实现。README 中的模块名表示计划中的接口，不代表已经完成或经过公开基准验证。

## Design goals

- 在本地环境中组合向量检索与关系图谱，支持事实召回和关系推理；
- 在工具调用前进行参数完整性与置信度检查，信息不足时主动澄清；
- 根据任务类型装配上下文，控制长对话中的噪声与显存占用；
- 让记忆、工具、模型和 UI 通过清晰接口解耦，便于替换后端。

## Proposed architecture

```mermaid
flowchart LR
    U["User request"] --> R["Task router"]
    R --> M["Memory retrieval"]
    M --> C["Context assembly"]
    C --> P["Planner / model"]
    P --> V["Tool-call validator"]
    V --> T["Tools"]
    T --> O["Observation"]
    O --> M
    O --> P
```

### Memory

- 向量索引用于语义召回；
- 关系图用于实体与证据之间的路径查询；
- 每条记忆保留来源、时间和可追溯标识。

### Context policy

计划以相关性、时间衰减和图中心性为上下文选择信号：

```text
anchor_score = relevance + recency + graph_centrality
```

具体权重必须通过留出任务评测确定，不在缺少实验时给出效果承诺。

### Tool safety

- 调用前校验参数、权限和预期副作用；
- 低置信度请求进入澄清或只读路径；
- 工具结果作为可引用 observation 返回，不让模型把推测写成事实。

## Planned implementation

```text
core/        agent loop, routing, context policy
memory/      vector index and relation graph
tools/       typed tool contracts and validators
evals/       retrieval, tool-use and long-context evaluations
ui/          optional local interface
```

## Evaluation plan

后续实现至少需要报告：

1. 检索 Recall@K 与证据可追溯率；
2. 工具调用参数正确率、澄清率和失败恢复率；
3. 不同上下文预算下的任务完成率与峰值显存；
4. 与“无图谱、无校验、无上下文策略”基线的消融对照。

## Status

- [x] 架构目标与模块边界
- [ ] 最小可运行 Agent loop
- [ ] 向量检索与关系图实现
- [ ] 工具调用契约
- [ ] 可复现评测集与结果

## License

GPL-3.0，详见 [LICENSE](LICENSE)。
