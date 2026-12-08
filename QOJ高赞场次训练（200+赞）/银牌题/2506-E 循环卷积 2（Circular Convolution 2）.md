---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-E"
tier: "silver"
topic: "随机化性质/最短路"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-E. 循环卷积 2（Circular Convolution 2）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥈 银牌题
- **核心考点**：随机化性质/最短路

---

- **时间限制**：3 秒
- **内存限制**：1024 MB

### 题意

在凭借 $O(n^{1.999})$ 解决 $(\min, +)$ 卷积问题获得 5202 年 IEEE 计算机科学基础研讨会（FOCS）最佳论文奖后，小青鱼希望你解决以下问题。

小青鱼定义两个长度为 $n$ 的序列 $a_0, a_1, \dots, a_{n-1}$ 与 $b_0, b_1, \dots, b_{n-1}$ 的 $(\min, +)$ 循环卷积为一个新序列 $a \times b$，满足：

$$(a \times b)_k = \min_{(i + j) \equiv k \pmod n} (a_i + b_j)$$

对于正整数 $t$，小青鱼定义序列 $a_0, a_1, \dots, a_{n-1}$ 的 $t$ 次幂为：

$$a^t = \begin{cases} a & t = 1 \\ a^{t-1} \times a & t > 1 \end{cases}$$

现在，小青鱼给你一个随机生成的长度为 $n$ 的序列 $a_0, a_1, \dots, a_{n-1}$。他希望你计算序列 $a^n$，即 $\underbrace{a \times a \times \cdots \times a}_{n \text{ 次}}$。

### 输入格式

第一行包含一个整数 $n$（$1 \le n \le 5 \times 10^5$）。

第二行包含 $n$ 个整数 $a_0, a_1, \dots, a_{n-1}$（$1 \le a_i \le 10^9$），表示该序列。

保证序列 $a$ 的每个元素都是在 $[1, 10^9]$ 中独立均匀随机生成的整数。本题（包含样例）共有不超过 $100$ 个测试点。

### 输出格式

输出一行 $n$ 个整数 $c_0, c_1, \dots, c_{n-1}$，表示答案。

### 样例

#### 样例输入 1
```
2
82688973 409689707
```

#### 样例输出 1
```
165377946 492378680
```

#### 样例输入 2
```
3
965805101 983238551 643391778
```

#### 样例输出 2
```
1930175334 2252588657 2270022107
```

---

## 题解

### 核心思路

$(a^n)_k$ 的组合意义是：选出 $n$ 个可重复的下标 $i_1, i_2, \dots, i_n \in [0, n-1]$，满足 $\sum_{j=1}^n i_j \equiv k \pmod n$，最小化 $\sum_{j=1}^n a_{i_j}$。

1. **平移最小值至 $0$**：
   设 $p = \arg\min_i a_i$ 为全局最小值的位置。令新序列 $b_i = a_{(i + p) \bmod n} - a_p \ge 0$，则 $b_0 = 0$，且：
   $$(a^n)_k = n \cdot a_p + (b^n)_{(k - n \cdot p) \bmod n} = n \cdot a_p + (b^n)_k$$
   由于 $b_0 = 0$，我们可以任意用 $b_0$ 补齐不足 $n$ 个的元素。因此，$(b^n)_k$ 等价于：在模 $n$ 意义下，选出**不超过 $n$ 个**非零元素 $b_i$ 使其下标和同余 $k$ 的最小权和。

2. **转化为同余最短路**：
   构造有向图 $G$：顶点为 $0, 1, \dots, n-1$，对每个 $i \in [1, n-1]$，从每个顶点 $u$ 向 $(u + i) \bmod n$ 连一条权值为 $b_i$ 的边。
   因为所有边权非负，从 $0$ 到 $k$ 的最短路必然不含环，经过的边数一定 $\le n - 1 < n$，因此从 $0$ 到 $k$ 的最短路长度恰好就是 $(b^n)_k$！

3. **利用随机性剪枝**：
   由于 $a_i$ 在 $[1, 10^9]$ 中独立均匀随机生成，将 $b_i$ 按权值从小到大排序：$0 = b_{p_0} \le b_{p_1} \le b_{p_2} \le \dots$。
   在随机边权的 Cayley 图上，仅使用最小的 $B$ 条边（例如 $B = \min(n - 1, 25)$，若这些步长与 $n$ 的 $\gcd > 1$ 则继续加边直到 $\gcd = 1$）跑一次 Dijkstra，就能得到所有点最短路的一个极紧上界 $D = \max_{0 \le k < n} \text{dist}[k]$。
   期望上，$D = O\big(\frac{10^9 \ln^2 n}{n}\big)$，满足 $b_i < D$ 的有效边数 $M$ 期望仅为 $O(\ln^2 n)$（当 $n = 5 \times 10^5$ 时约一百余条）！
   任何满足 $b_i \ge D$ 的边都不可能出现在任意点的最短路上，可以直接丢弃。

4. **精确求解**：
   保留所有满足 $b_i < D$ 的边，在已有 `dist` 上（或从源点 $0$ 重新）跑一次 Dijkstra；并且在弹出 `(d, u)` 后按 $b_j$ 从小到大枚举边，一旦 $d + b_j \ge D$ 立即 `break`。这样不仅保证结果 **100% 精确**，且实际松弛次数极少，运行极快。

### 复杂度分析
- **时间复杂度**：期望 $O(n \log^2 n)$，其中有效边数 $M = O(\log^2 n)$，结合 $d + b_j \ge D$ 剪枝后常数极小。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const ll INF = (1LL << 60);

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    int p = 0;
    for (int i = 0; i < n; i++) {
        cin >> a[i];
        if (a[i] < a[p]) p = i;
    }

    if (n == 1) {
        cout << a[0] << '\n';
        return 0;
    }

    ll min_a = a[p];
    vector<pair<ll, int>> b;
    b.reserve(n - 1);
    for (int i = 1; i < n; i++) {
        b.emplace_back(a[(i + p) % n] - min_a, i);
    }
    sort(b.begin(), b.end());

    // 先选前 B 条最小的边（保证与 n 的 gcd 为 1）跑一次 Dijkstra 获取紧上界 D
    int B = 0, g = n;
    while (B < (int)b.size() && (B < 25 || g > 1)) {
        g = std::gcd(g, b[B].second);
        B++;
    }

    vector<ll> dist(n, INF);
    priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<>> pq;

    auto run_dijkstra = [&](int limit, ll bound) {
        fill(dist.begin(), dist.end(), INF);
        dist[0] = 0;
        pq.emplace(0, 0);
        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();
            if (d > dist[u]) continue;
            for (int j = 0; j < limit; j++) {
                ll nd = d + b[j].first;
                if (nd >= bound) break;
                int v = u + b[j].second;
                if (v >= n) v -= n;
                if (nd < dist[v]) {
                    dist[v] = nd;
                    pq.emplace(nd, v);
                }
            }
        }
    };

    run_dijkstra(B, INF);
    ll D = *max_element(dist.begin(), dist.end());

    // 保留所有权值严格小于 D 的边，精确跑一遍 Dijkstra
    int M = 0;
    while (M < (int)b.size() && b[M].first < D) M++;
    if (M > B) {
        run_dijkstra(M, D);
    }

    ll base = (ll)n * min_a;
    for (int i = 0; i < n; i++) {
        cout << base + dist[i] << (i + 1 == n ? '\n' : ' ');
    }
    return 0;
}
```


