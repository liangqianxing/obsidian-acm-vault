---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-K"
tier: "gold"
topic: "图论、Erdős-Gallai 定理、决策单调性、可持久化线段树"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-K. 度序列 3（Degree Sequence 3）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥇 金牌题
- **核心考点**：图论、Erdős-Gallai 定理、决策单调性、可持久化线段树

---

- **时间限制**：3 秒
- **内存限制**：1024 MB

### 题意

在第二届 Universal Cup 半决赛中，你在奇琴伊察（Chichén Itzá）发现了玛雅文明关于图论研究的一些记录。在遗迹中，你找到了一些古代玛雅人记录的树的度序列。

后来，在 2024 年贵安 ICPC 训练营中，你也许（或也许没有）解决过《Degree Sequence 2》这道题。小青鱼很想与你分享那道题，但因为那场比赛可能会作为第四届 Universal Cup 的常规赛出现，他现在还不能剧透。

不过别失望！谁说你必须先做《Degree Sequence 2》才能挑战《Degree Sequence 3》呢？它来了！

回顾度序列的定义：对于一个有 $n$ 个顶点的无向简单图（即无重边、无自环），其度序列是一个长度为 $n$ 的整数序列 $d_1, d_2, \dots, d_n$，其中 $d_i$ 等于顶点 $i$ 的度数（即与顶点 $i$ 关联的边数）。

如果存在一个无向简单图，其度序列恰好为序列 $a$，则称序列 $a$ 是**可图的（graphic）**，或称其为一个**合法的度序列**。例如，$(3, 4, 2, 2, 1, 2)$ 就是一个合法的度序列。

现在，小青鱼给你一个序列 $a_1, a_2, \dots, a_n$，他希望你将该序列转化为某个无向简单图的合法度序列。为此，小青鱼可以进行任意次以下操作：
- 选择一个下标 $1 \le i \le n$，令 $a_i \leftarrow a_i - 1$，代价为 $b_i$ 美元。
- 选择一个下标 $1 \le i \le n$，令 $a_i \leftarrow a_i + 1$，代价同样为 $b_i$ 美元。

给定序列 $a$ 和 $b$，你的任务是求出将序列 $a$ 转化为合法度序列所需的最小总代价。

### 输入格式

每个测试文件包含多组测试数据。第一行包含一个整数 $T$（$T \ge 1$），表示测试数据组数。对于每组测试数据：

第一行包含一个整数 $n$（$1 \le n \le 10^5$）。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$0 \le a_i \le n$），表示初始序列。

第三行包含 $n$ 个整数 $b_1, b_2, \dots, b_n$（$1 \le b_i \le 10^9$），表示修改每个元素的单位代价。

保证所有测试数据中 $n$ 的总和不超过 $10^6$。

### 输出格式

对于每组测试数据，输出一行一个整数，表示最小总代价。

### 样例

#### 样例输入
```
3
3
2 1 1
100 1000 10000
3
2 1 0
100 10 1
5
1 2 3 4 5
1 10 100 1000 10000
```

#### 样例输出
```
0
1
10002
```

### 样例解释

- 对于第一组测试数据，不需要进行任何操作，因为 $(2, 1, 1)$ 已经是一个合法的度序列。
- 对于第二组测试数据，最优方案是令 $a_3 \leftarrow a_3 + 1$，使序列 $a$ 变为 $(2, 1, 1)$，总代价为 $b_3 = 1$。
- 对于第三组测试数据，最优方案是令 $a_5 \leftarrow a_5 - 1$ 一次，再令 $a_1 \leftarrow a_1 + 1$ 两次，使序列 $a$ 变为 $(3, 2, 3, 4, 4)$，总代价为 $2 \cdot b_1 + b_5 = 10002$。

---

## 题解

### 核心思路

1. **Erdős–Gallai 定理的等价集合形式**
   记全集 $U = \{1, 2, \dots, n\}$。根据 Erdős–Gallai 定理，序列 $d_1, \dots, d_n$ 是合法无向简单图的度序列，当且仅当：
   - 对任意两个不交子集 $S, T \subseteq U$（$S \cap T = \varnothing$），满足
     $$\sum_{i \in S} d_i - \sum_{i \in T} d_i \le |S|(n - 1 - |T|)$$
   - $\sum_{i=1}^n d_i$ 为偶数。

