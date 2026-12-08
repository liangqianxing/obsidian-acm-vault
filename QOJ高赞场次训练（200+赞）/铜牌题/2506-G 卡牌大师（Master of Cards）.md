---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-G"
tier: "bronze"
topic: "图论/DFS构造"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-G. 卡牌大师（Master of Cards）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥉 铜牌题
- **核心考点**：图论/DFS构造

---

- **时间限制**：1 秒
- **内存限制**：1024 MB

### 题意

小青鱼是一位卡牌大师。今天，他收到了 $3n$ 张卡牌。总共有 $n$ 种类型的卡牌，每种类型恰好有 $3$ 张完全相同的卡牌。第 $i$ 种类型的每张卡牌上都写着一个整数三元组 $(a_i, b_i, c_i)$。

他可以进行任意次如下操作：
- 首先，选择 $2$ 张卡牌。这两张卡牌必须满足以下条件：
  - 设这两张卡牌的类型分别为 $i$ 和 $j$，则 $a_i = a_j$、$b_i = b_j$、$c_i = c_j$ 三者中至少有一个成立。
- 然后，丢弃选中的这两张卡牌（被丢弃的卡牌不能再被使用）。

小青鱼的目标是进行尽可能多的操作。请你为他找出一种合法的操作方案！

### 输入格式

第一行包含一个整数 $n$（$1 \le n \le 2 \times 10^5$）。

接下来 $n$ 行描述所有卡牌。第 $i$ 行包含三个整数 $a_i, b_i, c_i$（$1 \le a_i, b_i, c_i \le n$）。

### 输出格式

第一行输出一个整数 $k$，表示小青鱼能够进行的最大操作次数。

接下来 $k$ 行描述所有操作。第 $i$ 行包含两个整数 $u_i$ 和 $v_i$，表示第 $i$ 次操作丢弃一张类型为 $u_i$ 的卡牌和一张类型为 $v_i$ 的卡牌。

### 样例

#### 样例输入 1
```
2
1 2 2
2 1 2
```

#### 样例输出 1
```
3
2 2
2 1
1 1
```

#### 样例输入 2
```
3
1 2 3
2 2 1
3 3 1
```

#### 样例输出 2
```
4
1 1
2 2
3 3
2 3
```

### 样例解释

在第一个样例中，总共可以进行 $3$ 次操作，这是最大值。具体操作如下：
- 丢弃两张类型为 $2$ 的卡牌。
- 丢弃一张类型为 $2$ 的卡牌和一张类型为 $1$ 的卡牌。
- 丢弃两张类型为 $1$ 的卡牌。

---

## 题解

### 核心思路

每种卡牌有 $3$ 张，且同种卡牌之间可以任意两两消除。考虑建立一张二分图：
- 左部为 $n$ 个**卡牌点** $1, 2, \dots, n$；
- 右部为 $3n$ 个**属性点**，分别对应 $a_i \in [1, n]$、$b_i \in [1, n]$、$c_i \in [1, n]$；
- 每个卡牌点 $i$ 恰好连向其对应的 $3$ 个属性点，因此**每个卡牌点的度数恰好为 $3$**。

两个卡牌能够配对消除，当且仅当它们在二分图中与同一个属性点相连。因此，不同连通块之间的卡牌无法互相配对。对于一个包含 $s$ 种卡牌的连通块，总共有 $3s$ 张牌：
- 若 $s$ 为偶数，理论上界是全部 $3s$ 张牌消完，即 $\frac{3s}{2}$ 次操作；
- 若 $s$ 为奇数，总牌数为奇数，至少剩下 $1$ 张牌，理论上界为 $\frac{3s - 1}{2}$ 次操作。

