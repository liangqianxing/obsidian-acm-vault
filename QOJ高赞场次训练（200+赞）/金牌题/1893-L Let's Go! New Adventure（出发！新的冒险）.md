---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-L"
tier: "gold"
topic: "动态规划 / 决策单调性 / 四边形不等式 / 二分队列"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-L. Let's Go! New Adventure（出发！新的冒险）

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥇 金牌题
- **核心考点**：动态规划 / 决策单调性 / 四边形不等式 / 二分队列

---

### 题目描述

在 Pigeland，*Pishin* 是一款热门的开放世界动作角色扮演游戏，玩家可以游玩多个角色。每个角色都有独立的冒险等阶，随着游玩过程中获得经验值（EXP）而提升。初始时，每个角色的冒险等阶均为 $0$ 级，最高可提升至 $m$ 级。从 $(i - 1)$ 级提升到 $i$ 级（$1 \le i \le m$）需要获得 $b_i$ 点经验值。当前等阶越高，升级越困难，即对所有 $1 \le i < m$ 恒有 $b_i \le b_{i+1}$。

Grammy 计划在接下来的 $n$ 天里游玩 *Pishin*。作为一个富有的女孩，她的 *Pishin* 账号里拥有无限多个角色。然而，作为一个懒惰的女孩，在这 $n$ 天开始时，她账号里所有角色的冒险等阶都是 $0$ 级。每一天，Grammy 会恰好选择一个角色来游玩，但一旦她停止游玩某个角色，之后就再也不能继续游玩该角色。换句话说，她只能在连续的若干天内持续游玩同一个角色。

在第 $i$ 天，Grammy 会为她所游玩的角色获得 $a_i$ 点经验值。这意味着，如果她从第 $l$ 天到第 $r$ 天（含两端）连续游玩同一个角色，那么该角色的冒险等阶将提升至 $k$ 级，其中 $k$ 是满足 $0 \le k \le m$ 且所获总经验值不小于升至 $k$ 级所需总经验值的最大整数，即：

$$\sum_{i=l}^{r} a_i \ge \sum_{i=1}^{k} b_i$$

作为一个贪心的女孩，Grammy 希望最大化这 $n$ 天结束后她所有角色的冒险等阶之和。然而，作为一个专一的女孩，她不希望游玩太多不同的角色。为了平衡这两点，她引入了一个惩罚系数 $c$。她的目标是最大化：

$$\text{所有角色在 } n \text{ 天后的冒险等阶总和} - c \times d$$

其中 $d$ 是她游玩过的不同角色的数量。作为 Grammy 最好的朋友，你的任务是计算在最优的角色选择策略下，她所能达到的最大值。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 5 \times 10^4$），表示测试数据的组数。对于每组测试数据：

- 第一行包含三个整数 $n, m, c$（$1 \le n, m \le 5 \times 10^5$，$0 \le c \le 5 \times 10^5$）。
- 第二行包含 $n$ 个整数 $a_1, a_2, \cdots, a_n$（$0 \le a_i \le 10^{12}$，$0 \le \sum_{i=1}^{n} a_i \le 10^{12}$）。
- 第三行包含 $m$ 个整数 $b_1, b_2, \cdots, b_m$（$0 \le b_i \le 10^{12}$，$b_i \le b_{i+1}$，$0 \le \sum_{i=1}^{m} b_i \le 10^{12}$）。

保证所有测试数据中 $n$ 的总和以及 $m$ 的总和均不超过 $5 \times 10^5$。

### 输出格式

对于每组测试数据，输出一行一个整数，表示能够达到的最大值。

### 样例

#### 输入

```
2
5 4 2
1 0 3 1 2
0 1 1 2
4 5 1
7 16 23 4
1 3 6 20 20
```

#### 输出

```
3
6
```

### 样例解释

- 第一组测试数据：一种最优方案是前三天游玩一个角色使其达到冒险等阶 $4$，后两天游玩另一个角色使其达到冒险等阶 $3$，总价值为 $(4 - 2) + (3 - 2) = 3$。
- 第二组测试数据：每天游玩一个不同的角色，获得的冒险等阶分别为 $2, 3, 3, 2$，总价值为 $(2 - 1) + (3 - 1) + (3 - 1) + (2 - 1) = 6$。

---

## 题解

### 核心思路

设 $A_i = \sum_{t=1}^{i} a_t$，$B_k = \sum_{t=1}^{k} b_t$（$B_0 = 0$），$h(x)$ 表示总经验值为 $x$ 时能够提升到的最大整数等级（即最大的 $k \in [0, m]$ 使得 $B_k \le x$）。

令 $f_i$ 表示前 $i$ 天的最大总价值，则有分段 DP 转移方程：
$$f_i = \max_{0 \le j < i} \left\{ f_j + h(A_i - A_j) - c \right\}$$

