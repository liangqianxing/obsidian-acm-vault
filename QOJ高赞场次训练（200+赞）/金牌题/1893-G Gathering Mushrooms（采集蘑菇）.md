---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-G"
tier: "gold"
topic: "内向基环树 / 反图 DFS / 平衡树"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-G. Gathering Mushrooms（采集蘑菇）

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥇 金牌题
- **核心考点**：内向基环树 / 反图 DFS / 平衡树

---

### 题目描述

BaoBao 正在森林里采蘑菇。森林里共有 $n$ 个地点，在第 $i$ 个地点生长着无限多类型为 $t_i$ 的蘑菇。每个地点还有一块木制路标，第 $i$ 个地点的路标指向地点 $a_i$（可能存在 $a_i = i$）。

由于森林里雾气很重，为了安全起见，BaoBao 决定沿着路标在各地点之间移动。他带着一个空篮子从地点 $s$ 出发；每当他走进一个地点 $c$（包括起始地点 $c = s$，且无论之前是否访问过地点 $c$），他都会采摘一个类型为 $t_c$ 的蘑菇放进篮子里，然后前往地点 $a_c$。

给定一个整数 $k$，对于每个 $1 \le s \le n$，请你求出篮子里**第一个出现次数达到至少 $k$ 次**的蘑菇类型。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试数据的组数。对于每组测试数据：

- 第一行包含两个整数 $n$ 和 $k$（$1 \le n \le 2 \times 10^5$，$1 \le k \le 10^9$），分别表示地点的数量和要求的蘑菇出现次数。
- 第二行包含 $n$ 个整数 $t_1, t_2, \cdots, t_n$（$1 \le t_i \le n$），其中 $t_i$ 表示地点 $i$ 生长的蘑菇类型。
- 第三行包含 $n$ 个整数 $a_1, a_2, \cdots, a_n$（$1 \le a_i \le n$），其中 $a_i$ 表示地点 $i$ 的路标所指向的地点。

保证所有测试数据中 $n$ 的总和不超过 $2 \times 10^5$。

### 输出格式

为了减少输出量，对于每组测试数据，输出一行一个整数，表示 $\sum_{i=1}^{n} (i \times v_i)$，其中 $v_i$ 表示 $s = i$ 时的答案。

### 样例

#### 输入

```
3
5 3
2 2 1 3 3
2 5 1 2 4
5 4
2 2 1 3 3
2 5 1 2 4
3 10
1 2 3
1 3 2
```

#### 输出

```
41
45
14
```

### 样例解释

对于第一组测试数据，$v_1 = 2, v_2 = 3, v_3 = 2, v_4 = 3, v_5 = 3$，因此输出 $1 \times 2 + 2 \times 3 + 3 \times 2 + 4 \times 3 + 5 \times 3 = 41$。当 $s = 3$ 时，BaoBao 依次采摘的蘑菇类型为 $\{1, 2, 2, 3, 3, 2, \cdots\}$，因此类型 $2$ 是第一个在篮子中出现至少 $3$ 次的蘑菇类型。

---

## 题解

### 核心思路

每个地点恰有一条出边 $i \to a_i$，整张图构成一个**内向基环树森林**，每个连通块独立处理。

对于单个连通块，设其环长为 $L$。我们任取环上一点作为起点，顺着出边给环上的点依次编号为 $0, 1, \dots, L - 1$。
若从某个起点出发，顺着路标走相当于先走过一段前缀路径，再进入环中无限循环。我们可以给路径上的每个位置赋予一个整数坐标：环上第 $i$ 个点在无限循环中的坐标为 $i, i + L, i + 2L, \dots$；而如果我们在**反图**上从当前起点 $u$（坐标为 $d$）往前走一步到前驱 $v$，就等价于在当前行走序列的最前面插入点 $v$，赋予 $v$ 的坐标为 $d - 1$。

对每种蘑菇类型 $x$，维护两个数组：
- `pos[x]`：类型 $x$ 在环上出现的所有位置编号（严格递增，长度记为 $q$）；
- `pre[x]`：当前在环之前额外插入的前缀中，类型 $x$ 出现的所有坐标（按插入顺序存储，严格递减，长度记为 $m$）。

