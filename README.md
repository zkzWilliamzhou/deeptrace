# deeptrace

> **Install note (2026-12-03):** the unscoped name on the public registry belongs to a different project. This repository is not published there. Source version is 0.1.0. Use the GitHub install command below until the scoped package `@zkzwilliamzhou/deeptrace` is released.

**Distributed tracing and debugging tool. Deep inspection of request flows across services.**

## 描述

deeptrace 提供分布式追踪能力，帮助开发者深度调试跨服务请求流程。

## 功能特性

- **请求追踪**：端到端请求流程可视化
- **性能分析**：识别瓶颈和延迟源头
- **错误传播**：追踪错误在服务间的传播路径
- **依赖图谱**：自动生成服务依赖拓扑

## 安装

```bash
pip install "git+https://github.com/zkzWilliamzhou/deeptrace.git"
```

## 使用

```python
from deeptrace import Tracer

tracer = Tracer(service_name="api-gateway")

@tracer.trace
def handle_request(req):
    # 自动追踪下游调用
    result = call_service_a(req)
    return call_service_b(result)

# 查看追踪
traces = tracer.get_traces()
tracer.visualize("trace.html")
```

## 许可证

MIT