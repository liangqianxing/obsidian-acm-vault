---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-E"
tier: "silver"
topic: "树形DP/换根DP"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-E. 切断通信 (Disrupting Communications)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥈 银牌题
- **核心考点**：树形DP/换根DP

---

- **时间限制**：2 seconds
- **内存限制**：1024 megabytes

### 题目描述

敌人在多个地点建立了通信哨所，这些哨所可以表示为网络中的节点和边。该网络构成一棵树——一种连通且无环的图。作为通信工程专家，你的任务是切断他们的通信。

每次通信沿着树上两个节点之间的简单路径进行。你可以选择这棵树的一个子图，并破坏该子图中的每一个节点。如果通信路径包含至少一个被破坏的节点，则该通信被成功切断。你选择的子图必须由原树的节点子集和边子集组成，并且必须是连通的，也就是说它本身也是一棵树。

该通信网络由 $n$ 个节点组成，编号为 $1$ 到 $n$。你的任务是回答 $q$ 个独立的询问。对于每个询问，给定两个节点 $u_i$ 和 $v_i$，你需要计算有多少种不同的子图可供选择，从而切断这两个节点之间的通信。由于数量可能非常大，请输出答案对 $998244353$ 取模的结果。可能出现 $u_i = v_i$ 的情况，这表示节点内部的通信，你也可以通过选择包含该节点的子图来切断它。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。

每个测试用例的第一行包含两个整数 $n$（$2 \le n \le 10^5$）和 $q$（$1 \le q \le 10^5$），分别表示节点数量和询问数量。

第二行包含 $n - 1$ 个整数 $p_2, p_3, \dots, p_n$（$1 \le p_i < i$），表示节点 $i$ 和 $p_i$ 之间有一条边相连。

接下来的 $q$ 行，每行包含两个整数 $u_i, v_i$（$1 \le u_i, v_i \le n$），表示第 $i$ 个询问。

保证所有测试用例的 $n$ 之和与 $q$ 之和分别不超过 $3 \cdot 10^5$。

### 输出格式

对于每个测试用例，输出 $q$ 行，每行包含对应询问的结果对 $998244353$ 取模后的值。

### 样例

**输入**
```
2
3 2
1 1
2 3
1 2
5 3
1 1 2 2
4 5
2 4
2 3
```

**输出**
```
6
5
14
13
15
```

### 样例解释

在样例的第一个测试用例中，总共可以选择 $6$ 个连通子图。对于第一个询问，所有 $6$ 个子图都能切断通信。对于第二个询问，有 $5$ 个子图能切断通信；唯一的例外是仅由节点 $3$ 组成的子图。

---

## 题解

### 核心思路

以 $1$ 为根建立有根树。任意一个非空连通子图 $S$ 在有根树中都有一个**唯一的深度最小的节点**（称为 $S$ 的最高点 $r$）。

记 $f[x]$ 表示以 $x$ 为最高点（即所有节点都在 $x$ 的子树内且包含 $x$）的连通子图个数，由树形 DP 可得：
$$f[x] = \prod_{y \in \text{son}(x)} (f[y] + 1)$$

对于一次询问 $(u, v)$，设 $w = \text{LCA}(u, v)$，路径为 $P(u, v)$。考虑所有与 $P(u, v)$ 有交集的连通子图 $S$，按其最高点 $r$ 的位置分类：
1. **$r \in P(u, v)$**：此时 $S$ 必然包含 $r \in P(u, v)$，一定与路径相交。这部分贡献为：
   $$\sum_{x \in P(u, v)} f[x]$$
2. **$r \notin P(u, v)$**：若 $S$ 与 $P(u, v)$ 相交于某点 $z$，由于 $r$ 是 $z$ 的祖先且 $r \notin P(u, v)$，则 $r$ 必然是 $w$ 的**真祖先**；又因为 $S$ 连通，所以 $S$ 必然包含 $w$。反之，任何包含 $w$ 且最高点为 $w$ 的真祖先的连通子图都一定与路径相交。

记 $up[x]$ 表示在 $x$ 的父节点方向（即去掉 $x$ 的子树后）包含 $fa[x]$ 的非空连通子图个数（规定 $up[1] = 0$）。那么第 2 类连通子图的个数恰好为：
$$g[w] = f[w] \cdot up[w]$$

