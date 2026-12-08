---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-F"
tier: "silver"
topic: "强连通分量/前缀和"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-F. Fuzzy Ranking

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥈 银牌题
- **核心考点**：强连通分量/前缀和

---

### 题目描述

在 Pigeland 有 $n$ 所大学，编号从 $1$ 到 $n$。每年都会有若干排名机构发布这些大学的排行榜。今年共有 $k$ 份排行榜，每份排行榜都是 $1$ 到 $n$ 的一个排列，代表这 $n$ 所大学。在每份排行榜中，一所大学在排列中的位置越靠前，说明它在这份榜单中的排名越好。

> （题面配图注释：2024 ICPC World Finals 中的真实故事。）

Supigar 是一名想在 Pigeland 申请博士项目的大四学生，他有自己的一套综合评价这 $n$ 所大学的方法。他认为大学 $x$ **优于**另一所大学 $y$，当且仅当满足以下条件之一：

- 至少存在一份排行榜，使得 $x$ 在该榜单中的排名比 $y$ 靠前；或
- 存在另一所大学 $z$（$z \neq x, z \neq y$），使得至少有一份排行榜中 $x$ 的排名比 $z$ 靠前，且 $z$ 优于 $y$。

显然，在这一定义下，可能存在某些大学对 $(x, y)$（$x < y$），使得 $x$ 优于 $y$ 且 $y$ 也优于 $x$。Supigar 称这样的大学对为**模糊对（fuzzy）**。

Supigar 有 $q$ 次询问，第 $i$ 次询问由三个整数 $id_i, l_i, r_i$（$l_i \le r_i$）表示。对于每次询问，他会考虑第 $id_i$ 份排行榜中从第 $l_i$ 个位置到第 $r_i$ 个位置（含两端）的所有大学，并想知道在这些大学中有多少对是模糊对。注意，模糊对的定义始终需要综合考虑全部 $k$ 份排行榜中的“优于”关系。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 2 \times 10^5$），表示测试数据的组数。对于每组测试数据：