2. **单位代价（$b_i = 1$）且忽略奇偶性限制**
   定义 $G(S, T) = \sum_{i \in S} a_i - \sum_{i \in T} a_i - |S|(n - 1 - |T|)$，以及 $H(a) = \max_{S \cap T = \varnothing} G(S, T)$。
   每次操作只能使某个 $a_i$ 变化 $1$，因此 $H(a)$ 显然是最小操作次数的下界。
   进一步地，定义不交集合对的交 $(S_1, T_1) \wedge (S_2, T_2) = (S_1 \cap S_2, T_1 \cap T_2)$ 与并 $(S_1, T_1) \vee (S_2, T_2) = ((S_1 \cup S_2) \setminus (T_1 \cup T_2),\, (T_1 \cup T_2) \setminus (S_1 \cup S_2))$，可以验证 $G$ 满足**超模不等式**：
   $$G(S_1, T_1) + G(S_2, T_2) \le G((S_1, T_1) \wedge (S_2, T_2)) + G((S_1, T_1) \vee (S_2, T_2))$$
   利用该不等式可归纳证明：当 $H(a) = M > 0$ 时，取所有达到最大值 $M$ 的集合对的交 $(S_0, T_0)$，必有 $S_0 \neq \varnothing$，任取 $i \in S_0$ 将 $a_i$ 减 $1$ 即可使 $H(a)$ 精确下降至 $M - 1$。因此最小代价**恰好等于** $H(a)$。

3. **推广到一般代价 $b_i$（分层拆解）**
   对每个整数 $x \ge 1$，记 $A_x = \{i \in U \mid b_i \ge x\}$，并记 $H_{A_x} = \max_{S, T \subseteq A_x,\, S \cap T = \varnothing} G(S, T)$（注意 $G$ 中的 $n$ 仍为原序列总长度）。
   一次修改 $a_i$ 相当于在所有包含 $i$ 的层各花费 $1$，因此 $\sum_{x \ge 1} H_{A_x}$ 是总代价的下界；再利用超模不等式可以证明各层的极小最优集合对具有嵌套一致性，从而存在一种操作方案同时达到所有层的下界，且总操作次数恰好为 $H_U = H_{A_1}$。

4. **奇偶性调整**
   在上述不考虑奇偶性的最优方案中，总操作次数为 $H_U$。若 $(H_U + \sum_{i=1}^n a_i) \bmod 2 \neq 0$，则最终度序列之和为奇数。
   通过将集合对写成符号向量并利用 $C(w) = \sum_{u < v} \max(0, w_u + w_v)$ 的次可加性，可以证明：对于任意下标 $i$，总存在对 $a_i$ 加 $1$ 或减 $1$ 一次的操作使序列合法；而任何合法方案总操作次数至少为 $H_U + 1$，在所有 $1 \le x \le \min b_i$ 的层均需多花费 $1$，因此额外代价恰好为 $\min_{1 \le i \le n} b_i$。

5. **可持久化线段树 + 决策单调性分治**
   将所有元素按 $b_i$ 从大到小排序（$b_1 \ge b_2 \ge \dots \ge b_n$，令 $b_{n+1} = 0$）。对前 $k$ 个元素，固定 $|T| = i$（$0 \le i \le k$），显然应取前 $k$ 个元素中 $a$ 最小的 $i$ 个放入 $T$，其余 $k - i$ 个中所有满足 $a_j > n - 1 - i$ 的元素放入 $S$：
   $$F(k, i) = -\sum_{j=1}^{i} a^{(k)}_j + \sum_{j=i+1}^{k} \max\!\big(0,\, a^{(k)}_j - (n - 1 - i)\big)$$
   其中 $a^{(k)}_1 \le \dots \le a^{(k)}_k$ 为前 $k$ 个元素的 $a$ 值升序排列。
   - **单点求值 $F(k, i)$**：建立一棵值域 $[0, n]$ 的可持久化权值线段树，第 $k$ 个版本插入前 $k$ 个元素的 $a_j$，维护区间元素个数与权值和，即可在 $O(\log n)$ 内查出前 $i$ 小元素之和及大于阈值 $n - 1 - i$ 的贡献。
   - **决策单调性**：容易分类验证 $F(k, i) - F(k-1, i) \le F(k, i+1) - F(k-1, i+1)$，即使 $F(k, i)$ 取最大值的最大 $i$ 随 $k$ 单调不降。对 $k$ 进行**决策单调性分治**，共需 $O(n \log n)$ 次求值，即可在 $O(n \log^2 n)$ 时间内求出所有 $H[k] = \max_{0 \le i \le k} F(k, i)$（也可进一步用 SMAWK 算法优化至 $O(n \log n)$）。
   - 最终总代价为 $\sum_{k=1}^n (b_k - b_{k+1}) \cdot H[k]$，若 $(H[n] + \sum a_i)$ 为奇数则加上 $b_n$。

