---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-D"
tier: "gold"
topic: "贪心、构造、RMQ、第 k 小"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-D. 最近错排 (Closest Derangement)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥇 金牌题
- **核心考点**：贪心、构造、RMQ、第 k 小

---

- **时间限制**：3 seconds
- **内存限制**：1024 megabytes

### 题目描述

Blackbird 有一个长度为 $n$ 的排列 $p$。他想找到 $p$ 的一个错排 $q$，即 $q$ 是另一个长度为 $n$ 的排列，满足对于每个 $i = 1, 2, \dots, n$ 都有 $q_i \neq p_i$。同时，需要最小化 $\sum_{i=1}^n |p_i - q_i|$。满足上述条件的排列 $q$ 被称为 $p$ 的**最近错排（closest derangement）**。

$p$ 的最近错排可能有多个，你的任务是输出字典序第 $k$ 小的最近错排。如果 $p$ 的最近错排少于 $k$ 个，输出 `-1`。

长度为 $n$ 的排列是指由 $1$ 到 $n$ 的正整数组成、且所有元素互不相同的长度为 $n$ 的序列。排列可以按字典序排序：设 $a$ 和 $b$ 是两个不同的长度为 $n$ 的排列，则 $a < b$ 当且仅当在最小的满足 $a_i \neq b_i$ 的下标 $i$ 处，有 $a_i < b_i$。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。

对于每个测试用例，第一行包含两个正整数 $n$（$2 \le n \le 2 \cdot 10^5$）和 $k$（$1 \le k \le 10^9$）。

第二行包含 $n$ 个正整数 $p_1, p_2, \dots, p_n$，表示排列 $p$。

保证所有测试用例的 $n$ 之和不超过 $10^6$。

### 输出格式

对于每个测试用例，如果存在至少 $k$ 个最近错排，在一行中输出 $n$ 个用空格分隔的正整数 $q_1, q_2, \dots, q_n$，表示 $p$ 的字典序第 $k$ 小的最近错排。否则，输出 `-1`。

### 样例

**输入**
```
2
2 2
2 1
3 2
1 2 3
```

**输出**
```
-1
3 1 2
```

### 样例解释

对于第一个测试用例，$[1, 2]$ 是唯一的最近错排，因此输出 `-1`。

对于第二个测试用例，$[2, 3, 1]$ 和 $[3, 1, 2]$ 都是 $p$ 的最近错排，且 $[3, 1, 2]$ 在字典序上大于 $[2, 3, 1]$。

---

## 题解

### 核心思路

1. **刻画所有最近错排的结构**：
   将 $q_i$ 写成 $q_i = f(p_i)$，其中 $f$ 是 $\{1, \dots, n\}$ 上的一个错排（$f(x) \neq x$），目标是最小化 $\sum_{x=1}^n |x - f(x)|$。
   显然对每个 $x$ 有 $|x - f(x)| \ge 1$，因此总和至少为 $n$。按 $n$ 的奇偶性分类：
   - **$n$ 为偶数**：下界 $n$ 可取到，且当且仅当每个 $x$ 满足 $|x - f(x)| = 1$，唯一对应相邻两两对换：$f = (2, 1, 4, 3, \dots, n, n-1)$。因此最近错排只有 $1$ 个，若 $k > 1$ 输出 `-1`，否则直接输出 $q_i = f(p_i)$。
   - **$n$ 为奇数**：由于 $\sum_{x=1}^n (x - f(x)) = 0$，所以 $\sum_{x=1}^n |x - f(x)|$ 必为偶数，故最小值至少为 $n + 1$。要达到 $n + 1$，必须有 $n - 1$ 个位置满足 $|x - f(x)| = 1$、恰好 $1$ 个位置满足 $|x - f(x)| = 2$。
     这对应于将 $\{1, \dots, n\}$ 划分为：一个长度为 $3$ 的连续三元环 $\{2j+1, 2j+2, 2j+3\}$（$0 \le j \le \frac{n-3}{2}$），其余前缀 $\{1, \dots, 2j\}$ 和后缀 $\{2j+4, \dots, n\}$ 唯一地两两相邻对换。三元环有两种方向：
     - 类型 $0$：$2j+1 \to 2j+2 \to 2j+3 \to 2j+1$；
     - 类型 $1$：$2j+1 \to 2j+3 \to 2j+2 \to 2j+1$。
     因此，$n$ 为奇数时恰好有 $2 \times \frac{n-1}{2} = n - 1$ 个最近错排！若 $k > n - 1$ 输出 `-1`。

