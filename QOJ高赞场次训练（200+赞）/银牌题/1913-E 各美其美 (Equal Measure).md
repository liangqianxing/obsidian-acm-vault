---
contest: "3rd UCup S29: Metropolis (+208)"
qoj_id: "1913-E"
tier: "silver"
topic: "图论/点双连通分量"
url: "https://qoj.ac/contest/1913"
status: "todo"
---

# 1913-E. 各美其美 (Equal Measure)

- **来源**：3rd UCup S29: Metropolis (+208)（[QOJ 原题场次](https://qoj.ac/contest/1913)）
- **分级**：🥈 银牌题
- **核心考点**：图论/点双连通分量

---

- **输入文件**：标准输入
- **输出文件**：标准输出
- **时间限制**：2 秒
- **内存限制**：1024 MB

### 题意

一位朋友买了一块绿底白格的布料。“啊，它看起来像棋盘！”“在我看来，它更像稿纸。”“它真让我想起绿豆糕。”同样的一块布，每个人看到的却各不相同。每个人对美的看法都有所不同，持有不同观点并无大碍。真正重要的是包容和尊重彼此的视角。

如果一个人透过门就能欣赏日出之美，何必强求他走到窗边听鸟儿歌唱？你享受你的鸟鸣，他们欣赏他们的日出，双方都能以同等的分量领略美好。

你决定前往植物园，来一场聆听鸟鸣的旅行。植物园中有 $n$ 个区域和 $m$ 条小径，第 $i$ 条小径连接第 $u_i$ 个区域和第 $v_i$ 个区域。

植物园中的一条**路线**定义为一个长度为 $k$ 的区域序列 $a_1, a_2, \dots, a_k$，满足以下条件：
- $k \ge 3$；
- 对任意 $i \ne j$，有 $a_i \ne a_j$；
- 对任意 $1 \le i < k$，第 $a_i$ 个区域与第 $a_{i+1}$ 个区域之间有一条小径相连；
- 第 $a_k$ 个区域与第 $a_1$ 个区域之间有一条小径相连。

为了确保每位游客都能以同等的分量体验美好，你决定编写一个程序，判断植物园中的所有路线是否具有相同的长度。如果植物园中不存在任何路线，我们认为所有路线具有相同的长度。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 5 \times 10^5$），表示测试数据组数。

对于每组测试数据，第一行包含两个整数 $n, m$（$1 \le n \le 5 \times 10^5$，$0 \le m \le 5 \times 10^5$），分别表示区域数和小径数。保证所有 $T$ 组测试数据中 $\sum n \le 5 \times 10^5$ 且 $\sum m \le 5 \times 10^5$。

接下来 $m$ 行，第 $i$ 行包含两个整数 $u_i, v_i$（$1 \le u_i, v_i \le n$，$u_i \ne v_i$），表示第 $i$ 条小径连接第 $u_i$ 个区域和第 $v_i$ 个区域。同一对区域之间最多只有一条小径。保证图是连通的，即从任意区域出发都可以通过小径到达其他任意区域。

### 输出格式

对于每组测试数据，如果所有路线的长度都相同，输出 `Yes`；否则输出 `No`。

### 样例

#### 样例输入 1
```
1
5 6
1 2
2 3
3 1
1 4
4 5
5 1
```

#### 样例输出 1
```
Yes
```

#### 样例输入 2
```
2
2 1
1 2
5 6
1 2
2 3
3 1
2 4
3 5
4 5
```

#### 样例输出 2
```
Yes
No
```

#### 样例输入 3
```
2
4 5
1 2
2 3
3 1
2 4
4 1
5 6
1 2
2 3
1 4
1 5
4 3
5 3
```

#### 样例输出 3
```
No
Yes
```

---

## 题解

### 核心思路
题目要求判断一个连通简单无向图中，所有简单环的长度是否全部相等（无环也视为相等）。

由于任意一个简单环必然完全包含在某一个**点双连通分量（v-BCC）**中，因此原图合法当且仅当：
1. 每个非桥（边数 $\ge 2$）的点双连通分量内部的所有简单环长度都相等；
2. 所有非桥点双连通分量的环长彼此相等。

接下来刻画一个点数 $V \ge 3$ 的点双连通分量内部所有简单环长度相等的充要条件。在点双连通分量内部统计每个点的局部度数 $\deg(x)$：
- **情况 1：所有点度数均为 $2$**：该点双本身就是一个简单环 $C_V$，唯一环长为 $V$。
- **情况 2：恰好有 $2$ 个点度数 $\ge 3$（记为 $u, v$），其余所有点度数均为 $2$**：此时该点双由 $u, v$ 之间 $t \ge 3$ 条内部不相交的简单路径组成（广义 $\Theta$-图）。任意两条路径拼成一个简单环，因此所有环长相等当且仅当这 $t$ 条路径长度全部相等（设为 $L$，由于无重边必有 $L \ge 2$），此时所有环长均为 $2L$。
- **情况 3：度数 $\ge 3$ 的点超过 $2$ 个**：由点双连通分量的耳分解性质可知，必然存在长度不同的简单环，直接不合法。

实现上，使用 Tarjan 算法按边划分出所有点双连通分量：
- 若点双边数为 $1$（桥），跳过。
- 否则在点双内部建局部邻接表，统计度数 $\ge 3$ 的点个数：
  - 若为 $0$，环长为点双点数 $V$；
  - 若为 $2$，从其中一个度数 $\ge 3$ 的点出发，沿每条邻边走到另一个度数 $\ge 3$ 的点，检查所有路径长度是否全部相等（设为 $L$），环长为 $2L$；
  - 否则直接返回 `No`。
- 用全局变量 `common_len` 记录第一个非桥点双的环长，若后续点双环长与之不同则返回 `No`。

### 复杂度分析
- **时间复杂度**：单组测试数据 $O(n + m)$，总时间复杂度 $O(\sum n + \sum m)$。
- **空间复杂度**：$O(n + m)$，用于存储图、Tarjan 栈及点双信息。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n, m;
    cin >> n >> m;
    vector<vector<pair<int, int>>> adj(n + 1);
    for (int i = 0; i < m; ++i) {
        int u, v;
        cin >> u >> v;
        adj[u].emplace_back(v, i);
        adj[v].emplace_back(u, i);
    }

    vector<int> dfn(n + 1, 0), low(n + 1, 0);
    vector<pair<int, int>> estk;
    int timer = 0;
    bool ok = true;
    int common_len = -1;

    vector<int> deg(n + 1, 0);
    vector<vector<int>> local_adj(n + 1);
    vector<int> vis_node(n + 1, 0);
    int vis_tag = 0;

    auto check_bcc = [&](const vector<pair<int, int>>& edges) {
        if (!ok || edges.size() <= 1) return;
        ++vis_tag;
        vector<int> nodes;
        for (auto [u, v] : edges) {
            if (vis_node[u] != vis_tag) {
                vis_node[u] = vis_tag;
                deg[u] = 0;
                local_adj[u].clear();
                nodes.push_back(u);
            }
            if (vis_node[v] != vis_tag) {
                vis_node[v] = vis_tag;
                deg[v] = 0;
                local_adj[v].clear();
                nodes.push_back(v);
            }
            ++deg[u];
            ++deg[v];
            local_adj[u].push_back(v);
            local_adj[v].push_back(u);
        }

        vector<int> high;
        for (int u : nodes) {
            if (deg[u] >= 3) high.push_back(u);
        }

        int len = -1;
        if (high.empty()) {
            len = (int)nodes.size();
        } else if (high.size() == 2) {
            int s = high[0], t = high[1];
            int path_len = -1;
            for (int nxt : local_adj[s]) {
                int prev = s, cur = nxt, d = 1;
                while (cur != t) {
                    int to = (local_adj[cur][0] == prev ? local_adj[cur][1] : local_adj[cur][0]);
                    prev = cur;
                    cur = to;
                    ++d;
                }
                if (path_len == -1) path_len = d;
                else if (path_len != d) {
                    ok = false;
                    return;
                }
            }
            len = 2 * path_len;
        } else {
            ok = false;
            return;
        }

        if (common_len == -1) common_len = len;
        else if (common_len != len) ok = false;
    };

    function<void(int, int)> tarjan = [&](int u, int peid) {
        dfn[u] = low[u] = ++timer;
        for (auto [v, eid] : adj[u]) {
            if (eid == peid) continue;
            if (!dfn[v]) {
                estk.emplace_back(u, v);
                tarjan(v, eid);
                low[u] = min(low[u], low[v]);
                if (low[v] >= dfn[u]) {
                    vector<pair<int, int>> bcc;
                    while (true) {
                        auto e = estk.back();
                        estk.pop_back();
                        bcc.push_back(e);
                        if (e.first == u && e.second == v) break;
                    }
                    check_bcc(bcc);
                }
            } else if (dfn[v] < dfn[u]) {
                estk.emplace_back(u, v);
                low[u] = min(low[u], dfn[v]);
            }
        }
    };

    tarjan(1, -1);
    cout << (ok ? "Yes\n" : "No\n");
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;
    while (T--) {
        solve();
    }
    return 0;
}
```

