---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-F"
tier: "gold"
topic: "后缀自动机（SAM）、组合数学、分治 NTT"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-F. First Word（第一个词）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥇 金牌题
- **核心考点**：后缀自动机（SAM）、组合数学、分治 NTT

---

**时间限制**：5s

### 题意

VegiCat 有一个长度为 $n$ 的小写英文字母字符串 $S$。他想构建一个包含 $k$ 个互不相同的 $S$ 的非空子串作为单词的字典。子串是指字符串中连续的一段。内容相同的子串被视为同一个单词，即使它们在 $S$ 中出现的位置不同。

令 $\pi$ 为从字母 `a, b, ..., z` 到这 $26$ 个小写英文字母的一个排列的映射。例如，排列 `qwertyuiopasdfghjklzxcvbnm` 定义了如下映射：

| $c$ | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o | p | q | r | s | t | u | v | w | x | y | z |
| --- | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| $\pi(c)$ | q | w | e | r | t | y | u | i | o | p | a | s | d | f | g | h | j | k | l | z | x | c | v | b | n | m |

对于字符串 $u = u_1 u_2 \cdots u_m$，定义
$$\pi(u) = \pi(u_1)\pi(u_2)\cdots\pi(u_m)$$
例如，在上述映射下，$\pi(\text{apple}) = \text{qhhst}$。

VegiCat 希望字典中存在一个单词 $w$，使得对字典中的每个单词应用**任意**这样的映射 $\pi$ 后，$\pi(w)$ 始终是结果字典中字典序最小的单词。

对于每个 $k = 1, 2, \dots, n$，求出包含 $k$ 个互不相同单词且满足上述条件的字典数量，对 $998244353$ 取模。两个字典被视为不同，当且仅当在应用任何映射之前它们包含的单词集合不同。

注：字符串 $a$ 的字典序小于字符串 $b$，当且仅当 $a$ 是 $b$ 的前缀（且 $a \ne b$），或者存在下标 $i$（$1 \le i \le \min(|a|, |b|)$）使得 $a_i < b_i$ 且对所有 $1 \le j < i$ 都有 $a_j = b_j$。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例的第一行包含一个整数 $n$（$1 \le n \le 10^5$）。

第二行包含一个长度为 $n$ 的字符串 $S$，仅由小写英文字母组成。

保证所有测试用例中 $n$ 的总和不超过 $10^5$。

### 输出格式

对于每个测试用例，输出一行 $n$ 个整数。第 $k$ 个整数表示包含 $k$ 个互不相同单词且满足要求的字典数量，对 $998244353$ 取模。

### 样例

**Sample Input 1**
```
3
3
aab
4
ppqq
7
abcaabc
```

**Sample Output 1**
```
5 4 3
8 10 11 10
21 52 87 119 139 128 84
```

### 样例解释

以下每个字典以单词集合的形式写出。对于第一个测试用例 $S = \text{aab}$，当 $k = 1, 2, 3$ 时满足要求的字典如下：

| $k$ | 满足要求的单词集合 | 字典数量 |
| --- | --- | --- |
| 1 | `{"a"}`, `{"b"}`, `{"aa"}`, `{"ab"}`, `{"aab"}` | 5 |
| 2 | `{"a", "aa"}`, `{"a", "ab"}`, `{"a", "aab"}`, `{"aa", "aab"}` | 4 |
| 3 | `{"a", "aa", "ab"}`, `{"a", "aa", "aab"}`, `{"a", "ab", "aab"}` | 3 |

---

## 题解

### 核心思路

1. **充要条件转化**：
   对任意字母表排列 $\pi$，都有 $\pi(w) < \pi(u)$（$u \ne w$）的充要条件是：**$w$ 是 $u$ 的真前缀**。
   （若二者互不为前缀，则它们在首个不同位置字符不同，总可构造 $\pi$ 使得 $\pi(u) < \pi(w)$；若 $u$ 是 $w$ 的真前缀，则恒有 $\pi(u) < \pi(w)$。）
   因此，一个字典 $D$ 合法当且仅当 $D$ 中存在一个（必然唯一的）最短单词 $w$，使得其余所有单词都以 $w$ 为真前缀。

