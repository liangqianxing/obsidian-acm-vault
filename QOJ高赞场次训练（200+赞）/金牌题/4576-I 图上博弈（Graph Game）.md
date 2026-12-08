---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-I"
tier: "gold"
topic: "交互题 / 博弈论 / 补图 BFS"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-I. 图上博弈（Graph Game）

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥇 金牌题
- **核心考点**：交互题 / 博弈论 / 补图 BFS

---

**时间限制**：3 秒

**这是一道交互题。**

小青鱼有一张包含 $n$ 个顶点（编号从 $1$ 到 $n$）和 $m$ 条边（编号从 $1$ 到 $m$）的简单无向图。最初，顶点 $i$ 的颜色为 $i$。

两名玩家 A 和 B 进行一场共 $m$ 轮的博弈。在每一轮中，两名玩家按顺序执行以下操作：
1. 玩家 A 选择一条此前任何一轮中都未被选择过的边 $(u, v)$。
2. 玩家 B 选择这条边的一个端点，并将其颜色修改为另一个端点当前的颜色。

在全部 $m$ 轮结束后，如果所有顶点的颜色都相同，则玩家 B 获胜；否则，玩家 A 获胜。

小青鱼希望你判断哪位玩家无论对方如何操作都能保证必胜，然后扮演该玩家与他对弈并赢得游戏。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试数据的组数。

对于每组测试数据：
- 第一行包含两个整数 $n$ 和 $m$（$2 \le n \le 10^5$，$1 \le m \le 10^5$），分别表示顶点数和边数。
- 接下来 $m$ 行描述各条边。第 $i$ 行包含两个整数 $u_i$ 和 $v_i$（$1 \le u_i, v_i \le n$，$u_i \neq v_i$），表示第 $i$ 条边连接顶点 $u_i$ 和 $v_i$。

保证图中没有自环或重边。图可能不连通。
保证所有测试数据中 $n$ 的总和不超过 $10^5$，$m$ 的总和不超过 $10^5$。

读入一张图后，必须先完成该组测试数据的交互，再读入下一张图。

### 交互协议

首先，输出一行 `A` 或 `B` 来选择你的角色：如果玩家 A 有必胜策略则输出 `A`，如果玩家 B 有必胜策略则输出 `B`。小青鱼将扮演另一名玩家。

随后进行恰好 $m$ 轮交互：
- 如果你扮演 A：输出一行一个整数 $e$（$1 \le e \le m$），表示一条此前未被选择过的边的编号。作为回复，你会读入一行一个整数 $x$，表示边 $e$ 的一个端点，其颜色将变为另一端点当前的颜色。
- 如果你扮演 B：读入一行一个整数 $e$（$1 \le e \le m$），表示一条此前未被选择过的边的编号。输出一行一个整数 $x$，表示边 $e$ 的一个端点，顶点 $x$ 的颜色将变为另一端点当前的颜色。

在全部 $m$ 轮结束后，读入一个整数。如果你选择了正确的角色并赢得了游戏，该整数为 `1`。收到 `1` 后，继续处理下一组测试数据；在最后一组测试数据结束后，程序应正常终止。

如果你选择了错误的角色、做出了非法操作或输掉了游戏，交互器将发送 `-1`。如果在任意时刻读入 `-1`，你的程序必须立即终止。

在输出角色或每一步操作后，不要忘记输出换行符并刷新输出缓冲区。

**测试工具说明**：附件中提供了测试工具以帮助选手开发和测试解答。使用 `-h` 选项运行该工具可查看使用说明。该工具仅覆盖官方交互器所支持的部分测试场景和功能。

### 样例交互 1

| 读入（Read） | 输出（Write） |
| :--- | :--- |
| `2` | |
| `3 2` | |
| `2 3` | |
| `1 2` | |
| | `B` |
| `1` | |
| | `3` |
| `2` | |
| | `1` |
| `1` | |
| `4 3` | |
| `1 2` | |
| `2 3` | |
| `3 4` | |
| | `A` |
| | `1` |
| `2` | |
| | `3` |
| `4` | |
| | `2` |
| `3` | |
| `1` | |

#### 样例解释

