---
contest: "3rd UCup S18: SEERC (+251)"
qoj_id: "1849-E"
tier: "gold"
topic: "组合数学 / 几何转化 / 容斥"
url: "https://qoj.ac/contest/1849"
status: "todo"
---

# 1849-E. Shrooks（史莱克的车）

- **来源**：3rd UCup S18: SEERC (+251)（[QOJ 原题场次](https://qoj.ac/contest/1849)）
- **分级**：🥇 金牌题
- **核心考点**：组合数学 / 几何转化 / 容斥

---

- **时间限制**：2 秒
- **内存限制**：512 MB

### 题意

史莱克想在一个 $n \times n$ 的棋盘上放置 $n$ 个车（rook），使得满足以下条件：

- 每一行和每一列都恰好有 $1$ 个车；
- 任意两个车之间的曼哈顿距离不超过 $n$。

更糟的是，驴子已经在棋盘上放了一些车（幸运的是，目前每一行和每一列仍至多只有一个车）。请计算放置剩余车使得上述条件成立的方案数。由于答案可能很大，请对 $998244353$ 取模后输出。

这里，位于第 $x_1$ 行第 $y_1$ 列交点处的车与位于第 $x_2$ 行第 $y_2$ 列交点处的车之间的曼哈顿距离定义为 $|x_1 - x_2| + |y_1 - y_2|$。

### 输入格式

每个测试点包含多组测试数据。第一行包含一个整数 $t$，表示测试数据组数。接下来是每组测试数据的描述。

每组测试数据的第一行包含一个整数 $n$，表示棋盘的大小。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$。如果 $a_i = -1$，表示第 $i$ 行目前还没有车；否则，表示第 $i$ 行第 $a_i$ 列处已经放了一个车。

### 数据范围

- $1 \le t \le 10^5$；
- $2 \le n \le 2 \cdot 10^5$；
- 所有测试数据中 $n$ 的总和不超过 $2 \cdot 10^5$；
- 对所有 $1 \le i \le n$，有 $a_i = -1$ 或 $1 \le a_i \le n$；
- 对任意 $i \ne j$，若 $a_i, a_j \ne -1$，则 $a_i \ne a_j$。

### 输出格式

对每组测试数据，输出一个整数，表示方案数对 $998244353$ 取模的结果。

### 样例

#### 样例输入

```
6
2
1 2
3
-1 -1 -1
4
1 -1 -1 -1
5
1 -1 -1 -1 5
6
3 -1 -1 -1 -1 4
10
-1 -1 -1 -1 -1 -1 -1 -1 -1 -1
```

#### 样例输出

```
1
4
1
0
6
92
```

### 样例解释

- 在第一组数据中，车已经放好，且满足条件（$(1,1), (2,2)$）。
- 在第二组数据中，有 $4$ 种合法放法（$3 \times 3$ 棋盘上 $3! = 6$ 种排列中，除 $(1,1),(2,2),(3,3)$ 及其副对角线镜像 $(1,3),(2,2),(3,1)$ 中首尾曼哈顿距离为 $4 > 3$ 外，其余 $4$ 种均合法）。
- 在第三组数据中，恰好有 $1$ 种合法放法。
- 在第四组数据中，已经放置了两个车 $(1,1)$ 和 $(5,5)$，它们之间的曼哈顿距离已经达到 $8 > 5$，因此不存在满足条件的放置方案。

---

## 题解

### 核心思路

将曼哈顿距离转化为切比雪夫坐标：任意两个车 $(x_1, y_1)$ 与 $(x_2, y_2)$ 的曼哈顿距离不超过 $n$，等价于：
$$\max(x - y) - \min(x - y) \le n \quad \text{且} \quad \max(x + y) - \min(x + y) \le n.$$
也就是说，存在整数 $A, B$，使得所有车 $(x, y)$ 都落在菱形区域内：
$$A \le x - y \le A + n, \qquad B \le x + y \le B + n.$$

将两式相加得 $A + B \le 2x \le A + B + 2n$。由于 $x$ 取遍 $1 \sim n$，必须有 $A + B \le 2$ 且 $A + B + 2n \ge 2n$，即：
$$0 \le A + B \le 2.$$
同理，将两式相减得 $B - A - n \le 2y \le B - A + n$，由于 $y$ 取遍 $1 \sim n$，必须有：
$$n \le B - A \le n + 2.$$

因此合法的 $(A, B)$ 只有极少数种可能，按 $n$ 的奇偶性分类讨论：

#### 情况 1：$n = 2k + 1$（奇数）
满足条件的 $(A, B)$ 共有 $4$ 组：$(-k-1, k+1), (-k, k+1), (-k-1, k+2), (-k, k+2)$，它们恰好互为棋盘的 $90^\circ$ 旋转。

对于基准情形 $(A, B) = (-k-1, k+1)$：
- 第 $n$ 行的车必在 $(n, k + 1)$。
- 其余 $2k$ 个车按列分成 $k$ 对：对每个 $i \in [1, k]$，列 $\{i, n + 1 - i\}$ 必须与行 $\{k + 1 - i, k + i\}$ 匹配，有 $2$ 种独立选法：
  $$\{(k + 1 - i, i), (k + i, n + 1 - i)\} \quad \text{或} \quad \{(k + i, i), (k + 1 - i, n + 1 - i)\}.$$
- 结合已放置的车，可以 $O(n)$ 求出兼容该基准情形的方案数（每对独立贡献 $0, 1$ 或 $2$ 的因子）。将棋盘旋转 $4$ 次并累加。
- **去重**：同时满足两个相邻 $(A, B)$ 的方案恰好有 $4$ 个（互为 $90^\circ$ 旋转），基准为：$(n, k + 1)$ 加上 $\{(k + 1 - i, i), (k + i, n + 1 - i)\}_{i=1}^k$。检查这 $4$ 个完整方案是否与已有车兼容，若兼容则各减去 $1$。

#### 情况 2：$n = 2k$（偶数）
满足条件的 $(A, B)$ 共有 $5$ 组：
1. **中心对称组** $(-k, k + 1)$：对每个 $i \in [1, k]$，行 $\{i, 2k + 1 - i\}$ 与列 $\{k + 1 - i, k + i\}$ 匹配，有 $2$ 种独立选法：
   $$\{(i, k + 1 - i), (2k + 1 - i, k + i)\} \quad \text{或} \quad \{(i, k + i), (2k + 1 - i, k + 1 - i)\}.$$
2. **四个旋转组** $(-k, k), (-k, k + 2), (-k - 1, k + 1), (-k + 1, k + 1)$：基准 $(-k, k)$ 中必有 $(2k, k)$ 与 $(k, 2k)$，其余对每个 $i \in [1, k - 1]$，行 $\{i, 2k - i\}$ 与列 $\{k - i, k + i\}$ 匹配，有 $2$ 种独立选法：
   $$\{(i, k - i), (2k - i, k + i)\} \quad \text{或} \quad \{(i, k + i), (2k - i, k - i)\}.$$
3. **去重**：中心对称组与四个旋转组的交集各有唯一 $1$ 个方案（互为 $90^\circ$ 旋转），基准为：$(2k, k), (k, 2k)$ 加上 $\{(i, k + i), (2k - i, k - i)\}_{i=1}^{k-1}$。检查这 $4$ 个方案是否与已有车兼容，若兼容则各减去 $1$。

### 复杂度分析
- **时间复杂度**：$O(n)$（每组数据）
- **空间复杂度**：$O(n)$

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const ll MOD = 998244353;

// 顺时针旋转 90 度：(r, c) -> (c, n + 1 - r)
vector<int> rotate_board(const vector<int>& a) {
    int n = (int)a.size() - 1;
    vector<int> b(n + 1, -1);
    for (int r = 1; r <= n; ++r) {
        if (a[r] != -1) {
            b[a[r]] = n + 1 - r;
        }
    }
    return b;
}

bool ok_cell(const vector<int>& a, const vector<int>& col_row, int r, int c) {
    if (a[r] != -1 && a[r] != c) return false;
    if (col_row[c] != -1 && col_row[c] != r) return false;
    return true;
}

vector<int> build_col_row(const vector<int>& a) {
    int n = (int)a.size() - 1;
    vector<int> col_row(n + 1, -1);
    for (int r = 1; r <= n; ++r) {
        if (a[r] != -1) col_row[a[r]] = r;
    }
    return col_row;
}

void solve() {
    int n;
    cin >> n;
    vector<int> a(n + 1);
    for (int i = 1; i <= n; ++i) cin >> a[i];

    ll ans = 0;

    if (n % 2 == 1) {
        int k = n / 2;
        vector<int> cur = a;
        for (int rot = 0; rot < 4; ++rot) {
            auto cr = build_col_row(cur);
            // 1. 统计基准 (-k-1, k+1)
            ll ways = ok_cell(cur, cr, n, k + 1) ? 1 : 0;
            for (int i = 1; i <= k && ways; ++i) {
                int r1 = k + 1 - i, r2 = k + i;
                int c1 = i, c2 = n + 1 - i;
                int cnt = 0;
                if (ok_cell(cur, cr, r1, c1) && ok_cell(cur, cr, r2, c2)) cnt++;
                if (ok_cell(cur, cr, r2, c1) && ok_cell(cur, cr, r1, c2)) cnt++;
                ways = ways * cnt % MOD;
            }
            ans = (ans + ways) % MOD;

            // 2. 减去重复方案
            bool dup = ok_cell(cur, cr, n, k + 1);
            for (int i = 1; i <= k && dup; ++i) {
                if (!ok_cell(cur, cr, k + 1 - i, i) || !ok_cell(cur, cr, k + i, n + 1 - i)) {
                    dup = false;
                }
            }
            if (dup) ans = (ans - 1 + MOD) % MOD;

            cur = rotate_board(cur);
        }
    } else {
        int k = n / 2;
        // 1. 中心对称组 (-k, k+1)
        {
            auto cr = build_col_row(a);
            ll ways = 1;
            for (int i = 1; i <= k && ways; ++i) {
                int r1 = i, r2 = n + 1 - i;
                int c1 = k + 1 - i, c2 = k + i;
                int cnt = 0;
                if (ok_cell(a, cr, r1, c1) && ok_cell(a, cr, r2, c2)) cnt++;
                if (ok_cell(a, cr, r1, c2) && ok_cell(a, cr, r2, c1)) cnt++;
                ways = ways * cnt % MOD;
            }
            ans = (ans + ways) % MOD;
        }

        // 2. 四个旋转组及去重
        vector<int> cur = a;
        for (int rot = 0; rot < 4; ++rot) {
            auto cr = build_col_row(cur);
            ll ways = (ok_cell(cur, cr, n, k) && ok_cell(cur, cr, k, n)) ? 1 : 0;
            for (int i = 1; i <= k - 1 && ways; ++i) {
                int r1 = i, r2 = n - i;
                int c1 = k - i, c2 = k + i;
                int cnt = 0;
                if (ok_cell(cur, cr, r1, c1) && ok_cell(cur, cr, r2, c2)) cnt++;
                if (ok_cell(cur, cr, r1, c2) && ok_cell(cur, cr, r2, c1)) cnt++;
                ways = ways * cnt % MOD;
            }
            ans = (ans + ways) % MOD;

            bool dup = ok_cell(cur, cr, n, k) && ok_cell(cur, cr, k, n);
            for (int i = 1; i <= k - 1 && dup; ++i) {
                if (!ok_cell(cur, cr, i, k + i) || !ok_cell(cur, cr, n - i, k - i)) {
                    dup = false;
                }
            }
            if (dup) ans = (ans - 1 + MOD) % MOD;

            cur = rotate_board(cur);
        }
    }

    cout << ans << "\n";
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    if (cin >> T) {
        while (T--) solve();
    }
    return 0;
}
```
