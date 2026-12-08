---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-C"
tier: "bronze"
topic: "笛卡尔树/数据结构"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-C. Roman Numerals（罗马数字）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥉 铜牌题
- **核心考点**：笛卡尔树/数据结构

---

- **时间限制**：2 秒
- **内存限制**：1024 MiB

### 题意

考虑如下对罗马数字的推广。共有 $m$ 种数字（原文此处笔误写为 $n$），每种数字都有各自的优先级和数值。在本题中，我们用由大小写英文字母组成的字符串来表示这些数字。记第 $i$ 种罗马数字的优先级、数值和字符串表示分别为 $p_i, v_i, d_i$。

一个罗马数字表示的数是由若干罗马数字组成的序列。序列 $d_1 \dots d_k$ 的数值按如下方式递归计算：首先，选择一个具有最高优先级的数字所在的位置 $i$；如果有多个数字同为最高优先级，则选择其中位置 $i$ **最小**的那一个。然后：
$$\text{value}(d_1 \dots d_k) = v_i - \text{value}(d_1 \dots d_{i-1}) + \text{value}(d_{i+1} \dots d_k)$$
其中 $v_i$ 是 $d_i$ 的数值。约定空序列的数值为 $0$。

例如，考虑三元组 $(p_i, v_i, d_i)$：$(1, 1, \texttt{I})$、$(2, 5, \texttt{V})$、$(3, 10, \texttt{X})$。它们给常见的罗马数字赋予了常规的数值，例如 $\text{value}(\texttt{II}) = 2$，$\text{value}(\texttt{IX}) = 9$，$\text{value}(\texttt{XIV}) = 14$。不过，这种表示法不再唯一：$\text{value}(\texttt{IXI}) = \text{value}(\texttt{IIIIIXV}) = \text{value}(\texttt{X}) = 10$。

给定一个长度为 $n$ 的罗马数字序列 $s_1 \dots s_n$，以及 $q$ 个独立的询问 $(\ell, r)$。对于每个询问，计算子数组 $s_\ell \dots s_r$ 的数值。

### 输入格式

第一行包含三个整数 $m, n, q$（$1 \le m \le 10^5$，$1 \le n, q \le 3 \cdot 10^5$），分别表示罗马数字的种类数、给定序列的长度和询问次数。

接下来 $m$ 行，第 $i$ 行包含两个整数 $p_i, v_i$（$1 \le p_i \le m$，$1 \le v_i \le 10^9$），后跟一个由大小写英文字母组成的字符串 $d_i$（$1 \le |d_i| \le 7$），分别表示第 $i$ 种罗马数字的优先级、数值和字符串表示。保证所有 $d_i$ 互不相同。

接下来一行包含 $n$ 个由空格分隔的罗马数字字符串 $s_1 \dots s_n$。

接下来 $q$ 行，每行包含两个整数 $\ell, r$（$1 \le \ell \le r \le n$）。

### 输出格式

对于每个询问，输出一行一个整数，表示子数组 $s_\ell \dots s_r$ 的数值。

### 样例

#### 样例输入 1
```text
3 5 3
1 1 I
2 5 V
3 10 X
I X I V X
1 2
1 3
3 5
```

#### 样例输出 1
```text
9
10
6
```

#### 样例输入 2
```text
3 6 1
1 6 six
1 16 sixteen
1 60 sixty
six sixty six sixteen six sixteen
1 6
```

#### 样例输出 2
```text
110
```

---

## 题解

### 核心思路

根据题目定义，对任意区间 $s_\ell \dots s_r$ 求值时，总是选取区间内优先级 $p_i$ 最大（若相同则下标 $i$ 最小）的位置作为根，递归计算左半部分并取反、加上根的数值、再加上右半部分。这恰好对应以二元组 $(p_i, -i)$ 为键值的**大根笛卡尔树**。

在这棵笛卡尔树中，每个节点对根节点的贡献符号取决于从根走到它时**经过左儿子边的次数的奇偶性**：每向左走一步符号翻转一次，向右走一步符号不变。

考虑任意询问区间 $[\ell, r]$：
1. 设 $rt$ 为区间 $[\ell, r]$ 内 $(p_i, -i)$ 最大的位置（可用 ST 表 $O(1)$ 求得），它就是区间 $[\ell, r]$ 对应笛卡尔树的根。
2. 观察原笛卡尔树中从 $rt$ 到 $\ell$ 的路径（当 $\ell < rt$ 时）：
   - 路径上每当某个祖先 $x$ 走向其**左儿子**时，必有 $x > \ell$，且 $x$ 的整个右子树都落在区间 $(x, rt) \subseteq [\ell, r]$ 内，因此 $x$ 及其右子树会完整保留在区间笛卡尔树的左链上。
   - 路径上每当某个祖先 $x$ 走向其**右儿子**时，必有 $x < \ell$，该节点及其左子树完全在区间外，被直接丢弃。
   - 节点 $\ell$ 自身的右子树完整保留，左子树被丢弃。
   - 由此可得一个非常优美的性质：所有保留下来的节点，在区间笛卡尔树中的“走左儿子次数”恰好等于它们在原笛卡尔树中从 $rt$ 出发的“走左儿子次数”！