由此可以 $O(1)$ 计算类型 $x$ 在当前行走序列中**第 $k$ 次出现的位置** $f_x$：
- 若 $m \ge k$：第 $k$ 次出现在前缀中。由于实际访问前缀的顺序与插入顺序相反，故
  $$f_x = \text{pre}[x][m - k]$$
- 若 $m < k$：还需要在无限重复的环中找到第 $r = k - m$ 次出现。若 $q = 0$ 则 $f_x = +\infty$；否则
  $$f_x = \left\lfloor \frac{r - 1}{q} \right\rfloor \cdot L + \text{pos}[x][(r - 1) \bmod q]$$

我们用 `std::set<pair<long long, int>>` 维护所有可达类型的 $(f_x, x)$。从环上起点 $0$ 开始，先在反图上对其挂出的子树做 DFS（进入子节点时往 `pre` 压入坐标 $d-1$ 并更新 `set`，回溯时弹出并恢复 `set`）；随后沿环倒序依次把环上编号 $L-1, L-2, \dots, 1$ 的点作为前缀插入（坐标为 $\text{num}[j] - L$），并对每个环上点挂出的子树做同样的 DFS。由于每次移动只修改一种蘑菇类型的 $f_x$，每步维护与查询均为 $O(\log n)$。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$
- **空间复杂度**：$O(n)$

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int N = 200005;
const ll INF = (ll)4e18;

int n, k, t[N], to[N];
int vis[N], num[N], ans[N], cyc_len;
vector<int> g[N], pos[N], pre[N];
set<pair<ll, int>> st;
ll val[N];

void dfs_cyc(int u) {
    vis[u] = 1;
    int v = to[u];
    if (vis[v] == 0) {
        dfs_cyc(v);
    } else if (vis[v] == 1) {
        int x = v, cnt = 0;
        do {
            num[x] = cnt++;
            x = to[x];
        } while (x != v);
    }
    vis[u] = 2;
}

ll calc(int x) {
    int m = (int)pre[x].size();
    int q = (int)pos[x].size();
    if (m >= k) return pre[x][m - k];
    if (q == 0) return INF;
    int r = k - m;
    return 1LL * ((r - 1) / q) * cyc_len + pos[x][(r - 1) % q];
}

void update(int x) {
    if (val[x] != INF) st.erase({val[x], x});
    val[x] = calc(x);
    if (val[x] != INF) st.insert({val[x], x});
}

void dfs_tree(int u, int d) {
    update(t[u]);
    ans[u] = st.begin()->second;
    for (int v : g[u]) {
        if (num[v] != -1) continue;
        pre[t[v]].push_back(d - 1);
        dfs_tree(v, d - 1);
        pre[t[v]].pop_back();
        update(t[v]);
    }
}

void solve() {
    cin >> n >> k;
    for (int i = 1; i <= n; i++) {
        g[i].clear();
        pos[i].clear();
        pre[i].clear();
        vis[i] = ans[i] = 0;
        num[i] = -1;
        val[i] = INF;
    }
    for (int i = 1; i <= n; i++) cin >> t[i];
    for (int i = 1; i <= n; i++) {
        cin >> to[i];
        g[to[i]].push_back(i);
    }
    for (int i = 1; i <= n; i++) {
        if (!vis[i]) dfs_cyc(i);
    }

    for (int i = 1; i <= n; i++) {
        if (num[i] == 0) {
            st.clear();
            vector<int> cycle;
            int x = i;
            do {
                cycle.push_back(x);
                x = to[x];
            } while (x != i);
            cyc_len = (int)cycle.size();

            for (int u : cycle) {
                pos[t[u]].push_back(num[u]);
            }
            for (int u : cycle) {
                update(t[u]);
            }

            reverse(cycle.begin(), cycle.end());
            dfs_tree(i, 0);
            for (int u : cycle) {
                if (u == i) continue;
                pre[t[u]].push_back(num[u] - cyc_len);
                dfs_tree(u, num[u] - cyc_len);
            }
            for (int u : cycle) {
                pos[t[u]].clear();
                pre[t[u]].clear();
                val[t[u]] = INF;
            }
        }
    }

    ll res = 0;
    for (int i = 1; i <= n; i++) res += 1LL * i * ans[i];
    cout << res << "\n";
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