样例中的两局游戏：
- 第一局（$n = 3, m = 2$，边为 $(2, 3), (1, 2)$）：玩家 B 必胜。A 选边 $1$（即 $(2, 3)$），B 将顶点 $3$ 染成顶点 $2$ 的颜色；A 选边 $2$（即 $(1, 2)$），B 将顶点 $1$ 染成顶点 $2$ 的颜色。最终所有顶点颜色相同，B 获胜。
- 第二局（$n = 4, m = 3$，边为 $(1, 2), (2, 3), (3, 4)$）：玩家 A 必胜。A 依次选择边 $1$、边 $3$、边 $2$，最终无法使所有顶点同色，A 获胜。

---

## 题解

### 核心思路

设原图为 $G = (V, E)$，其补图为 $\overline{G}$。核心结论如下：
**玩家 B 有必胜策略，当且仅当 $\overline{G}$ 不连通；反之，当 $\overline{G}$ 连通时，玩家 A 有必胜策略。**

#### 1. $\overline{G}$ 不连通：玩家 B 必胜
若 $\overline{G}$ 不连通，可将点集 $V$ 划分为两个非空集合 $L, R$，使得 $\overline{G}$ 中 $L$ 与 $R$ 之间无边，即原图 $G$ 中 $L \times R \subseteq E$（存在跨 $L, R$ 的完全二分图）。

玩家 B 的必胜策略：
- 在玩家 A 第一次选择跨 $L, R$ 的边 $(u_1, v_1)$（$u_1 \in L, v_1 \in R$）之前，任意操作。
- 当第一条跨 $L, R$ 的边 $(u_1, v_1)$ 被选中时，将 $v_1$ 染成 $u_1$ 当前的颜色 $c^*$，并初始化同色集合 $S = \{u_1, v_1\}$。
- 此后每当玩家 A 选择边 $(x, y)$：若恰有一个端点在 $S$ 中，则将不在 $S$ 中的端点染成在 $S$ 中端点的颜色（即 $c^*$），并将其加入 $S$；否则任意操作。

由于 $(u_1, v_1)$ 是第一条跨 $L, R$ 的边，对任意 $x \in L \setminus \{u_1\}$，边 $(x, v_1) \in E$ 必在之后被选中，此时 $v_1 \in S$，故 $x$ 必进入 $S$；同理所有 $y \in R \setminus \{v_1\}$ 也会通过 $(u_1, y)$ 进入 $S$。最终 $S = V$，所有点同色，B 必胜。

#### 2. $\overline{G}$ 连通：玩家 A 必胜
若 $\overline{G}$ 连通，在 $\overline{G}$ 中任取一棵生成树 $T$，按 BFS 序（拓扑序）将顶点排为 $v_1, v_2, \dots, v_n$。对每个 $k \ge 2$，记 $V_k = \{v_1, \dots, v_k\}$，则 $v_k$ 在 $T$ 中的父亲 $p_k \in V_{k-1}$ 且 $(v_k, p_k) \notin E$。

记 $N_k = \{u \in V_{k-1} \mid (v_k, u) \in E\}$。所有边按端点在拓扑序中较大者分为 $n - 1$ 组，玩家 A 按 $k = 2, 3, \dots, n$ 分阶段操作，第 $k$ 阶段只选 $v_k$ 与 $N_k$ 之间的边。我们归纳证明每阶段结束后 $V_k$ 中至少存在两种颜色：
- $k = 2$ 时 $(v_2, v_1) \notin E$，无边可选，$v_1, v_2$ 颜色不同。
- $k \ge 3$ 时，阶段开始前 $V_{k-1}$ 的颜色均来自 $V_{k-1}$，$v_k$ 仍为初始颜色 $v_k \notin V_{k-1}$。设此时 $p_k$ 的颜色为 $c^*$，由于 $(v_k, p_k) \notin E$，$p_k$ 在本阶段颜色不变。
- 将 $N_k$ 分为当前颜色不等于 $c^*$ 的集合 $N_k^{\neq}$ 和等于 $c^*$ 的集合 $N_k^{=}$。玩家 A **先选所有 $(v_k, u)\ (u \in N_k^{\neq})$，再选所有 $(v_k, u)\ (u \in N_k^{=})$**。
- 由归纳假设，阶段开始前存在 $w \in V_{k-1}$ 颜色不为 $c^*$：若 $w \notin N_k$，其颜色不变；若 $w \in N_k^{\neq}$，第一批边中所有涉及的点颜色均不为 $c^*$，无论 B 如何选，第一批结束后 $w$ 颜色仍不为 $c^*$，第二批不再涉及 $w$。因此阶段结束后 $w$ 与 $p_k$ 颜色仍不同。

