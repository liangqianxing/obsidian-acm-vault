---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-K"
tier: "silver"
topic: "贪心/动态规划"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-K. Iridescent Universe 3

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥈 银牌题
- **核心考点**：贪心/动态规划

---

**时间限制**：4 秒

杯子宇宙（Universe of Cup）是小青鱼居住的地方。在这个宇宙最大的行星——彩虹地球（Rainbow-Earth）上，所有事物都被涂成了 $k$ 种颜色之一，颜色编号从 $1$ 到 $k$。小青鱼有 $n$ 件物品，第 $i$ 件物品的颜色为 $a_i$，价值为 $b_i$。

作为首席执行官，小青鱼正在为第 4 届 Universal Cup 总决赛的选手准备欢迎礼物。他热爱五彩斑斓的世界，因此希望恰好选出 $k$ 件物品，每种颜色恰好一件。

出于某种原因（也许是因为他喜欢这个词，或者只是不知道还能问你什么），小青鱼定义一次选择的**得分**为所有被选物品的无序对之间价值差的绝对值之和。形式化地，对于一个满足 $|S| = k$ 且 $\{a_i \mid i \in S\} = \{1, 2, \dots, k\}$ 的下标集合 $S \subseteq \{1, 2, \dots, n\}$，其得分为：

$$\sum_{\substack{i, j \in S \\ i < j}} |b_i - b_j|$$

请你求出可能的最大得分。

### 输入格式

- 第一行包含两个整数 $n$ 和 $k$（$1 \le n \le 2 \times 10^5$，$1 \le k \le \min(n, 2000)$），分别表示物品数量和颜色数量。
- 第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$1 \le a_i \le k$），其中 $a_i$ 表示第 $i$ 件物品的颜色。
- 第三行包含 $n$ 个整数 $b_1, b_2, \dots, b_n$（$0 \le b_i \le 10^9$），其中 $b_i$ 表示第 $i$ 件物品的价值。

保证 $1$ 到 $k$ 中的每个整数在数组 $a$ 中至少出现一次。

### 输出格式

输出一行一个整数，表示可能的最大得分。

### 样例

#### 样例输入 1

```text
4 2
1 1 2 2
0 2 1 3
```

#### 样例输出 1

```text
3
```

#### 样例输入 2

```text
6 3
1 2 1 3 2 3
1 7 9 4 2 6
```

#### 样例输出 2

```text
14
```

#### 样例输入 3

```text
8 4
1 1 2 2 3 3 4 4
0 1 0 1 0 1 0 1
```

#### 样例输出 3

```text
4
```

#### 样例解释

- 在第一组样例中，小青鱼可以选择下标 $1$ 和 $4$，得分为 $|0 - 3| = 3$。
- 在第二组样例中，选择下标 $3, 5, 4$ 得到价值 $9, 2, 4$，得分为 $|9 - 2| + |9 - 4| + |2 - 4| = 14$。
- 在第三组样例中，小青鱼可以从每种颜色中各选一件，得到价值 $0, 0, 1, 1$。四对价值不同的物品各贡献 $1$，因此最大得分为 $4$。

---

## 题解

### 核心思路

对每种颜色 $c \in \{1, \dots, k\}$，记该颜色物品价值的最小值和最大值为 $L_c, R_c$，选出的价值为 $x_c$。固定其余颜色的选择后，总得分关于 $x_c$ 是凸函数 $\sum_{d \ne c} |x_c - x_d| + \text{const}$，因此在闭区间 $[L_c, R_c]$ 上必在端点 $L_c$ 或 $R_c$ 取到最大值。由此可知，一定存在最优解满足 $\forall c, x_c \in \{L_c, R_c\}$。

将所有 $L_c, R_c$ 去重并升序排列为 $e_1 < e_2 < \dots < e_V$（$V \le 2k$），记相邻段长 $w_p = e_{p+1} - e_p$（$1 \le p < V$）。记 $c_p$ 为满足 $x_c \le e_p$ 的颜色个数，则跨过区间 $[e_p, e_{p+1}]$ 的无序对恰有 $c_p(k - c_p)$ 个，故总得分为：

$$\sum_{1 \le c < d \le k} |x_c - x_d| = \sum_{p=1}^{V-1} w_p c_p(k - c_p)$$

利用 $c_p(k - c_p) = (k - 1)c_p - c_p(c_p - 1)$ 以及 $\sum_{p=1}^{V-1} w_p c_p = \sum_{c=1}^k (e_V - x_c) = \sum_{c=1}^k (e_V - L_c) - \sum_{c=1}^k (x_c - L_c)$，总得分可改写为：

$$(k - 1)\sum_{c=1}^k (e_V - L_c) - \left(\sum_{c=1}^k (k - 1)(x_c - L_c) + \sum_{p=1}^{V-1} w_p c_p(c_p - 1)\right)$$

第一项为常数，最大化总得分等价于最小化括号内的代价。

**最小费用最大流建模**：
记 $e_{\ell_c} = L_c, e_{r_c} = R_c$。建立源点 $S = 0$，节点 $1 \dots V$，汇点 $T = V$：
- 对每个 $v \in \{1, \dots, V\}$，连边 $S \to v$，容量为满足 $\ell_c = v$ 的颜色数，费用 $0$；
- 对每种满足 $\ell_c < r_c$ 的颜色 $c$，连跨越边 $\ell_c \to r_c$，容量 $1$，费用 $(k - 1)(R_c - L_c)$（流 $1$ 表示选 $R_c$，流 $0$ 表示选 $L_c$）；
- 对每个 $p \in \{1, \dots, V - 1\}$，在 $p \to p + 1$ 间连容量为 $k$ 的凸费用边，第 $t$ 单位流量（$t = 1 \dots k$）费用为 $2(t - 1)w_p$，总费用恰为 $\sum_{t=1}^{f_p} 2(t - 1)w_p = w_p f_p(f_p - 1)$。

