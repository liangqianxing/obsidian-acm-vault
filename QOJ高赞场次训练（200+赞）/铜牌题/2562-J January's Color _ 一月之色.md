---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-J"
tier: "bronze"
topic: "树形DP/倍增"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-J. January's Color / 一月之色

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥉 铜牌题
- **核心考点**：树形DP/倍增

---

- **时间限制**：2 秒
- **内存限制**：512 MB

### 题意

给定一棵以顶点 $1$ 为根、包含 $n$ 个顶点的有根树。保证树中没有恰好只有一个子节点的顶点；换言之，每个顶点要么是叶子节点，要么至少有两个子节点。

你手中可以持有若干个树上的顶点。你可以通过以下两种方式获得新的顶点：

- 直接花费 $c_i$ 的代价从银行购买顶点 $i$；
- 从手中选择两个**不同**的、且拥有相同父节点的顶点，将它们丢弃，并免费获得它们的父节点。

现在有 $m$ 次询问。在每次询问中，你初始时手中恰好只有一个顶点 $x$，你希望最终手中恰好只剩下顶点 $y$（且没有其他剩余顶点）。求达成目标所需的最小花费，如果无解则报告无解。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $t$（$1 \le t \le 10^5$），表示测试数据组数。对于每组测试数据：

- 第一行包含两个整数 $n$ 和 $m$（$3 \le n \le 3 \cdot 10^5$，$1 \le m \le 3 \cdot 10^5$），分别表示树的顶点数和询问次数；
- 第二行包含 $n$ 个整数 $c_1, c_2, \dots, c_n$（$1 \le c_i \le 10^9$），表示从银行购买每个顶点的花费；
- 接下来 $n - 1$ 行，每行包含两个整数 $u$ 和 $v$（$1 \le u, v \le n, u \ne v$），表示树中的一条边；
- 接下来 $m$ 行，每行包含两个整数 $x$ 和 $y$（$1 \le x, y \le n, x \ne y$），表示一次询问。

保证所有测试数据的 $n$ 之和以及 $m$ 之和均不超过 $3 \cdot 10^5$。

### 输出格式

对于每次询问，输出一行一个整数，表示该次询问所需的最小额外花费。如果无法最终只剩下单个顶点 $y$，输出 `-1`。

### 样例

#### 输入
```text
3
5 5
1 2 3 4 5
1 2
1 3
2 4
2 5
3 1
2 1
4 1
5 1
5 2
5 5
1 5 1 1 1
1 2
1 3
2 4
2 5
3 1
2 1
4 1
5 1
2 5
6 5
9 9 8 2 4 4
1 2
1 3
1 4
1 5
1 6
2 1
3 1
4 1
5 1
6 1
```

#### 输出
```text
2
3
8
7
4
2
1
2
2
-1
2
2
4
2
2
```

### 样例解释

在第一组测试数据的第 $1$ 次询问中，你初始拥有顶点 $3$ 并希望得到顶点 $1$。最便宜的方案是花费 $c_2 = 2$ 直接购买顶点 $2$，然后丢弃顶点 $2$ 和 $3$ 以免费获得它们的公共父节点 $1$。可以证明这是最小花费方案。

在第二组测试数据的第 $1$ 次询问中，你同样从顶点 $3$ 出发希望得到顶点 $1$。你不选择直接购买顶点 $2$，而是花费总计 $c_4 + c_5 = 2$ 购买顶点 $4$ 和 $5$，丢弃 $4$ 和 $5$ 免费获得它们的父节点 $2$，再丢弃 $2$ 和 $3$ 免费获得父节点 $1$。可以证明这是最小花费方案。

注意：你不能再购买一个顶点 $3$ 并将其与原有的顶点 $3$ 一起丢弃来获得顶点 $1$，因为这两个顶点 $3$ 不满足“两个不同顶点”的要求。

---

## 题解

### 核心思路

每次合并操作只能将两个**不同**的同父节点替换为它们的父节点，且最终手中必须恰好只剩下顶点 $y$。因此，初始持有的顶点 $x$ 必须沿着树边一路向上合并，最终变成 $y$。
- 若 $y$ 不是 $x$ 的祖先，则无法消除 $x$ 并只保留 $y$，直接无解输出 `-1`。
- 若 $y$ 是 $x$ 的真祖先，设从 $x$ 到 $y$ 的路径为 $x = v_0 \to v_1 \to \dots \to v_k = y$。为了从 $v_i$ 合并得到 $v_{i+1}$，我们必须额外凭空获得一个 $v_{i+1}$ 的不同于 $v_i$ 的子节点 $w$。

