---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-L"
tier: "bronze"
topic: "最短路/最小生成树"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-L. 机器人朋友 2（Bot Friends 2）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥉 铜牌题
- **核心考点**：最短路/最小生成树

---

- **时间限制**：3 秒
- **内存限制**：1024 MB

### 题意

小青鱼正在一张地图上指挥你最喜欢的机器人朋友们。地图可以表示为一个包含 $n$ 个顶点和 $m$ 条边的连通无向图。顶点编号为 $1$ 到 $n$，第 $i$ 个顶点的点权为 $a_i$；边编号为 $1$ 到 $m$，第 $i$ 条边的边权为 $w_i$。

初始时共有 $n$ 个机器人，每个顶点上各有一个：第 $i$ 个机器人位于顶点 $i$。每天，小青鱼可以进行任意次以下操作：
- 选择一个当前位于顶点 $u$ 的机器人 $x$，以及一条与 $u$ 相连的边 $(u, v)$（边权为 $w$），将该机器人从 $u$ 移动到 $v$。该操作花费 $w$ 美元。
- 选择两个当前位于同一个顶点 $u$ 的机器人 $x$ 和 $y$，将它们合并为一个机器人。该操作花费 $a_u$ 美元。

小青鱼很想让你开心，但是……好吧，你只爱一个机器人。因此，小青鱼必须将所有机器人合并成**一个**机器人。请帮他求出达成这一目标所需的最小总花费！

### 输入格式

每个测试文件包含多组测试数据。第一行包含一个整数 $T$（$T \ge 1$），表示测试数据组数。对于每组测试数据：

第一行包含两个整数 $n$ 和 $m$（$n \ge 1$），分别表示顶点数和边数。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$1 \le a_i \le 10^{12}$），表示每个顶点的点权。

接下来 $m$ 行描述所有边。第 $i$ 行包含三个整数 $u_i, v_i, w_i$（$1 \le u_i, v_i \le n$，$1 \le w_i \le 10^9$，$u_i \ne v_i$），表示一条连接顶点 $u_i$ 和 $v_i$、边权为 $w_i$ 的无向边。

保证图是连通的，但两个顶点之间可能存在重边。

保证所有测试数据中 $n$ 的总和不超过 $5 \times 10^5$，$m$ 的总和不超过 $10^6$。

### 输出格式

对于每组测试数据，输出一行一个整数，表示将所有机器人合并为一个机器人所需的最小总花费。

可以证明，在本题的数据范围内一定存在合法方案。

### 样例

#### 样例输入
```
3
4 4
2 3 7 1
1 2 3
1 3 1
2 3 2
3 4 2
5 4
100000 100000 100000 100000 1
1 2 10
2 3 100
3 4 1000
4 5 10000
1 0
1000000000
```

#### 样例输出
```
12
43214
0
```

---

## 题解

### 核心思路

将所有机器人的合并过程抽象为一棵有根树：设最终剩下的机器人位于根 $r$。通过调整法可以证明，总存在一种最优方案，使得不存在某个点 $z$ 自己的机器人已经离开、但仍有其他两个机器人在 $z$ 处合并（否则可让 $z$ 留在原地参与合并，再让合体后的机器人沿原路径离开，总花费不增）。

因此，最优方案等价于选定一棵以 $r$ 为根的生成树 $T$，每个非根节点 $u$ 的机器人直接沿最短路移动到其父节点 $p_u$ 处合并，花费 $\operatorname{dis}(u, p_u) + a_{p_u}$。总花费为：
$$\sum_{(u, v) \in T} \operatorname{dis}(u, v) + \sum_{u \ne r} (\deg_T(u) - 1) a_u + \deg_T(r) a_r$$
将其改写为每条边 $(u, v)$ 的新边权 $W(u, v) = a_u + a_v + \operatorname{dis}(u, v)$ 的和：
$$\sum_{(u, v) \in T} \big(a_u + a_v + \operatorname{dis}(u, v)\big) = \sum_{(u, v) \in T} \operatorname{dis}(u, v) + \sum_{u=1}^{n} \deg_T(u) \cdot a_u$$
对比两式可知，最优总花费恰好等于：
$$\operatorname{MST}(W) - \sum_{i=1}^{n} a_i + \min_{1 \le i \le n} a_i$$
其中 $\operatorname{MST}(W)$ 是以 $W(u, v) = a_u + a_v + \operatorname{dis}(u, v)$ 为边权的完全图的最小生成树权值。

