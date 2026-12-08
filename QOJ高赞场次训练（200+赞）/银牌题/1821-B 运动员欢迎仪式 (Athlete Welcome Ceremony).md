---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-B"
tier: "silver"
topic: "动态规划/三维前缀和"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-B. 运动员欢迎仪式 (Athlete Welcome Ceremony)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥈 银牌题
- **核心考点**：动态规划/三维前缀和

---

- **时间限制**：2.5 seconds
- **内存限制**：1024 megabytes

### 题目描述

成都即将举办 2025 年世界运动会。在开幕式的运动员欢迎仪式上，将有 $n$ 名志愿者身着三种不同款式的传统民族服装排成一排欢迎运动员。这三种服装分别记为类型 `a`、`b` 和 `c`。志愿者的站位已经确定，现在需要为志愿者分配服装。为了达到特定的视觉效果，相邻的志愿者不能穿着相同类型的服装。

在这 $n$ 名志愿者中，有些人已经拥有了这三种民族服装中的一种，而另一些人还没有服装，需要由主办方提供定制服装。共有 $Q$ 种定制方案，每种方案指定：定制 $x$ 套服装 `a`、$y$ 套服装 `b` 和 $z$ 套服装 `c`。

对于每种定制方案，计算将定制服装分发给没有服装的志愿者后，能够形成多少种不同的合法服装排列。具体而言，求在不超过给定方案数量限制的条件下，分配服装 `a`、`b`、`c` 的方案数。如果两种排列中存在某一名志愿者被分配到的服装类型不同，则认为这两种排列是不同的。注意，同类型的服装之间不作区分。

由于答案可能非常大，请输出答案对 $10^9 + 7$ 取模的结果。

### 输入格式

第一行包含两个整数 $n$（$1 \le n \le 300$）和 $Q$（$1 \le Q \le 10^5$），分别表示志愿者的数量和定制方案的数量。

第二行是一个长度为 $n$ 的字符串 $s$。保证字符串 $s$ 仅包含字符 `a`、`b`、`c` 和 `?`。如果第 $i$ 个字符是 `a`、`b`、`c` 之一，表示第 $i$ 名志愿者已经拥有对应的服装；如果为 `?`，表示第 $i$ 名志愿者还没有服装。

接下来的 $Q$ 行，每行包含三个整数 $x, y, z$（$0 \le x, y, z \le 300$），表示一种定制方案。保证 $x + y + z$ 不小于没有服装的志愿者人数。

### 输出格式

输出 $Q$ 行，第 $i$ 行包含一个整数，表示第 $i$ 种定制方案下满足要求的合法服装排列数。请输出答案对 $10^9 + 7$ 取模的结果。

### 样例

**输入 1**
```
6 3
a?b??c
2 2 2
1 1 1
1 0 2
```

**输出 1**
```
3
1
1
```

**输入 2**
```
6 3
??????
2 2 2
2 3 3
3 3 3
```

**输出 2**
```
30
72
96
```

### 样例解释

在第一个样例中，第一种定制方案下的合法服装排列为 `acbabc`、`acbcac` 和 `acbcbc`。

---

## 题解

### 核心思路

设字符串 $s$ 中 `?` 的总数为 $m$（$m \le n \le 300$）。

#### 第一步：线性 DP 统计每种定制消耗的合法方案数
从左到右逐位进行动态规划。当处理到第 $i$ 名志愿者时，设前 $i$ 个位置中已经出现了 $k$ 个 `?`。如果我们记录：
- 已分配的定制服装 `a` 的数量 $ca$；
- 已分配的定制服装 `b` 的数量 $cb$；
- 第 $i$ 名志愿者穿着的服装类型 $col \in \{0, 1, 2\}$（分别对应 `a`, `b`, `c`）。

那么已分配的定制服装 `c` 的数量自然就是 $cc = k - ca - cb$，无需额外记录一维。
状态 `dp[ca][cb][col]` 滚动数组转移即可：
- 枚举第 $i$ 个位置的服装类型 $nc \in \{0, 1, 2\}$（若 $s_i \ne \text{`?`}$ 则 $nc$ 固定为 $s_i$ 对应的类型）；
- 要求 $nc \ne col$（满足相邻不同）；
- 若 $s_i = \text{`?`}$，则根据 $nc$ 更新 $(ca, cb)$，转移到新状态。

DP 结束后，对于所有满足 $ca + cb + cc = m$ 的三元组 $(ca, cb, cc)$，其合法方案数为：
$$f[ca][cb][cc] = \sum_{col=0}^{2} dp[ca][cb][col]$$

