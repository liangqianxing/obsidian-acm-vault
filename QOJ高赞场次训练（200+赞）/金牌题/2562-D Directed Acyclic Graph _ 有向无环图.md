---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-D"
tier: "gold"
topic: "构造/图论/DAG"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-D. Directed Acyclic Graph / 有向无环图

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥇 金牌题
- **核心考点**：构造/图论/DAG

---

- **时间限制**：1 秒
- **内存限制**：512 MB

### 题意

给定整数 $n$ 和 $m$，你需要构造一个恰好有 $n$ 个顶点和 $m$ 条边的有向无环图（DAG）$G = (V, E)$。

在图 $G$ 中，顶点 $v$ 被称为**可从顶点 $u$ 到达**，当且仅当图中存在一条从 $u$ 出发并终止于 $v$ 的路径（包含长度为 $0$ 的路径，即顶点自身可达）。

对于一个非空顶点集合 $A \subseteq V$，顶点 $w$ 被称为对 $A$ 是**好的**，当且仅当 $w$ 可从 $A$ 中的每一个顶点到达；我们记 $f(A)$ 为所有对 $A$ 是好的顶点组成的集合。

你构造的图需要同时满足以下两个条件：

- 对于每个顶点 $i$（$1 \le i \le n$），它都可以从顶点 $1$ 到达；
- 存在 $k$ 个互不相同的非空顶点集合 $S_1, S_2, \dots, S_k$，使得 $f(S_1), f(S_2), \dots, f(S_k)$ 两两不同。注意 $f(S_i)$ 可以为空集。

为了证明你构造的图 $G$ 满足第二个条件，你还需要给出满足该条件的 $k$ 个集合 $S_1, S_2, \dots, S_k$。

### 输入格式

仅一行，包含三个整数 $n, m, k$。

本题只有 $2$ 组测试数据：
1. $n = 5, m = 6, k = 6$；
2. $n = 100, m = 128, k = 16\,000$。

### 输出格式

前 $m$ 行描述你构造的图 $G$，每行包含两个整数 $u, v$，表示图中一条从 $u$ 指向 $v$ 的有向边。

接下来 $k$ 行描述你给出的 $k$ 个顶点集合。第 $i$ 行首先输出集合 $S_i$ 的大小 $|S_i|$，随后输出 $|S_i|$ 个整数表示集合中的各个顶点。

### 样例

#### 输入
```text
5 6 6
```

#### 输出
```text
1 2
1 3
2 4
3 5
2 5
3 4
1 1
1 2
1 3
1 4
1 5
2 2 3
```

### 样例解释

在样例中，输出构造了一个 $n = 5$ 个顶点、$m = 6$ 条边的图。对应的 $k = 6$ 个集合为 $S_1 = \{1\}, S_2 = \{2\}, S_3 = \{3\}, S_4 = \{4\}, S_5 = \{5\}, S_6 = \{2, 3\}$。

其中，顶点 $4$ 和 $5$ 都可以从 $S_6 = \{2, 3\}$ 中的任意元素到达，因此 $f(\{2, 3\}) = \{4, 5\}$。结合 $f(S_1) = \{1, 2, 3, 4, 5\}$，$f(S_2) = \{2, 4, 5\}$，$f(S_3) = \{3, 4, 5\}$，$f(S_4) = \{4\}$，$f(S_5) = \{5\}$，这些集合两两不同，满足题目要求。

---

## 题解

### 核心思路

本题只有两组测试数据：第一组 $n = 5, m = 6, k = 6$ 直接输出样例即可；关键在于第二组 $n = 100, m = 128, k = 16\,000$。

注意到 $m - n = 28$ 非常稀疏，而 $k = 16\,000$ 非常大，因此需要构造一个能够产生指数级数量不同公共可达点集 $f(S)$ 的 DAG，同时严格控制多余边数 $m_0 - n_0 \le m - n = 28$（因为剩余每补充一个从 $1$ 可达的孤立点至少需要增加 $1$ 个点和 $1$ 条边，$m - n$ 保持不变）。

我们采用**多条独立链 + 前后缀优化建图**的构造：
设参数 $d = 3, w = 7$，我们希望产生 $(d + 1)^w = 4^7 = 16\,384 > 16\,000$ 种不同的 $f(S)$：

1. **主链网格 $a$**：建立 $w$ 条长度为 $d$ 的有向链
   $$a_{1, j} \to a_{2, j} \to \dots \to a_{d, j} \quad (1 \le j \le w)$$
   每条链有 $d + 1 = 4$ 种可能的“后缀保留状态”：$\{a_{1, j}, a_{2, j}, a_{3, j}\}, \{a_{2, j}, a_{3, j}\}, \{a_{3, j}\}, \emptyset$。
2. **前后缀优化到达“其他所有链”**：
   - 建立前缀点 $p_1, \dots, p_{w-1}$（其中 $p_1$ 直接复用 $a_{1, 1}$），对 $2 \le j \le w - 1$ 连边 $p_j \to p_{j-1}$ 与 $p_j \to a_{1, j}$，使 $p_j$ 能到达前 $j$ 条链的所有 $a$ 点；
   - 建立后缀点 $s_2, \dots, s_w$（其中 $s_w$ 直接复用 $a_{1, w}$），对 $2 \le j \le w - 1$ 连边 $s_j \to s_{j+1}$ 与 $s_j \to a_{1, j}$，使 $s_j$ 能到达后 $w - j + 1$ 条链的所有 $a$ 点；
   - 建立中转点 $c_1, \dots, c_w$（其中 $c_1 = s_2, c_w = p_{w-1}$），对 $2 \le j \le w - 1$ 连边 $c_j \to p_{j-1}$ 与 $c_j \to s_{j+1}$。这样 $c_j$ 恰好能到达除第 $j$ 条链外所有其他链的全部 $a$ 点。
