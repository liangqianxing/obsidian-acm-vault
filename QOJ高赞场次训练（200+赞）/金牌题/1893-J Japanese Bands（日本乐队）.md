---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-J"
tier: "gold"
topic: "组合数学 / 容斥转化 / SOS DP"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-J. Japanese Bands（日本乐队）

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥇 金牌题
- **核心考点**：组合数学 / 容斥转化 / SOS DP

---

### 题目描述

Grammy 正在以她最喜爱的日本音乐企划 *BanG Dream!* 为题材设计一款新的集换式卡牌游戏（TCG）。按照她的设计，游戏中共有 $n_1$ 张角色卡和 $n_2$ 张音乐卡。现在她需要为每张卡牌分配一个 $1$ 到 $m$（含两端）之间的整数，表示该卡牌蕴含的魔力值。

在每款 TCG 游戏中，都会有一些特定的连招（combo）能够造成额外伤害。Grammy 正在考虑一条与卡牌数值相关的特殊规则。具体地，给定 $k$ 对整数 $(a_1, b_1), (a_2, b_2), \cdots, (a_k, b_k)$，满足 $1 \le a_i, b_i \le m$。Grammy 希望确保每一组数值连招都能在她的游戏中打出来。因此，对于每一对整数 $(a_i, b_i)$，赋值方案必须至少满足以下两个条件之一：

- $a_i$ 出现在某张角色卡上，且 $b_i$ 出现在某张音乐卡上；
- $a_i$ 出现在某张音乐卡上，且 $b_i$ 出现在某张角色卡上。

请你帮助 Grammy 统计合法的卡牌赋值方案数。

设 $C$ 为所有角色卡上数值组成的多重集，$M$ 为所有音乐卡上数值组成的多重集。如果两个赋值方案的 $C$ 不同或 $M$ 不同，则认为这两个方案是不同的。

回顾：一个整数在多重集中可以出现多次。称两个多重集 $X$ 和 $Y$ 不同，当且仅当存在某个整数 $k$，使得 $k$ 在 $X$ 中的出现次数与在 $Y$ 中的出现次数不相等。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 500$），表示测试数据的组数。对于每组测试数据：

- 第一行包含四个整数 $n_1, n_2, m, k$（$1 \le n_1, n_2 \le 10^9$，$1 \le m \le 20$，$1 \le k \le m^2$）。
- 接下来 $k$ 行，第 $i$ 行包含两个整数 $a_i$ 和 $b_i$（$1 \le a_i, b_i \le m$）。

保证满足 $m > 10$ 的测试数据不超过 $5$ 组。

### 输出格式

对于每组测试数据，输出一行一个整数，表示合法的卡牌赋值方案数。由于答案可能很大，请将答案对 $10^9 + 7$ 取模后输出。

### 样例

#### 输入

```
3
2 3 3 3
2 3
1 1
2 3
2 2 2 1
1 1
1 1 10 2
1 2
1 3
```

#### 输出

```
6
4
0
```

### 样例解释

- 对于第一组测试数据，合法的 $(C, M)$ 对为 $(\{1, 2\}, \{1, 1, 3\})$、$(\{1, 2\}, \{1, 2, 3\})$、$(\{1, 2\}, \{1, 3, 3\})$、$(\{1, 3\}, \{1, 1, 2\})$、$(\{1, 3\}, \{1, 2, 2\})$ 和 $(\{1, 3\}, \{1, 2, 3\})$。
- 对于第二组测试数据，合法的 $(C, M)$ 对为 $(\{1, 1\}, \{1, 1\})$、$(\{1, 2\}, \{1, 1\})$、$(\{1, 1\}, \{1, 2\})$ 和 $(\{1, 2\}, \{1, 2\})$。

---

## 题解

### 核心思路

设 $S, T \subseteq \{1, 2, \dots, m\}$ 分别表示角色卡和音乐卡中**至少出现一次**的魔力值集合。根据插板法，当 $S, T$ 固定时，对应合法多重集 $(C, M)$ 的方案数为：
$$\binom{n_1 - 1}{|S| - 1} \cdot \binom{n_2 - 1}{|T| - 1}$$

令 $U$ 为在全部 $k$ 对连招 $(a_i, b_i)$ 中出现过的数值集合，$D_0 = \{1, \dots, m\} \setminus U$ 为未受任何连招约束的自由数值集合。
由于 $D_0$ 中的数值是否出现对合法性没有任何影响，我们可以将它们从集合枚举中剥离，直接合并到插板法中（允许 $D_0$ 中元素出现 $0$ 次）：令 $S_0 = S \cap U,\; T_0 = T \cap U$，则固定 $(S_0, T_0)$ 时的总方案数为：
$$\binom{n_1 + |D_0| - 1}{|S_0| + |D_0| - 1} \cdot \binom{n_2 + |D_0| - 1}{|T_0| + |D_0| - 1}$$

