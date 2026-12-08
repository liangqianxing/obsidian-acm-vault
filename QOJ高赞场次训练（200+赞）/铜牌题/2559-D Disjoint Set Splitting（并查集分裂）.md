---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-D"
tier: "bronze"
topic: "并查集/离线思维"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-D. Disjoint Set Splitting（并查集分裂）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥉 铜牌题
- **核心考点**：并查集/离线思维

---

- **时间限制**：2.5 秒
- **内存限制**：1024 MiB

### 题意

给定一张包含 $n$ 个顶点和 $m$ 条边的无向图，顶点编号从 $0$ 开始：$0, 1, \dots, n - 1$。你需要处理 $q$ 个询问。每个询问给出一个顶点对 $(u, v)$，要求你从图中删除边 $(u, v)$；如果图中不存在这条边（例如 $u = v$，或该边已被删除），则什么也不做。每次询问后，输出当前图是否连通。

### 输入格式

输入包含多组测试数据。第一行包含一个整数 $t$（$1 \le t \le 5 \cdot 10^5$），表示测试数据组数。接下来是每组测试数据的描述。

每组测试数据的第一行包含三个整数 $n, m, q$（$2 \le n \le 10^6$，$1 \le m, q \le 10^6$），分别表示顶点数、边数和询问数。

接下来 $m$ 行，每行包含两个整数 $u_i, v_i$（$0 \le u_i, v_i < n$），表示顶点 $u_i$ 和 $v_i$ 之间的一条无向边。保证图中无自环、无重边。

接下来 $q$ 行描述询问。然而，询问参数 $u_j, v_j$ 并不是直接给出的，而是强制在线加密的：第 $j$ 行包含两个整数 $a_j, b_j$（$0 \le a_j, b_j < n$）。设第 $k$ 个询问的答案为 $c_k$（图连通时 $c_k = 1$，不连通时 $c_k = 0$），则 $u_j$ 和 $v_j$ 按如下公式生成：
$$u_j = \left(2^{j-2} c_1 + 2^{j-3} c_2 + \dots + 2^1 c_{j-2} + 2^0 c_{j-1} + a_j\right) \bmod n,$$
$$v_j = \left(3^{j-2} c_1 + 3^{j-3} c_2 + \dots + 3^1 c_{j-2} + 3^0 c_{j-1} + b_j\right) \bmod n.$$

保证所有测试数据中 $n$ 的总和、$m$ 的总和以及 $q$ 的总和均不超过 $10^6$。

### 输出格式

对于每组测试数据，输出 $q$ 行，每行一个整数 $c_1, \dots, c_q$，表示各个询问的答案。

### 样例

#### 样例输入
```text
2
3 1 2
0 1
0 0
0 1
4 4 4
0 1
1 2
2 3
0 3
0 1
1 3
0 0
2 3
```

#### 样例输出
```text
0
0
1
1
0
0
```

### 样例解释

- 第一组测试数据中，询问依次要求删除边 $(0, 0)$（不存在）和 $(0, 1)$。
- 第二组测试数据中，询问依次要求删除边 $(0, 1)$、$(2, 0)$（不存在）、$(3, 0)$ 和 $(0, 3)$（已在上一次操作中被删除）。

---

## 题解

### 核心思路

本题表面上是一个强制在线的动态图删边连通性问题，但注意到答案序列 $c_1, c_2, \dots, c_q \in \{0, 1\}$ 具有**单调性**：
- 由于只有删边操作，图一旦变得不连通，后续无论再删除什么边，图永远保持不连通。
- 因此，答案序列必然是一段前缀的 `1` 加上一段后缀的 `0`。

这带来了一个关键突破：
1. 首先检查初始图是否连通。若初始图本身就不连通，则所有询问的答案必然全为 `0`。
2. 若初始图连通，在图第一次变得不连通之前，所有历史答案 $c_1, c_2, \dots, c_{j-1}$ **全部都是 `1`**！
3. 至于图变得不连通**之后**的询问，无论解密出什么边，答案都已经确定为 `0`，我们根本不关心它们！

