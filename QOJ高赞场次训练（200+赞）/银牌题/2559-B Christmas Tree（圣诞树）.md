---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-B"
tier: "silver"
topic: "树形DP"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-B. Christmas Tree（圣诞树）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥈 银牌题
- **核心考点**：树形DP

---

- **时间限制**：1 秒
- **内存限制**：1024 MiB

### 题意

你的房间里有一棵圣诞树。圣诞树是一棵包含 $n$ 个顶点和 $n - 1$ 条边的连通无向图。树的每个顶点上都有一个灯泡，顶点 $v$ 上的灯泡亮度为 $a_v$ 单位。

这棵树非常可爱，发出的光也很耀眼。不过，你现在很累，想小睡一会儿。如果能把灯光调暗一点就好了，可惜没有调光开关。取而代之的是，你可以给每条边定向，以降低整棵树的照明强度。对于每条边 $(u, v)$，你需要恰好选择一个方向：$u \to v$ 或 $u \leftarrow v$，表示光线只能沿该方向传播。对于顶点 $v$，定义它的**对比度（contrast）**为所有满足“存在从 $u$ 到 $v$ 的有向路径”的顶点 $u$（包括 $v$ 自身）的亮度 $a_u$ 之和。

在所有给树边定向的方案中，所有顶点的对比度之和最小可能是多少？

### 输入格式

输入包含多组测试数据。第一行包含一个整数 $t$（$1 \le t \le 250$），表示测试数据组数。接下来是每组测试数据的描述。

每组测试数据的第一行包含一个整数 $n$（$2 \le n \le 500$），表示树的顶点数。

第二行包含 $n$ 个整数 $a_1, \dots, a_n$（$0 \le a_i \le 10^{12}$），表示各个顶点上灯泡的亮度。

接下来 $n - 1$ 行，每行包含两个整数 $u_i$ 和 $v_i$（$1 \le u_i, v_i \le n$，$u_i \ne v_i$），表示顶点 $u_i$ 和 $v_i$ 之间的一条无向边。保证这些边构成一棵树。

保证所有测试数据中 $n$ 的总和不超过 $500$。

### 输出格式

对于每组测试数据，输出一行一个整数，表示最小的对比度之和。

### 样例

#### 样例输入
```text
2
2
10 20
1 2
4
10 30 60 100
1 2
2 3
2 4
```

#### 样例输出
```text
40
290
```

### 样例解释

- 第一组测试数据中，应将边定向为 $1 \to 2$。此时顶点 $1$ 的对比度为 $10$（仅被自己照亮，$a_1 = 10$），顶点 $2$ 的对比度为 $30$（被顶点 $1$ 和 $2$ 照亮，$a_1 + a_2 = 30$），总和为 $10 + 30 = 40$。
- 第二组测试数据中，可以将边定向为 $1 \to 2$、$2 \to 3$ 和 $2 \to 4$（此时对比度分别为 $10, 40, 100, 140$，总和为 $290$）。

---

## 题解

### 核心思路

首先转换贡献的计算方式：所有顶点的对比度之和等于每个顶点 $u$ 的亮度 $a_u$ 乘以**从 $u$ 出发沿有向路径能到达的顶点个数**（含 $u$ 自身），即：
$$\sum_{v=1}^n \text{contrast}(v) = \sum_{u=1}^n a_u \cdot \text{reach}(u)$$

任选 $1$ 号点作为树根，考虑树形 DP。对于子树 $u$ 及其父边 $(fa_u, u)$，根据父边的方向设计两类状态：
- $f[u][j]$：父边定向为 $fa_u \to u$（$u$ 无法到达子树外），且 $u$ 在子树 $u$ 内能到达 $j$ 个点（$1 \le j \le sz_u$）时，子树 $u$ 内所有点对总代价的最小贡献和。
- $g[u][k]$：父边定向为 $u \to fa_u$（$u$ 可以到达子树外），且 $u$ 通过 $u \to fa_u$ 能到达子树 $u$ 之外的 $k$ 个点（$1 \le k \le n - sz_u$）时，子树 $u$ 内所有点对总代价的最小贡献和。