先通过一次自底向上的树形 DP 求出 $dp[u]$，表示**凭空获得顶点 $u$（且不留下多余节点）的最小花费**：
- 若 $u$ 是叶子节点，只能直接购买，$dp[u] = c_u$；
- 否则，要么直接花 $c_u$ 购买，要么凭空获得 $u$ 的两个不同子节点并合并，即：
  $$dp[u] = \min\left(c_u,\; \text{min1}(u) + \text{min2}(u)\right)$$
  其中 $\text{min1}(u), \text{min2}(u)$ 分别是 $u$ 的所有子节点中 $dp$ 值的最小值与次小值（题目保证非叶节点至少有两个子节点）。

接着，对于每个非根节点 $u$（父节点为 $p$），从 $u$ 合并到 $p$ 所需的最小额外花费 $\text{cost}[u]$ 为 $p$ 的所有异于 $u$ 的子节点中 $dp$ 的最小值：
- 若 $dp[u] = \text{min1}(p)$（且 $u$ 是取到最小值的那个子节点），则 $\text{cost}[u] = \text{min2}(p)$；
- 否则 $\text{cost}[u] = \text{min1}(p)$。

最后，再做一次自顶向下的遍历维护树上前缀和 $\text{sum}[u] = \text{sum}[p] + \text{cost}[u]$（$\text{sum}[1] = 0$），同时记录每个点的 DFS 序区间 $[\text{tin}[u], \text{tout}[u]]$：
- 询问 $(x, y)$ 时，通过 $\text{tin}[y] \le \text{tin}[x] \le \text{tout}[y]$ 即可 $O(1)$ 判断 $y$ 是否为 $x$ 的祖先；
- 若是，最小花费即为 $\text{sum}[x] - \text{sum}[y]$；否则输出 `-1`。

### 复杂度分析
- **时间复杂度**：$O(n + m)$，线性预处理加上 $O(1)$ 单次询问。
- **空间复杂度**：$O(n)$，用于存储树结构、DP 数组、前缀和及 DFS 序。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n, m;
    cin >> n >> m;
    vector<long long> c(n + 1);
    for (int i = 1; i <= n; ++i) cin >> c[i];

    vector<vector<int>> adj(n + 1);
    for (int i = 0; i < n - 1; ++i) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    vector<int> parent(n + 1, 0), order;
    order.reserve(n);
    vector<int> tin(n + 1), tout(n + 1);
    int timer = 0;

    // 非递归 DFS 求 DFS 序与父节点，避免链状树爆栈
    vector<pair<int, int>> st;
    st.push_back({1, 0});
    while (!st.empty()) {
        auto &[u, idx] = st.back();
        if (idx == 0) {
            tin[u] = ++timer;
            order.push_back(u);
        }
        if (idx < (int)adj[u].size()) {
            int v = adj[u][idx++];
            if (v == parent[u]) continue;
            parent[v] = u;
            st.push_back({v, 0});
        } else {
            tout[u] = timer;
            st.pop_back();
        }
    }

    const long long INF = 4e18;
    vector<long long> dp = c;
    vector<long long> min1(n + 1, INF), min2(n + 1, INF);
    vector<int> min1_id(n + 1, -1);

    // 自底向上计算 dp[u] 以及每个节点的最小/次小子节点
    for (int i = n - 1; i >= 0; --i) {
        int u = order[i];
        if (min2[u] < INF) {
            dp[u] = min(dp[u], min1[u] + min2[u]);
        }
        int p = parent[u];
        if (p != 0) {
            if (dp[u] < min1[p]) {
                min2[p] = min1[p];
                min1[p] = dp[u];
                min1_id[p] = u;
            } else if (dp[u] < min2[p]) {
                min2[p] = dp[u];
            }
        }
    }

    // 自顶向下计算前缀和
    vector<long long> pref(n + 1, 0);
    for (int u : order) {
        int p = parent[u];
        if (p != 0) {
            long long step = (u == min1_id[p]) ? min2[p] : min1[p];
            pref[u] = pref[p] + step;
        }
    }

    while (m--) {
        int x, y;
        cin >> x >> y;
        if (tin[y] <= tin[x] && tin[x] <= tout[y]) {
            cout << pref[x] - pref[y] << '\n';
        } else {
            cout << -1 << '\n';
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}
```

