---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-M"
tier: "bronze"
topic: "笛卡尔树/数论"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-M. Make It Divisible

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥉 铜牌题
- **核心考点**：笛卡尔树/数论

---

### 题目描述

给定一个长度为 $n$ 的正整数序列 $a_1, a_2, \cdots, a_n$。如果对于区间 $[l, r]$（$1 \le l \le r \le n$），存在一个整数 $d$ 满足 $l \le d \le r$，且对所有 $l \le i \le r$ 都有 $a_i$ 能被 $a_d$ 整除，则称区间 $[l, r]$ 为**可整除区间（divisible interval）**。如果对所有 $1 \le l \le r \le n$，区间 $[l, r]$ 都是可整除区间，则称整个序列为**可整除序列（divisible sequence）**。

现在给定另一个长度为 $n$ 的序列 $b_1, b_2, \cdots, b_n$ 和一个整数 $k$，请你找出所有满足 $1 \le x \le k$ 且序列 $b_1 + x, b_2 + x, \cdots, b_n + x$ 为可整除序列的整数 $x$。由于满足条件的整数可能很多，你只需要输出所有合法整数 $x$ 的个数以及它们的和。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 500$），表示测试数据的组数。对于每组测试数据：

- 第一行包含两个整数 $n$ 和 $k$（$1 \le n \le 5 \times 10^4$，$1 \le k \le 10^9$）。
- 第二行包含 $n$ 个整数 $b_1, b_2, \cdots, b_n$（$1 \le b_i \le 10^9$）。

保证所有测试数据中 $n$ 的总和不超过 $5 \times 10^4$。

### 输出格式

对于每组测试数据，输出一行两个用空格分隔的整数，第一个整数表示合法 $x$ 的个数，第二个整数表示所有合法 $x$ 的总和。

### 样例

#### 输入

```
3
5 10
7 79 1 7 1
2 1000000000
1 2
1 100
1000000000
```

#### 输出

```
3 8
0 0
100 5050
```

### 样例解释

- 第一组测试数据中，$x = 1, x = 2, x = 5$ 是合法的，个数为 $3$，总和为 $1 + 2 + 5 = 8$。
- 第三组测试数据中，所有 $1 \le x \le 100$ 均合法，个数为 $100$，总和为 $5050$。

---

## 题解

### 核心思路

1. **笛卡尔树刻画可整除序列**：
   一个正整数序列 $a_1, \dots, a_n$ 是可整除序列，当且仅当每个区间的最小值都能整除该区间内的所有元素。这等价于：在 $a$ 的**小根笛卡尔树**上，每个节点的权值都能整除其所有子节点的权值（由整除的传递性，这等价于整除子树内所有节点）。

2. **平移不变性与候选 $x$ 的范围**：
   将序列整体加上 $x$ 得到 $b_i + x$，任意两个元素的大小关系不变，因此 $b_i + x$ 的小根笛卡尔树形态与原序列 $b_i$ **完全相同**。
   - **特判**：如果原序列所有元素均相等，则任意 $1 \le x \le k$ 均合法，个数为 $k$，总和为 $\frac{k(k+1)}{2}$。
   - **一般情况**：设 $m = \min_i b_i$（即笛卡尔树的根）。因为根的权值 $m + x$ 必须整除所有 $b_i + x$，所以 $(m + x) \mid (b_i - m)$ 对所有 $i$ 成立，从而 $(m + x)$ 必须整除：
     $$g = \gcd_{i=1}^{n-1} |b_{i+1} - b_i|$$
   - 由于元素不全相等，有 $1 \le g \le 10^9$。枚举 $g$ 的所有正约数 $d$，即可得到所有候选 $x = d - m$（需满足 $1 \le x \le k$）。$10^9$ 以内整数的约数个数最多为 $1344$ 个。

3. **验证候选 $x$**：
   建出 $b$ 的小根笛卡尔树，提取所有满足 $b_u < b_v$ 的父子边 $(u, v)$。对于每个候选 $x$，逐条检查是否满足 $(b_u + x) \mid (b_v - b_u)$，一旦不满足立即剪枝退出。

### 复杂度分析
- **时间复杂度**：$O(n + \sqrt{V} + d(g) \cdot n)$，其中 $V = 10^9$，$d(g) \le 1344$ 为 $g$ 的约数个数，实际运行中由于剪枝远快于最坏上界。
- **空间复杂度**：$O(n)$，用于存储序列和笛卡尔树边。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n;
    long long k;
    cin >> n >> k;
    vector<long long> b(n);
    long long mn = 2e9;
    for (int i = 0; i < n; i++) {
        cin >> b[i];
        mn = min(mn, b[i]);
    }

    long long g = 0;
    for (int i = 0; i + 1 < n; i++) {
        g = std::gcd(g, llabs(b[i + 1] - b[i]));
    }
    if (g == 0) {
        cout << k << " " << k * (k + 1) / 2 << "\n";
        return;
    }

    // 建立小根笛卡尔树
    vector<int> ls(n, -1), rs(n, -1), st;
    st.reserve(n);
    for (int i = 0; i < n; i++) {
        int last = -1;
        while (!st.empty() && b[st.back()] > b[i]) {
            last = st.back();
            st.pop_back();
        }
        if (!st.empty()) rs[st.back()] = i;
        ls[i] = last;
        st.push_back(i);
    }

    vector<pair<long long, long long>> edges;
    edges.reserve(n);
    for (int u = 0; u < n; u++) {
        if (ls[u] != -1 && b[ls[u]] > b[u]) {
            edges.emplace_back(b[u], b[ls[u]] - b[u]);
        }
        if (rs[u] != -1 && b[rs[u]] > b[u]) {
            edges.emplace_back(b[u], b[rs[u]] - b[u]);
        }
    }

    vector<long long> divs;
    for (long long d = 1; d * d <= g; d++) {
        if (g % d == 0) {
            divs.push_back(d);
            if (d * d != g) divs.push_back(g / d);
        }
    }

    long long cnt = 0, sum = 0;
    for (long long d : divs) {
        long long x = d - mn;
        if (x < 1 || x > k) continue;
        bool ok = true;
        for (const auto& [bu, diff] : edges) {
            if (diff % (bu + x) != 0) {
                ok = false;
                break;
            }
        }
        if (ok) {
            cnt++;
            sum += x;
        }
    }
    cout << cnt << " " << sum << "\n";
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