因此，我们可以**直接假设所有历史答案均为 `1`**，提前把所有 $q$ 个询问全部解密出来！
- 维护 $p_2 = \sum_{k=1}^{j-1} 2^{j-1-k} \bmod n$（递推式 $p_2 \leftarrow (2 p_2 + 1) \bmod n$）和 $p_3 = \sum_{k=1}^{j-1} 3^{j-1-k} \bmod n$（递推式 $p_3 \leftarrow (3 p_3 + 1) \bmod n$），即可 $O(1)$ 解密每个询问 $(u_j, v_j)$。
- 接下来问题变成完全离线的删边维护连通性：记录原图每条边最早被删除的时刻 `del_time`（若从未被删除，设为 $q + 1$）。
- 使用并查集**倒序加边**：先加入所有 `del_time == q + 1` 的边；若此时已连通，则全部 $q$ 个答案均为 `1`。否则从 $t = q$ 倒序遍历到 $1$，加入在时刻 $t$ 被删除的边，第一次使图连通的时刻 $t$ 就是图最早被删断的时刻——前 $t - 1$ 个询问答案为 `1`，第 $t$ 到第 $q$ 个询问答案为 `0`。

### 复杂度分析
- **时间复杂度**：$O((n + m + q) \log m)$，排序原图边并用二分查找对应询问边，并查集倒序合并为近似线性。
- **空间复杂度**：$O(n + m + q)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

struct DSU {
    vector<int> fa, sz;
    int comp;
    DSU(int n) : fa(n), sz(n, 1), comp(n) {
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
        --comp;
    }
};

void solve() {
    int n, m, q;
    cin >> n >> m >> q;

    vector<pair<int, int>> edges(m);
    DSU init_dsu(n);
    for (int i = 0; i < m; ++i) {
        int u, v;
        cin >> u >> v;
        if (u > v) swap(u, v);
        edges[i] = {u, v};
        init_dsu.unite(u, v);
    }

    vector<int> a(q), b(q);
    for (int i = 0; i < q; ++i) {
        cin >> a[i] >> b[i];
    }

    if (init_dsu.comp > 1) {
        for (int i = 0; i < q; ++i) cout << "0\n";
        return;
    }

    sort(edges.begin(), edges.end());
    vector<int> del_time(m, q + 1);
    vector<int> at_time(q + 1, -1);

    ll p2 = 0, p3 = 0;
    for (int i = 1; i <= q; ++i) {
        int u = (p2 + a[i - 1]) % n;
        int v = (p3 + b[i - 1]) % n;
        p2 = (p2 * 2 + 1) % n;
        p3 = (p3 * 3 + 1) % n;

        if (u == v) continue;
        if (u > v) swap(u, v);
        auto it = lower_bound(edges.begin(), edges.end(), make_pair(u, v));
        if (it != edges.end() && *it == make_pair(u, v)) {
            int id = static_cast<int>(it - edges.begin());
            if (del_time[id] == q + 1) {
                del_time[id] = i;
                at_time[i] = id;
            }
        }
    }

    DSU dsu(n);
    for (int i = 0; i < m; ++i) {
        if (del_time[i] == q + 1) {
            dsu.unite(edges[i].first, edges[i].second);
        }
    }

    int ones = q;
    if (dsu.comp > 1) {
        for (int t = q; t >= 1; --t) {
            if (at_time[t] != -1) {
                int id = at_time[t];
                dsu.unite(edges[id].first, edges[id].second);
            }
            if (dsu.comp == 1) {
                ones = t - 1;
                break;
            }
        }
    }

    for (int i = 1; i <= q; ++i) {
        cout << (i <= ones ? 1 : 0) << '\n';
    }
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