**转移方法**：
在节点 $u$ 处，**枚举 $u$ 最终在整棵树中能到达的总点数 $J \in [1, n]$**。一旦固定了 $J$：
- 节点 $u$ 自身对答案的贡献直接确定为 $J \cdot a_u$。
- 对于 $u$ 的每个儿子 $v$：
  - 若边定向为 $v \to u$，则 $v$ 能到达子树 $v$ 之外的点数恰好等于 $J$，贡献为 $g[v][J]$，且不增加 $u$ 在子树内能到达的点数。
  - 若边定向为 $u \to v$，则 $v$ 不能到达子树 $v$ 之外，设 $v$ 在其子树内能到达 $c$ 个点（$1 \le c \le sz_v$），贡献为 $f[v][c]$，同时 $u$ 在子树内能到达的点数增加 $c$。

因此，固定 $J$ 后，只需对 $u$ 的所有儿子做一次标准的**树形背包**：设 `dp[j]` 表示合并完已处理的儿子后，$u$ 在子树内能到达 $j$ 个点的最小代价（初始 `dp[1] = J * a[u]`）。
合并完所有儿子后：
- 若 $J \le sz_u$，用 `dp[J]` 更新 $f[u][J]$（此时子树外到达点数为 $0$）。
- 对所有 $1 \le j \le \min(sz_u, J - 1)$，令 $k = J - j \ge 1$，用 `dp[j]` 更新 $g[u][k]$（此时子树外到达点数为 $k$）。

最终答案为 $\min_{1 \le J \le n} f[1][J]$。

### 复杂度分析
- **时间复杂度**：$O(n^3)$。对于每个固定的 $J \in [1, n]$，整棵树的树形背包合并总复杂度为 $O(n^2)$，因此总复杂度严格为 $O(n^3)$。
- **空间复杂度**：$O(n^2)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const ll INF = 4e18;

void solve() {
    int n;
    cin >> n;
    vector<ll> a(n + 1);
    for (int i = 1; i <= n; ++i) cin >> a[i];

    vector<vector<int>> adj(n + 1);
    for (int i = 0; i < n - 1; ++i) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    vector<vector<ll>> f(n + 1, vector<ll>(n + 1, INF));
    vector<vector<ll>> g(n + 1, vector<ll>(n + 1, INF));
    vector<int> sz(n + 1, 0);

    function<void(int, int)> dfs = [&](int u, int fa) {
        vector<int> children;
        sz[u] = 1;
        for (int v : adj[u]) {
            if (v == fa) continue;
            dfs(v, u);
            children.push_back(v);
            sz[u] += sz[v];
        }

        for (int J = 1; J <= n; ++J) {
            vector<ll> dp(2, INF);
            dp[1] = 1LL * J * a[u];
            int cur_sz = 1;

            for (int v : children) {
                vector<ll> ndp(cur_sz + sz[v] + 1, INF);
                for (int j = 1; j <= cur_sz; ++j) {
                    if (dp[j] == INF) continue;
                    // 方向 v -> u：v 到达子树外的点数为 J
                    if (g[v][J] != INF) {
                        ndp[j] = min(ndp[j], dp[j] + g[v][J]);
                    }
                    // 方向 u -> v：v 到达子树内的点数为 c
                    for (int c = 1; c <= sz[v]; ++c) {
                        if (f[v][c] != INF) {
                            ndp[j + c] = min(ndp[j + c], dp[j] + f[v][c]);
                        }
                    }
                }
                cur_sz += sz[v];
                dp.swap(ndp);
            }

            if (J <= sz[u]) {
                f[u][J] = min(f[u][J], dp[J]);
            }
            int lim = min(sz[u], J - 1);
            for (int j = 1; j <= lim; ++j) {
                int k = J - j;
                if (k <= n - sz[u]) {
                    g[u][k] = min(g[u][k], dp[j]);
                }
            }
        }
    };

    dfs(1, 0);

    ll ans = INF;
    for (int J = 1; J <= n; ++J) {
        ans = min(ans, f[1][J]);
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

