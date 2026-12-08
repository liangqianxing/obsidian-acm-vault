---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-J"
tier: "gold"
topic: "WQS 二分 / 根号分治 / 凸性优化 DP"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-J. One Permutation（一个排列）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥇 金牌题
- **核心考点**：WQS 二分 / 根号分治 / 凸性优化 DP

---

- **时间限制**：4 秒
- **内存限制**：1024 MiB

### 题意

给定一个长度为 $n$ 的排列 $p$。对于 $p$ 的一个连续子段，定义其**代价（cost）**为该子段的最长递增子序列（LIS）的长度。对于将 $p$ 划分为若干个互不相交的连续子段的方案，定义该划分的代价为所有子段的代价之和。

定义 $a_k$ 为将 $p$ 划分为恰好 $k$ 个非空连续子段的所有方案中，能够得到的最大代价。

你需要对每个 $k = 1, 2, \dots, n$ 求出 $a_k$。

### 输入格式

输入包含多组测试数据。第一行包含一个整数 $t$（$1 \le t \le 10^3$），表示测试数据组数。接下来是每组测试数据的描述。

每组测试数据的第一行包含一个整数 $n$（$1 \le n \le 10^5$）。

第二行包含 $n$ 个互不相同的整数 $p_1, p_2, \dots, p_n$（$1 \le p_i \le n$），构成 $1, 2, \dots, n$ 的一个排列。

保证所有测试数据中 $n$ 的总和不超过 $10^5$。

### 输出格式

对于每组测试数据，输出一行 $n$ 个整数 $a_1, a_2, \dots, a_n$。

### 样例

#### 样例输入
```text
5
5
1 2 3 4 5
5
5 4 3 2 1
8
2 4 1 3 6 5 8 7
9
3 2 1 6 5 4 9 8 7
1
1
```

#### 样例输出
```text
5 5 5 5 5
1 2 3 4 5
4 6 7 8 8 8 8 8
3 4 5 6 7 8 9 9 9
1
```

### 样例解释

考虑第三组测试数据，排列 $p = [2, 4, 1, 3, 6, 5, 8, 7]$：
- 当 $k = 1$ 时，答案就是整个排列 $p$ 的最长递增子序列长度，即 $a_1 = 4$。
- 当 $k = 2$ 时，划分为 $[2, 4]$ 和 $[1, 3, 6, 5, 8, 7]$ 可取得最大代价：$a_2 = 2 + 4 = 6$。
- 当 $k = 3$ 时，划分为 $[2, 4]$、$[1, 3, 6]$ 和 $[5, 8, 7]$ 可取得最大代价：$a_3 = 2 + 3 + 2 = 7$。
- 当 $k = 4$ 时，划分为 $[2, 4]$、$[1, 3, 6]$、$[5, 8]$ 和 $[7]$ 可取得最大代价：$a_4 = 2 + 3 + 2 + 1 = 8$。
- 当 $k > 4$ 时，容易看出 $a_k = 8$。

---

## 题解

### 核心思路

#### 1. 凸性与拉格朗日松弛（WQS 二分）
将排列划分为恰好 $k$ 段、最大化各段 LIS 长度之和，其答案序列 $a_1, a_2, \dots, a_n$ 关于 $k$ 是**单调不减的上凸函数**（差分斜率 $d_k = a_k - a_{k-1} \ge 0$ 单调不增，可由最大费用流模型严格证明）。

考虑对段数施加固定惩罚 $C \ge 0$（每新开一段扣除 $C$），求带惩罚的最大总权值：
$$g(C) = \max_{1 \le k \le n} (a_k - k \cdot C)$$
对于固定的 $C$，可以用 $O(n \log n)$ 的 DP 求出 $g(C)$：设 $dp[i]$ 表示以位置 $i$ 结尾（且 $p_i$ 被选入当前段 LIS 中）的最大带惩罚总权值，转移只有两种：
1. **接在当前段 LIS 后**：从 $j < i$ 且 $p_j < p_i$ 转移，$dp[i] = \max_{j < i,\, p_j < p_i} dp[j] + 1$；
2. **新开一段**：从任意前缀 $0 \le j < i$ 转移，$dp[i] = \max_{0 \le j < i} dp[j] + 1 - C$。

