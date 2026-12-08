---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-K"
tier: "gold"
topic: "构造/网络流/最大流"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-K. Killing Bits / 比特消除

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥇 金牌题
- **核心考点**：构造/网络流/最大流

---

- **时间限制**：4 秒
- **内存限制**：512 MB

### 题意

给定两个长度均为 $n$ 的非负整数数组 $a$ 和 $b$。你可以对数组 $a$ 执行任意次（可能为 $0$ 次）如下操作：

- 首先，选择一个 $0, 1, \dots, n - 1$ 的排列 $p$；
- 然后，对于每个 $1 \le i \le n$，将 $a_i$ 更新为 $a_i \mathbin{\&} p_i$。其中 $\mathbin{\&}$ 表示按位与运算。

请判断是否可以将数组 $a$ 变为数组 $b$。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $t$（$1 \le t \le 10^4$），表示测试数据组数。对于每组测试数据：

- 第一行包含一个整数 $n$（$1 \le n \le 5 \cdot 10^4$），表示数组 $a$ 和 $b$ 的长度；
- 第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$0 \le a_i \le n - 1$），表示数组 $a$ 的元素；
- 第三行包含 $n$ 个整数 $b_1, b_2, \dots, b_n$（$0 \le b_i \le n - 1$），表示数组 $b$ 的元素。

保证所有测试数据的 $n$ 之和不超过 $5 \cdot 10^4$。

### 输出格式

对于每组测试数据，如果可以将 $a$ 变为 $b$，输出一行 `Yes`；否则输出一行 `No`。

答案对大小写不敏感（例如 `yEs`、`yes`、`Yes`、`YES` 都会被视为肯定回答）。

### 样例

#### 输入
```text
4
3
0 1 2
2 1 0
5
1 0 1 3 4
0 0 1 1 4
8
1 2 3 4 5 6 7 7
1 2 3 4 5 6 7 7
8
7 7 7 7 7 7 7 7
1 2 3 4 5 6 7 7
```

#### 输出
```text
No
Yes
Yes
No
```

### 样例解释

在第一组测试数据中，我们至少需要一次操作将 $a$ 变为 $b$。注意由于 $a_1 = 0$，$a_1 \mathbin{\&} p_1$ 恒为 $0$，而 $b_1 > 0$，因此无论如何选择排列都无法使 $a_1 = b_1$。

在第二组测试数据中，可以选择排列 $p = [2, 0, 3, 1, 4]$，经过该次操作后 $a$ 变为 $b$。

在第三组测试数据中，$a = b$，因此不需要任何操作。

---

## 题解

### 核心思路

首先特判 $a = b$ 的情况：不需要任何操作，直接输出 `Yes`。

当 $a \ne b$ 时，至少需要执行一次操作。我们可以证明，能够将 $a$ 变为 $b$ 的**充要条件**为同时满足以下两点：
1. 对所有 $1 \le i \le n$，有 $(a_i \mathbin{\&} b_i) = b_i$（即 $b_i$ 是 $a_i$ 的二进制子集）；
2. 存在一个 $0, 1, \dots, n - 1$ 的排列 $p$，使得对所有 $1 \le i \le n$，都有 $(p_i \mathbin{\&} b_i) = b_i$（即 $b_i$ 是 $p_i$ 的二进制子集）。

**证明**：
- **必要性**：
  - 按位与操作只能将 $1$ 变为 $0$，不能将 $0$ 变为 $1$，因此条件 1 显然必要；
  - 既然 $a \ne b$，至少执行了一次操作，设某次（或最后一次）使用的排列为 $p$，操作后 $a_i$ 仍需包含 $b_i$ 的所有 $1$ 位，因此必然有 $(p_i \mathbin{\&} b_i) = b_i$，条件 2 必要。
- **充分性**：
  - 设 $p$ 是满足条件 2 的排列。只要当前仍有某个位置 $i$ 满足 $a_i \ne b_i$，我们就在排列 $p$ 中找到值恰好等于 $b_i$ 的位置 $j$（即 $p_j = b_i$）。
  - 交换 $p_i$ 与 $p_j$ 得到新排列 $p'$，并用 $p'$ 对 $a$ 执行一次操作：
    - 在位置 $i$ 上，$a_i \leftarrow a_i \mathbin{\&} p'_i = a_i \mathbin{\&} b_i = b_i$，位置 $i$ 被精确修正为 $b_i$；
    - 在位置 $j$ 上，由于原本有 $(p_j \mathbin{\&} b_j) = b_j$ 且 $p_j = b_i$、$(p_i \mathbin{\&} b_i) = b_i$，因此 $b_j \subseteq b_i \subseteq p_i = p'_j$，操作后 $a_j \mathbin{\&} p'_j$ 依然包含 $b_j$ 的所有 $1$ 位，不会破坏合法性；
    - 其余位置 $k \notin \{i, j\}$ 满足 $p'_k = p_k \supseteq b_k$，同样不会破坏合法性。
  - 重复至多 $n$ 次即可将所有位置修正为 $b$。