- 第一行包含三个整数 $n, k, q$（$1 \le n, k, q \le 2 \times 10^5$，$1 \le n \times k \le 2 \times 10^5$），分别表示大学数量、排行榜数量和询问数量。
- 接下来 $k$ 行，第 $i$ 行包含 $n$ 个互不相同的整数 $a_{i,1}, a_{i,2}, \dots, a_{i,n}$（$1 \le a_{i,j} \le n$），表示第 $i$ 份排行榜。
- 接下来 $q$ 行，第 $i$ 行包含三个整数 $id'_i, l'_i, r'_i$（$0 \le id'_i < k$，$0 \le l'_i, r'_i < n$），表示第 $i$ 次询问加密后的榜单编号和询问区间：
  - 真实的 $id_i = ((id'_i + v_{i-1}) \bmod k) + 1$；
  - 真实的 $l_i = ((l'_i + v_{i-1}) \bmod n) + 1$；
  - 真实的 $r_i = ((r'_i + v_{i-1}) \bmod n) + 1$。
  其中 $v_{i-1}$ 表示第 $i - 1$ 次询问的答案，特别地定义 $v_0 = 0$。通过这种方式强制在线，你必须在处理下一次询问之前计算出当前询问的答案。保证解码后满足 $1 \le id_i \le k$ 且 $1 \le l_i \le r_i \le n$。

保证所有测试数据中 $n \times k$ 的总和以及 $q$ 的总和均不超过 $2 \times 10^5$。

### 输出格式

对于每组测试数据，输出 $q$ 行，每行一个整数，表示对应询问中模糊对的数量。

### 样例

#### 输入

```
2
5 2 2
1 2 3 4 5
5 4 3 2 1
1 0 2
1 2 1
5 3 3
1 2 3 4 5
1 3 2 4 5
1 2 3 5 4
0 0 2
0 2 3
1 0 3
```

#### 输出

```
3
10
1
1
2
```

### 样例解释

- 第一组测试数据中，解码后的两次询问分别为 `2 1 3` 和 `1 1 5`。
- 第二组测试数据中，解码后的三次询问分别为 `1 1 3`、`2 4 5` 和 `3 2 5`。

---

## 题解

### 核心思路

1. **转化为强连通分量（SCC）**：
   对于每份排行榜 $a_{i,1}, a_{i,2}, \dots, a_{i,n}$，连有向边 $a_{i,j} \to a_{i,j+1}$（$1 \le j < n$），总边数为 $k(n - 1) \le 2 \times 10^5$。
   “$x$ 优于 $y$”等价于在有向图中 $x$ 可达 $y$。因此，$(x, y)$ 是模糊对，当且仅当 **$x$ 和 $y$ 属于同一个强连通分量**。使用 Tarjan 算法在 $O(nk)$ 时间内求出每个点所属的 SCC 编号 `scc[u]`。

2. **关键性质：同一 SCC 在每份榜单中必然连续**：
   考虑任意一份榜单 $id$，若位置 $p_1 < p_2$ 的两所大学 $u = a_{id, p_1}, v = a_{id, p_2}$ 属于同一个 SCC，则对于任意 $p_1 < p < p_2$ 的大学 $w = a_{id, p}$，有 $u \to \dots \to w \to \dots \to v$，而 $v$ 又可达 $u$，故 $w$ 必然也在同一个 SCC 中！
   因此，在每份榜单中，相同 SCC 编号的元素一定构成若干个互不相交的**极长连续段**。

3. **前缀和 $O(1)$ 在线回答询问**：
   对每份榜单 $id$，预处理：
   - 每个位置 $j$ 所在极长连续段的左端点 `segL[id][j]` 和右端点 `segR[id][j]`；
   - 前缀和 `pref[id][j]`，表示前 $j$ 个位置内部同 SCC 点对的总数。

   对于解码后的询问 $(id, l, r)$：
   - 若 `segL[id][l] == segL[id][r]`（$l, r$ 在同一连续段内），答案为 $\binom{r - l + 1}{2}$；
   - 否则，记 $R_l = \text{segR}[id][l]$，$L_r = \text{segL}[id][r]$（有 $l \le R_l < L_r \le r$）。区间 $[l, r]$ 拆分为左侧残缺段 $[l, R_l]$、中间完整段 $[R_l + 1, L_r - 1]$、右侧残缺段 $[L_r, r]$，三者互无跨段模糊对，答案为：
     $$\binom{R_l - l + 1}{2} + \left(\text{pref}[id][L_r - 1] - \text{pref}[id][R_l]\right) + \binom{r - L_r + 1}{2}$$

### 复杂度分析
- **时间复杂度**：$O(nk + q)$，Tarjan 求 SCC 与预处理均为线性，单次询问 $O(1)$。
- **空间复杂度**：$O(nk)$，用于存储图与各榜单的预处理数组。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

inline long long C2(long long len) {
    return len * (len - 1) / 2;
}

void solve() {
    int n, k, q;
    cin >> n >> k >> q;
    vector<vector<int>> a(k + 1, vector<int>(n + 1));
    vector<vector<int>> adj(n + 1);

    for (int i = 1; i <= k; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
            if (j > 1) adj[a[i][j - 1]].push_back(a[i][j]);
        }
    }

    // Tarjan 求 SCC
    vector<int> dfn(n + 1, 0), low(n + 1, 0), scc(n + 1, 0), st;
    vector<char> in_st(n + 1, 0);
    int timer = 0, scc_cnt = 0;

    auto tarjan = [&](auto&& self, int u) -> void {
        dfn[u] = low[u] = ++timer;
        st.push_back(u);
        in_st[u] = 1;
        for (int v : adj[u]) {
            if (!dfn[v]) {
                self(self, v);
                low[u] = min(low[u], low[v]);
            } else if (in_st[v]) {
                low[u] = min(low[u], dfn[v]);
            }
        }
        if (low[u] == dfn[u]) {
            scc_cnt++;
            while (true) {
                int x = st.back();
                st.pop_back();
                in_st[x] = 0;
                scc[x] = scc_cnt;
                if (x == u) break;
            }
        }
    };

    for (int i = 1; i <= n; i++) {
        if (!dfn[i]) tarjan(tarjan, i);
    }

    vector<vector<int>> segL(k + 1, vector<int>(n + 1));
    vector<vector<int>> segR(k + 1, vector<int>(n + 1));
    vector<vector<long long>> pref(k + 1, vector<long long>(n + 1, 0));

    for (int i = 1; i <= k; i++) {
        int j = 1;
        while (j <= n) {
            int r = j;
            while (r + 1 <= n && scc[a[i][r + 1]] == scc[a[i][j]]) r++;
            for (int p = j; p <= r; p++) {
                segL[i][p] = j;
                segR[i][p] = r;
                pref[i][p] = pref[i][p - 1] + (p - j);
            }
            j = r + 1;
        }
    }

    long long last_ans = 0;
    while (q--) {
        long long id_p, l_p, r_p;
        cin >> id_p >> l_p >> r_p;
        int id = (id_p + last_ans) % k + 1;
        int l = (l_p + last_ans) % n + 1;
        int r = (r_p + last_ans) % n + 1;

        long long ans = 0;
        if (segL[id][l] == segL[id][r]) {
            ans = C2(r - l + 1);
        } else {
            int rl = segR[id][l];
            int lr = segL[id][r];
            ans = C2(rl - l + 1) + (pref[id][lr - 1] - pref[id][rl]) + C2(r - lr + 1);
        }
        cout << ans << "\n";
        last_ans = ans;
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


