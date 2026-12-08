---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-G"
tier: "silver"
topic: "图论/构造"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-G. Graph Reconstruction（图重构）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥈 银牌题
- **核心考点**：图论/构造

---

**时间限制**：2s

### 题意

VegiCat 有一个 $n \times n$ 的整数矩阵 $A = (a_{ij})$。对于每个 $1 \le i, j \le n$：
- 如果 $i = j$、$i = 1$ 或 $j = 1$，则 $a_{ij} = -1$。
- 否则，$a_{ij}$ 是一个非负整数。

请帮助 VegiCat 构造一个包含 $n$ 个顶点的无向简单图 $G$，顶点编号为 $1$ 到 $n$。

对于每一对不同的顶点 $i, j$（满足 $i > 1$ 且 $j > 1$），该图必须满足以下条件：删除顶点 $i$ 和 $j$ 以及所有以 $i$ 或 $j$ 为端点的边后，剩余的边数恰好为 $a_{ij}$。

每一对顶点 $i, j$ 都是独立考虑的，即每次都从尚未删除任何顶点或边的原图 $G$ 开始。

保证至少存在一个这样的图。如果有多个解，输出任意一个即可。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 6 \cdot 10^4$），表示测试用例的数量。接下来是各测试用例的描述。

对于每个测试用例，第一行包含一个整数 $n$（$4 \le n \le 10^3$），表示图的顶点数。

接下来的 $n$ 行，每行包含 $n$ 个用空格分隔的整数 $a_{ij}$（$-1 \le a_{ij} \le \frac{(n-3)(n-2)}{2}$），表示题目描述中的矩阵 $A$。

保证所有测试用例中 $n^2$ 的总和不超过 $1.2 \cdot 10^6$，且至少存在一个对应矩阵 $A$ 的图。

### 输出格式

对于每个测试用例，输出你构造的图的邻接矩阵。输出 $n$ 行，每行包含 $n$ 个用空格分隔的整数，每个整数为 `0` 或 `1`。第 $i$ 行第 $j$ 列的数若为 `1` 表示顶点 $i$ 和 $j$ 之间有边，为 `0` 表示无边。如果有多个解，输出任意一个即可。

### 样例

**Sample Input 1**
```
2
5
-1 -1 -1 -1 -1
-1 -1 3 1 2
-1 3 -1 2 2
-1 1 2 -1 1
-1 2 2 1 -1
7
-1 -1 -1 -1 -1 -1 -1
-1 -1 4 5 3 6 5
-1 4 -1 5 4 5 5
-1 5 5 -1 5 7 5
-1 3 4 5 -1 4 4
-1 6 5 7 4 -1 5
-1 5 5 5 4 5 -1
```

**Sample Output 1**
```
0 1 0 1 1
1 0 0 0 0
0 0 0 1 0
1 0 1 0 1
1 0 0 1 0
0 1 1 0 1 0 0
1 0 0 0 0 1 1
1 0 0 0 1 0 1
0 0 0 0 1 1 0
1 0 1 1 0 0 1
0 1 0 1 0 0 0
0 1 1 0 1 0 0
```

### 样例解释

实际输入矩阵中相邻两个整数之间只有一个空格；原题样例中的额外空格仅用于排版对齐。

---

## 题解

### 核心思路

设原图 $G$ 的总边数为 $M$，顶点 $i$ 的度数为 $d_i$，邻接矩阵元素为 $e_{ij} \in \{0, 1\}$。
对于任意 $2 \le i \ne j \le n$，删去顶点 $i, j$ 后剩余的边数为：
$$a_{ij} = M - d_i - d_j + e_{ij}$$

**特判 $n = 4$**：
此时删去 $\{2, 3\}$ 后只剩 $\{1, 4\}$，故 $e_{14} = a_{23}$；同理 $e_{13} = a_{24}$，$e_{12} = a_{34}$，其余边 $e_{23}, e_{24}, e_{34}$ 均可直接设为 $0$。

**一般情况 $n \ge 5$**：
对每个 $i \in [2, n]$，将第 $i$ 行求和，记 $R_i = \sum_{j=2, j \ne i}^{n} a_{ij}$。利用 $\sum_{j=2, j \ne i}^{n} e_{ij} = d_i - e_{1i}$ 和 $\sum_{j=2, j \ne i}^{n} d_j = 2M - d_1 - d_i$，化简得：
$$R_i = (n - 4) M + d_1 - (n - 4) d_i - e_{1i}$$

再对所有 $i \in [2, n]$ 求和，记 $S = \sum_{i=2}^{n} R_i$，化简得：
$$S = (n - 3)\big((n - 4) M + 2 d_1\big)$$

