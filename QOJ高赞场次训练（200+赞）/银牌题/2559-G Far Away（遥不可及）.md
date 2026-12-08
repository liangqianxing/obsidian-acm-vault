---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-G"
tier: "silver"
topic: "图论/BFS性质"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-G. Far Away（遥不可及）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥈 银牌题
- **核心考点**：图论/BFS性质

---

- **时间限制**：3 秒
- **内存限制**：1024 MiB

### 题意

给定一张包含 $n$ 个顶点和 $m$ 条边的无向图。图中不含自环和重边，且不一定连通。顶点编号为 $1$ 到 $n$。

有 $q$ 个询问，每个询问给出一对顶点 $(x, y)$，你需要判断 $x$ 和 $y$ 之间的距离是否**严格大于** $20\,000$。

两个顶点之间的距离定义为它们之间最短路径所包含的边数。如果不存在连接它们的路径，则距离视为 $+\infty > 20\,000$。

### 输入格式

第一行包含三个整数 $n, m, q$（$1 \le n \le 10^5$，$0 \le m \le 3 \cdot 10^5$，$1 \le q \le 3 \cdot 10^5$）。

接下来 $m$ 行，每行包含两个整数 $u_i, v_i$（$1 \le u_i < v_i \le n$，保证没有重边），表示图中的一条无向边。

接下来 $q$ 行，每行包含两个整数 $x_i, y_i$（$1 \le x_i, y_i \le n$，$x_i$ 和 $y_i$ 可能相同），表示一个询问。

### 输出格式

输出 $q$ 行，每行输出 `YES` 或 `NO`，表示对应询问的答案。

### 样例

#### 样例输入
```text
10 5 10
1 2
1 7
3 10
4 10
5 6
3 3
5 6
5 2
10 6
9 4
6 6
1 7
10 1
10 5
8 7
```

#### 样例输出
```text
NO
NO
YES
YES
YES
NO
NO
YES
YES
YES
```

### 样例解释

在样例中，图中只有 $10$ 个顶点，因此相当于直接判断两个顶点是否位于不同的连通分量中。

---

## 题解

### 核心思路

本题要求判断无向图中两点间最短距离是否严格大于 $D = 20\,000$，而总顶点数 $n \le 10^5$。注意阈值 $D$ 相对于 $n$ 非常大（$D \ge \frac{n}{5}$），这非常适合使用**随机撒点 + BFS**。

1. **预处理连通分量**：
   用并查集求出每个点所属的连通分量及其大小 `comp_sz`：
   - 若 $x$ 和 $y$ 不在同一连通分量，距离为 $+\infty > D$，直接输出 `YES`。
   - 若 $x$ 和 $y$ 在同一连通分量且 `comp_sz <= D + 1`（即 $\le 20\,001$），由于简单路径长度不超过点数减 $1$，距离必然 $\le D$，直接输出 `NO`。

2. **对大连通分量随机撒点跑 BFS**：
   收集所有属于大小 $> D + 1$ 的连通分量的顶点，从中随机抽取 $K$ 个源点（如 $K = 200$）。对每个随机源点 $s$ 跑一次 BFS 求出到所有点的距离 `dist[u]`，然后遍历所有尚未确定为 `NO` 的询问 $(x, y)$：
   - 若 `dist[x] + dist[y] <= D`，由三角不等式必有 $\text{dist}(x, y) \le \text{dist}(s, x) + \text{dist}(s, y) \le D$，将其答案确定为 `NO`。
   - 所有 $K$ 轮结束后仍未触发的询问，输出 `YES`。