2. **$O(1)$ 比较两个候选错排的字典序**：
   记 $pos[v]$ 为值 $v$ 在排列 $p$ 中的下标（即 $p_{pos[v]} = v$）。比较两个候选错排 $f_1 = (j_1, t_1)$ 与 $f_2 = (j_2, t_2)$ 对应的排列 $q^{(1)}$ 与 $q^{(2)}$，只需找到最小的下标 $i$ 使得 $f_1(p_i) \neq f_2(p_i)$，即在所有满足 $f_1(v) \neq f_2(v)$ 的值 $v$ 中，找到 $pos[v]$ 最小的 $v^*$，然后比较 $f_1(v^*)$ 与 $f_2(v^*)$。

   观察 $f_1$ 与 $f_2$ 的差异集合（不妨设 $j_1 \le j_2$）：
   - 在 $v \le 2j_1$ 和 $v \ge 2j_2 + 4$ 处，两者完全相同。
   - 在中间区间 $[2j_1 + 4, 2j_2]$（当 $j_1 + 2 \le j_2$ 时非空）内，两者对换的奇偶配对完全错开，因此**该区间内所有 $v$ 都满足 $f_1(v) \neq f_2(v)$**！我们可以用 ST 表（RMQ）在 $O(1)$ 时间内查出该区间中 $pos[v]$ 最小的 $v$。
   - 剩下的差异点只可能出现在两个三元块 $\{2j_1+1, 2j_1+2, 2j_1+3\}$ 和 $\{2j_2+1, 2j_2+2, 2j_2+3\}$ 中，至多 $6$ 个点，直接暴力枚举取 $pos[v]$ 最小者即可。

3. **求第 $k$ 小**：
   将 $n - 1$ 个候选错排放入数组，使用上述 $O(1)$ 比较器调用 `std::nth_element` 即可在 $O(n)$ 期望时间内找出第 $k$ 小的错排并输出。

### 复杂度分析
- **时间复杂度**：建立 ST 表为 $O(n \log n)$，`nth_element` 为期望 $O(n)$，总时间复杂度 $O(n \log n)$。
- **空间复杂度**：$O(n \log n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Cand {
    int j, t; // 三元环位于 [2j+1, 2j+3], t=0: (2j+2, 2j+3, 2j+1), t=1: (2j+3, 2j+1, 2j+2)
};

inline int eval(const Cand& c, int v) {
    int L = 2 * c.j + 1;
    if (v < L) return (v & 1) ? v + 1 : v - 1;
    if (v > L + 2) return (v & 1) ? v - 1 : v + 1;
    if (c.t == 0) {
        if (v == L) return L + 1;
        if (v == L + 1) return L + 2;
        return L;
    } else {
        if (v == L) return L + 2;
        if (v == L + 1) return L;
        return L + 1;
    }
}

void solve() {
    int n, k;
    cin >> n >> k;
    vector<int> p(n + 1), pos(n + 1);
    for (int i = 1; i <= n; ++i) {
        cin >> p[i];
        pos[p[i]] = i;
    }

    if (n % 2 == 0) {
        if (k > 1) {
            cout << -1 << "\n";
            return;
        }
        for (int i = 1; i <= n; ++i) {
            int v = p[i];
            int q = (v & 1) ? v + 1 : v - 1;
            cout << q << (i == n ? '\n' : ' ');
        }
        return;
    }

    if (k > n - 1) {
        cout << -1 << "\n";
        return;
    }

    int lg = __lg(n) + 1;
    vector<vector<int>> st(lg, vector<int>(n + 1));
    for (int i = 1; i <= n; ++i) st[0][i] = i;
    auto better = [&](int a, int b) {
        return pos[a] < pos[b] ? a : b;
    };
    for (int b = 1; b < lg; ++b) {
        for (int i = 1; i + (1 << b) - 1 <= n; ++i) {
            st[b][i] = better(st[b - 1][i], st[b - 1][i + (1 << (b - 1))]);
        }
    }
    auto query_min = [&](int l, int r) {
        int b = __lg(r - l + 1);
        return better(st[b][l], st[b][r - (1 << b) + 1]);
    };

    auto cmp = [&](const Cand& a, const Cand& b) {
        if (a.j == b.j && a.t == b.t) return false;
        int j1 = min(a.j, b.j), j2 = max(a.j, b.j);
        int best_v = -1;
        auto upd = [&](int v) {
            if (eval(a, v) != eval(b, v)) {
                if (best_v == -1 || pos[v] < pos[best_v]) best_v = v;
            }
        };
        for (int v = 2 * j1 + 1; v <= 2 * j1 + 3; ++v) upd(v);
        if (j2 != j1) {
            for (int v = 2 * j2 + 1; v <= 2 * j2 + 3; ++v) upd(v);
            if (2 * j1 + 4 <= 2 * j2) {
                upd(query_min(2 * j1 + 4, 2 * j2));
            }
        }
        return eval(a, best_v) < eval(b, best_v);
    };

    vector<Cand> cands;
    cands.reserve(n - 1);
    for (int j = 0; j < (n - 1) / 2; ++j) {
        cands.push_back({j, 0});
        cands.push_back({j, 1});
    }

    nth_element(cands.begin(), cands.begin() + (k - 1), cands.end(), cmp);
    Cand ans = cands[k - 1];
    for (int i = 1; i <= n; ++i) {
        cout << eval(ans, p[i]) << (i == n ? '\n' : ' ');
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
