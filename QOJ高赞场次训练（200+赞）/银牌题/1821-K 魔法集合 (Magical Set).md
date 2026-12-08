---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-K"
tier: "silver"
topic: "网络流/费用流"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-K. 魔法集合 (Magical Set)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥈 银牌题
- **核心考点**：网络流/费用流

---

- **时间限制**：1 second
- **内存限制**：1024 megabytes

### 题目描述

你有一个魔法集合，初始时包含 $n$ 个互不相同的整数。你发现这些数字可以通过分裂成它们的因数来产生能量。在每一步中，你可以从集合中选择任意一个大于 $1$ 的数，将其移除，并插入它的一个因数。你插入的因数不能等于原来的数。此外，由于魔法集合的不稳定性，你的操作必须保证集合中的数字始终互不相同。

每次操作会产生 $1$ 单位的能量，你的目标是通过执行尽可能多的操作来最大化产生的总能量。给定集合中的初始数字，求最多能产生多少能量，即最多能执行多少次操作。

### 输入格式

第一行包含一个整数 $n$（$1 \le n \le 300$），表示初始集合中整数的个数。

第二行包含 $n$ 个互不相同的整数 $a_i$（$1 \le a_i \le 10^9$），表示初始集合中的数字。

### 输出格式

输出一个整数，表示最多能产生的能量，即最多能执行的操作次数。

### 样例

**输入 1**
```
3
2 4 6
```

**输出 1**
```
3
```

**输入 2**
```
6
2 3 5 6 10 12
```

**输出 2**
```
3
```

---

## 题解

### 核心思路

设 $\Omega(x)$ 表示正整数 $x$ 的质因子个数（计重数，例如 $\Omega(1) = 0, \Omega(12) = 3$）。

假设初始集合 $a_1, a_2, \dots, a_n$ 经过若干次操作后，最终变成了互不相同的数 $b_1, b_2, \dots, b_n$，其中每个 $b_i \mid a_i$。由于每次操作至少使某个数的 $\Omega$ 值减少 $1$，因此总操作次数的上界为：
$$\sum_{i=1}^{n} \big(\Omega(a_i) - \Omega(b_i)\big) = \sum_{i=1}^{n} \Omega(a_i) - \sum_{i=1}^{n} \Omega(b_i)$$

#### 关键结论：该上界总是可以达到的
只要选定了两两不同的最终值 $b_1, \dots, b_n$（满足 $b_i \mid a_i$），就一定存在合法的操作序列达到 $\sum (\Omega(a_i) - \Omega(b_i))$ 次操作：
- 只要当前集合中还存在 $x_i > b_i$，任取一个 $x_i > b_i$，选定一个质因子 $p \mid (x_i / b_i)$，准备将 $x_i$ 替换为 $x_i' = x_i / p$。
- 若 $x_i'$ 不在当前集合中，则直接执行该操作，总步数 $+1$。
- 若 $x_i'$ 已在当前集合中（设为 $x_j = x_i'$），注意 $b_i \mid x_j$ 且 $b_j \mid x_j \mid x_i$，我们可以**交换 $i$ 和 $j$ 的目标**（令 $x_i$ 目标为 $b_j$，$x_j$ 目标为 $b_i$），然后转而尝试操作更小的数 $x_j$。由于数值严格递减，有限步内必然能找到一个不冲突的合法操作。

#### 转化为最小费用最大流
问题等价于：为每个 $a_i$ 选择一个互不相同的因数 $b_i \mid a_i$，最小化 $\sum_{i=1}^{n} \Omega(b_i)$。建立二分图费用流模型：
- 源点 $S$ 向每个 $a_i$ 连边，容量 $1$，费用 $0$；
- 每个 $a_i$ 向它的因数 $d$ 连边，容量 $1$，费用 $\Omega(d)$；
- 每个出现的因数 $d$ 向汇点 $T$ 连边，容量 $1$，费用 $0$。

**剪枝优化**：由于右侧最多只需要匹配 $n$ 个因数，对于每个 $a_i$，若其因数个数超过 $n$，只需保留 $\Omega(d)$ 最小的 $n$ 个因数即可。这样总边数不超过 $n^2 \le 9 \times 10^4$。

由于所有边权非负，使用 **Primal-Dual（势能 Dijkstra）最小费用最大流**，初始势能直接为 $0$，跑 $n$ 次增广即可。最终答案为 $\sum_{i=1}^n \Omega(a_i) - \text{minCost}$。

