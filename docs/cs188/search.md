# Search

本节展示 MkDocs + Material 的基础能力示例。

## 经典搜索框架

- 状态空间
- 初始状态、目标状态
- 状态转移
- 代价函数

## 代码高亮

```python
from collections import deque

def bfs(start, is_goal, neighbors):
    frontier = deque([start])
    visited = {start}
    while frontier:
        state = frontier.popleft()
        if is_goal(state):
            return state
        for nxt in neighbors(state):
            if nxt not in visited:
                visited.add(nxt)
                frontier.append(nxt)
    return None
```

## 数学公式

行内公式 $f(n)=g(n)+h(n)$，块级公式：

$$
V^*(s) = \max_a \sum_{s'} T(s,a,s')\left[R(s,a,s') + \gamma V^*(s')\right]
$$

!!! warning "注意"
    启发式函数需要满足可采纳性（admissible）。