接下来分析 $(S_0, T_0)$ 合法的充要条件：
1. 对任意 $x \in U$，它至少出现在某对 $(a_i, b_i)$ 中，因此 $x$ 必须至少出现在 $S_0$ 或 $T_0$ 之一，即 $S_0 \cup T_0 = U$。
2. 记 $B_0 = U \setminus T_0$（仅在 $S_0$ 中出现）、$C_0 = U \setminus S_0$（仅在 $T_0$ 中出现）。由于 $S_0 \cup T_0 = U$，必有 $B_0 \cap C_0 = \emptyset$。
3. 对每一对 $(a_i, b_i)$，要求 $(a_i \in S_0 \land b_i \in T_0) \lor (a_i \in T_0 \land b_i \in S_0)$。在 $S_0 \cup T_0 = U$ 的前提下，该条件不满足当且仅当 $a_i, b_i$ 同时属于 $B_0$ 或同时属于 $C_0$！
   也就是说，把 $(a_i, b_i)$ 看作无向边（含自环），条件等价于 **$B_0$ 和 $C_0$ 均为该图的独立集**！

记 $P(V)$ 表示集合 $V \subseteq U$ 是否为独立集（即不存在边 $(a_i, b_i)$ 满足 $a_i \in V \land b_i \in V$）。又因为 $|S_0| + |D_0| = m - |C_0|$，$|T_0| + |D_0| = m - |B_0|$，答案可化简为：
$$\sum_{\substack{B_0, C_0 \subseteq U \\ B_0 \cap C_0 = \emptyset}} \left([P(B_0)] \binom{n_2 + |D_0| - 1}{m - |B_0| - 1}\right) \left([P(C_0)] \binom{n_1 + |D_0| - 1}{m - |C_0| - 1}\right)$$

令 $f(B_0) = [P(B_0)] \binom{n_2 + |D_0| - 1}{m - |B_0| - 1}$，$g(C_0) = [P(C_0)] \binom{n_1 + |D_0| - 1}{m - |C_0| - 1}$。
对 $g$ 做一次 **SOS DP（高维前缀和）** 求出 $\hat{g}(X) = \sum_{C_0 \subseteq X} g(C_0)$，然后枚举 $B_0 \subseteq U$，累加 $f(B_0) \cdot \hat{g}(U \setminus B_0)$ 即可。

### 复杂度分析
- **时间复杂度**：$O\left(2^{|U|} \cdot (k + |U|)\right)$（也可通过邻接掩码优化独立集判定至 $O(2^{|U|} \cdot |U|)$），其中 $|U| \le m \le 20$，且 $m > 10$ 的数据不超过 $5$ 组。
- **空间复杂度**：$O(2^m)$

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 1000000007;
const int MAXM = 20;

int inv[MAXM + 5];
int comb1[MAXM + 5], comb2[MAXM + 5];
int f[1 << MAXM], g[1 << MAXM];
bool indep[1 << MAXM];

void init_inv() {
    inv[1] = 1;
    for (int i = 2; i <= MAXM; i++) {
        inv[i] = 1LL * (MOD - MOD / i) * inv[MOD % i] % MOD;
    }
}

void build_comb(int n, int m, int comb[]) {
    comb[0] = 1;
    for (int i = 1; i <= m; i++) {
        if (n - i + 1 <= 0) comb[i] = 0;
        else comb[i] = 1LL * comb[i - 1] * ((n - i + 1) % MOD) % MOD * inv[i] % MOD;
    }
}

inline void add(int &x, int y) {
    if ((x += y) >= MOD) x -= MOD;
}

void solve() {
    int n1, n2, m, k;
    cin >> n1 >> n2 >> m >> k;

    vector<int> id(m + 1, -1);
    int cnt = 0;
    vector<int> adj(m, 0);
    int self_loop = 0;

    for (int i = 0; i < k; i++) {
        int u, v;
        cin >> u >> v;
        if (id[u] == -1) id[u] = cnt++;
        if (id[v] == -1) id[v] = cnt++;
        u = id[u];
        v = id[v];
        if (u == v) {
            self_loop |= (1 << u);
        } else {
            adj[u] |= (1 << v);
            adj[v] |= (1 << u);
        }
    }

    int d0 = m - cnt;
    build_comb(n2 + d0 - 1, m, comb1);
    build_comb(n1 + d0 - 1, m, comb2);

    int full = (1 << cnt) - 1;
    indep[0] = true;
    for (int mask = 1; mask <= full; mask++) {
        int lb = __builtin_ctz(mask);
        int prev = mask ^ (1 << lb);
        indep[mask] = indep[prev] && !((self_loop >> lb) & 1) && ((prev & adj[lb]) == 0);
    }

    for (int mask = 0; mask <= full; mask++) {
        if (!indep[mask]) {
            f[mask] = g[mask] = 0;
        } else {
            int r = m - __builtin_popcount(mask) - 1;
            f[mask] = (r >= 0 ? comb1[r] : 0);
            g[mask] = (r >= 0 ? comb2[r] : 0);
        }
    }

    for (int i = 0; i < cnt; i++) {
        for (int mask = 0; mask <= full; mask++) {
            if (mask & (1 << i)) add(g[mask], g[mask ^ (1 << i)]);
        }
    }

    int ans = 0;
    for (int mask = 0; mask <= full; mask++) {
        ans = (ans + 1LL * f[mask] * g[full ^ mask]) % MOD;
    }
    cout << ans << "\n";
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    init_inv();
    int T;
    cin >> T;
    while (T--) solve();
    return 0;
}
```