如何求 $up[x]$？使用**换根 DP**：对于 $x$ 的子节点 $y$，在 $y$ 的父节点方向包含 $x$ 的非空连通子图，由“$x$ 向上选或不选”与“$x$ 的其他子节点选或不选”组合而成：
$$up[y] = (up[x] + 1) \cdot \prod_{z \in \text{son}(x),\ z \ne y} (f[z] + 1)$$
注意 $f[z] + 1$ 在模 $998244353$ 意义下可能为 $0$，因此不能使用除法求逆元，应对 $x$ 的子节点列表预处理**前缀积和后缀积**来转移。

最后，预处理根到每个节点的 $f$ 值前缀和 `pref[x]` 以及倍增 LCA，每次询问 $(u, v)$ 即可在 $O(\log n)$ 时间内算出：
$$\text{ans}(u, v) = (pref[u] + pref[v] - pref[w] - pref[fa[w]] + f[w] \cdot up[w]) \bmod 998244353$$

### 复杂度分析
- **时间复杂度**：$O((n + q) \log n)$，树形 DP 与换根 DP 为 $O(n)$，倍增 LCA 预处理 $O(n \log n)$，单次询问 $O(\log n)$。
- **空间复杂度**：$O(n \log n)$，用于存储倍增祖先表和 DP 数组。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

static constexpr int MOD = 998244353;
static constexpr int LOG = 18;

void solve() {
    int n, q;
    cin >> n >> q;
    vector<vector<int>> ch(n + 1);
    vector<int> fa(n + 1, 0), dep(n + 1, 0);
    for (int i = 2; i <= n; ++i) {
        cin >> fa[i];
        ch[fa[i]].push_back(i);
        dep[i] = dep[fa[i]] + 1;
    }

    // 1. 自底向上计算 f[x]（由于 p_i < i，逆序遍历即拓扑逆序）
    vector<long long> f(n + 1, 1);
    for (int u = n; u >= 1; --u) {
        for (int v : ch[u]) {
            f[u] = f[u] * (f[v] + 1) % MOD;
        }
    }

    // 2. 自顶向下换根计算 up[x]（使用前后缀积避免除以 0）
    vector<long long> up(n + 1, 0);
    for (int u = 1; u <= n; ++u) {
        int k = (int)ch[u].size();
        if (k == 0) continue;
        vector<long long> pre(k + 1, 1), suf(k + 1, 1);
        for (int i = 0; i < k; ++i) {
            pre[i + 1] = pre[i] * (f[ch[u][i]] + 1) % MOD;
        }
        for (int i = k - 1; i >= 0; --i) {
            suf[i] = suf[i + 1] * (f[ch[u][i]] + 1) % MOD;
        }
        long long base = (up[u] + 1) % MOD;
        for (int i = 0; i < k; ++i) {
            int v = ch[u][i];
            up[v] = base * pre[i] % MOD * suf[i + 1] % MOD;
        }
    }

    // 3. 计算树上前缀和 pref[x] 与倍增表
    vector<long long> pref(n + 1, 0);
    vector<array<int, LOG>> anc(n + 1);
    for (int u = 1; u <= n; ++u) {
        pref[u] = (pref[fa[u]] + f[u]) % MOD;
        anc[u][0] = fa[u];
        for (int j = 1; j < LOG; ++j) {
            anc[u][j] = anc[anc[u][j - 1]][j - 1];
        }
    }

    auto lca = [&](int u, int v) {
        if (dep[u] < dep[v]) swap(u, v);
        int diff = dep[u] - dep[v];
        for (int j = 0; j < LOG; ++j) {
            if (diff & (1 << j)) u = anc[u][j];
        }
        if (u == v) return u;
        for (int j = LOG - 1; j >= 0; --j) {
            if (anc[u][j] != anc[v][j]) {
                u = anc[u][j];
                v = anc[v][j];
            }
        }
        return anc[u][0];
    };

    while (q--) {
        int u, v;
        cin >> u >> v;
        int w = lca(u, v);
        long long path_sum = (pref[u] + pref[v] - pref[w] - pref[fa[w]]) % MOD;
        if (path_sum < 0) path_sum += MOD;
        long long ans = (path_sum + f[w] * up[w]) % MOD;
        cout << ans << '\n';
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