如果转移代价 $w(j, i) = f_j + h(A_i - A_j) - c$ 满足四边形不等式（即对任意 $j_1 < j_2 < i_1 < i_2$，有 $h(A_{i_1} - A_{j_1}) + h(A_{i_2} - A_{j_2}) \ge h(A_{i_2} - A_{j_1}) + h(A_{i_1} - A_{j_2})$），则该 DP 满足**决策单调性**。

然而，$h(x)$ 是一个阶梯函数，存在平段和跳变，直接套用并不严格满足四边形不等式。
关键观察在于题目保证 $b_1 \le b_2 \le \cdots \le b_m$！我们构造一个连续的分段线性函数 $\tilde{h}(x)$：
- 将 $h(x)$ 相邻两个台阶的左端点 $(B_k, k)$ 与 $(B_{k+1}, k + 1)$ 用线段相连，即对 $x \in [B_k, B_{k+1})$（$k < m$）：
  $$\tilde{h}(x) = k + \frac{x - B_k}{B_{k+1} - B_k} = k + \frac{x - B_k}{b_{k+1}}$$
- 当 $x \ge B_m$ 时，$\tilde{h}(x) = m$。

由于 $b_1 \le b_2 \le \cdots \le b_m$，各段斜率 $\frac{1}{b_{k+1}}$ 单调不增，因此 $\tilde{h}(x)$ 是一个**上凸函数**（凹函数），严格满足四边形不等式！同时，在所有整数等级处 $\lfloor \tilde{h}(x) \rfloor = h(x)$。

于是我们可以用**二分队列（单调队列 + 二分查找决策反超点）**维护每个决策点 $j$ 在 $\tilde{w}(j, i) = f_j + \tilde{h}(A_i - A_j) - c$ 意义下成为最优决策的区间 $[l_j, r_j]$：
- 计算 $f_i$ 时，从队首取出最优决策 $j$，使用真实的整数函数 $f_i = f_j + h(A_i - A_j) - c$（不能直接累加浮点值再取整，否则会引入误差）。
- 维护队尾单调性及二分反超点时，使用上凸函数 $\tilde{w}(j, i)$ 进行比较，并设置合适的浮点精度容差 $\varepsilon = 10^{-5}$ 避免 `long double` 精度抖动。

### 复杂度分析
- **时间复杂度**：$O(n \log n \log m)$
- **空间复杂度**：$O(n + m)$

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ld = long double;

const int N = 500005;
const ld EPS = 1e-5L;

int n, m, c;
int ql[N], qr[N];
i64 A[N], B[N], f[N];

inline int h_int(i64 x) {
    return (int)(upper_bound(B + 1, B + m + 1, x) - B) - 1;
}

inline i64 calc_int(int j, int i) {
    return f[j] + h_int(A[i] - A[j]) - c;
}

inline ld calc_real(int j, int i) {
    i64 x = A[i] - A[j];
    int k = h_int(x);
    if (k == m) return (ld)(f[j] + m - c);
    ld frac = (ld)(x - B[k]) / (ld)(B[k + 1] - B[k]);
    return (ld)(f[j] + k - c) + frac;
}

void solve() {
    cin >> n >> m >> c;
    A[0] = 0;
    for (int i = 1; i <= n; i++) {
        cin >> A[i];
        A[i] += A[i - 1];
    }
    B[0] = 0;
    for (int i = 1; i <= m; i++) {
        cin >> B[i];
        B[i] += B[i - 1];
    }

    deque<int> q;
    f[0] = 0;
    ql[0] = 1;
    qr[0] = n;
    q.push_back(0);

    for (int i = 1; i <= n; i++) {
        while (!q.empty() && qr[q.front()] < i) q.pop_front();
        ql[q.front()] = i;
        f[i] = calc_int(q.front(), i);

        while (!q.empty() && calc_real(i, ql[q.back()]) > calc_real(q.back(), ql[q.back()]) + EPS) {
            q.pop_back();
        }
        if (q.empty()) {
            ql[i] = i;
            qr[i] = n;
            q.push_back(i);
        } else if (calc_real(i, qr[q.back()]) <= calc_real(q.back(), qr[q.back()]) + EPS) {
            if (qr[q.back()] < n) {
                ql[i] = qr[q.back()] + 1;
                qr[i] = n;
                q.push_back(i);
            }
        } else {
            int lo = ql[q.back()], hi = qr[q.back()], pos = hi;
            while (lo <= hi) {
                int mid = (lo + hi) >> 1;
                if (calc_real(i, mid) > calc_real(q.back(), mid) + EPS) {
                    pos = mid;
                    hi = mid - 1;
                } else {
                    lo = mid + 1;
                }
            }
            qr[q.back()] = pos - 1;
            ql[i] = pos;
            qr[i] = n;
            q.push_back(i);
        }
    }

    cout << f[n] << "\n";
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
