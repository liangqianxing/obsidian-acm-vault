---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-F"
tier: "gold"
topic: "动态规划 / 容斥原理 / 整数分拆"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-F. 众数（Mode）

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥇 金牌题
- **核心考点**：动态规划 / 容斥原理 / 整数分拆

---

**时间限制**：3 秒

小青鱼有一个 $n \times n$ 的矩阵 $W$。

对于一个满足 $1 \le a_i \le n$ 的整数序列 $a_1, a_2, \dots, a_n$，令 $b_i$ 表示在前缀 $a_1, a_2, \dots, a_i$ 中出现次数最多的不同整数的个数。例如，在前缀 $1, 2, 1, 2, 3$ 中，$1$ 和 $2$ 都出现了两次，因此 $b_5 = 2$。

小青鱼定义该序列的权值为：

$$\prod_{i=1}^{n} w_{i, b_i}$$

请你求出所有这样的序列的权值之和。由于答案可能非常大，请将其对 $998244353$ 取模后输出。

### 输入格式

第一行包含一个整数 $n$（$1 \le n \le 100$），表示序列的长度和矩阵的大小。

接下来 $n$ 行描述矩阵 $W$。第 $i$ 行包含 $n$ 个整数 $w_{i,1}, w_{i,2}, \dots, w_{i,n}$（$0 \le w_{i,j} < 998244353$）。

### 输出格式

输出一行一个整数，表示所有序列的权值之和对 $998244353$ 取模的结果。

### 样例

#### 样例输入 1

```text
1
7
```

#### 样例输出 1

```text
7
```

#### 样例输入 2

```text
2
1 2
3 4
```

#### 样例输出 2

```text
14
```

#### 样例输入 3

```text
3
1 1 1
3 1 1
0 0 1
```

#### 样例输出 3

```text
6
```

#### 样例解释

- 在第一组样例中，唯一的序列是 $(1)$，其权值为 $7$。
- 在第二组样例中，序列 $(1, 1)$ 和 $(2, 2)$ 的权值均为 $3$，而 $(1, 2)$ 和 $(2, 1)$ 的权值均为 $4$。总和为 $3 + 3 + 4 + 4 = 14$。
- 在第三组样例中，只有当三个元素互不相同时，序列的权值才非零。共有 $6$ 个这样的序列，每个权值均为 $1$。

---

## 题解

### 核心思路

设前缀 $a_1, \dots, a_t$ 中每个整数 $v \in \{1, \dots, n\}$ 的出现次数为 $c_t(v)$，最大出现次数为 $M_t = \max_v c_t(v)$，定义 $v$ 的**差值**为 $d_t(v) = M_t - c_t(v) \ge 0$。当前众数恰为 $d_t(v) = 0$ 的元素，设其个数为 $c \ge 1$，其余 $n - c$ 个非众数集合记为 $V_{\mathrm{non}}$。

#### 1. 容斥转化与消失引理
固定时刻 $t$、众数个数 $c$ 及非众数差值。对子集 $T \subseteq V_{\mathrm{non}}$，定义 $F_t(c; T)$ 为所有后缀 $a_{t+1}, \dots, a_n$ 的权值乘积之和，其中后续统计众数时**仅计入当前 $c$ 个众数与 $T$ 中的元素**，永久忽略 $V_{\mathrm{non}} \setminus T$。做子集反演：

$$G_t(c; S) = \sum_{T \subseteq S} (-1)^{|S|-|T|} F_t(c; T), \qquad F_t(c; U) = \sum_{S \subseteq U} G_t(c; S).$$

由对称性，$G_t(c; S)$ 仅依赖于 $S$ 中各元素差值构成的可重集（仍记作 $S$）。

**消失引理**：若 $\Psi(S) := \sum_{x \in S} x > n - t$，则 $G_t(c; S) = 0$。
因为对任意后缀，设 $v \in S$ 出现 $k_v$ 次，有 $\sum_{v \in S} k_v \le n - t < \sum_{v \in S} d_t(v)$，必存在 $v^* \in S$ 满足 $k_{v^*} < d_t(v^*)$，它永远无法追上 $M_t$，是否纳入统计对权值无影响，从而在反演中正负成对抵消。