2. **反串 SAM 与曲棍球棒恒等式**：
   枚举唯一的最短单词 $w$，设 $f(w)$ 为 $S$ 中以 $w$ 为真前缀的本质不同子串数，则答案为
   $$\operatorname{ans}[k] = \sum_{w} \binom{f(w)}{k - 1}$$
   将字符串 $S$ 反转后建立后缀自动机（SAM），原串的“前缀”变为反串的“后缀”，原串中以 $w$ 为前缀的本质不同子串对应反串后缀链接树（parent 树）中 $w$ 的子树。
   对每个非根状态 $u$，记 $d_u = \operatorname{len}_u - \operatorname{len}_{\operatorname{link}_u}$，子树内总不同子串数为 $S_u = \sum_{v \in \operatorname{sub}(u)} d_v$。状态 $u$ 包含的 $d_u$ 个子串的 $f(w)$ 恰好构成连续整数段 $S_u - d_u, S_u - d_u + 1, \dots, S_u - 1$。由曲棍球棒恒等式：
   $$\sum_{j = S_u - d_u}^{S_u - 1} \binom{j}{k - 1} = \binom{S_u}{k} - \binom{S_u - d_u}{k}$$
   从而问题转化为：给定至多 $4n$ 个带权项 $(c_i, x_i)$（$c_i \in \{+1, -1\}$，$x_i$ 可达 $O(n^2)$），对所有 $k = 1, \dots, n$ 求
   $$A_k = \sum_i c_i \binom{x_i}{k} \pmod{998244353}$$

3. **分治 NTT 求幂和 + 下降幂转普通幂的转置**：
   由于 $k \le n < 998244353$，可将 $x_i$ 先对模数取模。利用下降幂展开：
   $$A_k = \frac{1}{k!} \sum_i c_i x_i^{\underline{k}} = \frac{1}{k!} \sum_{m=0}^{k} s(k, m) \underbrace{\left(\sum_i c_i x_i^m\right)}_{B_m}$$
   其中 $s(k, m)$ 为有符号第一类斯特林数。
   - **第一步**：利用分治 NTT 计算有理分式和 $\sum_i \frac{c_i}{1 - x_i z} \pmod{z^{n+1}}$，其 $z^m$ 项系数即为幂和 $B_m = \sum_i c_i x_i^m$。
   - **第二步**：计算 $C_k = \sum_{m=0}^k s(k, m) B_m$ 恰好是“下降幂多项式转普通幂多项式”的线性转置。通过自顶向下的分治 NTT（配合中间乘积 / 转置乘法），可在 $O(n \log^2 n)$ 时间内由 $B_0, \dots, B_n$ 一次性求出所有 $C_k$，再除以 $k!$ 即得 $A_k$。