我们可以在每个连通块的**任意一棵生成树**上通过 DFS 构造出达到理论上界的方案：
- 维护每种卡牌当前剩余张数 `cnt[u]`（初始为 $3$）。
- **当 DFS 位于属性点 $p$ 时**：遍历其所有子卡牌点，收集所有“向上传出 $1$ 张牌”的子卡牌点，将它们两两配对消除（它们都与属性点 $p$ 相连，合法！）。如果配对后还剩下 $1$ 个子卡牌点 $v$，且 $p$ 有父节点（必为卡牌点 $fa$），则将 $v$ 与 $fa$ 配对消除（消耗 `cnt[v]` 与 `cnt[fa]` 各 $1$ 张）。
- **当 DFS 位于卡牌点 $u$ 时**：先递归处理所有子属性点。由于 $u$ 在原二分图中的度数恰好为 $3$，它的子属性点至多有 $3$ 个（非根时至多 $2$ 个），每个子属性点至多消耗 $u$ 的 $1$ 张牌，因此 `cnt[u]` **绝不会减为负数**！
  处理完所有子树后：
  - 若 `cnt[u]` 为偶数（$0$ 或 $2$），直接自消（若为 $2$ 则输出 `(u, u)`），不向上传牌；
  - 若 `cnt[u]` 为奇数（$1$ 或 $3$），若为 $3$ 则先自消一对 `(u, u)` 使其变为 $1$；然后若 $u$ 不是根，将剩余的 $1$ 张牌传给父属性点等待配对（若是根则只能剩下这 $1$ 张牌）。

这样每个连通块至多在根节点处剩 $1$ 张牌，必然达到理论上界。

### 复杂度分析
- **时间复杂度**：$O(n)$，二分图共有 $4n$ 个点、$3n$ 条边，DFS 线性遍历即可。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    // 1..n 为卡牌点，n+1..4n 为属性点
    int V = 4 * n;
    vector<vector<int>> adj(V + 1);
    for (int i = 1; i <= n; i++) {
        int a, b, c;
        cin >> a >> b >> c;
        int pa = n + a;
        int pb = 2 * n + b;
        int pc = 3 * n + c;
        adj[i].push_back(pa); adj[pa].push_back(i);
        adj[i].push_back(pb); adj[pb].push_back(i);
        adj[i].push_back(pc); adj[pc].push_back(i);
    }

    vector<int> vis(V + 1, 0), cnt(n + 1, 3);
    vector<pair<int, int>> ans;
    ans.reserve(3 * n / 2);

    // 返回值：对卡牌点，返回是否向上传出 1 张牌（即返回自身编号，否则 0）
    // 对属性点，不向上传牌（直接和父卡牌点配对掉），返回 0
    function<int(int, int)> dfs = [&](int u, int fa) -> int {
        vis[u] = 1;
        if (u <= n) {
            // 卡牌点
            for (int v : adj[u]) {
                if (!vis[v]) dfs(v, u);
            }
            while (cnt[u] >= 2) {
                ans.emplace_back(u, u);
                cnt[u] -= 2;
            }
            if (cnt[u] == 1 && fa != 0) {
                return u;
            }
            return 0;
        } else {
            // 属性点
            vector<int> rem;
            for (int v : adj[u]) {
                if (!vis[v]) {
                    int r = dfs(v, u);
                    if (r) rem.push_back(r);
                }
            }
            while (rem.size() >= 2) {
                int x = rem.back(); rem.pop_back();
                int y = rem.back(); rem.pop_back();
                ans.emplace_back(x, y);
                cnt[x]--;
                cnt[y]--;
            }
            if (!rem.empty() && fa != 0) {
                int x = rem.back();
                ans.emplace_back(x, fa);
                cnt[x]--;
                cnt[fa]--;
            }
            return 0;
        }
    };

    for (int i = 1; i <= n; i++) {
        if (!vis[i]) dfs(i, 0);
    }

    cout << ans.size() << '\n';
    for (auto &[u, v] : ans) {
        cout << u << ' ' << v << '\n';
    }
    return 0;
}
```