由流量守恒，总流量为 $k$ 时主链边 $p \to p + 1$ 上的流量 $f_p$ 恰好等于 $c_p$，且总费用恰好等于括号内的表达式。

**高效实现**：所有初始边权非负，初始势能全为 $0$。无需实际建 $k$ 条平行边，只需维护当前主链流量 $f_p$：残量网络中 $p \to p + 1$ 仅需保留一条费用为 $2 f_p w_p$ 的正向边（当 $f_p < k$），$p + 1 \to p$ 仅需保留一条费用为 $-2(f_p - 1)w_p$ 的反向边（当 $f_p > 0$）。使用基于 Johnson 势能的 Dijkstra 逐次增广 $k$ 次，每次在弹出 $T$ 时提前停止并按 $h(v) \leftarrow h(v) + \min(d(v), d(T))$ 更新势能即可。

### 复杂度分析
- **时间复杂度**：$O(n + k^2 \log k)$，共增广 $k$ 次，每次 Dijkstra 在 $O(k)$ 个点和 $O(k)$ 条有效边上运行。
- **空间复杂度**：$O(n + k)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const long long INF = (1LL << 62);

struct Edge {
    int to, rev, cap;
    long long cost;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k;
    cin >> n >> k;
    vector<int> a(n);
    vector<long long> b(n);
    for (int i = 0; i < n; ++i) cin >> a[i];
    for (int i = 0; i < n; ++i) cin >> b[i];

    vector<long long> L(k + 1, INF), R(k + 1, -INF);
    for (int i = 0; i < n; ++i) {
        int c = a[i];
        L[c] = min(L[c], b[i]);
        R[c] = max(R[c], b[i]);
    }

    vector<long long> vals;
    vals.reserve(2 * k);
    for (int c = 1; c <= k; ++c) {
        vals.push_back(L[c]);
        vals.push_back(R[c]);
    }
    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    int V = (int)vals.size();

    auto get_id = [&](long long x) {
        return (int)(lower_bound(vals.begin(), vals.end(), x) - vals.begin()) + 1;
    };

    int S = 0, T = V;
    vector<vector<Edge>> adj(V + 1);
    auto add_edge = [&](int u, int v, int cap, long long cost) {
        Edge e1{v, (int)adj[v].size(), cap, cost};
        Edge e2{u, (int)adj[u].size(), 0, -cost};
        adj[u].push_back(e1);
        adj[v].push_back(e2);
    };

    vector<int> cnt_l(V + 1, 0);
    long long base_sum = 0;
    long long eV = vals.back();
    for (int c = 1; c <= k; ++c) {
        int l = get_id(L[c]), r = get_id(R[c]);
        cnt_l[l]++;
        base_sum += (long long)(k - 1) * (eV - L[c]);
        if (l < r) {
            add_edge(l, r, 1, (long long)(k - 1) * (R[c] - L[c]));
        }
    }
    for (int v = 1; v <= V; ++v) {
        if (cnt_l[v] > 0) add_edge(S, v, cnt_l[v], 0);
    }

    vector<long long> w(V + 1, 0);
    for (int p = 1; p < V; ++p) w[p] = vals[p] - vals[p - 1];
    vector<int> f(V + 1, 0);

    vector<long long> h(V + 1, 0), dist(V + 1);
    vector<int> pv(V + 1), pe(V + 1); // pe >= 0: adj index; -2: chain fwd; -3: chain bwd
    long long min_cost = 0;

    using P = pair<long long, int>;
    for (int step = 0; step < k; ++step) {
        fill(dist.begin(), dist.end(), INF);
        priority_queue<P, vector<P>, greater<P>> pq;
        dist[S] = 0;
        pq.push({0, S});

        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();
            if (d != dist[u]) continue;
            if (u == T) break;

            for (int i = 0; i < (int)adj[u].size(); ++i) {
                const auto& e = adj[u][i];
                if (e.cap > 0) {
                    long long nd = d + e.cost + h[u] - h[e.to];
                    if (nd < dist[e.to]) {
                        dist[e.to] = nd;
                        pv[e.to] = u;
                        pe[e.to] = i;
                        pq.push({nd, e.to});
                    }
                }
            }
            if (u >= 1 && u < V && f[u] < k) {
                long long cost = 2LL * f[u] * w[u];
                long long nd = d + cost + h[u] - h[u + 1];
                if (nd < dist[u + 1]) {
                    dist[u + 1] = nd;
                    pv[u + 1] = u;
                    pe[u + 1] = -2;
                    pq.push({nd, u + 1});
                }
            }
            if (u >= 2 && u <= V && f[u - 1] > 0) {
                long long cost = -2LL * (f[u - 1] - 1) * w[u - 1];
                long long nd = d + cost + h[u] - h[u - 1];
                if (nd < dist[u - 1]) {
                    dist[u - 1] = nd;
                    pv[u - 1] = u;
                    pe[u - 1] = -3;
                    pq.push({nd, u - 1});
                }
            }
        }

        long long dT = dist[T];
        for (int v = 0; v <= V; ++v) {
            h[v] += min(dist[v], dT);
        }
        min_cost += h[T];

        for (int v = T; v != S; v = pv[v]) {
            int u = pv[v], idx = pe[v];
            if (idx >= 0) {
                adj[u][idx].cap -= 1;
                adj[v][adj[u][idx].rev].cap += 1;
            } else if (idx == -2) {
                f[u] += 1;
            } else {
                f[u - 1] -= 1;
            }
        }
    }

    cout << (base_sum - min_cost) << '\n';
    return 0;
}
```


