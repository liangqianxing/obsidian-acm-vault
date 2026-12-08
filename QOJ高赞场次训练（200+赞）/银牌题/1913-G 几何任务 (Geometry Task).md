---
contest: "3rd UCup S29: Metropolis (+208)"
qoj_id: "1913-G"
tier: "silver"
topic: "二分答案/贪心"
url: "https://qoj.ac/contest/1913"
status: "todo"
---

# 1913-G. 几何任务 (Geometry Task)

- **来源**：3rd UCup S29: Metropolis (+208)（[QOJ 原题场次](https://qoj.ac/contest/1913)）
- **分级**：🥈 银牌题
- **核心考点**：二分答案/贪心

---

- **输入文件**：标准输入
- **输出文件**：标准输出
- **时间限制**：2 秒
- **内存限制**：1024 MB

### 题意

二维平面上有 $n$ 条红色直线和 $n$ 条蓝色直线。第 $i$ 条红色直线的方程为 $y = a_i x + b_i$，第 $i$ 条蓝色直线的方程为 $x = c_i$。

定义将一条红色直线与一条蓝色直线配对的价值为它们交点的 $y$ 坐标。你需要将每条红色直线与恰好一条蓝色直线配对，从而得到 $n$ 个价值。求这 $n$ 个价值的**中位数**的最大可能值。

长度为 $n$ 的数组的中位数定义为数组中第 $\lceil \frac{n}{2} \rceil$ 大的元素。例如，数组 $[3, 4, 2]$ 的中位数是 $3$，数组 $[1, 1, 4, 5, 1, 4]$ 的中位数是 $4$。

### 输入格式

第一行包含测试数据组数 $T$（$1 \le T \le 10^5$）。接下来是各组测试数据的描述。

每组测试数据包含四行：
- 第一行包含一个整数 $n$（$1 \le n \le 10^5$）；
- 第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$-10^9 \le a_i \le 10^9$）；
- 第三行包含 $n$ 个整数 $b_1, b_2, \dots, b_n$（$-10^{18} \le b_i \le 10^{18}$）；
- 第四行包含 $n$ 个整数 $c_1, c_2, \dots, c_n$（$-10^9 \le c_i \le 10^9$）。

保证所有测试数据中 $n$ 的总和不超过 $10^5$。

### 输出格式

对于每组测试数据，输出一个整数，表示可能的最大中位数。

### 样例

#### 样例输入
```
3
5
0 5 -2 1 2
9 -4 0 10 5
-4 -1 4 -2 4
10
-6 3 1 0 6 -2 -4 3 0 10
22 65 11 1 -34 -1 -39 -28 25 24
10 9 1 -2 -5 8 -7 -10 -7 -7
1
101
48763
651
```

#### 样例输出
```
9
25
114514
```

---

## 题解

### 核心思路
求第 $K = \lceil n / 2 \rceil$ 大的最大可能值，显然可以**二分答案** $M$，转化为判定问题：是否存在一种红蓝直线的一一匹配，使得至少有 $K$ 对配对满足 $a_i c_j + b_i \ge M$。

先将蓝线的 $c_1, c_2, \dots, c_n$ 升序排序。对于给定的 $M$，每条红线 $i$ 能够合法匹配的蓝线下标集合有三种情况：
1. **$a_i = 0$**：若 $b_i \ge M$，则可以与任意蓝线匹配，记此类红线数量为 $\text{zero\_ok}$；否则无法产生贡献。
2. **$a_i > 0$**：要求 $c_j \ge \lceil \frac{M - b_i}{a_i} \rceil$，对应排序后 $c$ 数组的一个**后缀** $[L_i, n]$（二分查找确定 $L_i$）。
3. **$a_i < 0$**：要求 $c_j \le \lfloor \frac{M - b_i}{a_i} \rfloor$，对应排序后 $c$ 数组的一个**前缀** $[1, R_i]$（二分查找确定 $R_i$）。

在任意合法匹配中，前缀区间占用的蓝线可以向左压缩到最前的一段前缀，后缀区间占用的蓝线可以向右压缩到最后的一段后缀。因此我们只需分别贪心求出：
- 前缀区间的最大独立匹配数 $p_{\max}$：用桶 `cntR[r]` 统计右端点为 $r$ 的前缀区间个数，从 $r = 1$ 到 $n$ 扫描，维护 `p = min(r, p + cntR[r])`。
- 后缀区间的最大独立匹配数 $q_{\max}$：用桶 `cntL[l]` 统计左端点为 $l$ 的后缀区间个数，从 $l = n$ 到 $1$ 扫描，维护 `q = min(n - l + 1, q + cntL[l])`。

由于 $a_i = 0$ 且 $b_i \ge M$ 的红线可任意匹配剩余蓝线，总的最大合法匹配数即为：
$$\min(n, p_{\max} + q_{\max} + \text{zero\_ok})$$
判断该值是否 $\ge \lceil n / 2 \rceil$ 即可。

注意值域范围为 $[-2 \times 10^{18}, 2 \times 10^{18}]$，计算 $M - b_i$ 和整除上下取整时使用 `__int128` 即可完全避免溢出。

### 复杂度分析
- **时间复杂度**：单组测试数据 $O(n \log n \log V)$，其中 $V \approx 4 \times 10^{18}$；利用桶统计后每次 `check` 仅需 $O(n \log n)$（二分查找 $L_i, R_i$）。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using i128 = __int128_t;

long long floor_div(i128 a, i128 b) {
    // b > 0
    if (a >= 0) return (long long)(a / b);
    return (long long)(-(((-a) + b - 1) / b));
}

long long ceil_div(i128 a, i128 b) {
    // b > 0
    if (a >= 0) return (long long)((a + b - 1) / b);
    return (long long)(-(((-a)) / b));
}

void solve() {
    int n;
    cin >> n;
    vector<long long> a(n), b(n), c(n);
    for (int i = 0; i < n; ++i) cin >> a[i];
    for (int i = 0; i < n; ++i) cin >> b[i];
    for (int i = 0; i < n; ++i) cin >> c[i];
    sort(c.begin(), c.end());

    int need = (n + 1) / 2;
    vector<int> cntL(n + 2), cntR(n + 2);

    auto check = [&](long long mid) -> bool {
        fill(cntL.begin(), cntL.end(), 0);
        fill(cntR.begin(), cntR.end(), 0);
        int zero_ok = 0;
        for (int i = 0; i < n; ++i) {
            if (a[i] == 0) {
                if (b[i] >= mid) ++zero_ok;
            } else if (a[i] > 0) {
                // a[i] * x >= mid - b[i]
                i128 num = (i128)mid - (i128)b[i];
                i128 den = (i128)a[i];
                if (num > den * c[n - 1]) continue;
                if (num <= den * c[0]) {
                    ++cntL[1];
                } else {
                    long long need_x = ceil_div(num, den);
                    int idx = (int)(lower_bound(c.begin(), c.end(), need_x) - c.begin()) + 1;
                    if (idx <= n) ++cntL[idx];
                }
            } else {
                // (-a[i]) * x <= b[i] - mid
                i128 num = (i128)b[i] - (i128)mid;
                i128 den = (i128)(-a[i]);
                if (num < den * c[0]) continue;
                if (num >= den * c[n - 1]) {
                    ++cntR[n];
                } else {
                    long long max_x = floor_div(num, den);
                    int idx = (int)(upper_bound(c.begin(), c.end(), max_x) - c.begin());
                    if (idx >= 1) ++cntR[idx];
                }
            }
        }

        int p = 0;
        for (int r = 1; r <= n; ++r) {
            p = min(r, p + cntR[r]);
        }
        int q = 0;
        for (int l = n; l >= 1; --l) {
            q = min(n - l + 1, q + cntL[l]);
        }
        return min(n, p + q + zero_ok) >= need;
    };

    long long lo = -2000000000000000005LL;
    long long hi =  2000000000000000005LL;
    while (lo < hi) {
        long long mid = lo + ((hi - lo + 1) >> 1);
        if (check(mid)) lo = mid;
        else hi = mid - 1;
    }
    cout << lo << '\n';
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;
    while (T--) {
        solve();
    }
    return 0;
}
```