#### 2. 倒推转移方程
边界条件为 $G_n(c; \emptyset) = 1$，对非空 $S$ 有 $G_n(c; S) = 0$。
对 $1 \le t \le n - 1$，枚举 $a_{t+1}$ 的取值写出 $F_t(c; T)$ 的转移并代入子集反演，记 $m_S(x)$ 为 $x$ 在可重集 $S$ 中的重数，$S^{(+1)}$ 为 $S$ 中每个元素加 $1$ 所得可重集，$\{1^k\}$ 为 $k$ 个 $1$，可得：

$$\begin{aligned}
G_t(c; S) &= (n - c - |S|)\, w_{t+1, c}\, G_{t+1}(c; S) \\
&\quad + w_{t+1, c} \sum_{x \ge 2,\, m_S(x) > 0} m_S(x)\, G_{t+1}\big(c; (S \setminus \{x\}) \cup \{x - 1\}\big) \\
&\quad + m_S(1)\Big(w_{t+1, c+1}\, G_{t+1}(c + 1; S \setminus \{1\}) - w_{t+1, c}\, G_{t+1}(c; S \setminus \{1\})\Big) \\
&\quad + c\, w_{t+1, 1} \sum_{k=0}^{c - 1} \binom{c - 1}{k} G_{t+1}\big(1; S^{(+1)} \cup \{1^k\}\big),
\end{aligned}$$

其中 $\Psi > n - (t + 1)$ 的 $G_{t+1}$ 项直接取 $0$。最终答案为：

$$\mathrm{ans} = n\, w_{1, 1} \sum_{k=0}^{n-1} \binom{n - 1}{k} G_1\big(1; \{1^k\}\big).$$

#### 3. 折半状态界与字典树实现
除后缀上界 $\Psi(S) \le n - t$ 外，前缀可达性要求 $M_t \ge m := \max(\{1\} \cup S)$，且 $c$ 个众数与 $S$ 中元素的出现次数之和不超过 $t$，即：

$$\Phi(c, S) := (c + |S|) \cdot m - \sum_{x \in S} x \le t.$$

将两界相加消去 $t$，得到与 $t$ 无关的必要条件 $(c + |S|) \cdot \max(\{1\} \cup S) \le n$。
- 当 $t \ge \lceil n/2 \rceil$ 时，$\sum_{x \in S} x \le \lfloor n/2 \rfloor$；
- 当 $t < \lceil n/2 \rceil$ 时，令 $S' = \{m - x : x \in S, x < m\}$，则 $\sum_{y \in S'} y < t \le \lfloor n/2 \rfloor$。

因此状态数被压到整数分拆数折半的量级 $O(\mathrm{poly}(n)\, p(\lfloor n/2 \rfloor))$。$n = 100$ 时合法可重集 $S$ 仅 $370\,644$ 个，有效 $(c, S)$ 仅 $937\,745$ 对。

实现时将所有满足 $(1 + |S|) \max(\{1\} \cup S) \le n$ 的非增序列 $S$ 建成字典树并编号：末尾补 $1$ 和删 $1$ 对应走子节点 `1` 与回父节点，其余两类转移（$x \ge 2$ 减 $1$、全体加 $1$）通过字典树预处理存为邻接边与指针，随后按 $t = n$ 到 $1$ 滚动计算。

### 复杂度分析
- **时间复杂度**：$O\big(\mathrm{poly}(n)\, p(\lfloor n/2 \rfloor)\big)$，$n = 100$ 时有效转移约 $7.38 \times 10^7$ 次。
- **空间复杂度**：$O\big(n^2 \sum_{k=0}^{\lfloor n/2 \rfloor} p(k)\big)$（滚动数组）。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 998244353;

