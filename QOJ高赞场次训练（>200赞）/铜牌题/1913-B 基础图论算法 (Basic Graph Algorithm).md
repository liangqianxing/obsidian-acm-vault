---
contest: "3rd UCup S29: Metropolis (+208)"
qoj_id: "1913-B"
tier: "bronze"
topic: "图论/DFS贪心"
url: "https://qoj.ac/contest/1913"
status: "todo"
---

# 1913-B. 基础图论算法 (Basic Graph Algorithm)

- **来源**：3rd UCup S29: Metropolis (+208)（[QOJ 原题场次](https://qoj.ac/contest/1913)）
- **分级**：🥉 铜牌题
- **核心考点**：图论/DFS贪心

---

- **输入文件**：标准输入
- **输出文件**：标准输出
- **时间限制**：2 秒
- **内存限制**：1024 MB

### 题意

Aqua 正在学习图论。在学习了深度优先搜索（DFS）后，他写下了如下伪代码：

```text
function dfs(u)
    mark u as visited
    output u
    for v in vertices adjacent to u
        if v is not visited, then
            dfs(v)
        Endif
    Endfor
Endfunction

function run_dfs()
    for v in all vertices
        if v is not visited, then
            dfs(v)
        Endif
    Endfor
Endfunction
```

Aqua 注意到第 4 行和第 12 行存在不确定性行为。具体来说，遍历顶点的顺序可能不是固定的！

因此，Aqua 向你提出以下问题：给定一个有 $n$ 个顶点、$m$ 条边的无向图，以及一个排列 $p_1, p_2, \dots, p_n$，你最少需要添加多少条边，才能使得上述算法的输出顺序**有可能**恰好是排列 $p$？此外，你还需要输出所添加的边，以便 Aqua 检验你的答案。

可以证明，Aqua 的问题总是有解的。

### 输入格式

第一行包含两个整数 $n, m$（$1 \le n \le 3 \times 10^5$，$0 \le m \le 5 \times 10^5$），表示顶点数和边数。

接下来 $m$ 行，第 $i$ 行包含两个整数 $u_i, v_i$（$1 \le u_i, v_i \le n$，$u_i \ne v_i$），表示第 $i$ 条边连接顶点 $u_i$ 和顶点 $v_i$。

最后一行包含 $n$ 个整数 $p_1, p_2, \dots, p_n$，表示给定的排列。

### 输出格式

第一行输出一个整数 $k$，表示最少需要添加的边数。

接下来 $k$ 行，第 $i$ 行输出两个整数 $a_i, b_i$（$1 \le a_i, b_i \le n$，$a_i \ne b_i$），表示你添加的第 $i$ 条边连接顶点 $a_i$ 和 $b_i$。

如果存在多种合法方案，输出任意一种即可。

### 样例

#### 样例输入 1
```
6 6
1 3
1 4
2 3
3 4
3 6
5 6
1 2 3 4 5 6
```

#### 样例输出 1
```
2
1 2
4 5
```

#### 样例输入 2
```
8 8
2 8
3 8
5 6
1 6
6 3
8 7
2 3
4 3
1 8 7 5 4 2 3 6
```

#### 样例输出 2
```
4
1 8
7 5
5 4
4 2
```

---

