---
contest: "3rd UCup S29: Metropolis (+208)"
qoj_id: "1913-K"
tier: "gold"
topic: "二分图最大权匹配 / 费用流 / 贪心剪枝 / 优先队列"
url: "https://qoj.ac/contest/1913"
status: "todo"
---

# 1913-K. 暗夜骑士 (Knights of Night)

- **来源**：3rd UCup S29: Metropolis (+208)（[QOJ 原题场次](https://qoj.ac/contest/1913)）
- **分级**：🥇 金牌题
- **核心考点**：二分图最大权匹配 / 费用流 / 贪心剪枝 / 优先队列

---

- **输入文件**：标准输入
- **输出文件**：标准输出
- **时间限制**：7 秒
- **内存限制**：1024 MB

### 题意

在幻梦的第十六夜，骑士们聚集在一起，准备展开一场对决。

有两组骑士即将交战，每组各有 $n$ 名骑士。第一组第 $i$ 名骑士的实力为 $a_i$，第二组第 $j$ 名骑士的实力为 $b_j$。

你的任务是安排今晚骑士之间的对决。每场对决由两组各派一名骑士参加，且每名骑士最多参加一场对决。对决的胜负并不重要——真正重要的是对决有多么疯狂（lunatic）。

一场对决的**疯狂度（lunaticus）**定义为参赛两名骑士实力之和。然而，这里有一个特殊条件：如果一场对决的疯狂度达到 $998244353$，它会发生溢出并归零。具体来说，第一组第 $i$ 名骑士与第二组第 $j$ 名骑士之间对决的疯狂度为 $(a_i + b_j) \bmod 998244353$。

该特殊条件仅适用于单场对决的疯狂度。在计算多场对决的疯狂度总和时，总和可以超过 $998244353$（不取模）。

由于对决的场数尚未确定，你想对每个整数 $x \in [1, k]$，计算今晚恰好举办 $x$ 场对决时，疯狂度总和的最大可能值。此外，有 $m$ 对特定的对决是被禁止安排的。请在避开这 $m$ 条限制的前提下，最大化疯狂度总和。

### 输入格式

第一行包含三个整数 $n, m, k$（$1 \le n \le 10^5$，$0 \le m \le 3 \times 10^5$，$1 \le k \le \min(n, 200)$），分别表示每组骑士的数量、禁止安排的对决对数以及需要回答的询问数量。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$0 \le a_i < 998244353$），表示第一组骑士的实力。

第三行包含 $n$ 个整数 $b_1, b_2, \dots, b_n$（$0 \le b_i < 998244353$），表示第二组骑士的实力。

接下来 $m$ 行，第 $i$ 行包含两个整数 $u_i, v_i$（$1 \le u_i, v_i \le n$），表示不能安排第一组第 $u_i$ 名骑士与第二组第 $v_i$ 名骑士进行对决。保证所有给定的禁止对互不相同。

### 输出格式

输出一行 $k$ 个整数，第 $i$ 个数表示恰好举办 $i$ 场对决时疯狂度总和的最大可能值。如果无法安排恰好 $i$ 场对决，则第 $i$ 个数输出 `-1`。

### 样例

#### 样例输入 1
```
3 4 3
10 998244352 5
998244352 8 6
1 2
1 3
2 2
3 3
```

#### 样例输出 1
```
998244351 998244364 27
```

#### 样例输入 2
```
6 10 5
749208241 448597025 773867529 808779198 554621438 19807774
281439035 850615248 796547348 327547103 765641981 702406342
1 4
5 3
3 4
2 1
5 6
4 3
6 2
6 3
2 6
2 4
```

#### 样例输出 2
```
882168541 1667618296 2328768389 2900938913 3354309143
```

#### 样例输入 3
```
1 1 1
0
0
1 1
```

#### 样例输出 3
```
-1
```

---

## 题解

### 核心思路

本题要求在去掉 $m$ 条边的完全二分图（左右各 $n \le 10^5$ 个点，边权 $w(u, v) = (a_u + b_v) \bmod P$，$P = 998244353$）中，对每个 $x \in [1, k]$（$k \le 200$）求大小恰好为 $x$ 的最大权匹配。

由于 $k$ 很小，核心突破口是将 $O(n^2)$ 条边**无损剪枝到 $O(k^2)$ 条有效边**，再直接跑最小费用最大流（SSP）：

#### 1. 两个无损剪枝定理
- **定理 1（极大贪心匹配核化）**：
  将所有合法边按权值从大到小扫描，贪心选出一个大小尽量大、但不超过 $2k - 1$ 的匹配 $M_0$。设 $M_0$ 涉及的左、右端点集合分别为 $L_0, R_0$（$|L_0| = |R_0| \le 2k - 1$）。
  则对于任意大小 $x \le k$ 的最大权匹配 $M^*$，**不需要使用任何两端点都不在 $L_0 \cup R_0$ 中的边**。
  *证明*：若 $e = (u, v) \in M^*$ 满足 $u \notin L_0$ 且 $v \notin R_0$，则由贪心选边过程可知，$|M_0|$ 必已达到 $2k - 1$，且 $w(e) \le \min_{e' \in M_0} w(e')$。由于 $M^* \setminus \{e\}$ 至多有 $k - 1$ 条边，至多覆盖 $2k - 2$ 个端点，从而至多与 $M_0$ 中 $2k - 2$ 条边有公共端点；因此 $M_0$ 中必存在至少一条边 $e' = (u', v')$ 其两端点均未被 $M^*$ 匹配，将 $e$ 替换为 $e'$ 权值不减。

- **定理 2（单点前 $k$ 大出边剪枝）**：
  对于任意点 $u \in L_0$（或 $v \in R_0$），只需保留与其相连的**权值最大的 $k$ 条合法出边**。
  *证明*：若 $M^*$ 使用了 $u$ 的某条不在前 $k$ 大之列的边 $(u, v)$，因为 $M^* \setminus \{(u, v)\}$ 至多匹配了 $k - 1$ 个右部点，由抽屉原理，$u$ 的前 $k$ 大出边中必有至少一条的右端点未被匹配，替换后权值不减。

综上，我们只需保留：每个 $u \in L_0$ 的前 $k$ 大合法出边，以及每个 $v \in R_0$ 的前 $k$ 大合法出边，总有效边数不超过 $2(2k - 1)k < 4k^2$ 条！

#### 2. 高效找出 $M_0$ 与前 $k$ 大出边
将 $a$ 和 $b$ 分别升序排序。对于固定的 $a_u$，$(a_u + b_v) \bmod P$ 在排序后的 $b$ 数组中，从满足 $b_v < P - a_u$ 的最大下标开始，沿数组下标**循环递减**（$0$ 的前一个是 $n - 1$）恰好是**单调不增**的。
- **求 $M_0$**：维护一个大根堆，每个未匹配的左部点 $u$ 维护一个在 $b$ 环上逆时针移动的指针，并用**并查集**在环上跳过已被匹配的右部点（跳过禁止边全局至多 $m$ 次）。每次弹出堆顶 $(w, u, v)$，若 $v$ 未匹配则将 $(u, v)$ 加入 $M_0$ 并在并查集中删除 $v$，直到 $|M_0| = 2k - 1$ 或堆空。
- **求前 $k$ 大出边**：对每个 $u \in L_0$，从其起始位置逆时针扫过 $b$ 环，跳过禁止边取前 $k$ 条；对每个 $v \in R_0$ 对称地在 $a$ 环上取前 $k$ 条。

#### 3. 费用流求解
将保留下来的至多 $O(k^2)$ 条边离散化端点后建图，使用 **Dijkstra + Johnson 势能（SSP）** 增广 $k$ 次，第 $x$ 次增广后的总费用即为恰好举办 $x$ 场对决的最大疯狂度总和（若无法增广则输出 `-1`）。

### 复杂度分析
- **时间复杂度**：排序与堆求 $M_0$ 耗时 $O((n + m) \log n)$，提取 $O(k^2)$ 条候选边耗时 $O(k^2 + m)$，在 $O(k^2)$ 条边上跑 $k$ 次 Dijkstra 增广耗时 $O(k^3 \log k)$，总时间复杂度 $O((n + m) \log n + k^3 \log k)$。
- **空间复杂度**：$O(n + m + k^2)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const ll MOD = 998244353;
const ll INF = (1LL << 60);

struct DSU {
    vector<int> p;
    DSU(int n = 0) : p(n) { iota(p.begin(), p.end(), 0); }
    int find(int x) { return p[x] == x ? x : p[x] = find(p[x]); }
};

struct Edge {
    int to, rev, cap;
    ll cost;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m, k;
    if (!(cin >> n >> m >> k)) return 0;

    vector<pair<ll, int>> sa(n), sb(n);
    for (int i = 0; i < n; ++i) {
        cin >> sa[i].first;
        sa[i].second = i;
    }
    for (int i = 0; i < n; ++i) {
        cin >> sb[i].first;
        sb[i].second = i;
    }
    sort(sa.begin(), sa.end());
    sort(sb.begin(), sb.end());

    vector<int> posA(n), posB(n);
    vector<ll> a(n), b(n);
    for (int i = 0; i < n; ++i) {
        a[i] = sa[i].first;
        posA[sa[i].second] = i;
    }
    for (int i = 0; i < n; ++i) {
        b[i] = sb[i].first;
        posB[sb[i].second] = i;
    }

    vector<vector<int>> banL(n), banR(n);
    for (int i = 0; i < m; ++i) {
        int u, v;
        cin >> u >> v;
        --u; --v;
        u = posA[u];
        v = posB[v];
        banL[u].push_back(v);
        banR[v].push_back(u);
    }
    for (int i = 0; i < n; ++i) {
        sort(banL[i].begin(), banL[i].end());
        sort(banR[i].begin(), banR[i].end());
    }

    auto is_ban = [&](int u, int v) {
        return binary_search(banL[u].begin(), banL[u].end(), v);
    };
    auto weight = [&](int u, int v) -> ll {
        ll s = a[u] + b[v];
        return s >= MOD ? s - MOD : s;
    };

    // 每个左部点 u 在 b 环上的最大权值起始下标
    vector<int> startL(n), curL(n), remL(n, n);
    for (int u = 0; u < n; ++u) {
        int idx = int(lower_bound(b.begin(), b.end(), MOD - a[u]) - b.begin()) - 1;
        if (idx < 0) idx = n - 1;
        startL[u] = curL[u] = idx;
    }

    // 1. 贪心求大小 <= 2k - 1 的最大权极大匹配 M0
    DSU dsu(n);
    vector<char> usedR(n, 0);
    int aliveR = n;

    auto next_valid_R = [&](int u) -> int {
        while (remL[u] > 0 && aliveR > 0) {
            int v = dsu.find(curL[u]);
            if (usedR[v]) break;
            int step = (curL[u] - v + n) % n;
            if (step >= remL[u]) {
                remL[u] = 0;
                break;
            }
            remL[u] -= step + 1;
            curL[u] = (v == 0 ? n - 1 : v - 1);
            if (!is_ban(u, v)) return v;
        }
        return -1;
    };

    priority_queue<tuple<ll, int, int>> pq;
    for (int u = 0; u < n; ++u) {
        int v = next_valid_R(u);
        if (v != -1) pq.push({weight(u, v), u, v});
    }

    vector<int> L0, R0;
    int limitM = min(n, 2 * k - 1);
    while (!pq.empty() && (int)L0.size() < limitM) {
        auto [w, u, v] = pq.top();
        pq.pop();
        if (usedR[v]) {
            int nv = next_valid_R(u);
            if (nv != -1) pq.push({weight(u, nv), u, nv});
            continue;
        }
        usedR[v] = 1;
        --aliveR;
        dsu.p[v] = dsu.find(v == 0 ? n - 1 : v - 1);
        L0.push_back(u);
        R0.push_back(v);
    }

    // 2. 提取候选边：L0 中每个点的前 k 大合法出边，R0 中每个点的前 k 大合法出边
    vector<pair<int, int>> cand;
    cand.reserve(4LL * k * k);

    for (int u : L0) {
        int v = startL[u], got = 0;
        for (int step = 0; step < n && got < k; ++step) {
            if (!is_ban(u, v)) {
                cand.push_back({u, v});
                ++got;
            }
            v = (v == 0 ? n - 1 : v - 1);
        }
    }
    for (int v : R0) {
        int u = int(lower_bound(a.begin(), a.end(), MOD - b[v]) - a.begin()) - 1;
        if (u < 0) u = n - 1;
        int got = 0;
        for (int step = 0; step < n && got < k; ++step) {
            if (!binary_search(banR[v].begin(), banR[v].end(), u)) {
                cand.push_back({u, v});
                ++got;
            }
            u = (u == 0 ? n - 1 : u - 1);
        }
    }

    sort(cand.begin(), cand.end());
    cand.erase(unique(cand.begin(), cand.end()), cand.end());

    // 3. 离散化有效点并建费用流图（求最大权匹配 -> 边权取负，并用初始势能消除负权）
    vector<int> lnodes, rnodes;
    for (auto [u, v] : cand) {
        lnodes.push_back(u);
        rnodes.push_back(v);
    }
    sort(lnodes.begin(), lnodes.end());
    lnodes.erase(unique(lnodes.begin(), lnodes.end()), lnodes.end());
    sort(rnodes.begin(), rnodes.end());
    rnodes.erase(unique(rnodes.begin(), rnodes.end()), rnodes.end());

    int NL = lnodes.size(), NR = rnodes.size();
    int S = 0, T = NL + NR + 1;
    vector<vector<Edge>> G(T + 1);
    auto add_edge = [&](int u, int v, int cap, ll cost) {
        G[u].push_back({v, (int)G[v].size(), cap, cost});
        G[v].push_back({u, (int)G[u].size() - 1, 0, -cost});
    };

    for (int i = 0; i < NL; ++i) add_edge(S, 1 + i, 1, 0);
    for (int j = 0; j < NR; ++j) add_edge(1 + NL + j, T, 1, 0);

    // 将边权转为非负代价：cost = (MOD - 1) - weight(u, v) >= 0，省去 SPFA 初始化势能
    for (auto [u, v] : cand) {
        int ui = int(lower_bound(lnodes.begin(), lnodes.end(), u) - lnodes.begin());
        int vi = int(lower_bound(rnodes.begin(), rnodes.end(), v) - rnodes.begin());
        add_edge(1 + ui, 1 + NL + vi, 1, (MOD - 1) - weight(u, v));
    }

    vector<ll> pot(T + 1, 0), dist(T + 1);
    vector<int> pv(T + 1), pe(T + 1);
    ll total_cost = 0;

    for (int step = 1; step <= k; ++step) {
        fill(dist.begin(), dist.end(), INF);
        dist[S] = 0;
        priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<>> dpq;
        dpq.push({0, S});
        while (!dpq.empty()) {
            auto [d, u] = dpq.top();
            dpq.pop();
            if (d != dist[u]) continue;
            for (int i = 0; i < (int)G[u].size(); ++i) {
                const auto& e = G[u][i];
                if (e.cap > 0) {
                    ll nd = d + e.cost + pot[u] - pot[e.to];
                    if (nd < dist[e.to]) {
                        dist[e.to] = nd;
                        pv[e.to] = u;
                        pe[e.to] = i;
                        dpq.push({nd, e.to});
                    }
                }
            }
        }
        if (dist[T] == INF) {
            for (int r = step; r <= k; ++r) {
                cout << -1 << (r == k ? '\n' : ' ');
            }
            break;
        }
        for (int i = 0; i <= T; ++i) {
            if (dist[i] < INF) pot[i] += dist[i];
        }
        total_cost += pot[T];
        for (int v = T; v != S; v = pv[v]) {
            auto& e = G[pv[v]][pe[v]];
            e.cap -= 1;
            G[v][e.rev].cap += 1;
        }
        ll ans = (ll)step * (MOD - 1) - total_cost;
        cout << ans << (step == k ? '\n' : ' ');
    }
    return 0;
}
```