### 复杂度分析
- **时间复杂度**：质因数分解 $O\left(n \cdot \frac{\sqrt{V}}{\ln \sqrt{V}}\right)$；费用流最多 $n$ 次增广，边数 $E \le n^2$，使用堆优化 Dijkstra 复杂度为 $O(n \cdot E \log V)$，实际运行远小于上界。
- **空间复杂度**：$O(n^2)$，用于存储离散化后的因数与网络流图。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct MCMF {
    struct Edge {
        int to, rev, cap, cost;
    };
    int n;
    vector<vector<Edge>> g;
    vector<int> pot, dist, pv, pe;

    MCMF(int n) : n(n), g(n), pot(n, 0), dist(n), pv(n), pe(n) {}

    void add_edge(int u, int v, int cap, int cost) {
        g[u].push_back({v, (int)g[v].size(), cap, cost});
        g[v].push_back({u, (int)g[u].size() - 1, 0, -cost});
    }

    pair<int, int> min_cost_max_flow(int s, int t) {
        int flow = 0, cost = 0;
        const int INF = 1e9;
        while (true) {
            fill(dist.begin(), dist.end(), INF);
            dist[s] = 0;
            priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> pq;
            pq.push({0, s});
            while (!pq.empty()) {
                auto [d, u] = pq.top();
                pq.pop();
                if (d != dist[u]) continue;
                for (int i = 0; i < (int)g[u].size(); ++i) {
                    const Edge &e = g[u][i];
                    if (e.cap > 0) {
                        int nd = d + e.cost + pot[u] - pot[e.to];
                        if (nd < dist[e.to]) {
                            dist[e.to] = nd;
                            pv[e.to] = u;
                            pe[e.to] = i;
                            pq.push({nd, e.to});
                        }
                    }
                }
            }
            if (dist[t] == INF) break;
            for (int i = 0; i < n; ++i) {
                if (dist[i] < INF) pot[i] += dist[i];
            }
            int f = INF;
            for (int v = t; v != s; v = pv[v]) {
                f = min(f, g[pv[v]][pe[v]].cap);
            }
            flow += f;
            cost += f * pot[t];
            for (int v = t; v != s; v = pv[v]) {
                Edge &e = g[pv[v]][pe[v]];
                e.cap -= f;
                g[v][e.rev].cap += f;
            }
        }
        return {flow, cost};
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    // 预处理 31623 以内的质数用于质因数分解
    const int LIM = 31623;
    vector<bool> is_comp(LIM + 1, false);
    vector<int> primes;
    for (int i = 2; i <= LIM; ++i) {
        if (!is_comp[i]) {
            primes.push_back(i);
            for (long long j = 1LL * i * i; j <= LIM; j += i) is_comp[j] = true;
        }
    }

    int n;
    cin >> n;
    vector<int> a(n);
    for (int i = 0; i < n; ++i) cin >> a[i];

    long long total_omega = 0;
    vector<vector<pair<int, int>>> divs(n); // (omega, divisor)
    vector<int> all_divs;

    for (int i = 0; i < n; ++i) {
        int x = a[i];
        vector<pair<int, int>> pf;
        int om = 0;
        for (int p : primes) {
            if (1LL * p * p > x) break;
            if (x % p == 0) {
                int cnt = 0;
                while (x % p == 0) {
                    x /= p;
                    ++cnt;
                }
                pf.push_back({p, cnt});
                om += cnt;
            }
        }
        if (x > 1) {
            pf.push_back({x, 1});
            om += 1;
        }
        total_omega += om;

        // DFS 枚举所有因数及其质因子个数
        auto dfs = [&](auto &&self, int idx, int cur, int cur_om) -> void {
            if (idx == (int)pf.size()) {
                divs[i].push_back({cur_om, cur});
                return;
            }
            auto [p, c] = pf[idx];
            long long val = cur;
            for (int k = 0; k <= c; ++k) {
                self(self, idx + 1, (int)val, cur_om + k);
                val *= p;
            }
        };
        dfs(dfs, 0, 1, 0);

        if ((int)divs[i].size() > n) {
            nth_element(divs[i].begin(), divs[i].begin() + n, divs[i].end());
            divs[i].resize(n);
        }
        for (auto &[w, d] : divs[i]) all_divs.push_back(d);
    }

    sort(all_divs.begin(), all_divs.end());
    all_divs.erase(unique(all_divs.begin(), all_divs.end()), all_divs.end());

    int m = (int)all_divs.size();
    int S = 0, T = n + m + 1;
    MCMF mcmf(T + 1);

    for (int i = 0; i < n; ++i) {
        mcmf.add_edge(S, i + 1, 1, 0);
        for (auto &[w, d] : divs[i]) {
            int id = (int)(lower_bound(all_divs.begin(), all_divs.end(), d) - all_divs.begin());
            mcmf.add_edge(i + 1, n + 1 + id, 1, w);
        }
    }
    for (int j = 0; j < m; ++j) {
        mcmf.add_edge(n + 1 + j, T, 1, 0);
    }

    auto [flow, min_cost] = mcmf.min_cost_max_flow(S, T);
    cout << total_omega - min_cost << '\n';
    return 0;
}
```