inline int add(int a, int b) { a += b; return a >= MOD ? a - MOD : a; }
inline int sub(int a, int b) { a -= b; return a < 0 ? a + MOD : a; }
inline int mul(long long a, long long b) { return (int)(a * b % MOD); }

struct TrieNode {
    int par = -1;
    int val = 0;       // last element added (non-increasing)
    int sz = 0;        // |S|
    int mx = 1;        // max({1} U S)
    int sum = 0;       // sum of elements in S
    int cnt1 = 0;      // multiplicity of 1
    int ch1 = -1;      // child with edge 1
    int plus1 = -1;    // id of S^(+1)
    vector<pair<int, int>> ch; // (val, child_id)
};

int n;
int w[105][105], C[105][105];
vector<TrieNode> tr;
vector<vector<pair<int, int>>> dec_edges; // (mult, target_id)

int find_child(int u, int v) {
    for (auto &p : tr[u].ch) if (p.first == v) return p.second;
    return -1;
}

int get_id(const vector<int>& seq) {
    int u = 0;
    for (int x : seq) {
        u = find_child(u, x);
        if (u == -1) return -1;
    }
    return u;
}

void gen_trie(int u, int last_v, int sz, int mx, int sum) {
    for (int v = 1; v <= last_v; ++v) {
        int nsz = sz + 1;
        int nmx = (sz == 0) ? v : mx;
        if ((1 + nsz) * nmx > n) continue;
        int id = (int)tr.size();
        TrieNode nd;
        nd.par = u;
        nd.val = v;
        nd.sz = nsz;
        nd.mx = nmx;
        nd.sum = sum + v;
        nd.cnt1 = tr[u].cnt1 + (v == 1);
        tr.push_back(nd);
        tr[u].ch.push_back({v, id});
        if (v == 1) tr[u].ch1 = id;
        gen_trie(id, v, nsz, nmx, sum + v);
    }
}

