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

## 题解

### 核心思路
我们可以直接按照给定的排列 $p_1, p_2, \dots, p_n$ 模拟 DFS 的执行过程，并贪心地决定何时必须加边。

首先，记录每个顶点在排列 $p$ 中的出现位置 $\text{pos}[v]$，并将原图中每个顶点 $u$ 的邻接表按 $\text{pos}[v]$ 从小到大排序。

维护一个全局指针 $\text{idx}$（初始为 $1$），表示当前下一个应该被访问的顶点是 $p_{\text{idx}}$。
- 外层 `run_dfs` 循环中，只要 $\text{idx} \le n$，就从 $p_{\text{idx}}$ 开始调用 $\text{dfs}(p_{\text{idx}})$。
- 在 $\text{dfs}(u)$ 中：
  1. 标记 $u$ 已访问，并令 $\text{idx} \leftarrow \text{idx} + 1$。
  2. 用指针 $\text{ptr}[u]$ 扫描 $u$ 的邻接表，跳过所有已经访问过的邻接点。
  3. 如果 $u$ 已经没有未访问的邻接点（或 $\text{idx} > n$），则 $\text{dfs}(u)$ 可以直接结束并回溯。
  4. 如果 $u$ 仍有未访问的邻接点，设其中 $\text{pos}$ 最小的点为 $v$：
     - 若 $v = p_{\text{idx}}$，说明原图中已有边 $(u, p_{\text{idx}})$，直接沿该边递归 $\text{dfs}(p_{\text{idx}})$。
     - 若 $v \ne p_{\text{idx}}$，因为 $p_{\text{idx}}$ 是当前所有未访问点中 $\text{pos}$ 最小的，所以 $p_{\text{idx}}$ 必然不是 $u$ 的邻接点。但只要 $u$ 还有未访问的邻接点，$\text{dfs}(u)$ 就无法回溯，下一个被访问的顶点 $p_{\text{idx}}$ 必须作为 $u$ 的子节点被访问。因此，此时**必须**添加一条无向边 $(u, p_{\text{idx}})$，并递归进入 $\text{dfs}(p_{\text{idx}})$。

上述贪心策略在每一步都只在“不加边就无法合法推进”时才加边，因此加边数量严格最少。

### 复杂度分析
- **时间复杂度**：$O(n + m \log m)$，瓶颈在于对每个顶点的邻接表排序；模拟 DFS 过程中每条边和每个点仅被扫描一次。
- **空间复杂度**：$O(n + m)$，用于存储邻接表、访问标记和答案边集。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    if (!(cin >> n >> m)) return 0;

    vector<vector<int>> adj(n + 1);
    for (int i = 0; i < m; ++i) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    vector<int> p(n + 1), pos(n + 1);
    for (int i = 1; i <= n; ++i) {
        cin >> p[i];
        pos[p[i]] = i;
    }

    for (int u = 1; u <= n; ++u) {
        sort(adj[u].begin(), adj[u].end(), [&](int a, int b) {
            return pos[a] < pos[b];
        });
    }

    vector<int> ptr(n + 1, 0);
    vector<char> vis(n + 1, 0);
    vector<pair<int, int>> added;
    int idx = 1;

    function<void(int)> dfs = [&](int u) {
        vis[u] = 1;
        ++idx;
        while (idx <= n) {
            while (ptr[u] < (int)adj[u].size() && vis[adj[u][ptr[u]]]) {
                ++ptr[u];
            }
            if (ptr[u] == (int)adj[u].size()) {
                break;
            }
            int nxt = p[idx];
            if (adj[u][ptr[u]] == nxt) {
                ++ptr[u];
                dfs(nxt);
            } else {
                added.emplace_back(u, nxt);
                dfs(nxt);
            }
        }
    };

    while (idx <= n) {
        dfs(p[idx]);
    }

    cout << added.size() << '\n';
    for (auto [u, v] : added) {
        cout << u << ' ' << v << '\n';
    }
    return 0;
}
```