用树状数组按值域 $p_j$ 维护前缀最大值，并维护全局前缀最大值，单次计算 $g(C)$ 仅需 $O(n \log n)$。

#### 2. 根号分治求全部 $a_1, \dots, a_n$
因为 $a_n \le n$ 且相邻斜率 $d_k = a_k - a_{k-1}$ 是非负单调不增整数，有：
$$\sum_{k=2}^{n} d_k = a_n - a_1 \le n$$
取阈值 $B = \min(n, \lceil \sqrt{n} \rceil)$，将所有 $k \in [1, n]$ 分为两部分：
1. **小段数 $k \le B$**：直接做 $B$ 层分层 DP，每层用树状数组 $O(n \log n)$ 转移，直接精确求出 $a_1, a_2, \dots, a_B$。
2. **大段数 $k > B$**：由单调性知其切线斜率必然满足 $0 \le d_k \le \left\lfloor \frac{n}{B} \right\rfloor \le \sqrt{n}$。
   枚举所有整数斜率 $C = 0, 1, \dots, \left\lfloor \frac{n}{B} \right\rfloor$，每次 $O(n \log n)$ 算出 $g(C)$。根据上凸函数的切线性质，对任意 $k$ 都有：
   $$a_k \le g(C) + k \cdot C$$
   且当 $C$ 取到 $k$ 处的切线斜率时取等号！因此只需对所有 $k \in [B + 1, n]$ 执行 $a_k \leftarrow \min(a_k,\ g(C) + k \cdot C)$，即可一次性还原出全部 $a_{B+1}, \dots, a_n$，无需记录切点或处理三点共线。

### 复杂度分析
- **时间复杂度**：$O\big(n \sqrt{n} \log n\big)$，前 $B$ 层 DP 与枚举 $\lfloor n/B \rfloor + 1$ 个斜率各耗时 $O(n \sqrt{n} \log n)$，更新 $a_k$ 耗时 $O(n \sqrt{n})$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int NEG_INF = -1e9;

struct BIT {
    int n;
    vector<int> t;
    void init(int sz) {
        n = sz;
        t.assign(n + 1, NEG_INF);
    }
    void update(int i, int v) {
        for (; i <= n; i += i & -i) {
            if (v > t[i]) t[i] = v;
        }
    }
    int query(int i) const {
        int res = NEG_INF;
        for (; i > 0; i -= i & -i) {
            if (t[i] > res) res = t[i];
        }
        return res;
    }
};

void solve() {
    int n;
    cin >> n;
    vector<int> p(n + 1);
    for (int i = 1; i <= n; i++) cin >> p[i];

    int B = min(n, (int)ceil(sqrt(n)));
    vector<int> ans(n + 1, n);
    BIT bit;

    // 1. 前 B 层直接分层 DP 求出 a[1..B]
    vector<int> prev_pref(n + 1, 0), cur_pref(n + 1, NEG_INF);
    for (int k = 1; k <= B; k++) {
        bit.init(n);
        cur_pref[0] = NEG_INF;
        for (int i = 1; i <= n; i++) {
            int v1 = bit.query(p[i] - 1) + 1;
            int v2 = (k == 1) ? 1 : (prev_pref[i - 1] >= 0 ? prev_pref[i - 1] + 1 : NEG_INF);
            int cur = max(v1, v2);
            if (cur > NEG_INF / 2) bit.update(p[i], cur);
            cur_pref[i] = max(cur_pref[i - 1], cur);
        }
        ans[k] = cur_pref[n];
        prev_pref.swap(cur_pref);
    }

    // 2. 对 k > B，斜率不超过 n / B，枚举斜率 C 做 WQS DP
    if (B < n) {
        int maxC = n / B;
        for (int C = 0; C <= maxC; C++) {
            bit.init(n);
            int best = 0;
            for (int i = 1; i <= n; i++) {
                int v1 = bit.query(p[i] - 1) + 1;
                int v2 = best + 1 - C;
                int cur = max(v1, v2);
                bit.update(p[i], cur);
                if (cur > best) best = cur;
            }
            for (int k = B + 1; k <= n; k++) {
                ans[k] = min(ans[k], best + k * C);
            }
        }
    }

    for (int k = 1; k <= n; k++) {
        cout << ans[k] << (k == n ? '\n' : ' ');
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    if (!(cin >> t)) return 0;
    while (t--) solve();
    return 0;
}
```