### 复杂度分析
- **时间复杂度**：$O(n \log^2 n)$（可持久化线段树单次查询 $O(\log n)$，决策单调性分治共 $O(n \log n)$ 次查询）。
- **空间复杂度**：$O(n \log n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int l, r, cnt;
    long long sum;
};

vector<Node> tr;
vector<int> root;

int update(int prev, int l, int r, int pos) {
    int cur = (int)tr.size();
    tr.push_back(tr[prev]);
    tr[cur].cnt++;
    tr[cur].sum += pos;
    if (l == r) return cur;
    int mid = (l + r) >> 1;
    if (pos <= mid) {
        int lc = update(tr[prev].l, l, mid, pos);
        tr[cur].l = lc;
    } else {
        int rc = update(tr[prev].r, mid + 1, r, pos);
        tr[cur].r = rc;
    }
    return cur;
}

// 查询版本 u 中前 k 小元素的 (总和, 第 k 小的值)
pair<long long, int> query_kth_sum(int u, int l, int r, int k) {
    if (k == 0) return {0LL, -1};
    if (l == r) return {1LL * k * l, l};
    int mid = (l + r) >> 1;
    int lcnt = tr[tr[u].l].cnt;
    if (k <= lcnt) {
        return query_kth_sum(tr[u].l, l, mid, k);
    } else {
        auto res = query_kth_sum(tr[u].r, mid + 1, r, k - lcnt);
        return {tr[tr[u].l].sum + res.first, res.second};
    }
}

// 查询版本 u 中值在 [ql, qr] 内的 (元素个数, 元素和)
pair<int, long long> query_range(int u, int l, int r, int ql, int qr) {
    if (!u || ql > qr || qr < l || ql > r) return {0, 0LL};
    if (ql <= l && r <= qr) return {tr[u].cnt, tr[u].sum};
    int mid = (l + r) >> 1;
    auto L = query_range(tr[u].l, l, mid, ql, qr);
    auto R = query_range(tr[u].r, mid + 1, r, ql, qr);
    return {L.first + R.first, L.second + R.second};
}

void solve() {
    int n;
    cin >> n;
    vector<pair<int, int>> items(n);
    long long sum_a = 0;
    for (int i = 0; i < n; i++) {
        cin >> items[i].second; // a_i
        sum_a += items[i].second;
    }
    for (int i = 0; i < n; i++) {
        cin >> items[i].first;  // b_i
    }

    // 按 b_i 从大到小排序
    sort(items.begin(), items.end(), [](const auto& x, const auto& y) {
        return x.first > y.first;
    });

    tr.clear();
    tr.reserve(n * 22 + 5);
    tr.push_back({0, 0, 0, 0});
    root.assign(n + 1, 0);
    for (int k = 1; k <= n; k++) {
        root[k] = update(root[k - 1], 0, n, items[k - 1].second);
    }

    auto eval_F = [&](int k, int i) -> long long {
        auto [s_min, v_i] = query_kth_sum(root[k], 0, n, i);
        int L = n - 1 - i;
        long long contrib = 0;
        if (L >= v_i) {
            auto [cnt, sum] = query_range(root[k], 0, n, L + 1, n);
            contrib = sum - 1LL * cnt * L;
        } else {
            long long rem_sum = tr[root[k]].sum - s_min;
            contrib = rem_sum - 1LL * (k - i) * L;
        }
        return -s_min + contrib;
    };

    vector<long long> H(n + 1, 0);
    auto dc = [&](auto& self, int kl, int kr, int il, int ir) -> void {
        if (kl > kr) return;
        int km = (kl + kr) >> 1;
        int upper = min(ir, km);
        int best_i = il;
        long long best_val = -4e18;
        for (int i = il; i <= upper; i++) {
            long long val = eval_F(km, i);
            if (val >= best_val) { // 取最大的最优 i 保证单调性
                best_val = val;
                best_i = i;
            }
        }
        H[km] = max(0LL, best_val);
        self(self, kl, km - 1, il, best_i);
        self(self, km + 1, kr, best_i, ir);
    };

    dc(dc, 1, n, 0, n);

    long long ans = 0;
    for (int k = 1; k <= n; k++) {
        long long b_cur = items[k - 1].first;
        long long b_nxt = (k == n ? 0 : items[k].first);
        ans += (b_cur - b_nxt) * H[k];
    }

    // 奇偶性调整
    if (((H[n] + sum_a) & 1LL) != 0) {
        ans += items[n - 1].first; // min b_i
    }

    cout << ans << "\n";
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