直接建完全图边数为 $O(n^2)$，不可接受。我们采用经典的**多源 Dijkstra + Kruskal** 技巧：
1. 以所有点 $1 \dots n$ 为源点跑一次多源 Dijkstra：初始时 `dist[u] = a[u]`，`bel[u] = u`（表示使 `a[x] + dis(u, x)` 最小的源点 $x$）。
2. 生成候选边集：
   - 对每个点 $u$，若 `bel[u] != u`，连接边 `(u, bel[u])`，权值为 `a[u] + dist[u]`（即 $a_u + a_{\text{bel}[u]} + \operatorname{dis}(u, \text{bel}[u])$）。
   - 对原图每条边 `(u, v, w)`，若 `bel[u] != bel[v]`，连接边 `(bel[u], bel[v])`，权值为 `dist[u] + dist[v] + w`。
3. 在这至多 $n + m$ 条候选边上跑 Kruskal 求最小生成树即可。可以证明，完全图 MST 的所有边均被上述候选边集所覆盖（反证法：若某最短路径跨越多个 Voronoi 区域，拆分后的相邻区域边权严格更小）。

最后将 MST 权值减去 $\sum a_i$ 再加上 $\min a_i$ 即为答案（注意 $n = 1$ 时答案为 $0$）。

### 复杂度分析
- **时间复杂度**：$O((n + m) \log(n + m))$，多源 Dijkstra 与 Kruskal 排序均为对数线性。
- **空间复杂度**：$O(n + m)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

struct DSU {
    vector<int> p;
    DSU(int n) : p(n + 1) { iota(p.begin(), p.end(), 0); }
    int find(int x) { return p[x] == x ? x : p[x] = find(p[x]); }
    bool unite(int x, int y) {
        x = find(x); y = find(y);
        if (x == y) return false;
        p[x] = y;
        return true;
    }
};

struct Edge {
    int u, v;
    ll w;
    bool operator<(const Edge& o) const { return w < o.w; }
};

void solve() {
    int n, m;
    cin >> n >> m;
    vector<ll> a(n + 1);
    ll sum_a = 0, min_a = LLONG_MAX;
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        sum_a += a[i];
        min_a = min(min_a, a[i]);
    }

    vector<vector<pair<int, ll>>> adj(n + 1);
    vector<tuple<int, int, ll>> raw_edges;
    raw_edges.reserve(m);
    for (int i = 0; i < m; i++) {
        int u, v;
        ll w;
        cin >> u >> v >> w;
        adj[u].emplace_back(v, w);
        adj[v].emplace_back(u, w);
        raw_edges.emplace_back(u, v, w);
    }

    if (n == 1) {
        cout << 0 << '\n';
        return;
    }

    // 多源 Dijkstra
    vector<ll> dist(n + 1);
    vector<int> bel(n + 1);
    priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<>> pq;
    for (int i = 1; i <= n; i++) {
        dist[i] = a[i];
        bel[i] = i;
        pq.emplace(dist[i], i);
    }
    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        if (d > dist[u]) continue;
        for (auto &[v, w] : adj[u]) {
            if (d + w < dist[v]) {
                dist[v] = d + w;
                bel[v] = bel[u];
                pq.emplace(dist[v], v);
            }
        }
    }

    // 构造候选边集
    vector<Edge> edges;
    edges.reserve(n + m);
    for (int i = 1; i <= n; i++) {
        if (bel[i] != i) {
            edges.push_back({i, bel[i], a[i] + dist[i]});
        }
    }
    for (auto &[u, v, w] : raw_edges) {
        if (bel[u] != bel[v]) {
            edges.push_back({bel[u], bel[v], dist[u] + dist[v] + w});
        }
    }

    sort(edges.begin(), edges.end());
    DSU dsu(n);
    ll mst = 0;
    for (auto &e : edges) {
        if (dsu.unite(e.u, e.v)) {
            mst += e.w;
        }
    }

    cout << mst - sum_a + min_a << '\n';
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while (T--) solve();
    return 0;
}
```