由此可见：
1. **当 $n = 5$ 时**：直接枚举 $e_{12}, e_{13}, e_{14}, e_{15} \in \{0, 1\}$（仅 $2^4 = 16$ 种情况），即可确定 $d_1 = \sum e_{1i}$、$M = \frac{S}{2} - 2 d_1$，进而唯一确定 $d_i = M + d_1 - R_i - e_{1i}$ 和 $e_{ij} = a_{ij} - M + d_i + d_j$，检验合法即可。
2. **当 $n \ge 6$ 时**：枚举 $d_1 \in [0, n - 1]$。一旦 $d_1$ 确定，即可由 $S$ 唯一解出 $M = \frac{S/(n-3) - 2d_1}{n - 4}$ 与常数 $C = (n - 4) M + d_1$。
   由 $(n - 4) d_i + e_{1i} = C - R_i$ 且 $e_{1i} \in \{0, 1\}$、$n - 4 \ge 2$，带余除法即可唯一确定：
   $$e_{1i} = (C - R_i) \bmod (n - 4), \qquad d_i = \left\lfloor \frac{C - R_i}{n - 4} \right\rfloor$$
   先在 $O(n)$ 时间内检验 $e_{1i} \in \{0, 1\}$、$\sum_{i=2}^n e_{1i} = d_1$ 及 $\sum_{i=2}^n d_i + d_1 = 2M$；由于模 $(n - 4)$ 的余数限制，满足该条件的 $d_1$ 至多只有常数个，对其再 $O(n^2)$ 还原 $e_{ij} = a_{ij} - M + d_i + d_j$ 并校验所有度数即可。

### 复杂度分析
- **时间复杂度**：$O(n^2)$。
- **空间复杂度**：$O(n^2)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n;
    cin >> n;
    vector<vector<int>> a(n + 1, vector<int>(n + 1));
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= n; ++j)
            cin >> a[i][j];

    vector<vector<int>> g(n + 1, vector<int>(n + 1, 0));

    auto print_graph = [&]() {
        for (int i = 1; i <= n; ++i) {
            for (int j = 1; j <= n; ++j) {
                cout << g[i][j] << (j == n ? '\n' : ' ');
            }
        }
    };

    if (n == 4) {
        g[1][2] = g[2][1] = a[3][4];
        g[1][3] = g[3][1] = a[2][4];
        g[1][4] = g[4][1] = a[2][3];
        print_graph();
        return;
    }

    vector<long long> R(n + 1, 0);
    long long S = 0;
    for (int i = 2; i <= n; ++i) {
        for (int j = 2; j <= n; ++j) {
            if (i != j) R[i] += a[i][j];
        }
        S += R[i];
    }

    auto verify_and_fill = [&](long long M, const vector<int>& d, const vector<int>& e1) -> bool {
        for (int i = 1; i <= n; ++i) fill(g[i].begin(), g[i].end(), 0);
        for (int i = 2; i <= n; ++i) {
            g[1][i] = g[i][1] = e1[i];
        }
        vector<int> deg(n + 1, 0);
        deg[1] = d[1];
        for (int i = 2; i <= n; ++i) deg[i] = e1[i];

        for (int i = 2; i <= n; ++i) {
            for (int j = i + 1; j <= n; ++j) {
                long long e = a[i][j] - M + d[i] + d[j];
                if (e != 0 && e != 1) return false;
                g[i][j] = g[j][i] = (int)e;
                deg[i] += (int)e;
                deg[j] += (int)e;
            }
        }
        for (int i = 2; i <= n; ++i) {
            if (deg[i] != d[i]) return false;
        }
        return true;
    };

    if (n == 5) {
        for (int mask = 0; mask < 16; ++mask) {
            vector<int> e1(6, 0), d(6, 0);
            int d1 = 0;
            for (int i = 2; i <= 5; ++i) {
                e1[i] = (mask >> (i - 2)) & 1;
                d1 += e1[i];
            }
            if (S % 2 != 0) continue;
            long long M = S / 2 - 2LL * d1;
            if (M < 0) continue;
            long long C = M + d1;
            d[1] = d1;
            long long sum_d = d1;
            bool ok = true;
            for (int i = 2; i <= 5; ++i) {
                long long di = C - R[i] - e1[i];
                if (di < 0 || di >= n) { ok = false; break; }
                d[i] = (int)di;
                sum_d += di;
            }
            if (ok && sum_d == 2 * M && verify_and_fill(M, d, e1)) {
                print_graph();
                return;
            }
        }
        return;
    }

    // n >= 6
    long long base = S / (n - 3);
    int k = n - 4;
    for (int d1 = 0; d1 < n; ++d1) {
        long long num = base - 2LL * d1;
        if (num < 0 || num % k != 0) continue;
        long long M = num / k;
        long long C = 1LL * k * M + d1;

        vector<int> e1(n + 1, 0), d(n + 1, 0);
        d[1] = d1;
        int sum_e1 = 0;
        long long sum_d = d1;
        bool ok = true;
        for (int i = 2; i <= n; ++i) {
            long long diff = C - R[i];
            if (diff < 0) { ok = false; break; }
            long long rem = diff % k;
            long long di = diff / k;
            if (rem > 1 || di >= n) { ok = false; break; }
            e1[i] = (int)rem;
            d[i] = (int)di;
            sum_e1 += e1[i];
            sum_d += di;
        }
        if (ok && sum_e1 == d1 && sum_d == 2 * M && verify_and_fill(M, d, e1)) {
            print_graph();
            return;
        }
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


