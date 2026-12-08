---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-F"
tier: "gold"
topic: "柯西不等式、WQS 二分、决策单调性"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-F. 双十一 (Double 11)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥇 金牌题
- **核心考点**：柯西不等式、WQS 二分、决策单调性

---

- **时间限制**：6 seconds
- **内存限制**：1024 megabytes

### 题目描述

随着双十一购物节临近，一家商店正在为活动管理其畅销商品。

共有 $n$ 种畅销商品，第 $i$ 种商品的日销量为 $s_i$。商品需要多次补货以满足销售需求，但由于仓库空间有限，总库存不能超过仓储容量。

如果每次只为一种商品补货，工作量会太大。为了优化补货，商店决定将这 $n$ 种商品分成 $m$ 组，并为每组分配一个补货参数。对于第 $j$ 组，补货参数 $k_j$ 是一个正实数，这意味着对于该组中的每种商品 $i$，每次补货会准备 $k_j \cdot s_i$ 的货量，并且平均每天补货 $\frac{1}{k_j}$ 次。注意 $k_j$ 可以大于、小于或等于 $1$。

设 $c_i$ 表示第 $i$ 种商品所属的组号。仓库中的最大库存可以表示为 $\sum_{i=1}^n k_{c_i} \cdot s_i$。由于仓库容量限制，该值不能超过 $1$。

你的任务是找到一种方案，将 $n$ 种商品分成 $m$ 组并为每组分配补货参数，使得在满足仓库容量限制的前提下，每天的总补货次数最小，即：在满足 $\sum_{i=1}^n k_{c_i} \cdot s_i \le 1$ 的条件下，最小化 $\sum_{i=1}^n \frac{1}{k_{c_i}}$。为方便起见，你需要输出最小答案的平方根，即 $\sqrt{\sum_{i=1}^n \frac{1}{k_{c_i}}}$。注意，你可以为不同的组分配相同的补货参数。

### 输入格式

第一行包含两个整数 $n$ 和 $m$（$1 \le m \le n \le 2 \cdot 10^5$），分别表示商品种类数和分组数。

第二行包含 $n$ 个整数 $s_i$（$1 \le s_i \le 10^5$），表示第 $i$ 种商品的日销量。

### 输出格式

输出一个实数，表示答案。如果你的输出与标准答案的相对误差或绝对误差不超过 $10^{-9}$，则认为正确。

### 样例

**输入 1**
```
4 2
1 2 3 4
```

**输出 1**
```
6.1911471295571
```

**输入 2**
```
10 3
1 2 3 4 5 6 7 8 9 10
```

**输出 2**
```
22.5916253665141
```

### 样例解释

对于第一个样例，令 $k_1 = \frac{1}{3 + \sqrt{21}}$，$k_2 = \frac{1}{7 + \sqrt{21}}$，且 $c_1 = c_2 = 1$，$c_3 = c_4 = 2$。此时最大库存为 $(1 + 2)k_1 + (3 + 4)k_2 = 1$，总补货次数为 $\frac{2}{k_1} + \frac{2}{k_2} = 20 + 4\sqrt{21}$。因此，答案为 $\sqrt{20 + 4\sqrt{21}} \approx 6.1911471295571$，这是最小值。

---

## 题解

### 核心思路

1. **利用柯西不等式化简目标函数**：
   设第 $j$ 组包含 $c_j$ 种商品，其日销量之和为 $S_j$，补货参数为 $k_j > 0$。我们需要在 $\sum_{j=1}^m k_j S_j \le 1$ 的条件下最小化 $\sum_{j=1}^m \frac{c_j}{k_j}$。
   由柯西不等式：
   $$\left(\sum_{j=1}^m k_j S_j\right)\left(\sum_{j=1}^m \frac{c_j}{k_j}\right) \ge \left(\sum_{j=1}^m \sqrt{c_j S_j}\right)^2$$
   当且仅当 $k_j \propto \sqrt{\frac{c_j}{S_j}}$ 且 $\sum_{j=1}^m k_j S_j = 1$ 时取等。因此题目要求的最小答案平方根恰好为：
   $$\min \sum_{j=1}^m \sqrt{c_j S_j}$$

