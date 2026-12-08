---
contest: "3rd UCup S18: SEERC (+251)"
qoj_id: "1849-M"
tier: "gold"
topic: "二分答案 / 换根 DP / 树的直径"
url: "https://qoj.ac/contest/1849"
status: "todo"
---

# 1849-M. Enchanted Lawns Quest（魔法草坪探索）

- **来源**：3rd UCup S18: SEERC (+251)（[QOJ 原题场次](https://qoj.ac/contest/1849)）
- **分级**：🥇 金牌题
- **核心考点**：二分答案 / 换根 DP / 树的直径

---

- **时间限制**：2 秒
- **内存限制**：512 MB

### 题意

在遥远王国，史莱克和驴子在魔法森林中漫步，森林里有一张由魔法小径连接起来的魔法草坪网络。草坪之间由小径相连，每条小径都有一个魔法阻力值，决定了沿着该小径行走的困难程度。

任意两片草坪之间恰好存在一条路径，构成一棵树。在这个网络中，最艰难的路径（即树的**直径**）定义为任意两片草坪之间简单路径上阻力值之和的最大值。

像往常一样，驴子有了个主意：“史莱克，要是我们在这些小径上加点魔法怎么样？”史莱克总是乐于接受新挑战，便同意了，但他知道他们手头的魔法能量是有限的——总共恰好有 $w$ 单位。他们必须谨慎地将这些额外的魔法能量分配到各条小径上，在用完所有 $w$ 单位能量的前提下，使树的直径尽可能小。

设 $a_i$ 表示第 $i$ 条小径的初始阻力值，他们需要找到新的阻力值 $b_i$，满足：
- $b_i \ge a_i$；
- $\sum b_i = w + \sum a_i$；
- 每个 $b_i$ 都是整数（因为魔法只能以整数单位施加）；
- 调整后魔法草坪网络的直径（任意两片草坪之间最艰难的路径长度）达到最小。

你能帮他们求出分配魔法后最小的可能直径吗？

### 输入格式

第一行包含两个整数 $n$ 和 $w$，分别表示草坪的数量以及需要分配的魔法能量总量。

接下来 $n - 1$ 行，每行包含三个整数 $v_i, u_i, a_i$，表示草坪 $v_i$ 与草坪 $u_i$ 之间有一条初始魔法阻力值为 $a_i$ 的小径。

### 数据范围

- $2 \le n \le 2 \cdot 10^5$；
- $1 \le w \le 10^{12}$；
- $1 \le u_i, v_i \le n$；
- $1 \le a_i \le 10^7$；
- 所有小径构成一棵树。

### 输出格式

输出一个整数，表示分配 $w$ 单位魔法能量后，树所能达到的最小可能直径。

### 样例

#### 样例 1 输入

```
5 7
1 2 2
1 3 4
1 4 5
3 5 2
```

#### 样例 1 输出

```
14
```

#### 样例 2 输入

```
2 7
1 2 4
```

#### 样例 2 输出

```
11
```

### 样例解释

- 在第一个样例中，可以将 $7$ 单位魔法能量分配到各条边上使直径最小为 $14$（原题面附有示意图）。
- 在第二个样例中，只有一条边，必须将全部 $7$ 单位能量加到这条边上，直径为 $4 + 7 = 11$。

---

## 题解

### 核心思路

二分最终的最小直径 $X$，问题转化为判定：**是否存在非负整数边权增量分配方案，总增量之和 $\ge w$，且新树的直径 $\le X$**。

#### 1. 直径中心与叶边贪心性质
一棵树的直径 $\le X$，当且仅当树上存在一个点 $C$（可以在某个顶点上，也可以在某条边的内部），使得 $C$ 到树上所有顶点的距离都不超过 $X / 2$。

固定中心点 $C$ 后，考虑如何尽可能多地分配魔法能量而不使任何点到 $C$ 的距离超过 $X / 2$：
- **关键性质**：只需给**连接叶子的边**增加权值。因为若给某条非叶边增加 $d$，将这 $d$ 同时加到它远离 $C$ 一侧子树中的所有叶边上，不会使任何点到 $C$ 的距离变大，而消耗的能量总和乘以了子树叶子数（$\ge 1$），严格不劣。
- 特判 $n = 2$ 时，只有一条边，答案直接为 $a_1 + w$。当 $n \ge 3$ 时，不存在两端都是叶子的边。

#### 2. 枚举中心点所在的边
枚举中心点 $C$ 落在某条边 $e = (u, v)$ 上（边权为 $a_e$）。为了避免小数，将所有距离与边权统一乘以 $2$：
- 边 $e$ 的长度为 $L_e = 2 a_e$，半径上限为 $X$（即原 $X / 2$ 的两倍）。
- 设 $C$ 距离 $u$ 为 $y \in [0, L_e]$，则距离 $v$ 为 $L_e - y$。由于每条边增加的权值必须是整数（乘 $2$ 后为偶数），中心点 $C$ 到各顶点的距离在原图中需与 $X / 2$ 同奇偶（整数或半整数），因此乘 $2$ 后必须满足 **$y \equiv X \pmod 2$**。

对边 $e = (u, v)$，定义从 $u$ 出发不经过边 $e$ 所能到达的所有叶子集合（若 $u$ 本身度数为 $1$，则该集合仅含 $u$ 自身）：
- $cnt_u$：叶子数量；
- $mx_u$：到这些叶子的最大距离（已乘 $2$）；
- $sum_u$：到这些叶子的距离总和（已乘 $2$）。
对 $v$ 侧同理定义 $cnt_v, mx_v, sum_v$。

中心点 $C$ 合法要求原图中所有叶子到 $C$ 的距离不超过 $X$：
$$mx_u + y \le X, \qquad mx_v + (L_e - y) \le X, \qquad 0 \le y \le L_e,$$
即：
$$y \in [\max(0, mx_v + L_e - X), \; \min(L_e, X - mx_u)].$$
将区间左右端点向内调整至与 $X$ 同奇偶，记为 $[lo, hi]$。若 $lo > hi$ 则该边不可行。

当 $y$ 固定时，每个叶子最多可增加的边权（乘 $2$ 后）之和为：
$$F(y) = (X - y) \cdot cnt_u - sum_u + (X - L_e + y) \cdot cnt_v - sum_v.$$
这是一个关于 $y$ 的**一次函数**，其最大值必然在端点 $y = lo$ 或 $y = hi$ 处取得！只需检查 $\max(F(lo), F(hi)) \ge 2w$ 即可。

#### 3. 换根 DP 预处理
在二分开始前，通过一次自底向上 DFS + 一次自顶向下换根 DFS，即可在 $O(n)$ 时间内求出每条边两侧的 $(cnt, sum, mx)$。随后二分答案 $X$，每次 `check(X)` 只需 $O(n)$ 遍历所有 $n - 1$ 条边。

### 复杂度分析
- **时间复杂度**：$O(n \log(n \max a_i + w))$
- **空间复杂度**：$O(n)$

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using i128 = __int128_t;

struct Edge {
    int to;
    ll w; // 已乘 2
};

int n;
ll W;
vector<vector<Edge>> adj;
vector<int> deg;

// 子树内（向下）统计
vector<ll> sub_cnt, sub_sum, sub_mx;
// 子树外（向上，经由父边到达父节点一侧）统计
vector<ll> up_cnt, up_sum, up_mx;

struct EdgeInfo {
    ll L;
    ll cnt_u, sum_u, mx_u;
    ll cnt_v, sum_v, mx_v;
};
vector<EdgeInfo> edges;

void dfs1(int u, int p) {
    if (deg[u] == 1 && p != 0) {
        sub_cnt[u] = 1;
        sub_sum[u] = 0;
        sub_mx[u] = 0;
        return;
    }
    sub_cnt[u] = 0;
    sub_sum[u] = 0;
    sub_mx[u] = 0;
    for (auto [v, w] : adj[u]) {
        if (v == p) continue;
        dfs1(v, u);
        sub_cnt[u] += sub_cnt[v];
        sub_sum[u] += sub_sum[v] + sub_cnt[v] * w;
        sub_mx[u] = max(sub_mx[u], sub_mx[v] + w);
    }
}

void dfs2(int u, int p) {
    // 计算 u 的所有子节点中最大和次大的 (sub_mx[v] + w)
    ll mx1 = (p == 0 ? 0 : up_mx[u]), mx2 = -1;
    int mx1_from = p;
    ll tot_cnt = (p == 0 ? 0 : up_cnt[u]);
    ll tot_sum = (p == 0 ? 0 : up_sum[u]);

    for (auto [v, w] : adj[u]) {
        if (v == p) continue;
        tot_cnt += sub_cnt[v];
        tot_sum += sub_sum[v] + sub_cnt[v] * w;
        ll cand = sub_mx[v] + w;
        if (cand > mx1) {
            mx2 = mx1;
            mx1 = cand;
            mx1_from = v;
        } else if (cand > mx2) {
            mx2 = cand;
        }
    }

    for (auto [v, w] : adj[u]) {
        if (v == p) continue;
        // 边 (u, v)：u 侧为除 v 子树外的全部，v 侧为 v 子树
        ll cu = tot_cnt - sub_cnt[v];
        ll su = tot_sum - (sub_sum[v] + sub_cnt[v] * w);
        ll mu = (mx1_from == v ? max(0LL, mx2) : mx1);

        edges.push_back({w, cu, su, mu, sub_cnt[v], sub_sum[v], sub_mx[v]});

        up_cnt[v] = cu;
        up_sum[v] = su + cu * w;
        up_mx[v] = mu + w;
        dfs2(v, u);
    }
}

bool check(ll X) {
    i128 target = (i128)2 * W;
    for (const auto& e : edges) {
        ll lo = max(0LL, e.mx_v + e.L - X);
        ll hi = min(e.L, X - e.mx_u);
        if ((lo & 1) != (X & 1)) lo++;
        if ((hi & 1) != (X & 1)) hi--;
        if (lo > hi) continue;

        auto eval = [&](ll y) -> i128 {
            return (i128)(X - y) * e.cnt_u - e.sum_u +
                   (i128)(X - e.L + y) * e.cnt_v - e.sum_v;
        };
        if (max(eval(lo), eval(hi)) >= target) return true;
    }
    return false;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    if (!(cin >> n >> W)) return 0;
    adj.assign(n + 1, {});
    deg.assign(n + 1, 0);

    ll single_w = 0;
    for (int i = 0; i < n - 1; ++i) {
        int u, v;
        ll w;
        cin >> u >> v >> w;
        single_w = w;
        adj[u].push_back({v, w * 2});
        adj[v].push_back({u, w * 2});
        deg[u]++;
        deg[v]++;
    }

    if (n == 2) {
        cout << single_w + W << "\n";
        return 0;
    }

    int root = 1;
    while (deg[root] == 1) root++;

    sub_cnt.assign(n + 1, 0);
    sub_sum.assign(n + 1, 0);
    sub_mx.assign(n + 1, 0);
    up_cnt.assign(n + 1, 0);
    up_sum.assign(n + 1, 0);
    up_mx.assign(n + 1, 0);

    dfs1(root, 0);
    dfs2(root, 0);

    ll lo = 0, hi = (ll)3e12;
    while (lo < hi) {
        ll mid = lo + (hi - lo) / 2;
        if (check(mid)) hi = mid;
        else lo = mid + 1;
    }
    cout << lo << "\n";
    return 0;
}
```