#### 3. 线性时间补图 BFS
维护未访问顶点链表/数组与队列 $Q$（初始含点 $1$）。每次取出队头 $u$，用时间戳标记 $u$ 在原图 $G$ 中的所有邻点；遍历未访问列表，未被标记的点 $x$ 满足 $(u, x) \in E(\overline{G})$，将其移出列表、记父亲为 $u$ 并入队。每个点至多被移出 $1$ 次，被跳过总次数不超过 $\sum \deg_G(u) = 2m$，总时间 $O(n + m)$。

### 复杂度分析
- **时间复杂度**：补图 BFS 与交互过程均为 $O(n + m)$，总时间复杂度 $O(\sum (n + m))$。
- **空间复杂度**：$O(n + m)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n, m;
    if (!(cin >> n >> m)) exit(0);
    vector<pair<int, int>> edges(m + 1);
    vector<vector<int>> adj(n + 1);
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        edges[i] = {u, v};
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    // Complement graph BFS from vertex 1
    vector<int> unvis;
    unvis.reserve(n);
    for (int i = 2; i <= n; ++i) unvis.push_back(i);

    vector<int> order, par(n + 1, 0), vis(n + 1, 0), mark(n + 1, 0);
    order.reserve(n);
    order.push_back(1);
    vis[1] = 1;
    int timer = 0;

    for (size_t head = 0; head < order.size(); ++head) {
        int u = order[head];
        ++timer;
        for (int v : adj[u]) mark[v] = timer;
        vector<int> nxt_unvis;
        for (int x : unvis) {
            if (mark[x] != timer) {
                vis[x] = 1;
                par[x] = u;
                order.push_back(x);
            } else {
                nxt_unvis.push_back(x);
            }
        }
        unvis.swap(nxt_unvis);
    }

    if ((int)order.size() < n) {
        // Complement graph is disconnected -> B wins
        cout << "B\n" << flush;
        // vis[x] == 1 is L, vis[x] == 0 is R
        vector<int> inS(n + 1, 0);
        bool started = false;
        for (int i = 0; i < m; ++i) {
            int e;
            cin >> e;
            if (e == -1) exit(0);
            auto [u, v] = edges[e];
            int out_v = u;
            if (!started) {
                if (vis[u] != vis[v]) {
                    started = true;
                    inS[u] = inS[v] = 1;
                    out_v = v;
                } else {
                    out_v = u;
                }
            } else {
                if (inS[u] && !inS[v]) {
                    inS[v] = 1;
                    out_v = v;
                } else if (!inS[u] && inS[v]) {
                    inS[u] = 1;
                    out_v = u;
                } else {
                    out_v = u;
                }
            }
            cout << out_v << '\n' << flush;
        }
    } else {
        // Complement graph is connected -> A wins
        cout << "A\n" << flush;
        vector<int> pos(n + 1);
        for (int i = 0; i < n; ++i) pos[order[i]] = i;

        vector<vector<pair<int, int>>> groups(n);
        for (int i = 1; i <= m; ++i) {
            auto [u, v] = edges[i];
            if (pos[u] < pos[v]) swap(u, v);
            // pos[u] > pos[v]
            groups[pos[u]].push_back({v, i});
        }

        vector<int> col(n + 1);
        iota(col.begin(), col.end(), 0);

        for (int k = 1; k < n; ++k) {
            int vk = order[k];
            int c_star = col[par[vk]];
            vector<pair<int, int>> neq_edges, eq_edges;
            for (auto [u, id] : groups[k]) {
                if (col[u] != c_star) neq_edges.push_back({u, id});
                else eq_edges.push_back({u, id});
            }
            auto play_batch = [&](const vector<pair<int, int>>& batch) {
                for (auto [u, id] : batch) {
                    cout << id << '\n' << flush;
                    int x;
                    cin >> x;
                    if (x == -1) exit(0);
                    int other = (x == vk) ? u : vk;
                    col[x] = col[other];
                }
            };
            play_batch(neq_edges);
            play_batch(eq_edges);
        }
    }

    int verdict;
    cin >> verdict;
    if (verdict == -1) exit(0);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    if (!(cin >> T)) return 0;
    while (T--) solve();
    return 0;
}
```
