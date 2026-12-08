---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-A"
tier: "silver"
topic: "线段树/数学计数"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-A. Average of Averages（平均值的平均值）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥈 银牌题
- **核心考点**：线段树/数学计数

---

**时间限制**：1s

### 题意

平均值的平均值并不总是等于平均值。

VegiCat 刚刚学习了线段树，想用它来练习。对于一个正整数 $n$，他考虑序列 $a_i = i$（$1 \le i \le n$）。他决定建一棵线段树来回答该序列上的区间平均值查询。

在 VegiCat 的线段树中，每个节点对应一个区间 $[l, r]$，并存储一个值 $v_{l, r}$，VegiCat 希望它代表该区间的平均值。根节点对应整个区间 $[1, n]$。

然而，VegiCat 错误地认为，父区间的平均值总是等于其两个子节点中存储值的平均值。因此，他将两个子节点中存储的值相加再除以 $2$。

VegiCat 首先调用 $\text{Build}(1, n)$ 构造线段树。线段树建好后，他通过调用 $\text{Query}(1, n, L, R)$ 来回答区间 $[L, R]$ 的查询。这两个递归过程如算法 1 所示：

```text
Algorithm 1 Build and Query
1: procedure Build(l, r)
2:     if l = r then
3:         v_{l,l} <- a_l
4:         return
5:     end if
6:     m <- floor((l + r) / 2)
7:     Build(l, m)
8:     Build(m + 1, r)
9:     v_{l,r} <- (v_{l,m} + v_{m+1,r}) / 2
10: end procedure

11: procedure Query(l, r, L, R)
12:     if L <= l and r <= R then
13:         return v_{l,r}
14:     end if
15:     m <- floor((l + r) / 2)
16:     if R <= m then
17:         return Query(l, m, L, R)
18:     else if L > m then
19:         return Query(m + 1, r, L, R)
20:     end if
21:     x <- Query(l, m, L, R)
22:     y <- Query(m + 1, r, L, R)
23:     return (x + y) / 2
24: end procedure
```

尽管 VegiCat 的算法在一般情况下是错误的，但对于某些区间，它仍能返回正确的平均值。请你统计这样的区间数量。

对于一个区间 $[L, R]$，其真实的平均值为
$$\frac{\sum_{i=L}^{R} a_i}{R - L + 1}$$

更准确地说，请你统计满足 $1 \le L \le R \le n$ 且
$$\text{Query}(1, n, L, R) = \frac{\sum_{i=L}^{R} a_i}{R - L + 1}$$
的数对 $(L, R)$ 的个数。

所有平均值均按精确有理数计算，不进行舍入或截断。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。接下来是各测试用例的描述。

接下来的 $T$ 行，每行包含一个整数 $n$（$1 \le n \le 10^6$），表示序列的长度。

保证所有测试用例中 $n$ 的总和不超过 $2 \cdot 10^6$。

### 输出格式

对于每个测试用例，输出一个整数——VegiCat 的查询过程能精确返回真实平均值的区间 $[L, R]$ 的数量。

### 样例

**Sample Input 1**
```
3
1
5
14
```

**Sample Output 1**
```
1
10
35
```

### 样例解释

对于第二个测试用例，$n = 5$，共有 $10$ 个合法区间：
$$[1, 1], [1, 2], [2, 2], [2, 3], [2, 5], [3, 3], [3, 4], [4, 4], [4, 5], [5, 5]$$

例如，查询 $[2, 5]$ 返回
$$\frac{\frac{2+3}{2} + \frac{4+5}{2}}{2} = \frac{7}{2}$$
这恰好等于 $2, 3, 4, 5$ 的真实平均值，因此 $[2, 5]$ 被计入。

相反，查询 $[1, 5]$ 返回
$$\frac{\frac{\frac{1+2}{2} + 3}{2} + \frac{4+5}{2}}{2} = \frac{27}{8}$$
而其真实平均值为 $3$，因此 $[1, 5]$ 不被计入。

---

## 题解

### 核心思路

由于 $a_i = i$，区间 $[L, R]$ 的真实平均值恰好为 $\frac{L + R}{2}$。

每个长度大于 $1$ 的查询区间 $[L, R]$ 在线段树中都有唯一的分裂节点 $[l, r]$（满足 $L \le m < R$，其中 $m = \lfloor \frac{l+r}{2} \rfloor$）。在该节点处，$\text{Query}(l, r, L, R)$ 返回：
$$\frac{\text{Query}(l, m, L, m) + \text{Query}(m + 1, r, m + 1, R)}{2}$$

令其等于真实平均值 $\frac{L + R}{2}$，移项得：
$$\text{Query}(l, m, L, m) - L = R - \text{Query}(m + 1, r, m + 1, R)$$