### 复杂度分析
- **时间复杂度**：建 SAM 与树形 DP 为 $O(n)$，两次分治 NTT 均为 $O(n \log^2 n)$，总时间复杂度 $O(n \log^2 n)$。
- **空间复杂度**：$O(n \log n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;

static constexpr int MOD = 998244353;
static constexpr int G = 3;

i64 power(i64 a, i64 b) {
    i64 r = 1;
    for (a %= MOD; b > 0; b >>= 1, a = a * a % MOD)
        if (b & 1) r = r * a % MOD;
    return r;
}

void ntt(vector<int>& a, bool inv) {
    int n = a.size();
    for (int i = 1, j = 0; i < n; ++i) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    for (int len = 2; len <= n; len <<= 1) {
        i64 wlen = power(G, (MOD - 1) / len);
        if (inv) wlen = power(wlen, MOD - 2);
        for (int i = 0; i < n; i += len) {
            i64 w = 1;
            for (int j = 0; j < len / 2; ++j) {
                int u = a[i + j], v = a[i + j + len / 2] * w % MOD;
                a[i + j] = (u + v >= MOD) ? (u + v - MOD) : (u + v);
                a[i + j + len / 2] = (u - v < 0) ? (u - v + MOD) : (u - v);
                w = w * wlen % MOD;
            }
        }
    }
    if (inv) {
        i64 inv_n = power(n, MOD - 2);
        for (int& x : a) x = x * inv_n % MOD;
    }
}

vector<int> mul(const vector<int>& a, const vector<int>& b) {
    if (a.empty() || b.empty()) return {};
    int need = a.size() + b.size() - 1;
    int n = 1;
    while (n < need) n <<= 1;
    vector<int> fa(a.begin(), a.end()), fb(b.begin(), b.end());
    fa.resize(n); fb.resize(n);
    ntt(fa, false); ntt(fb, false);
    for (int i = 0; i < n; ++i) fa[i] = 1LL * fa[i] * fb[i] % MOD;
    ntt(fa, true);
    fa.resize(need);
    return fa;
}

vector<int> poly_inv(const vector<int>& a, int m) {
    vector<int> b = {(int)power(a[0], MOD - 2)};
    for (int len = 2; len < 2 * m; len <<= 1) {
        int lim = min((int)a.size(), len);
        vector<int> a_cut(a.begin(), a.begin() + lim);
        auto t = mul(mul(b, b), a_cut);
        b.resize(len);
        for (int i = 0; i < len; ++i) {
            int v = (i < (int)t.size()) ? t[i] : 0;
            b[i] = (2LL * b[i] - v + MOD) % MOD;
        }
    }
    b.resize(m);
    return b;
}

// 转置乘法：给定长 len_a 的 A 和长 len_b 的 B (len_a >= len_b)，返回 C[k] = sum_j A[k+j] * B[j]
vector<int> mul_T(const vector<int>& a, const vector<int>& b, int out_len) {
    if (a.empty() || b.empty() || out_len <= 0) return vector<int>(out_len, 0);
    vector<int> rb(b.rbegin(), b.rend());
    auto prod = mul(a, rb);
    vector<int> res(out_len, 0);
    int shift = (int)b.size() - 1;
    for (int i = 0; i < out_len && i + shift < (int)prod.size(); ++i)
        res[i] = prod[i + shift];
    return res;
}

struct SAM {
    struct Node {
        int len = 0, link = -1;
        int next[26];
        Node() { fill(next, next + 26, -1); }
    };
    vector<Node> st;
    int last = 0;
    SAM(int n) { st.reserve(2 * n + 5); st.emplace_back(); }
    void extend(int c) {
        int cur = st.size();
        st.emplace_back();
        st[cur].len = st[last].len + 1;
        int p = last;
        while (p != -1 && st[p].next[c] == -1) {
            st[p].next[c] = cur;
            p = st[p].link;
        }
        if (p == -1) {
            st[cur].link = 0;
        } else {
            int q = st[p].next[c];
            if (st[p].len + 1 == st[q].len) {
                st[cur].link = q;
            } else {
                int clone = st.size();
                st.push_back(st[q]);
                st[clone].len = st[p].len + 1;
                while (p != -1 && st[p].next[c] == q) {
                    st[p].next[c] = clone;
                    p = st[p].link;
                }
                st[q].link = st[cur].link = clone;
            }
        }
        last = cur;
    }
};

void solve() {
    int n;
    string s;
    cin >> n >> s;
    reverse(s.begin(), s.end());
    SAM sam(n);
    for (char ch : s) sam.extend(ch - 'a');
    int sz = sam.st.size();
    vector<int> order(sz);
    iota(order.begin(), order.end(), 0);
    sort(order.begin(), order.end(), [&](int a, int b) {
        return sam.st[a].len > sam.st[b].len;
    });
    vector<i64> sub(sz, 0);
    for (int u : order) {
        if (u == 0) continue;
        int d = sam.st[u].len - sam.st[sam.st[u].link].len;
        sub[u] += d;
        sub[sam.st[u].link] += sub[u];
    }

    // 收集 (c_i, x_i) 项：+C(sub[u], k) - C(sub[u] - d_u, k)
    vector<pair<int, int>> terms;
    terms.reserve(2 * sz);
    for (int u = 1; u < sz; ++u) {
        int d = sam.st[u].len - sam.st[sam.st[u].link].len;
        terms.push_back({1, (int)(sub[u] % MOD)});
        terms.push_back({MOD - 1, (int)((sub[u] - d) % MOD)});
    }

    // 分治求 sum c_i / (1 - x_i z) mod z^{n+1}
    function<pair<vector<int>, vector<int>>(int, int)> dc_frac = [&](int l, int r) -> pair<vector<int>, vector<int>> {
        if (l == r) {
            int c = terms[l].first, x = terms[l].second;
            return {{c}, {1, (MOD - x) % MOD}};
        }
        int mid = (l + r) >> 1;
        auto [p1, q1] = dc_frac(l, mid);
        auto [p2, q2] = dc_frac(mid + 1, r);
        auto num1 = mul(p1, q2), num2 = mul(p2, q1);
        int len = max(num1.size(), num2.size());
        vector<int> num(len, 0);
        for (int i = 0; i < (int)num1.size(); ++i) num[i] = (num[i] + num1[i]) % MOD;
        for (int i = 0; i < (int)num2.size(); ++i) num[i] = (num[i] + num2[i]) % MOD;
        auto den = mul(q1, q2);
        if ((int)num.size() > n + 1) num.resize(n + 1);
        if ((int)den.size() > n + 1) den.resize(n + 1);
        return {num, den};
    };

    auto [P, Q] = dc_frac(0, (int)terms.size() - 1);
    auto B = mul(P, poly_inv(Q, n + 1));
    B.resize(n + 1);

    // 预构建下降幂线段树：prod_{j=l}^{r} (x - j)
    int m = n + 1;
    vector<vector<int>> tree(4 * m);
    function<void(int, int, int)> build = [&](int node, int l, int r) {
        if (l == r) {
            tree[node] = {(MOD - l) % MOD, 1};
            return;
        }
        int mid = (l + r) >> 1;
        build(node << 1, l, mid);
        build(node << 1 | 1, mid + 1, r);
        tree[node] = mul(tree[node << 1], tree[node << 1 | 1]);
    };
    build(1, 0, n);

    // 自顶向下转置分治求 C[k] = sum_{m=0}^k s(k, m) B[m]
    vector<int> C(n + 1, 0);
    function<void(int, int, int, const vector<int>&)> dc_stirling = [&](int node, int l, int r, const vector<int>& cur) {
        if (l == r) {
            C[l] = cur[0];
            return;
        }
        int mid = (l + r) >> 1;
        // 左半区间直接截取低位
        vector<int> left_cur(cur.begin(), cur.begin() + (mid - l + 1));
        dc_stirling(node << 1, l, mid, left_cur);
        // 右半区间需要做 mul_T(cur, prod_{j=l}^{mid} (x - j))
        auto right_cur = mul_T(cur, tree[node << 1], r - mid);
        dc_stirling(node << 1 | 1, mid + 1, r, right_cur);
    };
    dc_stirling(1, 0, n, B);

    // 除以 k! 输出 k = 1..n
    vector<i64> inv_fact(n + 1, 1);
    i64 fact = 1;
    for (int i = 1; i <= n; ++i) fact = fact * i % MOD;
    inv_fact[n] = power(fact, MOD - 2);
    for (int i = n; i >= 1; --i) inv_fact[i - 1] = inv_fact[i] * i % MOD;

    for (int k = 1; k <= n; ++k) {
        cout << C[k] * inv_fact[k] % MOD << (k == n ? '\n' : ' ');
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