**如何判定条件 2**：
条件 2 等价于在二分图上寻找完美匹配：左侧为排列元素 $0, 1, \dots, n - 1$，右侧为 $b_1, \dots, b_n$，当且仅当 $v$ 是 $u$ 的二进制子集时 $u$ 可匹配 $v$。
直接建边边数过多，我们可以利用**超立方体 DAG（逐位消 $1$）**建立网络流模型：
- 建 $n$ 个点对应值 $0, 1, \dots, n - 1$；
- 从源点 $S$ 向每个 $u \in [0, n - 1]$ 连一条容量为 $1$ 的边；
- 从每个 $u \in [0, n - 1]$ 向汇点 $T$ 连一条容量为 $\text{cnt}[u]$（$u$ 在数组 $b$ 中出现的次数）的边；
- 对于每个 $u \in [0, n - 1]$ 以及 $u$ 二进制表示中为 $1$ 的每一位 $k$，连一条有向边 $u \to (u \oplus 2^k)$，容量为 $+\infty$。

跑 Dinic 最大流，判断最大流是否等于 $n$ 即可。

### 复杂度分析
- **时间复杂度**：点数为 $O(n)$，边数为 $O(n \log n)$，在单位容量（源汇边总容量为 $n$）的分层图上 Dinic 实际运行极快，最坏不超过 $O(n \sqrt{n} \log n)$。
- **空间复杂度**：$O(n \log n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Dinic {
    struct Edge {
        int to, cap, rev;
    };
    int n, s, t;
    vector<vector<Edge>> g;
    vector<int> level, ptr;

    Dinic(int n, int s, int t) : n(n), s(s), t(t), g(n), level(n), ptr(n) {}

    void addEdge(int u, int v, int cap) {
        g[u].push_back({v, cap, (int)g[v].size()});
        g[v].push_back({u, 0, (int)g[u].size() - 1});
    }

    bool bfs() {
        fill(level.begin(), level.end(), -1);
        queue<int> q;
        level[s] = 0;
        q.push(s);
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            for (const auto &e : g[u]) {
                if (e.cap > 0 && level[e.to] == -1) {
                    level[e.to] = level[u] + 1;
                    q.push(e.to);
                }
            }
        }
        return level[t] != -1;
    }

    int dfs(int u, int pushed) {
        if (pushed == 0 || u == t) return pushed;
        for (int &cid = ptr[u]; cid < (int)g[u].size(); cid++) {
            auto &e = g[u][cid];
            if (e.cap > 0 && level[e.to] == level[u] + 1) {
                int tr = dfs(e.to, min(pushed, e.cap));
                if (tr > 0) {
                    e.cap -= tr;
                    g[e.to][e.rev].cap += tr;
                    return tr;
                }
            }
        }
        return 0;
    }

    int maxFlow() {
        int flow = 0;
        while (bfs()) {
            fill(ptr.begin(), ptr.end(), 0);
            while (int pushed = dfs(s, 1e9)) {
                flow += pushed;
            }
        }
        return flow;
    }
};

void solve() {
    int n;
    cin >> n;
    vector<int> a(n), b(n);
    for (int i = 0; i < n; i++) cin >> a[i];
    for (int i = 0; i < n; i++) cin >> b[i];

    if (a == b) {
        cout << "Yes\n";
        return;
    }
    for (int i = 0; i < n; i++) {
        if ((a[i] & b[i]) != b[i]) {
            cout << "No\n";
            return;
        }
    }

    vector<int> cnt(n, 0);
    for (int x : b) cnt[x]++;

    int S = n, T = n + 1;
    Dinic dinic(n + 2, S, T);
    for (int u = 0; u < n; u++) {
        dinic.addEdge(S, u, 1);
        if (cnt[u] > 0) dinic.addEdge(u, T, cnt[u]);
        for (int k = 0; (1 << k) <= u; k++) {
            if (u & (1 << k)) {
                dinic.addEdge(u, u ^ (1 << k), n);
            }
        }
    }

    cout << (dinic.maxFlow() == n ? "Yes\n" : "No\n");
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}
```