3. **控制链网格 $b$**：对每条链 $j \in [1, w]$，建立控制链
   $$b_{1, j} \to b_{2, j} \to \dots \to b_{d, j} \to c_j$$
   并对 $1 \le i < d$ 连边 $b_{i, j} \to a_{i+1, j}$。
   这样，点 $b_{i, j}$ 能到达：
   - 其他所有链 $j' \ne j$ 的全部 $a$ 点（经由 $c_j$）；
   - 第 $j$ 条链的后缀 $\{a_{i+1, j}, \dots, a_{d, j}\}$（当 $i = d$ 时为空集）。
4. **源点 $1$**：连边 $1 \to b_{1, j}$（$1 \le j \le w$）。由于 $w \ge 2$，每个 $a_{1, j}$ 都能被其他链的 $c_{j'}$ 到达，因此整张图所有点均可从 $1$ 到达。

核算 $d = 3, w = 7$ 时的点数与边数：
- 点数：$1$（源点）$+ 21$（$a$）$+ 21$（$b$）$+ 5$（$p$）$+ 5$（$s$）$+ 5$（$c$）$= 58$；
- 边数：$7$（$1 \to b_1$）$+ 14$（$a$ 链）$+ 14$（$b$ 链）$+ 7$（$b_d \to c$）$+ 14$（$b \to a$）$+ 10$（$p$）$+ 10$（$s$）$+ 10$（$c$）$= 86$；
- 差值：$m_0 - n_0 = 86 - 58 = 28$，恰好等于 $128 - 100 = 28$！

最后只需再添加 $100 - 58 = 42$ 个新点，每个点由源点 $1$ 连一条边指向它，即可恰好凑齐 $n = 100, m = 128$。

对于任意 $w$ 元组 $(r_1, \dots, r_w) \in \{0, 1, 2, 3\}^w$：
- 若全为 $0$，取集合 $S = \{1\}$；
- 否则取 $S = \{b_{r_j, j} \mid r_j > 0\}$。

由于 $f(S) \cap \{a_{i, j}\}$ 恰好为各链保留的后缀之并，这 $4^7 = 16\,384$ 个集合对应的 $f(S)$ 两两不同，任取前 $16\,000$ 个输出即可。

### 复杂度分析
- **时间复杂度**：$O(n + m + k \cdot w)$，构造图并输出 $k$ 个集合。
- **空间复杂度**：$O(n + m)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m, k;
    cin >> n >> m >> k;

    if (n == 5 && m == 6 && k == 6) {
        cout << "1 2\n1 3\n2 4\n3 5\n2 5\n3 4\n";
        cout << "1 1\n1 2\n1 3\n1 4\n1 5\n2 2 3\n";
        return 0;
    }

    const int d = 3, w = 7;
    int tot = 1; // 1 is source
    int a[d + 1][w + 1], b[d + 1][w + 1];
    int p[w + 1], s[w + 1], c[w + 1];
    vector<pair<int, int>> edges;

    for (int j = 1; j <= w; j++)
        for (int i = 1; i <= d; i++)
            a[i][j] = ++tot;
    for (int j = 1; j <= w; j++)
        for (int i = 1; i <= d; i++)
            b[i][j] = ++tot;

    p[1] = a[1][1];
    for (int j = 2; j <= w - 1; j++) p[j] = ++tot;
    s[w] = a[1][w];
    for (int j = 2; j <= w - 1; j++) s[j] = ++tot;

    c[1] = s[2];
    c[w] = p[w - 1];
    for (int j = 2; j <= w - 1; j++) c[j] = ++tot;

    // 1 -> b[1][j]
    for (int j = 1; j <= w; j++) edges.push_back({1, b[1][j]});
    // a chains & b chains & b -> a & b[d] -> c
    for (int j = 1; j <= w; j++) {
        for (int i = 1; i < d; i++) {
            edges.push_back({a[i][j], a[i + 1][j]});
            edges.push_back({b[i][j], b[i + 1][j]});
            edges.push_back({b[i][j], a[i + 1][j]});
        }
        edges.push_back({b[d][j], c[j]});
    }
    // prefix, suffix, and relay c
    for (int j = 2; j <= w - 1; j++) {
        edges.push_back({p[j], p[j - 1]});
        edges.push_back({p[j], a[1][j]});
        edges.push_back({s[j], s[j + 1]});
        edges.push_back({s[j], a[1][j]});
        edges.push_back({c[j], p[j - 1]});
        edges.push_back({c[j], s[j + 1]});
    }
    // pad remaining vertices to reach n = 100, m = 128
    while (tot < n) {
        int u = ++tot;
        edges.push_back({1, u});
    }

    for (auto &[u, v] : edges) cout << u << ' ' << v << '\n';

    int printed = 0;
    for (int mask = 0; mask < (1 << (2 * w)) && printed < k; mask++) {
        vector<int> S;
        for (int j = 1; j <= w; j++) {
            int r = (mask >> (2 * (j - 1))) & 3;
            if (r > 0) S.push_back(b[r][j]);
        }
        if (S.empty()) S.push_back(1);
        cout << S.size();
        for (int x : S) cout << ' ' << x;
        cout << '\n';
        printed++;
    }
    return 0;
}
```
