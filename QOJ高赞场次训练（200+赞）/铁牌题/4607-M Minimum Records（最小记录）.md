---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-M"
tier: "iron"
topic: "贪心"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-M. Minimum Records（最小记录）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🪨 铁牌题（签到）
- **核心考点**：贪心

---

**时间限制**：1s

### 题意

VegiCat 有 $n$ 个整数闭区间 $[l_1, r_1], [l_2, r_2], \dots, [l_n, r_n]$。

他想通过从每个区间 $[l_i, r_i]$ 中选择一个整数 $a_i$（即对每个 $1 \le i \le n$ 满足 $l_i \le a_i \le r_i$），构造一个序列 $a_1, a_2, \dots, a_n$。

如果对所有 $1 \le j < i$ 都有 $a_i > a_j$，则称位置 $i$ 为一个**记录位置（record position）**。特别地，位置 $1$ 总是记录位置。

请帮助 VegiCat 最小化记录位置的数量，并输出这个最小值。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例的第一行包含一个整数 $n$（$1 \le n \le 10^6$），表示区间的数量。

接下来的 $n$ 行中，第 $i$ 行包含两个整数 $l_i, r_i$（$-10^9 \le l_i \le r_i \le 10^9$），表示位置 $i$ 可选的区间。

保证所有测试用例中 $n$ 的总和不超过 $10^6$。

### 输出格式

对于每个测试用例，输出一个整数——记录位置数量的最小可能值。

### 样例

**Sample Input 1**
```
2
4
1 1
1 100
20 20
30 30
8
-3 -1
-5 4
0 1
2 2
1 8
5 6
10 12
12 12
```

**Sample Output 1**
```
2
4
```

### 样例解释

- 在第一个测试用例中，一种最优序列为 $a = [1, 100, 20, 30]$，其记录位置为 $1$ 和 $2$。
- 在第二个测试用例中，一种最优序列为 $a = [-1, 4, 1, 2, 8, 6, 12, 12]$，其记录位置为 $1, 2, 5, 7$。位置 $8$ 不是记录位置，因为它的值等于之前出现过的最大值。

---

## 题解

### 核心思路

从左到右贪心维护当前前缀最大值 `cur_max` 以及迄今为止所有区间右端点的最大值 `best_r`。

- 位置 $1$ 必然是记录位置，为了尽可能压制后续位置成为记录，最优选择是令 $a_1 = r_1$，此时 `cur_max = r_1`，`best_r = r_1`，记录数 `ans = 1`。
- 依次扫描 $i = 2, \dots, n$：
  - 先更新 `best_r = max(best_r, r_i)`。
  - 若 $l_i \le \text{cur\_max}$，则可令 $a_i = l_i \le \text{cur\_max}$，使位置 $i$ 不成为记录。
  - 若 $l_i > \text{cur\_max}$，则无论如何都必须在 $[1, i]$ 中新增至少一个记录位置，且新的前缀最大值至少要达到 $l_i$。此时贪心地将记录数 `ans` 加 $1$，并把 `cur_max` 提升至当前能达到的最大可能值 `best_r`。

**正确性说明**：
每次触发 `l_i > cur_max` 时，由于上一次更新 `cur_max` 后，之前所有区间的右端点均 $\le \text{cur\_max}$，而当前 `best_r >= r_i >= l_i > cur_max`，故达到 `best_r` 的位置必然严格位于上一个记录位置之后，可以合法地在该位置取右端点作为新的记录。同时由归纳法可知，在每次触发时刻，任何合法方案的记录数都不可能少于当前 `ans`，且前缀最大值都不可能超过当前 `cur_max`，因此贪心策略严格最优。

### 复杂度分析
- **时间复杂度**：$O(n)$。
- **空间复杂度**：$O(1)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n;
    cin >> n;
    long long l1, r1;
    cin >> l1 >> r1;
    long long cur_max = r1, best_r = r1;
    int ans = 1;
    for (int i = 2; i <= n; ++i) {
        long long l, r;
        cin >> l >> r;
        best_r = max(best_r, r);
        if (l > cur_max) {
            ++ans;
            cur_max = best_r;
        }
    }
    cout << ans << '\n';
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


