---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-L"
tier: "iron"
topic: "贪心/双指针"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-L. Let's Make a Convex! / 一起来拼凸多边形！

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🪨 铁牌题（签到）
- **核心考点**：贪心/双指针

---

- **时间限制**：1 秒
- **内存限制**：512 MB

### 题意

Kevin 是国际凸多边形锦标赛（ICPC）的主裁判。他为比赛出了一道几何题，但由于缺乏几何经验，他无法为这道题生成正确的凸多边形数据。

为了证明自己的几何水平，Kevin 开始玩木棍。他有 $n$ 根木棍，第 $i$ 根木棍的长度为 $a_i$。他想选出 $k$ 根木棍，使它们能够拼成一个非退化的凸多边形。

由于需要更强的测试数据，Kevin 希望最大化所拼凸多边形的周长（即最大化所选子集中所有木棍的 $a_i$ 之和）。请你帮他对从 $1$ 到 $n$ 的每一个整数 $k$ 求出该最大周长；如果不存在这样的凸多边形，则输出单个整数 $0$。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $t$（$1 \le t \le 10^5$），表示测试数据组数。对于每组测试数据：

- 第一行包含一个整数 $n$（$1 \le n \le 2 \cdot 10^5$），表示木棍的数量；
- 第二行包含 $n$ 个整数 $a_1, \dots, a_n$（$1 \le a_i \le 10^9$），表示每根木棍的长度。

保证所有测试数据的 $n$ 之和不超过 $2 \cdot 10^5$。

### 输出格式

对于每组测试数据，输出一行包含 $n$ 个整数，第 $k$ 个整数表示用 $k$ 根木棍能拼出的凸多边形的最大周长；若无法拼出，则输出 $0$。

### 样例

#### 输入
```text
7
5
1 2 3 4 5
5
1 2 4 8 16
5
2 2 2 2 2
4
1 4 10 7
2
1 2
3
2 3 4
4
3 1 2 6
```

#### 输出
```text
0 0 12 14 15
0 0 0 0 0
0 0 6 8 10
0 0 21 22
0 0
0 0 9
0 0 0 0
```

### 样例解释

在第一组测试数据中，显然不存在 $1$ 条边或 $2$ 条边的凸多边形。当 $k = 3$ 时，凸多边形的最大周长为 $12$（边长为 $3, 4, 5$ 的直角三角形）。类似地，当 $k = 4$ 时，最大周长为 $2 + 3 + 4 + 5 = 14$；当 $k = 5$ 时，选择全部木棍合法，周长为 $1 + 2 + 3 + 4 + 5 = 15$。

在第二组测试数据中，可以证明无论怎么选木棍都无法拼成凸多边形。

---

## 题解

### 核心思路

$k$ 根木棍能拼成非退化凸多边形的充要条件是 $k \ge 3$ 且最长边严格小于其余 $k - 1$ 条边之和。

将木棍长度按从小到大排序：$a_1 \le a_2 \le \dots \le a_n$，并预处理前缀和 $S_i = \sum_{j=1}^i a_j$。

1. **贪心选取连续区间**：若固定选出的最长边为 $a_r$ 且边数为 $k$，为了既最大化周长又最容易满足凸多边形条件，其余 $k - 1$ 条边必定贪心选择紧邻 $a_r$ 左侧的 $k - 1$ 根木棍，即区间 $[l, r]$（其中 $l = r - k + 1$）。
2. **合法条件转化**：区间 $[l, r]$ 合法当且仅当 $l \le r - 2$ 且
   $$S_{r-1} - S_{l-1} > a_r \iff S_{l-1} < S_{r-1} - a_r$$
   由于 $a_i \ge 1$，前缀和 $S$ 严格递增，因此对于固定的 $r$，合法的左端点 $l$ 是一段前缀 $[1, l_{\max}(r)]$（若 $S_{r-1} - a_r \le 0$ 则无合法 $l$）。对应地，合法的边数 $k = r - l + 1$ 是一段后缀 $[k_{\min}(r), r]$，其中 $k_{\min}(r) = r - l_{\max}(r) + 1$。
3. **倒序覆盖**：对于同一个边数 $k$，右端点 $r$ 越大，区间 $[r - k + 1, r]$ 的元素之和就越大。因此，将 $r$ 从 $n$ 倒序枚举到 $3$，每个边数 $k$ **第一次**被某个 $r$ 的合法区间 $[k_{\min}(r), r]$ 覆盖时，对应的 $S_r - S_{r-k}$ 就是该 $k$ 的最大周长！

维护当前尚未确定答案的最大边数 `cur_k`（初始为 $n$）：对每个 $r$ 二分求出 $l_{\max}(r)$，从而得到 $k_{\min}(r)$，将所有满足 $k_{\min}(r) \le k \le \min(r, \text{cur\_k})$ 的 $k$ 赋值为 $S_r - S_{r-k}$，再将 `cur_k` 更新为 $\min(\text{cur\_k}, k_{\min}(r) - 1)$。每个 $k$ 至多被赋值一次。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$，排序与对每个 $r$ 的二分均为 $O(n \log n)$，赋值总次数不超过 $n$。
- **空间复杂度**：$O(n)$，用于存储排序后的数组、前缀和与答案数组。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n;
    cin >> n;
    vector<long long> a(n + 1);
    for (int i = 1; i <= n; ++i) cin >> a[i];
    sort(a.begin() + 1, a.end());

    vector<long long> pref(n + 1, 0);
    for (int i = 1; i <= n; ++i) pref[i] = pref[i - 1] + a[i];

    vector<long long> ans(n + 1, 0);
    int cur_k = n;

    for (int r = n; r >= 3 && cur_k >= 3; --r) {
        long long limit = pref[r - 1] - a[r];
        if (limit <= 0) continue;
        // 找最大的 l <= r - 2 使得 pref[l - 1] < limit
        // 即在 pref[0 .. r - 3] 中找最后一个 < limit 的位置 pos，则 l = pos + 1
        int pos = int(lower_bound(pref.begin(), pref.begin() + (r - 2), limit) - pref.begin()) - 1;
        if (pos < 0) continue;
        int l_max = pos + 1;
        int k_min = r - l_max + 1;

        int hi = min(r, cur_k);
        for (int k = k_min; k <= hi; ++k) {
            ans[k] = pref[r] - pref[r - k];
        }
        cur_k = min(cur_k, k_min - 1);
    }

    for (int k = 1; k <= n; ++k) {
        cout << ans[k] << (k == n ? '\n' : ' ');
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}
```