#### 第二步：三维前缀和 $O(1)$ 回答询问
每次询问给出 $(x, y, z)$，要求计算满足 $ca \le x,\ cb \le y,\ cc \le z$ 的所有 $f[ca][cb][cc]$ 之和。
我们对数组 $f[0 \dots m][0 \dots m][0 \dots m]$ 做一次**三维前缀和**，得到 `pre[x][y][z]`。
对于每组询问，将 $x, y, z$ 分别对 $m$ 取最小值，直接输出 `pre[min(x, m)][min(y, m)][min(z, m)]` 即可。

### 复杂度分析
- **时间复杂度**：$O(n \cdot m^2 + m^3 + Q)$，其中 $m \le n \le 300$，总运算量约 $10^8$ 级别，可在 2.5 秒内轻松通过。
- **空间复杂度**：$O(m^3)$，三维前缀和数组 `int pre[301][301][301]` 约占 109 MB，远小于 1024 MB 限制。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

static constexpr int MOD = 1'000'000'007;
static constexpr int MAXN = 301;

int dp[MAXN][MAXN][3], ndp[MAXN][MAXN][3];
int pre[MAXN][MAXN][MAXN];

inline void add(int &a, int b) {
    a += b;
    if (a >= MOD) a -= MOD;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, Q;
    cin >> n >> Q;
    string s;
    cin >> s;

    int qcnt = 0;
    // 初始化第 0 个位置
    if (s[0] == '?') {
        dp[1][0][0] = 1;
        dp[0][1][1] = 1;
        dp[0][0][2] = 1;
        qcnt = 1;
    } else {
        dp[0][0][s[0] - 'a'] = 1;
    }

    for (int i = 1; i < n; ++i) {
        int nq = qcnt + (s[i] == '?');
        for (int a = 0; a <= nq; ++a)
            for (int b = 0; a + b <= nq; ++b)
                ndp[a][b][0] = ndp[a][b][1] = ndp[a][b][2] = 0;

        if (s[i] == '?') {
            for (int a = 0; a <= qcnt; ++a) {
                for (int b = 0; a + b <= qcnt; ++b) {
                    int v0 = dp[a][b][0], v1 = dp[a][b][1], v2 = dp[a][b][2];
                    if (v0) {
                        add(ndp[a][b + 1][1], v0);
                        add(ndp[a][b][2], v0);
                    }
                    if (v1) {
                        add(ndp[a + 1][b][0], v1);
                        add(ndp[a][b][2], v1);
                    }
                    if (v2) {
                        add(ndp[a + 1][b][0], v2);
                        add(ndp[a][b + 1][1], v2);
                    }
                }
            }
        } else {
            int c = s[i] - 'a';
            for (int a = 0; a <= qcnt; ++a) {
                for (int b = 0; a + b <= qcnt; ++b) {
                    int sum = 0;
                    for (int prev = 0; prev < 3; ++prev) {
                        if (prev != c) add(sum, dp[a][b][prev]);
                    }
                    ndp[a][b][c] = sum;
                }
            }
        }

        qcnt = nq;
        for (int a = 0; a <= qcnt; ++a)
            for (int b = 0; a + b <= qcnt; ++b)
                for (int c = 0; c < 3; ++c)
                    dp[a][b][c] = ndp[a][b][c];
    }

    int m = qcnt;
    for (int a = 0; a <= m; ++a) {
        for (int b = 0; a + b <= m; ++b) {
            int c = m - a - b;
            int sum = 0;
            add(sum, dp[a][b][0]);
            add(sum, dp[a][b][1]);
            add(sum, dp[a][b][2]);
            pre[a][b][c] = sum;
        }
    }

    // 三维前缀和
    for (int a = 0; a <= m; ++a)
        for (int b = 0; b <= m; ++b)
            for (int c = 1; c <= m; ++c)
                add(pre[a][b][c], pre[a][b][c - 1]);

    for (int a = 0; a <= m; ++a)
        for (int b = 1; b <= m; ++b)
            for (int c = 0; c <= m; ++c)
                add(pre[a][b][c], pre[a][b - 1][c]);

    for (int a = 1; a <= m; ++a)
        for (int b = 0; b <= m; ++b)
            for (int c = 0; c <= m; ++c)
                add(pre[a][b][c], pre[a - 1][b][c]);

    while (Q--) {
        int x, y, z;
        cin >> x >> y >> z;
        x = min(x, m);
        y = min(y, m);
        z = min(z, m);
        cout << pre[x][y][z] << '\n';
    }
    return 0;
}
```


