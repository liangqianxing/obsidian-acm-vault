---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-I"
tier: "bronze"
topic: "树上构造/位运算"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-I. Imagined Holly / 幻想冬青

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥉 铜牌题
- **核心考点**：树上构造/位运算

---

- **时间限制**：1 秒
- **内存限制**：512 MB

### 题意

给定一个大小为 $n \times n$ 的非负整数矩阵 $A$。对于一棵有 $n$ 个顶点（编号从 $1$ 到 $n$）的树，我们称它是一棵**冬青树（holly tree）**，当且仅当：

- 对于任意一对顶点 $u$ 和 $v$（$1 \le u, v \le n$），$A_{u, v}$ 等于树上从 $u$ 到 $v$ 的简单路径上所有顶点编号的按位异或和。

你的任务是构造一棵冬青树。题目保证这样的冬青树总是存在。

### 输入格式

第一行包含一个整数 $n$（$2 \le n \le 2000$），表示矩阵 $A$ 的大小。

接下来 $n$ 行描述矩阵 $A$。第 $i$ 行包含 $n - i + 1$ 个整数 $A_{i, i}, A_{i, i+1}, \dots, A_{i, n}$（$0 \le A_{i, j} < 2^{11}$）。注意对于所有 $1 \le i, j \le n$ 均有 $A_{i, j} = A_{j, i}$。

保证满足条件的冬青树一定存在。

### 输出格式

输出 $n - 1$ 行，每行包含两个整数 $u$ 和 $v$（$1 \le u, v \le n$），表示冬青树的一条边。

### 样例

#### 输入 1
```text
2
1 3
2
```

#### 输出 1
```text
1 2
```

#### 输入 2
```text
4
1 3 2 5
2 0 7
3 6
4
```

#### 输出 2
```text
1 2
1 3
1 4
```

#### 输入 3
```text
6
1 7 4 5 2 3
2 1 6 7 0
3 5 4 3
4 3 2
5 5
6
```

#### 输出 3
```text
4 1
2 3
6 4
5 2
4 2
```

### 样例解释

在第二个样例中，输出的树是一棵以 $1$ 为中心、连接 $2, 3, 4$ 的菊花图。例如，对于顶点对 $(2, 4)$，从 $2$ 到 $4$ 的简单路径包含顶点 $2, 1, 4$，其按位异或和为 $2 \oplus 1 \oplus 4 = 7$，满足输入中给出的 $A_{2, 4} = 7$。

---

## 题解

### 核心思路

任选顶点 $1$ 作为有根树的根，记 $d_u = A_{1, u}$ 表示根 $1$ 到顶点 $u$ 的路径上所有顶点编号的异或和。

对于任意两个顶点 $u, v$，考虑 $1 \to u$、$1 \to v$ 与 $u \to v$ 三条路径的异或和：
- 从 $1$ 到 $\operatorname{lca}(u, v)$ 的真祖先在 $d_u$ 和 $d_v$ 中各出现一次，异或后恰好抵消；
- 顶点 $\operatorname{lca}(u, v)$ 本身在 $d_u$、$d_v$、$A_{u, v}$ 中均各出现一次，共出现 $3$ 次；
- 路径 $u \to v$ 上除 $\operatorname{lca}(u, v)$ 外的其余顶点在 $A_{u, v}$ 与 $d_u \oplus d_v$ 中各出现一次，异或后抵消。

因此有恒等式：
$$\operatorname{lca}(u, v) = A_{u, v} \oplus A_{1, u} \oplus A_{1, v}$$

由此可以 $O(1)$ 计算出以 $1$ 为根时任意两点的最近公共祖先：
1. 顶点 $u$ 是顶点 $v$ 的祖先，当且仅当 $\operatorname{lca}(u, v) = u$。
2. 每个顶点 $v$ 的深度 $\text{dep}_v$ 等于其祖先的个数，即满足 $\operatorname{lca}(u, v) = u$ 的 $u$ 的数量。
3. 对于每个 $v \neq 1$，它的父节点就是其所有**真祖先**（$u \neq v$ 且 $\operatorname{lca}(u, v) = u$）中深度 $\text{dep}_u$ 最大的那个点。

### 复杂度分析
- **时间复杂度**：$O(n^2)$，枚举所有点对求深度和每个点的父节点。
- **空间复杂度**：$O(n^2)$，用于存储矩阵 $A$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;
    vector<vector<int>> a(n + 1, vector<int>(n + 1));
    for (int i = 1; i <= n; ++i) {
        for (int j = i; j <= n; ++j) {
            cin >> a[i][j];
            a[j][i] = a[i][j];
        }
    }

    auto lca = [&](int u, int v) {
        return a[u][v] ^ a[1][u] ^ a[1][v];
    };

    vector<int> dep(n + 1, 0);
    for (int v = 1; v <= n; ++v) {
        for (int u = 1; u <= n; ++u) {
            if (lca(u, v) == u) ++dep[v];
        }
    }

    for (int v = 2; v <= n; ++v) {
        int fa = 1;
        for (int u = 1; u <= n; ++u) {
            if (u != v && lca(u, v) == u && dep[u] > dep[fa]) {
                fa = u;
            }
        }
        cout << fa << ' ' << v << '\n';
    }
    return 0;
}
```

