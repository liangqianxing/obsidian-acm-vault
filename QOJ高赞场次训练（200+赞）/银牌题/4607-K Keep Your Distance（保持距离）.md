---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-K"
tier: "silver"
topic: "二分答案/贪心"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-K. Keep Your Distance（保持距离）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥈 银牌题
- **核心考点**：二分答案/贪心

---

**时间限制**：1s

### 题意

VegiCat 正在执行一次排雷任务。数轴上有 $n$ 颗地雷，第 $i$ 颗地雷位于整数坐标 $a_i$ 处。地雷按坐标顺序编号，即 $a_1 \le a_2 \le \cdots \le a_n$，地雷坐标可以重复。

VegiCat 按 $1, 2, \dots, n$ 的顺序依次检测每颗地雷一次。对于第 $i$ 颗地雷，他选择一个整数坐标 $b_i$ 作为检测位置（$b_i$ 可以为负数或零），该次检测的误差为 $|a_i - b_i|$。

对于每个 $2 \le i \le n$，给定一个整数 $l_i$，表示第 $i-1$ 颗地雷和第 $i$ 颗地雷的检测位置之间必须满足的最小距离，即
$$|b_i - b_{i-1}| \ge l_i$$

请帮助 VegiCat 最小化最大的检测误差，即求
$$\min_{\substack{b_1, \dots, b_n \in \mathbb{Z} \\ |b_i - b_{i-1}| \ge l_i \ (2 \le i \le n)}} \left( \max_{1 \le i \le n} |a_i - b_i| \right)$$

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例的第一行包含一个整数 $n$（$2 \le n \le 10^5$），表示地雷的数量。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$1 \le a_i \le 10^9$），表示各地雷的坐标，保证 $a_1 \le a_2 \le \cdots \le a_n$。

第三行包含 $n - 1$ 个整数 $l_2, l_3, \dots, l_n$（$1 \le l_i \le 10^9$），其中 $l_i$ 表示第 $i-1$ 颗与第 $i$ 颗地雷检测位置的最小距离。

保证所有测试用例中 $n$ 的总和不超过 $10^5$。

### 输出格式

对于每个测试用例，输出一个整数——最大检测误差的最小可能值。

### 样例

**Sample Input 1**
```
2
2
1 1
1
7
2 6 12 14 14 16 19
11 8 4 2 10 9
```

**Sample Output 1**
```
1
6
```

### 样例解释

- 在第一个测试用例中，选择 $b_1 = 1, b_2 = 2$ 可得最大误差为 $1$。若误差为 $0$ 则必须有 $b_1 = b_2 = 1$，违反了距离要求。
- 在第二个测试用例中，一种最优方案为 $b = [-4, 7, 15, 10, 8, 22, 13]$，满足所有距离要求且最大误差为 $6$。

---

## 题解

### 核心思路

最大误差具有单调性，首先二分答案 $D \in [0, 2 \times 10^9]$。

固定 $D$ 后，第 $i$ 颗地雷的合法检测位置必须落在区间 $I_i = [a_i - D, a_i + D]$ 内，且相邻两次检测满足 $|b_i - b_{i-1}| \ge l_i$。

设 $S_i \subseteq I_i$ 为所有合法前缀方案中 $b_i$ 能取到的值集合。观察从 $S_{i-1}$ 到 $S_i$ 的转移：
一个位置 $x$ 满足「存在 $y \in S_{i-1}$ 使得 $|x - y| \ge l_i$」，当且仅当 $x$ 离 $S_{i-1}$ 的最大值或最小值至少相距 $l_i$！即记 $m_{i-1} = \min(S_{i-1})$、$M_{i-1} = \max(S_{i-1})$，则：
$$\exists y \in S_{i-1},\ |x - y| \ge l_i \iff x \le M_{i-1} - l_i \ \text{或}\ x \ge m_{i-1} + l_i$$

因此，我们**完全不需要维护整个集合 $S_i$，只需维护其最小值 $m_i$ 与最大值 $M_i$**！
每一步将 $I_i = [a_i - D, a_i + D]$ 分别与 $(-\infty, M_{i-1} - l_i]$ 和 $[m_{i-1} + l_i, +\infty)$ 求交，得到至多两个非空子区间：
- 左交集 $L_i = [a_i - D, \min(a_i + D, M_{i-1} - l_i)]$；
- 右交集 $R_i = [\max(a_i - D, m_{i-1} + l_i), a_i + D]$。

若两个交集均为空，则当前 $D$ 无解；否则更新 $m_i$ 为非空交集的最小左端点，$M_i$ 为非空交集的最大右端点，继续向后递推即可。

### 复杂度分析
- **时间复杂度**：$O(n \log V)$，其中 $V \le 2 \times 10^9$ 为二分值域。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n;
    cin >> n;
    vector<long long> a(n), l(n);
    for (int i = 0; i < n; ++i) cin >> a[i];
    for (int i = 1; i < n; ++i) cin >> l[i];

    auto check = [&](long long D) -> bool {
        long long mn = a[0] - D, mx = a[0] + D;
        for (int i = 1; i < n; ++i) {
            long long lo = a[i] - D, hi = a[i] + D;
            long long r1 = min(hi, mx - l[i]);
            long long l2 = max(lo, mn + l[i]);
            bool ok1 = (lo <= r1);
            bool ok2 = (l2 <= hi);
            if (!ok1 && !ok2) return false;
            long long nmn = ok1 ? lo : l2;
            long long nmx = ok2 ? hi : r1;
            mn = nmn;
            mx = nmx;
        }
        return true;
    };

    long long lo = 0, hi = 2000000000LL;
    while (lo < hi) {
        long long mid = lo + ((hi - lo) >> 1);
        if (check(mid)) hi = mid;
        else lo = mid + 1;
    }
    cout << lo << '\n';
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


