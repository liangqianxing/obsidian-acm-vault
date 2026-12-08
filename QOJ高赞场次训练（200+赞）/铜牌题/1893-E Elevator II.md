---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-E"
tier: "bronze"
topic: "贪心/排序"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-E. Elevator II

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥉 铜牌题
- **核心考点**：贪心/排序

---

### 题目描述

有一栋高 $10^9$ 层的大楼，但只有 $1$ 部电梯。初始时，电梯停在第 $f$ 层。

有 $n$ 个人正在等电梯。第 $i$ 个人当前在第 $l_i$ 层，想要乘电梯前往第 $r_i$ 层（$l_i < r_i$）。由于电梯非常小，每次最多只能载 $1$ 个人。

电梯每向上移动 $1$ 层需要消耗 $1$ 单位电能，向下移动则不消耗电能。也就是说，电梯从第 $x$ 层移动到第 $y$ 层消耗的电能为 $\max(y - x, 0)$ 单位。

请你找出将所有人送到目的地的最优顺序，使得总电能消耗最小。

更正式地，设 $a_1, a_2, \cdots, a_n$ 为 $1 \sim n$ 的一个排列，其中 $a_i$ 表示第 $i$ 个乘坐电梯的人的编号。总电能消耗的计算公式为：

$$\sum_{i=1}^{n} \left( \max(l_{a_i} - r_{a_{i-1}}, 0) + r_{a_i} - l_{a_i} \right)$$

其中为了方便起见，定义 $a_0 = 0, r_0 = f$。

回顾：长度为 $n$ 的序列 $a_1, a_2, \cdots, a_n$ 是 $n$ 的一个排列，当且仅当 $1$ 到 $n$（含两端）的每个整数在序列中恰好出现一次。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试数据的组数。对于每组测试数据：

- 第一行包含两个整数 $n$ 和 $f$（$1 \le n \le 10^5$，$1 \le f \le 10^9$），分别表示人数和电梯的初始楼层。
- 接下来 $n$ 行，第 $i$ 行包含两个整数 $l_i$ 和 $r_i$（$1 \le l_i < r_i \le 10^9$），表示第 $i$ 个人想乘电梯从第 $l_i$ 层前往第 $r_i$ 层。

保证所有测试数据中 $n$ 的总和不超过 $3 \times 10^5$。

### 输出格式

对于每组测试数据，第一行输出一个整数，表示最小的总电能消耗；第二行输出 $n$ 个用空格分隔的整数 $a_1, a_2, \cdots, a_n$，表示运送所有人的最优顺序。注意这 $n$ 个整数必须构成 $1 \sim n$ 的一个排列。如果存在多种最优顺序，输出任意一种即可。

### 样例

#### 输入

```
2
4 2
3 6
1 3
2 7
5 6
2 5
2 4
6 8
```

#### 输出

```
11
2 1 4 3
5
2 1
```
---

## 题解

### 核心思路

总电能消耗可以拆分为两部分：
$$\sum_{i=1}^{n} (r_i - l_i) + \sum_{i=1}^{n} \max(l_{a_i} - r_{a_{i-1}}, 0)$$
其中第一项 $\sum (r_i - l_i)$ 是固定值，我们只需最小化第二项——即**空载上行**的总代价。

考虑数轴上区间 $[f, \max_i r_i]$：
- 电梯从 $f$ 出发，最终必须到达过 $\max_i r_i$，因此 $[f, \max_i r_i]$ 中未被任何一个乘客区间 $[l_i, r_i]$ 覆盖的“空隙”总长度，是空载上行代价的**理论下界**。

我们可以通过如下两阶段贪心精确达到这个下界：
1. **第一阶段（不断推高当前楼层）**：将所有乘客按 $l_i$ 从小到大排序，维护当前电梯所在楼层 $cur$（初始为 $f$）。依次扫描每个乘客 $i$：
   - 若 $r_i \le cur$，暂时跳过，留到第二阶段；
   - 若 $r_i > cur$，立刻接送他：空载上行代价增加 $\max(l_i - cur, 0)$，然后更新 $cur = r_i$。
   - 注意：当 $l_i > cur$ 时，由于按 $l_i$ 升序扫描，之前所有乘客的 $r_j \le cur$，之后所有乘客的 $l_j \ge l_i$，因此 $(cur, l_i)$ 确实是未被任何区间覆盖的空隙，支付 $l_i - cur$ 恰好等于该段空隙长度。
2. **第二阶段（零代价清理剩余乘客）**：第一阶段结束后，电梯位于 $cur = \max(f, \max_i r_i)$。将所有未接送的乘客按 $r_i$ **从大到小**排序并依次接送：
   - 对第二阶段的第一个乘客 $u$，有 $l_u < r_u \le cur$，空载上行代价为 $0$；
   - 对第二阶段中相邻的两个乘客 $u, v$（$r_u \ge r_v$），从 $r_u$ 到 $l_v$ 满足 $l_v < r_v \le r_u$，空载上行代价同样为 $0$。

因此该构造方案的空载上行代价严格等于理论下界，必然最优。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$，瓶颈在于两次排序。
- **空间复杂度**：$O(n)$，用于存储乘客信息及答案排列。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Person {
    int l, r, id;
};

void solve() {
    int n;
    long long f;
    cin >> n >> f;
    vector<Person> a(n);
    long long ans = 0;
    for (int i = 0; i < n; i++) {
        cin >> a[i].l >> a[i].r;
        a[i].id = i + 1;
        ans += a[i].r - a[i].l;
    }
    sort(a.begin(), a.end(), [](const Person& x, const Person& y) {
        return x.l < y.l;
    });

    vector<int> order;
    order.reserve(n);
    vector<Person> rem;
    long long cur = f;

    for (const auto& p : a) {
        if (p.r > cur) {
            if (p.l > cur) ans += p.l - cur;
            cur = p.r;
            order.push_back(p.id);
        } else {
            rem.push_back(p);
        }
    }

    sort(rem.begin(), rem.end(), [](const Person& x, const Person& y) {
        return x.r > y.r;
    });
    for (const auto& p : rem) {
        order.push_back(p.id);
    }

    cout << ans << "\n";
    for (int i = 0; i < n; i++) {
        cout << order[i] << (i + 1 == n ? '\n' : ' ');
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