3. **正确性（错误率）分析**：
   - 若真实距离 $\text{dist}(x, y) > D$，由三角不等式永远不会误判为 `NO`。
   - 若真实距离 $L = \text{dist}(x, y) \le D$，记 $P$ 为 $x$ 到 $y$ 的一条最短路（含 $L + 1$ 个点），令 $r = \lfloor (D - L) / 2 \rfloor$。只要随机源点 $s$ 落在 $P$ 上任意一点的半径 $r$ 邻域 $U$ 内，就有：
     $$\text{dist}(s, x) + \text{dist}(s, y) \le L + 2r \le D$$
     由于所在连通分量大小 $> D + 1$，从 $P$ 向外扩展 $r$ 层至少覆盖 $L + 1 + r \ge \frac{D}{2} + 1 = 10\,001$ 个点，占全图点数比例至少为 $10\%$！
   - 因此，取 $K = 200$ 个随机源点时，单次询问漏判的概率不超过 $0.9^{200} \approx 7 \times 10^{-10}$，对 $3 \cdot 10^5$ 个询问的整体错误率极低，可以稳妥通过。

### 复杂度分析
- **时间复杂度**：$O(K(n + m + q))$，取 $K = 200$ 时总操作数在 $10^8$ 量级，且 BFS 与线性扫描常数极小。
- **空间复杂度**：$O(n + m + q)$（按轮次复用单个 `dist` 数组）。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct DSU {
    vector<int> fa, sz;
    DSU(int n) : fa(n + 1), sz(n + 1, 1) {
        iota(fa.begin(), fa.end(), 0);
    }
    int find(int x) {
        while (fa[x] != x) x = fa[x] = fa[fa[x]];
        return x;
    }
    void unite(int a, int b) {
        a = find(a);
        b = find(b);
        if (a == b) return;
        if (sz[a] < sz[b]) swap(a, b);
        fa[b] = a;
        sz[a] += sz[b];
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    const int D = 20000;
    const int K = 200;

    int n, m, q;
    cin >> n >> m >> q;

    vector<vector<int>> adj(n + 1);
    DSU dsu(n);
    for (int i = 0; i < m; ++i) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
        dsu.unite(u, v);
    }

    vector<int> qx(q), qy(q);
    vector<char> ans(q, 1); // 1 表示 YES (> D), 0 表示 NO (<= D)
    vector<int> pending;
    pending.reserve(q);

    for (int i = 0; i < q; ++i) {
        cin >> qx[i] >> qy[i];
        int rx = dsu.find(qx[i]);
        int ry = dsu.find(qy[i]);
        if (rx != ry) {
            ans[i] = 1;
        } else if (dsu.sz[rx] <= D + 1) {
            ans[i] = 0;
        } else {
            pending.push_back(i);
        }
    }

    if (!pending.empty()) {
        vector<int> big_nodes;
        big_nodes.reserve(n);
        for (int i = 1; i <= n; ++i) {
            if (dsu.sz[dsu.find(i)] > D + 1) {
                big_nodes.push_back(i);
            }
        }

        mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
        shuffle(big_nodes.begin(), big_nodes.end(), rng);
        int rounds = min(K, static_cast<int>(big_nodes.size()));

        vector<int> dist(n + 1);
        vector<int> que(n);

        for (int r = 0; r < rounds && !pending.empty(); ++r) {
            int s = big_nodes[r];
            fill(dist.begin(), dist.end(), -1);
            int head = 0, tail = 0;
            dist[s] = 0;
            que[tail++] = s;

            while (head < tail) {
                int u = que[head++];
                int du = dist[u] + 1;
                if (du > D) continue;
                for (int v : adj[u]) {
                    if (dist[v] == -1) {
                        dist[v] = du;
                        que[tail++] = v;
                    }
                }
            }

            vector<int> next_pending;
            next_pending.reserve(pending.size());
            for (int id : pending) {
                int dx = dist[qx[id]], dy = dist[qy[id]];
                if (dx != -1 && dy != -1 && dx + dy <= D) {
                    ans[id] = 0;
                } else {
                    next_pending.push_back(id);
                }
            }
            pending.swap(next_pending);
        }
    }

    for (int i = 0; i < q; ++i) {
        cout << (ans[i] ? "YES\n" : "NO\n");
    }

    return 0;
}
```

