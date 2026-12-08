---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-I"
tier: "silver"
topic: "数论GCD/线段树"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-I. 好划分 (Good Partitions)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥈 银牌题
- **核心考点**：数论GCD/线段树

---

- **时间限制**：1 second
- **内存限制**：1024 megabytes

### 题目描述

Lawliet 有一个长度为 $n$ 的数列 $a_1, a_2, \dots, a_n$，他想知道存在多少个“好划分大小（good partition size）”。

一个划分大小 $k$ 被称为好划分大小，当且仅当它满足 $1 \le k \le n$，且按大小 $k$ 将数列 $a$ 划分为若干段后，得到的每一段子序列都是非递减的。划分方式如下：
- 数列 $a$ 被划分为 $\lceil \frac{n}{k} \rceil$ 段。
- 对于第 $i$ 段（$1 \le i \le \lceil \frac{n}{k} \rceil - 1$），其元素为 $a_{(i-1) \times k + 1}, a_{(i-1) \times k + 2}, \dots, a_{i \times k}$。
- 对于第 $\lceil \frac{n}{k} \rceil$ 段，其元素为 $a_{(\lceil \frac{n}{k} \rceil - 1) \times k + 1}, \dots, a_n$。注意最后一段的长度可能小于 $k$。

Lawliet 觉得这个问题太简单了，所以他将进行 $q$ 次修改。每次修改给出两个正整数 $p$ 和 $v$，表示将 $a_p$ 的值修改为 $v$。

你的任务是帮助 Lawliet 计算在任何修改之前，以及在每次修改之后，好划分大小的数量。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10$），表示测试用例的数量。

对于每个测试用例，第一行包含两个整数 $n$（$1 \le n \le 2 \cdot 10^5$）和 $q$（$1 \le q \le 2 \cdot 10^5$），分别表示数列的长度和修改次数。

第二行包含 $n$ 个整数，表示数列 $a_1, a_2, \dots, a_n$（$1 \le a_i \le 2 \cdot 10^9$）。

接下来的 $q$ 行，每行包含两个整数 $p$（$1 \le p \le n$）和 $v$（$1 \le v \le 2 \cdot 10^9$），表示将数列中第 $p$ 个位置的元素修改为 $v$。

保证所有测试用例的 $n$ 之和与 $q$ 之和分别不超过 $2 \cdot 10^5$。

### 输出格式

对于每个测试用例，输出 $q + 1$ 行，分别表示在任何修改之前以及每次修改之后的好划分大小的数量。

### 样例

**输入**
```
1
5 2
4 3 2 6 1
2 5
3 5
```

**输出**
```
1
2
3
```

### 样例解释

初始时，唯一的好划分大小是 $k = 1$。

第一次修改后，数列变为 $[4, 5, 2, 6, 1]$。$k = 1$ 和 $k = 2$ 都是好划分大小。

第二次修改后，数列变为 $[4, 5, 5, 6, 1]$。好划分大小为 $k = 1$、$k = 2$ 和 $k = 4$。

---

## 题解

### 核心思路

定义**下降位置（断点）**集合为：
$$S = \{i \in [1, n - 1] \mid a_i > a_{i+1}\}$$

按大小 $k$ 将数列划分为若干段后，每一段都非递减，当且仅当没有任何一个下降位置 $i \in S$ 落在某一段的内部——也就是说，每一个 $i \in S$ 都必须是某一段的右端点，即：
$$\forall i \in S,\quad k \mid i$$

这等价于：
$$k \mid G, \quad \text{其中 } G = \gcd_{i \in S} i$$

分两种情况讨论：
1. 若 $S = \emptyset$（此时 $G = 0$），说明整个数列已经是非递减的，任意 $k \in [1, n]$ 都是好划分大小，答案为 $n$。
2. 若 $S \ne \emptyset$（此时 $1 \le G \le n - 1$），好划分大小的数量恰好为 $G$ 的正约数个数 $d(G)$（因为 $G$ 的所有正约数均不超过 $n$）。

每次单点修改 $a_p = v$ 只会影响至多两个相邻位置 $p - 1$ 和 $p$ 是否属于集合 $S$。因此：
- 预处理 $1 \dots 2 \cdot 10^5$ 内每个数的正约数个数 `div_cnt[x]`；
- 使用线段树维护区间 $[1, n - 1]$ 上所有下标的 $\gcd$：若 $a_i > a_{i+1}$，叶子 $i$ 的值为 $i$，否则为 $0$；
- 每次修改更新至多两个叶子节点，查询根节点的 $\gcd$ 值 $G$ 即可 $O(1)$ 得到答案。

### 复杂度分析
- **时间复杂度**：预处理约数个数 $O(N \log N)$；每个测试用例建树 $O(n)$，单次修改 $O(\log n \cdot \log n)$（线段树节点合并求 $\gcd$），总复杂度 $O(N \log N + (n + q) \log^2 n)$。
- **空间复杂度**：$O(N)$，用于存储约数个数数组和线段树。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

static constexpr int MAXN = 200005;
int div_cnt[MAXN];

struct SegTree {
    int n;
    vector<int> tr;

    void init(int _n) {
        n = _n;
        tr.assign(4 * max(1, n) + 5, 0);
    }

    void update(int idx, int val, int node, int l, int r) {
        if (l == r) {
            tr[node] = val;
            return;
        }
        int mid = (l + r) >> 1;
        if (idx <= mid) update(idx, val, node << 1, l, mid);
        else update(idx, val, node << 1 | 1, mid + 1, r);
        tr[node] = std::gcd(tr[node << 1], tr[node << 1 | 1]);
    }

    void update(int idx, int val) {
        if (n <= 0) return;
        update(idx, val, 1, 1, n);
    }

    int query() const {
        return n <= 0 ? 0 : tr[1];
    }
};

void solve() {
    int n, q;
    cin >> n >> q;
    vector<int> a(n + 1);
    for (int i = 1; i <= n; ++i) cin >> a[i];

    SegTree seg;
    seg.init(n - 1);
    for (int i = 1; i < n; ++i) {
        if (a[i] > a[i + 1]) seg.update(i, i);
    }

    auto answer = [&]() {
        int g = seg.query();
        cout << (g == 0 ? n : div_cnt[g]) << '\n';
    };

    answer();
    while (q--) {
        int p, v;
        cin >> p >> v;
        a[p] = v;
        if (p > 1) seg.update(p - 1, a[p - 1] > a[p] ? p - 1 : 0);
        if (p < n) seg.update(p, a[p] > a[p + 1] ? p : 0);
        answer();
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    for (int i = 1; i < MAXN; ++i) {
        for (int j = i; j < MAXN; j += i) {
            ++div_cnt[j];
        }
    }

    int T;
    cin >> T;
    while (T--) solve();
    return 0;
}
```