3. 同理，观察原笛卡尔树中从 $rt$ 到 $r$ 的路径（当 $r > rt$ 时）：
   - 路径上每当某个祖先 $y$ 走向其**右儿子**时，必有 $y < r$，且 $y$ 及其左子树完整保留在区间笛卡尔树的右链上；走向左儿子的祖先被丢弃。
   - 节点 $r$ 自身的左子树完整保留，右子树被丢弃。
   - 由于保留下来的全是沿右儿子边走下来的点，它们相对于 $rt$ 的符号全为 $+1$。

因此，我们在原笛卡尔树上预处理：
- `val[u]`：节点 $u$ 整棵子树的数值，即 `v[u] - val[lc[u]] + val[rc[u]]`。
- `depL[u]`：从整棵树的根到 $u$ 走左儿子边的次数。
- `sumL[u]`：从根到 $u$ 路径上，所有“往下走了左儿子”的祖先 $x$ 的 $(-1)^{\text{depL}[x]}(v_x + \text{val}[rc[x]])$ 之和。
- `sumR[u]`：从根到 $u$ 路径上，所有“往下走了右儿子”的祖先 $y$ 的 $(v_y - \text{val}[lc[y]])$ 之和。

查询 $[\ell, r]$ 时：
- 根的贡献为 $v_{rt}$。
- 若 $\ell < rt$，左半部分贡献为 $(-1)^{\text{depL}[rt]} \cdot \big((\text{sumL}[\ell] - \text{sumL}[lc[rt]]) + (-1)^{\text{depL}[\ell]}(v_\ell + \text{val}[rc[\ell]])\big)$。
- 若 $r > rt$，右半部分贡献为 $(\text{sumR}[r] - \text{sumR}[rc[rt]]) + (v_r - \text{val}[lc[r]])$。

三部分相加即为答案。

### 复杂度分析
- **时间复杂度**：$O(m + n \log n + q)$，单调栈建笛卡尔树为 $O(n)$，ST 表预处理为 $O(n \log n)$，每次查询 $O(1)$。
- **空间复杂度**：$O(m + n \log n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

const int MAXN = 300005;
const int LOGN = 19;

int m, n, q;
int p[MAXN];
ll v[MAXN];
int lc[MAXN], rc[MAXN];
ll val[MAXN], sumL[MAXN], sumR[MAXN];
int depL[MAXN];
int st[LOGN][MAXN], lg2[MAXN];

inline int better(int i, int j) {
    if (p[i] != p[j]) return p[i] > p[j] ? i : j;
    return i < j ? i : j;
}

inline int query_max(int l, int r) {
    int k = lg2[r - l + 1];
    return better(st[k][l], st[k][r - (1 << k) + 1]);
}

void dfs_val(int u) {
    if (!u) return;
    dfs_val(lc[u]);
    dfs_val(rc[u]);
    val[u] = v[u] - val[lc[u]] + val[rc[u]];
}

void dfs_pref(int u) {
    if (!u) return;
    ll sgn = (depL[u] & 1) ? -1LL : 1LL;
    if (lc[u]) {
        int x = lc[u];
        depL[x] = depL[u] + 1;
        sumL[x] = sumL[u] + sgn * (v[u] + val[rc[u]]);
        sumR[x] = sumR[u];
        dfs_pref(x);
    }
    if (rc[u]) {
        int x = rc[u];
        depL[x] = depL[u];
        sumL[x] = sumL[u];
        sumR[x] = sumR[u] + (v[u] - val[lc[u]]);
        dfs_pref(x);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> m >> n >> q;
    unordered_map<string, pair<int, ll>> dict;
    dict.reserve(m * 2);
    for (int i = 0; i < m; ++i) {
        int pi;
        ll vi;
        string d;
        cin >> pi >> vi >> d;
        dict[d] = {pi, vi};
    }

    for (int i = 1; i <= n; ++i) {
        string s;
        cin >> s;
        auto [pi, vi] = dict[s];
        p[i] = pi;
        v[i] = vi;
    }

    // 单调栈建大根笛卡尔树，键为 (p[i], -i)
    vector<int> stk;
    stk.reserve(n);
    for (int i = 1; i <= n; ++i) {
        int last = 0;
        while (!stk.empty() && p[stk.back()] < p[i]) {
            last = stk.back();
            stk.pop_back();
        }
        lc[i] = last;
        if (!stk.empty()) rc[stk.back()] = i;
        stk.push_back(i);
    }
    int root = stk[0];

    dfs_val(root);
    dfs_pref(root);

    // ST 表预处理区间最值位置
    lg2[1] = 0;
    for (int i = 2; i <= n; ++i) lg2[i] = lg2[i >> 1] + 1;
    for (int i = 1; i <= n; ++i) st[0][i] = i;
    for (int k = 1; (1 << k) <= n; ++k) {
        for (int i = 1; i + (1 << k) - 1 <= n; ++i) {
            st[k][i] = better(st[k - 1][i], st[k - 1][i + (1 << (k - 1))]);
        }
    }

    while (q--) {
        int l, r;
        cin >> l >> r;
        int rt = query_max(l, r);
        ll ans = v[rt];
        if (l < rt) {
            ll sgn_rt = (depL[rt] & 1) ? -1LL : 1LL;
            ll sgn_l = (depL[l] & 1) ? -1LL : 1LL;
            ll left_part = (sumL[l] - sumL[lc[rt]]) + sgn_l * (v[l] + val[rc[l]]);
            ans += sgn_rt * left_part;
        }
        if (r > rt) {
            ll right_part = (sumR[r] - sumR[rc[rt]]) + (v[r] - val[lc[r]]);
            ans += right_part;
        }
        cout << ans << '\n';
    }

    return 0;
}
```