2. **排序与区间划分性质**：
   将商品按日销量 $s_1 \le s_2 \le \dots \le s_n$ 升序排序。对于任意固定的分组大小序列，较大的销量应分到较小的组以降低 $\sqrt{c_j S_j}$ 的边际增长，因此一定存在一个最优方案将排序后的序列划分为 $m$ 个连续区间。

3. **四边形不等式与 WQS 二分 + 决策单调性**：
   设前缀和 $P_i = \sum_{t=1}^i s_t$，区间 $(l, r]$ 的代价为 $w(l, r) = \sqrt{(r - l)(P_r - P_l)}$。
   可以证明，由于 $s_i$ 单调递增，区间平均值单调递增，代价函数 $w(l, r)$ 满足**四边形不等式（Monge 性质）**：对任意 $a < b < c < d$，有
   $$w(a, d) + w(b, c) \ge w(a, c) + w(b, d)$$
   由此直接得到两个关键结论：
   - 最优答案关于分组数 $m$ 是下凸函数，可以用 **WQS 二分**去掉“恰好分 $m$ 组”的限制：每新开一组附加惩罚 $\lambda \ge 0$，求最小化 $dp[n]$ 时的最优组数 $cnt[n]$，二分 $\lambda$ 使 $cnt[n] \approx m$，最终答案为 $dp[n] - m \cdot \lambda$。
   - 内层转移 $dp[i] = \min_{0 \le j < i} \{dp[j] + w(j, i) + \lambda\}$ 满足**决策单调性**（最优决策点随 $i$ 单调不降），可以用**单调队列 + 二分**维护每个决策点支配的区间，单次 DP 复杂度 $O(n \log n)$。

   由于要求 $10^{-9}$ 精度，WQS 二分使用 `long double` 并迭代约 $70 \sim 80$ 次即可。

### 复杂度分析
- **时间复杂度**：$O(n \log n \log \epsilon^{-1})$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ld = long double;
using ll = long long;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<ll> s(n + 1), pref(n + 1, 0);
    for (int i = 1; i <= n; ++i) cin >> s[i];
    sort(s.begin() + 1, s.end());
    for (int i = 1; i <= n; ++i) pref[i] = pref[i - 1] + s[i];

    auto cost = [&](int l, int r) -> ld {
        return sqrtl((ld)(r - l) * (ld)(pref[r] - pref[l]));
    };

    vector<ld> dp(n + 1);
    vector<int> cnt(n + 1);

    struct Node {
        int j, l, r;
    };
    vector<Node> dq(n + 5);

    auto check = [&](ld lam) -> pair<ld, int> {
        dp[0] = 0;
        cnt[0] = 0;
        int head = 0, tail = 0;
        dq[tail++] = {0, 1, n};

        auto val = [&](int j, int i) -> ld {
            return dp[j] + cost(j, i) + lam;
        };

        for (int i = 1; i <= n; ++i) {
            while (head < tail && dq[head].r < i) head++;
            int best = dq[head].j;
            dp[i] = val(best, i);
            cnt[i] = cnt[best] + 1;

            if (i == n) break;

            int pos = n + 1;
            while (head < tail) {
                int j = dq[tail - 1].j;
                int L = max(dq[tail - 1].l, i + 1);
                int R = dq[tail - 1].r;
                if (val(i, L) < val(j, L)) {
                    pos = L;
                    tail--;
                } else {
                    int lo = L, hi = R;
                    while (lo <= hi) {
                        int mid = (lo + hi) >> 1;
                        if (val(i, mid) < val(j, mid)) {
                            pos = mid;
                            hi = mid - 1;
                        } else {
                            lo = mid + 1;
                        }
                    }
                    dq[tail - 1].r = pos - 1;
                    break;
                }
            }
            if (pos <= n) {
                dq[tail++] = {i, pos, n};
            }
        }
        return {dp[n], cnt[n]};
    };

    ld lo = 0, hi = cost(0, n);
    for (int iter = 0; iter < 75; ++iter) {
        ld mid = (lo + hi) * 0.5L;
        auto [v, c] = check(mid);
        if (c >= m) lo = mid;
        else hi = mid;
    }

    auto [v, c] = check(lo);
    ld ans = v - lo * m;
    cout << fixed << setprecision(12) << ans << "\n";
    return 0;
}
```