左右两边分别只依赖于 $L$ 和 $R$！记左式为 $A(L)$，右式为 $B(R)$，则跨越节点 $[l, r]$ 中点的合法区间数，就是满足 $A(L) = B(R)$ 的数对 $(L, R)$ 的个数。

**关键优化（记忆化本质不同的子树长度）**：
对于序列 $a_i = i$，将所有下标整体平移 $c$ 会使线段树节点的值和查询结果同步平移 $c$，因此**任意节点 $[l, r]$ 内部的合法区间总数只取决于其长度 $s = r - l + 1$**。
而在一棵大小为 $n$ 的线段树中，每一层节点的长度最多只有两种（$\lfloor n / 2^d \rfloor$ 与 $\lceil n / 2^d \rceil$），因此整棵树中本质不同的子树长度不超过 $2 \lceil \log_2 n \rceil$ 种，且所有这些本质不同长度之和不超过 $3n$！

因此，只需对长度 $s$ 做记忆化搜索：
1. 递归计算左子树长度 $s_L = \lceil s/2 \rceil$ 与右子树长度 $s_R = \lfloor s/2 \rfloor$ 的答案；
2. 用一次 $O(s_L)$ 的自顶向下 DFS 求出所有 $A(L)$（$1 \le L \le s_L$），用一次 $O(s_R)$ 的 DFS 求出所有 $B(R)$（$s_L + 1 \le R \le s$）；
3. 将两个数组排序后双指针统计相等数对个数，即为跨越中点的合法区间数。

为避免浮点误差，由于树高不超过 $20$，将所有数值统一乘以 $2^{22}$ 后用 64 位整数精确计算，每次除以 $2$ 均为精确右移。

### 复杂度分析
- **时间复杂度**：所有本质不同长度之和为 $O(n)$，对各长度排序统计总耗时 $O(n \log n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int SHIFT = 22;
constexpr long long SCALE = 1LL << SHIFT;

unordered_map<int, long long> memo_v;   // v_{1, s} - 1 (scaled by SCALE)
unordered_map<int, long long> memo_ans;

long long get_v(int s) {
    if (s == 1) return 0;
    auto it = memo_v.find(s);
    if (it != memo_v.end()) return it->second;
    int sL = (s + 1) >> 1, sR = s >> 1;
    long long res = (get_v(sL) + 1LL * sL * SCALE + get_v(sR)) >> 1;
    return memo_v[s] = res;
}

// 收集左子树 [l, r] 中所有后缀查询 Query(l, r, L, r) - L
void collect_A(int l, int r, int k, long long acc, vector<long long>& out) {
    if (l == r) {
        long long val = acc + ((1LL * l * SCALE) >> k);
        out.push_back(val - 1LL * l * SCALE);
        return;
    }
    int m = (l + r) >> 1;
    long long v_right = 1LL * (m + 1) * SCALE + get_v(r - m);
    collect_A(l, m, k + 1, acc + (v_right >> (k + 1)), out);
    collect_A(m + 1, r, k, acc, out);
}

// 收集右子树 [l, r] 中所有前缀查询 R - Query(l, r, l, R)
void collect_B(int l, int r, int k, long long acc, vector<long long>& out) {
    if (l == r) {
        long long val = acc + ((1LL * l * SCALE) >> k);
        out.push_back(1LL * l * SCALE - val);
        return;
    }
    int m = (l + r) >> 1;
    long long v_left = 1LL * l * SCALE + get_v(m - l + 1);
    collect_B(l, m, k, acc, out);
    collect_B(m + 1, r, k + 1, acc + (v_left >> (k + 1)), out);
}

long long calc(int s) {
    if (s == 1) return 1;
    auto it = memo_ans.find(s);
    if (it != memo_ans.end()) return it->second;
    int sL = (s + 1) >> 1, sR = s >> 1;
    long long res = calc(sL) + calc(sR);

    vector<long long> A, B;
    A.reserve(sL);
    B.reserve(sR);
    collect_A(1, sL, 0, 0, A);
    collect_B(sL + 1, s, 0, 0, B);

    sort(A.begin(), A.end());
    sort(B.begin(), B.end());

    size_t i = 0, j = 0;
    while (i < A.size() && j < B.size()) {
        if (A[i] < B[j]) {
            ++i;
        } else if (A[i] > B[j]) {
            ++j;
        } else {
            long long val = A[i];
            long long c1 = 0, c2 = 0;
            while (i < A.size() && A[i] == val) { ++i; ++c1; }
            while (j < B.size() && B[j] == val) { ++j; ++c2; }
            res += c1 * c2;
        }
    }
    return memo_ans[s] = res;
}

void solve() {
    int n;
    cin >> n;
    cout << calc(n) << '\n';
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