void build_transitions() {
    int numS = (int)tr.size();
    dec_edges.resize(numS);
    vector<int> seq;
    for (int id = 0; id < numS; ++id) {
        seq.clear();
        for (int cur = id; cur != 0; cur = tr[cur].par) seq.push_back(tr[cur].val);
        reverse(seq.begin(), seq.end());

        // S^(+1)
        vector<int> p1 = seq;
        for (int &x : p1) ++x;
        tr[id].plus1 = get_id(p1);

        // decrement distinct x >= 2
        int m = (int)seq.size();
        for (int i = 0; i < m; ) {
            int j = i;
            while (j < m && seq[j] == seq[i]) ++j;
            int x = seq[i], mult = j - i;
            if (x >= 2) {
                vector<int> tmp = seq;
                // replace last occurrence of x with x - 1 (keeps non-increasing order!)
                tmp[j - 1] = x - 1;
                int tid = get_id(tmp);
                if (tid != -1) dec_edges[id].push_back({mult, tid});
            }
            i = j;
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= n; ++j)
            cin >> w[i][j];

    for (int i = 0; i <= n; ++i) {
        C[i][0] = 1;
        for (int j = 1; j <= i; ++j)
            C[i][j] = add(C[i - 1][j - 1], C[i - 1][j]);
    }

    tr.push_back(TrieNode());
    gen_trie(0, n, 0, 1, 0);
    build_transitions();

    int numS = (int)tr.size();
    // Map (S, c) to compact index: for each S, c in [1, max_c(S)]
    vector<int> off(numS + 1, 0), max_c(numS, 0);
    for (int id = 0; id < numS; ++id) {
        max_c[id] = n / tr[id].mx - tr[id].sz;
        off[id + 1] = off[id] + max_c[id];
    }
    int total_pairs = off[numS];

    vector<int> dp_nxt(total_pairs, 0), dp_cur(total_pairs, 0);
    // Base case: t = n, G_n(c; empty) = 1
    for (int c = 1; c <= max_c[0]; ++c) dp_nxt[off[0] + c - 1] = 1;

    vector<int> p1_vals(n + 1);
    for (int t = n - 1; t >= 1; --t) {
        fill(dp_cur.begin(), dp_cur.end(), 0);
        int rem_cur = n - t;
        int rem_nxt = n - (t + 1);

        for (int id = 0; id < numS; ++id) {
            if (tr[id].sum > rem_cur) continue;
            int mc = max_c[id];
            // Check if at least c = 1 satisfies Phi(1, S) <= t
            if ((1 + tr[id].sz) * tr[id].mx - tr[id].sum > t) continue;

            // Precompute G_{t+1}(1; S^(+1) U {1^k}) for k = 0 .. mc - 1
            int cur_node = tr[id].plus1;
            int k_lim = 0;
            while (k_lim < mc && cur_node != -1 && tr[cur_node].sum <= rem_nxt) {
                p1_vals[k_lim] = dp_nxt[off[cur_node]]; // c = 1 is index 0
                cur_node = tr[cur_node].ch1;
                ++k_lim;
            }

            int par_id = (tr[id].cnt1 > 0) ? tr[id].par : -1;
            int cnt1 = tr[id].cnt1;
            int sz = tr[id].sz;
            int mx = tr[id].mx;
            int sum = tr[id].sum;

            for (int c = 1; c <= mc; ++c) {
                if ((c + sz) * mx - sum > t) break;
                long long val = 0;

                // Term 1: (n - c - |S|) * w[t+1][c] * G_{t+1}(c; S)
                if (sum <= rem_nxt) {
                    int g = dp_nxt[off[id] + c - 1];
                    if (g) val += 1LL * (n - c - sz) * w[t + 1][c] % MOD * g % MOD;
                }

                // Term 2: w[t+1][c] * sum_{x >= 2} m_S(x) * G_{t+1}(c; dec)
                if (sum - 1 <= rem_nxt) {
                    long long s2 = 0;
                    for (auto &e : dec_edges[id]) {
                        int tid = e.second;
                        if (c <= max_c[tid]) {
                            s2 += 1LL * e.first * dp_nxt[off[tid] + c - 1] % MOD;
                        }
                    }
                    val += (s2 % MOD) * w[t + 1][c] % MOD;
                }

                // Term 3: m_S(1) * (w[t+1][c+1] * G_{t+1}(c+1; S\{1}) - w[t+1][c] * G_{t+1}(c; S\{1}))
                if (cnt1 > 0 && sum - 1 <= rem_nxt) {
                    int g1 = (c + 1 <= max_c[par_id]) ? dp_nxt[off[par_id] + c] : 0;
                    int g2 = (c <= max_c[par_id]) ? dp_nxt[off[par_id] + c - 1] : 0;
                    int diff = sub(mul(w[t + 1][c + 1], g1), mul(w[t + 1][c], g2));
                    val += 1LL * cnt1 * diff % MOD;
                }

                // Term 4: c * w[t+1][1] * sum_{k=0}^{c-1} C(c-1, k) * G_{t+1}(1; S^(+1) U {1^k})
                int kl = min(c, k_lim);
                if (kl > 0) {
                    long long s4 = 0;
                    for (int k = 0; k < kl; ++k) {
                        s4 += 1LL * C[c - 1][k] * p1_vals[k] % MOD;
                    }
                    val += (s4 % MOD) * c % MOD * w[t + 1][1] % MOD;
                }

                dp_cur[off[id] + c - 1] = (int)(val % MOD);
            }
        }
        dp_nxt.swap(dp_cur);
    }

    long long ans = 0;
    int cur_node = 0;
    for (int k = 0; k <= n - 1 && cur_node != -1; ++k) {
        ans = (ans + 1LL * C[n - 1][k] * dp_nxt[off[cur_node]]) % MOD;
        cur_node = tr[cur_node].ch1;
    }
    ans = ans * n % MOD * w[1][1] % MOD;
    cout << ans << '\n';
    return 0;
}
```
