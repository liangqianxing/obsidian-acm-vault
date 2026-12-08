---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-C"
tier: "gold"
topic: "构造 / 置换环 / Bitset 背包"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-C. 奇怪的排序 3（Strange Sorting 3）

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥇 金牌题
- **核心考点**：构造 / 置换环 / Bitset 背包

---

**时间限制**：4 秒

小青鱼有一个 $1$ 到 $n$ 的排列 $p_1, p_2, \dots, p_n$，正如题目名称所示，他希望将其按升序排序。这一次，他可以执行的操作如下：

- 在一次操作中，小青鱼可以选择两个整数 $i$ 和 $j$，满足 $1 \le i < j \le n$，并交换 $p_i$ 和 $p_j$。

不过，拜托，谁都知道怎么用简单的交换来给排列排序，所以这显然不是本题要问的。相反，小青鱼定义一次操作的**距离**为 $j - i$。对于一个能将排列排序的操作序列，令 $a_d$ 表示距离为 $d$ 的操作次数（对每个 $1 \le d < n$）。

在所有能将排列排序的有限操作序列中，小青鱼希望你找到**字典序最小**的序列 $(a_1, a_2, \dots, a_{n-1})$，并构造一个长度不超过 $5n$ 的操作序列来实现它。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 10^6$），表示测试数据的组数。

对于每组测试数据：
- 第一行包含一个整数 $n$（$2 \le n \le 10^6$），表示排列的长度。
- 第二行包含 $n$ 个整数 $p_1, p_2, \dots, p_n$（$1 \le p_i \le n$），表示该排列。保证 $p$ 是长度为 $n$ 的排列。

保证所有测试数据中 $n$ 的总和不超过 $10^6$。

### 输出格式

对于每组测试数据，按如下格式输出答案：
- 第一行包含 $n - 1$ 个整数 $a_1, a_2, \dots, a_{n-1}$，表示字典序最小的序列。
- 第二行包含一个整数 $k$（$0 \le k \le 5n$），表示你构造的操作序列的长度。
- 接下来 $k$ 行，每行包含两个整数 $i$ 和 $j$（$1 \le i < j \le n$），表示对应操作选择的下标。按给定顺序执行这些操作后必须能将输入排列排好序，并且对于每个 $1 \le d < n$，距离为 $d$ 的操作次数必须恰好为 $a_d$。

可以证明，长度不超过 $5n$ 的最优操作序列总是存在的。如果存在多个合法的操作序列，输出任意一个即可。

### 样例

#### 样例输入 1

```text
3
3
3 2 1
4
2 1 3 4
4
1 3 2 4
```

#### 样例输出 1

```text
0 1
1
1 3
0 1 2
3
1 4
2 4
1 4
0 3 2
5
1 3
1 4
2 4
1 4
1 3
```

#### 样例解释

- 在第一组测试数据中，小青鱼交换位置 $1$ 和 $3$，仅用一次距离为 $2$ 的操作就将排列排好序。
- 在第二组测试数据中，一个最优序列是 $(1, 4), (2, 4), (1, 4)$。它们的距离分别为 $3, 2, 3$，因此得到的距离计数序列为 $(0, 1, 2)$。
- 在第三组测试数据中，一个最优序列是 $(2, 4), (1, 4), (1, 3), (1, 4), (2, 4)$（译注：样例输出给出了另一组等价序列），其距离计数序列为 $(0, 3, 2)$。

---

## 题解

### 核心思路

#### 1. 归约到双星图
令 $m = \lfloor n / 2 \rfloor$。
- 若存在距离 $d < m$ 的交换，由于所有距离 $\ge d + 1$ 的边构成的图连通，该交换可被替换为若干距离 $\ge d + 1$ 的交换，使 $a_d$ 严格减小。故 $a_1 = \dots = a_{m-1} = 0$。
- 若存在距离 $d \ge m$ 且两端点满足 $1 < i < j < n$ 的交换 $(i, j)$，它等价于依次执行 $(i, n), (1, n), (1, j), (1, n), (i, n)$，五条边距离均严格大于 $d$。

因此最优序列只使用与 $1$ 或 $n$ 相连且距离 $\ge m$ 的边集 $E^*$：当 $n = 2m$ 时为以 $1, n$ 为中心的双星树（$L = \{2, \dots, m\}$ 连向 $n$，$R = \{m+1, \dots, n-1\}$ 连向 $1$，中间桥边 $(1, n)$）；当 $n = 2m + 1$ 时，中间点 $m + 1$ 同时连向 $1$ 和 $n$（距离均为 $m$）。

#### 2. 确定 $a_m, \dots, a_{n-2}$ 与叶点操作次数
记每个 $v \in \{2, \dots, n - 1\}$ 的关联边距离为 $d(v)$（$v \le m$ 时为 $n - v$，否则为 $v - 1$，$n = 2m + 1$ 且 $v = m + 1$ 时为 $m$），记操作次数为 $c(v)$。在置换环分解（$u \to p_u$）中：
- 任意非不动点 $v$ 满足 $c(v) \ge 1$；
- 任意不含 $1, n$ 且长度 $\ge 2$ 的**纯叶环** $C$，其第一个被操作的点 $v_0$ 必满足 $c(v_0) \ge 2$。

记纯叶环 $C$ 的最大边距离 $d_{\max}(C) = \max_{v \in C} d(v)$。上述下界对所有 $d \in [m, n-2]$ 可同时取等，从而唯一确定：

$$a_d = |\{v \in \{2, \dots, n-1\} : d(v) = d,\, p_v \ne v\}| + |\{\text{纯叶环 } C : d_{\max}(C) = d\}|.$$

取等要求：不动点 $c(v) = 0$；含 $1$ 或 $n$ 的环上叶点 $c(v) = 1$；每个纯叶环 $C$ 恰有一个满足 $d(v^*) = d_{\max}(C)$ 的点 $v^*(C)$ 满足 $c(v^*) = 2$，其余点 $c(u) = 1$。若 $n = 2m + 1$ 且 $p_{m+1} \ne m+1$，必有 $c(m+1) = 1$，枚举 $m + 1$ 归入 $1$ 侧（$0$ 侧）或 $n$ 侧（$1$ 侧）取更优即可。

#### 3. 最小化桥边次数 $a_{n-1}$：双线程划分模型
追踪两个中心上的**线程** $A$（初始在 $0$ 侧）和 $B$（初始在 $1$ 侧），每次桥交换 $(1, n)$ 同时翻转两线程所在侧。可以证明每个纯叶环 $C$ 的全部操作必由同一线程完成；从 $1$ 出发的根路径 $R_0$ 由线程 $A$ 完成（跨侧边数 $L_0$），从 $n$ 出发的根路径 $R_1$ 由线程 $B$ 完成（跨侧边数 $L_1$），且 $L_0 \equiv L_1 \pmod 2$。

对每个纯叶环 $C$，记其跨侧边数为 $2k(C)$：
- $k(C) = 0$（同侧环）直接在最开始就地归位，不耗桥边；
- $k(C) \ge 1$（跨桥环）整体分配给线程 $A$（$\mathcal{S}_A$）或线程 $B$（$\mathcal{S}_B$），并任选 $d(u) = d_{\max}(C)$ 的点作为 $v^*(C)$。

两线程所需桥交换次数的精确下界为：

$$T_A = L_0 + \sum_{C \in \mathcal{S}_A} 2k(C) + 2 \cdot \mathbf{1}\bigl[L_0 = 0 \land \mathcal{S}_A \ne \emptyset \land \forall C \in \mathcal{S}_A,\, s(v^*(C)) = 1\bigr],$$
$$T_B = L_1 + \sum_{C \in \mathcal{S}_B} 2k(C) + 2 \cdot \mathbf{1}\bigl[L_1 = 0 \land \mathcal{S}_B \ne \emptyset \land \forall C \in \mathcal{S}_B,\, s(v^*(C)) = 0\bigr].$$

任何划分都能在恰好 $B = \max(T_A, T_B)$ 次桥交换内通过轮次拼接与两线程同步执行完成，且总操作次数不超过 $\frac{5}{2}n + 2 \le 5n$。

#### 4. 二进制捆绑 + Bitset 背包求最优划分
按 $v^*(C)$ 可选侧集合将跨桥纯叶环分为 $I_0$（仅 $0$ 侧）、$I_1$（仅 $1$ 侧）与 $I_{01}$（两侧皆可），以 $k_i = k(C_i)$ 为权值（总和 $S \le \lfloor n/2 \rfloor$）。在每组内将出现 $\ge 3$ 次的同权值物品两两捆绑合并为翻倍权值，物品数降至 $O(\sqrt{S})$。随后按 $L_0, L_1$ 是否为 $0$ 分类，用常数次 64 位 bitset 子集和 DP（对首次置 $1$ 的位记录前驱物品编号以线性还原方案）即可求出最小 $B$ 及对应划分。

### 复杂度分析
- **时间复杂度**：单组数据 $O(n + n\sqrt{n} / w)$（$w = 64$），总时间复杂度 $O\big((\sum n)^{3/2} / w\big)$。
- **空间复杂度**：$O(\max n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct BitsetDP {
    int S, W;
    vector<uint64_t> f;
    vector<int> prv; // item index that first made sum reachable

    void init(int max_s) {
        S = max_s;
        W = (S >> 6) + 1;
        f.assign(W, 0);
        prv.assign(S + 1, -1);
        f[0] = 1;
    }

    void add_item(int w, int id) {
        if (w <= 0 || w > S) return;
        int sh = w >> 6, rem = w & 63;
        for (int i = W - 1; i >= sh; --i) {
            uint64_t shifted = f[i - sh] << rem;
            if (rem && i - sh - 1 >= 0) shifted |= f[i - sh - 1] >> (64 - rem);
            uint64_t diff = shifted & ~f[i];
            if (i == W - 1) {
                int bits = (S & 63) + 1;
                if (bits < 64) diff &= (1ULL << bits) - 1;
            }
            f[i] |= diff;
            while (diff) {
                int b = __builtin_ctzll(diff);
                int pos = (i << 6) | b;
                if (pos <= S) prv[pos] = id;
                diff &= diff - 1;
            }
        }
    }

    bool test(int pos) const {
        return (pos >= 0 && pos <= S) && ((f[pos >> 6] >> (pos & 63)) & 1ULL);
    }

    void reset_bit(int pos) {
        if (pos >= 0 && pos <= S) f[pos >> 6] &= ~(1ULL << (pos & 63));
    }
};

struct Bundle {
    int w;
    vector<int> ids;
};

vector<Bundle> compress_items(const vector<pair<int, int>>& items, int max_s) {
    // items: (weight, orig_cycle_id)
    vector<vector<vector<int>>> bucket(max_s + 1);
    for (auto [w, id] : items) bucket[w].push_back({id});
    vector<Bundle> res;
    for (int w = 1; w <= max_s; ++w) {
        while (bucket[w].size() >= 3) {
            auto a = std::move(bucket[w].back()); bucket[w].pop_back();
            auto b = std::move(bucket[w].back()); bucket[w].pop_back();
            a.insert(a.end(), b.begin(), b.end());
            bucket[w * 2].push_back(std::move(a));
        }
        for (auto &v : bucket[w]) res.push_back({w, std::move(v)});
    }
    return res;
}

struct PureCycle {
    vector<int> nodes;
    int k;      // half of cross edges
    int v0, v1; // candidate v* on side 0 / side 1 (-1 if none)
};

// Build rounds for a path/cycle given side array s[]
vector<vector<int>> build_root_rounds(const vector<int>& seq, const vector<int>& s, int start_side) {
    vector<vector<int>> rounds(1);
    int cur = start_side;
    for (int u : seq) {
        if (s[u] != cur) {
            cur ^= 1;
            rounds.emplace_back();
        }
        rounds.back().push_back(u);
    }
    return rounds;
}

vector<vector<int>> build_cycle_rounds(const vector<int>& cyc, int v_star, const vector<int>& s) {
    int len = (int)cyc.size();
    int idx = 0;
    while (cyc[idx] != v_star) ++idx;
    vector<vector<int>> rounds(1);
    int cur = s[v_star];
    rounds[0].push_back(v_star);
    for (int step = 1; step < len; ++step) {
        int u = cyc[(idx + step) % len];
        if (s[u] != cur) {
            cur ^= 1;
            rounds.emplace_back();
        }
        rounds.back().push_back(u);
    }
    if (cur != s[v_star]) {
        cur ^= 1;
        rounds.emplace_back();
    }
    rounds.back().push_back(v_star);
    return rounds;
}

void append_rounds(vector<vector<int>>& dst, const vector<vector<int>>& src) {
    for (int u : src[0]) dst.back().push_back(u);
    for (size_t i = 1; i < src.size(); ++i) dst.push_back(src[i]);
}

struct Sol {
    int B = 1e9;
    vector<pair<int, int>> ops;
};

Sol solve_fixed_side(int n, const vector<int>& p, const vector<int>& s, const vector<int>& d_val) {
    vector<int> vis(n + 1, 0);
    // Extract root paths from 1 (side 0) and n (side 1)
    vector<int> R0, R1;
    auto trace_root = [&](int start, vector<int>& R) {
        int cur = p[start];
        vis[start] = 1;
        while (cur != 1 && cur != n) {
            R.push_back(cur);
            vis[cur] = 1;
            cur = p[cur];
        }
    };
    trace_root(1, R0);
    trace_root(n, R1);

    auto r0_rounds = build_root_rounds(R0, s, 0);
    auto r1_rounds = build_root_rounds(R1, s, 1);
    // Check if 1 and n are in the same cycle: final side must match end node
    bool same_cyc = (p[1] != 1);
    {
        int x = 1;
        same_cyc = false;
        do {
            x = p[x];
            if (x == n) { same_cyc = true; break; }
        } while (x != 1);
    }
    int end_side0 = same_cyc ? 1 : 0;
    int end_side1 = same_cyc ? 0 : 1;
    if (((int)r0_rounds.size() - 1) % 2 != (0 ^ end_side0)) r0_rounds.emplace_back();
    if (((int)r1_rounds.size() - 1) % 2 != (1 ^ end_side1)) r1_rounds.emplace_back();

    int L0 = (int)r0_rounds.size() - 1;
    int L1 = (int)r1_rounds.size() - 1;

    vector<pair<int, int>> init_ops;
    auto do_leaf_swap = [&](int u, int center, vector<pair<int, int>>& out) {
        out.push_back({min(u, center), max(u, center)});
    };

    vector<PureCycle> cycs;
    int total_k = 0;
    for (int i = 2; i <= n - 1; ++i) {
        if (vis[i] || p[i] == i) continue;
        vector<int> c;
        int cur = i;
        while (!vis[cur]) {
            vis[cur] = 1;
            c.push_back(cur);
            cur = p[cur];
        }
        int cross_cnt = 0;
        for (size_t j = 0; j < c.size(); ++j)
            if (s[c[j]] != s[c[(j + 1) % c.size()]]) ++cross_cnt;
        int mx_d = 0;
        for (int u : c) mx_d = max(mx_d, d_val[u]);
        int v0 = -1, v1 = -1;
        for (int u : c) if (d_val[u] == mx_d) {
            if (s[u] == 0) v0 = u;
            else v1 = u;
        }
        if (cross_cnt == 0) {
            int v_star = (v0 != -1) ? v0 : v1;
            int center = (s[v_star] == 0) ? 1 : n;
            int idx = 0;
            while (c[idx] != v_star) ++idx;
            for (size_t step = 0; step < c.size(); ++step)
                do_leaf_swap(c[(idx + step) % c.size()], center, init_ops);
            do_leaf_swap(v_star, center, init_ops);
        } else {
            cycs.push_back({std::move(c), cross_cnt / 2, v0, v1});
            total_k += cross_cnt / 2;
        }
    }

    int nc = (int)cycs.size();
    vector<pair<int, int>> g0_raw, g1_raw, g01_raw;
    int sum0 = 0, sum1 = 0, sum01 = 0;
    for (int i = 0; i < nc; ++i) {
        if (cycs[i].v0 != -1 && cycs[i].v1 != -1) {
            g01_raw.push_back({cycs[i].k, i}); sum01 += cycs[i].k;
        } else if (cycs[i].v0 != -1) {
            g0_raw.push_back({cycs[i].k, i}); sum0 += cycs[i].k;
        } else {
            g1_raw.push_back({cycs[i].k, i}); sum1 += cycs[i].k;
        }
    }

    auto b0 = compress_items(g0_raw, max(1, sum0));
    auto b1 = compress_items(g1_raw, max(1, sum1));
    auto b01 = compress_items(g01_raw, max(1, sum01));

    int best_B = 1e9;
    vector<int> best_assign(nc, 0); // 0 -> thread A, 1 -> thread B

    auto eval_and_update = [&](int sA, int penA, int penB, const function<vector<int>()>& reconstruct) {
        int tA = L0 + 2 * sA + penA;
        int tB = L1 + 2 * (total_k - sA) + penB;
        int curB = max(tA, tB);
        if (curB < best_B) {
            best_B = curB;
            best_assign = reconstruct();
        }
    };

    auto run_simple_dp = [&](const vector<Bundle>& items, int max_s, int penA, int penB,
                             bool forbid_zero, bool forbid_full, int fixed_base_sum,
                             const vector<int>& fixed_to_A) {
        BitsetDP dp;
        dp.init(max_s);
        for (int i = 0; i < (int)items.size(); ++i) dp.add_item(items[i].w, i);
        if (forbid_zero) dp.reset_bit(0);
        if (forbid_full) dp.reset_bit(max_s);

        int best_s = -1, local_best = 1e9;
        for (int sA = 0; sA <= max_s; ++sA) {
            if (!dp.test(sA)) continue;
            int totA = sA + fixed_base_sum;
            int curB = max(L0 + 2 * totA + penA, L1 + 2 * (total_k - totA) + penB);
            if (curB < local_best) { local_best = curB; best_s = sA; }
        }
        if (best_s != -1 && local_best < best_B) {
            best_B = local_best;
            best_assign.assign(nc, 1);
            for (int id : fixed_to_A) best_assign[id] = 0;
            int cur = best_s;
            while (cur > 0) {
                int idx = dp.prv[cur];
                for (int id : items[idx].ids) best_assign[id] = 0;
                cur -= items[idx].w;
            }
        }
    };

    // Helper for 2-layer DP: choose proper subset of X (sum < sumX), and >=1 item from Y, then any from Z
    auto run_two_layer = [&](const vector<Bundle>& X, int sumX,
                             const vector<Bundle>& Y, int sumY,
                             const vector<Bundle>& Z, int sumZ) {
        if (X.empty() || Y.empty()) return;
        BitsetDP dp0;
        dp0.init(sumX);
        for (int i = 0; i < (int)X.size(); ++i) dp0.add_item(X[i].w, i);
        dp0.reset_bit(sumX); // proper subset of X

        int maxS = sumX + sumY + sumZ;
        int W = (maxS >> 6) + 1;
        vector<uint64_t> f1(W, 0);
        vector<int> prv_y(maxS + 1, -1), from_f0(maxS + 1, 0);

        for (int idx = 0; idx < (int)Y.size(); ++idx) {
            int w = Y[idx].w;
            int sh = w >> 6, rem = w & 63;
            for (int i = W - 1; i >= sh; --i) {
                uint64_t s1 = f1[i - sh] << rem;
                if (rem && i - sh - 1 >= 0) s1 |= f1[i - sh - 1] >> (64 - rem);
                uint64_t s0 = 0;
                if (i - sh < dp0.W) s0 |= dp0.f[i - sh] << rem;
                if (rem && i - sh - 1 >= 0 && i - sh - 1 < dp0.W) s0 |= dp0.f[i - sh - 1] >> (64 - rem);

                uint64_t comb = (s1 | s0) & ~f1[i];
                if (i == W - 1) {
                    int bits = (maxS & 63) + 1;
                    if (bits < 64) comb &= (1ULL << bits) - 1;
                }
                f1[i] |= comb;
                while (comb) {
                    int b = __builtin_ctzll(comb);
                    int pos = (i << 6) | b;
                    if (pos <= maxS) {
                        prv_y[pos] = idx;
                        from_f0[pos] = ((s0 >> b) & 1ULL) ? 1 : 0;
                    }
                    comb &= comb - 1;
                }
            }
        }

        // Now add Z normally on top of f1
        vector<int> prv_z(maxS + 1, -1);
        for (int idx = 0; idx < (int)Z.size(); ++idx) {
            int w = Z[idx].w;
            int sh = w >> 6, rem = w & 63;
            for (int i = W - 1; i >= sh; --i) {
                uint64_t shifted = f1[i - sh] << rem;
                if (rem && i - sh - 1 >= 0) shifted |= f1[i - sh - 1] >> (64 - rem);
                uint64_t diff = shifted & ~f1[i];
                if (i == W - 1) {
                    int bits = (maxS & 63) + 1;
                    if (bits < 64) diff &= (1ULL << bits) - 1;
                }
                f1[i] |= diff;
                while (diff) {
                    int b = __builtin_ctzll(diff);
                    int pos = (i << 6) | b;
                    if (pos <= maxS) prv_z[pos] = idx;
                    diff &= diff - 1;
                }
            }
        }

        int best_s = -1, local_best = 1e9;
        for (int sA = 0; sA <= maxS; ++sA) {
            if (!((f1[sA >> 6] >> (sA & 63)) & 1ULL)) continue;
            int curB = max(L0 + 2 * sA, L1 + 2 * (total_k - sA));
            if (curB < local_best) { local_best = curB; best_s = sA; }
        }
        if (best_s != -1 && local_best < best_B) {
            best_B = local_best;
            best_assign.assign(nc, 1);
            int cur = best_s;
            while (prv_z[cur] != -1) {
                int idx = prv_z[cur];
                for (int id : Z[idx].ids) best_assign[id] = 0;
                cur -= Z[idx].w;
            }
            while (true) {
                int idx = prv_y[cur];
                for (int id : Y[idx].ids) best_assign[id] = 0;
                int f0_flag = from_f0[cur];
                cur -= Y[idx].w;
                if (f0_flag) break;
            }
            while (cur > 0) {
                int idx = dp0.prv[cur];
                for (int id : X[idx].ids) best_assign[id] = 0;
                cur -= X[idx].w;
            }
        }
    };

    if (nc == 0) {
        best_B = max(L0, L1);
    } else if (L0 > 0 && L1 > 0) {
        vector<Bundle> all = b0;
        all.insert(all.end(), b1.begin(), b1.end());
        all.insert(all.end(), b01.begin(), b01.end());
        run_simple_dp(all, total_k, 0, 0, false, false, 0, {});
    } else if (L0 == 0 && L1 > 0) {
        // S_A empty
        eval_and_update(0, 0, 0, [&]() { return vector<int>(nc, 1); });
        // S_A subset of I_1, non-empty (+2 for A)
        if (!b1.empty()) run_simple_dp(b1, sum1, 2, 0, true, false, 0, {});
        // S_A intersects I_0 U I_01 (no penalty)
        vector<Bundle> g0_01 = b0;
        g0_01.insert(g0_01.end(), b01.begin(), b01.end());
        if (!g0_01.empty()) {
            // Use two-layer with dummy X? Simpler: DP on g0_01, reset 0, then add b1
            BitsetDP dp;
            dp.init(total_k);
            for (int i = 0; i < (int)g0_01.size(); ++i) dp.add_item(g0_01[i].w, i);
            dp.reset_bit(0);
            int off = (int)g0_01.size();
            for (int i = 0; i < (int)b1.size(); ++i) dp.add_item(b1[i].w, off + i);
            int best_s = -1, local_best = 1e9;
            for (int sA = 1; sA <= total_k; ++sA) {
                if (!dp.test(sA)) continue;
                int curB = max(2 * sA, L1 + 2 * (total_k - sA));
                if (curB < local_best) { local_best = curB; best_s = sA; }
            }
            if (best_s != -1 && local_best < best_B) {
                best_B = local_best;
                best_assign.assign(nc, 1);
                int cur = best_s;
                while (cur > 0) {
                    int idx = dp.prv[cur];
                    const auto &vec = (idx < off) ? g0_01[idx].ids : b1[idx - off].ids;
                    for (int id : vec) best_assign[id] = 0;
                    cur -= (idx < off) ? g0_01[idx].w : b1[idx - off].w;
                }
            }
        }
    } else if (L0 > 0 && L1 == 0) {
        // Symmetric to L0 == 0, L1 > 0: swap roles of A/B
        eval_and_update(total_k, 0, 0, [&]() { return vector<int>(nc, 0); });
        // S_B subset of I_0, non-empty (+2 for B) => S_A contains all of I_1 U I_01 + proper subset of I_0
        vector<int> all1_01;
        for (auto &p : g1_raw) all1_01.push_back(p.second);
        for (auto &p : g01_raw) all1_01.push_back(p.second);
        if (!b0.empty()) run_simple_dp(b0, sum0, 0, 2, false, true, sum1 + sum01, all1_01);
        // S_B intersects I_1 U I_01 (no penalty) => S_A takes proper subset of I_1 U I_01, any of I_0
        vector<Bundle> g1_01 = b1;
        g1_01.insert(g1_01.end(), b01.begin(), b01.end());
        if (!g1_01.empty()) {
            BitsetDP dp;
            dp.init(total_k);
            for (int i = 0; i < (int)g1_01.size(); ++i) dp.add_item(g1_01[i].w, i);
            dp.reset_bit(sum1 + sum01);
            int off = (int)g1_01.size();
            for (int i = 0; i < (int)b0.size(); ++i) dp.add_item(b0[i].w, off + i);
            int best_s = -1, local_best = 1e9;
            for (int sA = 0; sA < total_k; ++sA) {
                if (!dp.test(sA)) continue;
                int curB = max(L0 + 2 * sA, 2 * (total_k - sA));
                if (curB < local_best) { local_best = curB; best_s = sA; }
            }
            if (best_s != -1 && local_best < best_B) {
                best_B = local_best;
                best_assign.assign(nc, 1);
                int cur = best_s;
                while (cur > 0) {
                    int idx = dp.prv[cur];
                    const auto &vec = (idx < off) ? g1_01[idx].ids : b0[idx - off].ids;
                    for (int id : vec) best_assign[id] = 0;
                    cur -= (idx < off) ? g1_01[idx].w : b0[idx - off].w;
                }
            }
        }
    } else {
        // L0 == 0 && L1 == 0
        // 1. S_A = empty or S_B = empty
        int penB_all = (g1_raw.empty() && g01_raw.empty()) ? 2 : 0;
        eval_and_update(0, 0, penB_all, [&]() { return vector<int>(nc, 1); });
        int penA_all = (g0_raw.empty() && g01_raw.empty()) ? 2 : 0;
        eval_and_update(total_k, penA_all, 0, [&]() { return vector<int>(nc, 0); });

        // 2. Only A has +2 (S_A subset of I_1, non-empty; S_B has all of I_0 U I_01)
        if (!b1.empty() && (!g0_raw.empty() || !g01_raw.empty() || b1.size() >= 2)) {
            int pB = (g01_raw.empty() && sum1 == 0) ? 2 : 0;
            run_simple_dp(b1, sum1, 2, pB, true, true, 0, {});
        }
        // 3. Only B has +2 (S_B subset of I_0, non-empty)
        if (!b0.empty()) {
            vector<int> all1_01;
            for (auto &p : g1_raw) all1_01.push_back(p.second);
            for (auto &p : g01_raw) all1_01.push_back(p.second);
            run_simple_dp(b0, sum0, 0, 2, false, true, sum1 + sum01, all1_01);
        }
        // 4. Both no penalty and both non-empty: 3 subcases
        vector<Bundle> g0_01 = b0;
        g0_01.insert(g0_01.end(), b01.begin(), b01.end());
        run_two_layer(b1, sum1, g0_01, sum0 + sum01, {}, 0);
        run_two_layer(b01, sum01, b0, sum0, b1, sum1);
        if (g01_raw.size() >= 2) {
            BitsetDP dp;
            dp.init(total_k);
            for (int i = 0; i < (int)b01.size(); ++i) dp.add_item(b01[i].w, i);
            dp.reset_bit(0);
            dp.reset_bit(sum01);
            vector<Bundle> g0_1 = b0;
            g0_1.insert(g0_1.end(), b1.begin(), b1.end());
            int off = (int)b01.size();
            for (int i = 0; i < (int)g0_1.size(); ++i) dp.add_item(g0_1[i].w, off + i);
            int best_s = -1, local_best = 1e9;
            for (int sA = 1; sA < total_k; ++sA) {
                if (!dp.test(sA)) continue;
                int curB = max(2 * sA, 2 * (total_k - sA));
                if (curB < local_best) { local_best = curB; best_s = sA; }
            }
            if (best_s != -1 && local_best < best_B) {
                best_B = local_best;
                best_assign.assign(nc, 1);
                int cur = best_s;
                while (cur > 0) {
                    int idx = dp.prv[cur];
                    const auto &vec = (idx < off) ? b01[idx].ids : g0_1[idx - off].ids;
                    for (int id : vec) best_assign[id] = 0;
                    cur -= (idx < off) ? b01[idx].w : g0_1[idx - off].w;
                }
            }
        }
    }

    // Reconstruct rounds for thread A (start_side 0) and thread B (start_side 1)
    auto build_thread = [&](int s0, const vector<vector<int>>& root_r, int L, int tid) {
        vector<vector<vector<int>>> same_g, opp_g;
        for (int i = 0; i < nc; ++i) {
            if (best_assign[i] != tid) continue;
            int v_star = (s0 == 0) ? (cycs[i].v0 != -1 ? cycs[i].v0 : cycs[i].v1)
                                   : (cycs[i].v1 != -1 ? cycs[i].v1 : cycs[i].v0);
            auto r = build_cycle_rounds(cycs[i].nodes, v_star, s);
            if (s[v_star] == s0) same_g.push_back(std::move(r));
            else opp_g.push_back(std::move(r));
        }
        vector<vector<int>> res(1);
        if (L > 0) {
            for (auto &r : same_g) append_rounds(res, r);
            for (int u : root_r[0]) res.back().push_back(u);
            res.push_back(root_r[1]);
            for (auto &r : opp_g) append_rounds(res, r);
            for (size_t i = 2; i < root_r.size(); ++i) res.push_back(root_r[i]);
        } else if (!same_g.empty()) {
            for (int u : root_r[0]) res.back().push_back(u);
            for (int u : same_g[0][0]) res.back().push_back(u);
            res.push_back(same_g[0][1]);
            for (auto &r : opp_g) append_rounds(res, r);
            for (size_t i = 2; i < same_g[0].size(); ++i) res.push_back(same_g[0][i]);
            for (size_t i = 1; i < same_g.size(); ++i) append_rounds(res, same_g[i]);
        } else if (!opp_g.empty()) {
            for (int u : root_r[0]) res.back().push_back(u);
            res.emplace_back();
            for (auto &r : opp_g) append_rounds(res, r);
            res.emplace_back();
        } else {
            res = root_r;
        }
        while ((int)res.size() <= best_B) res.emplace_back();
        return res;
    };

    auto trA = build_thread(0, r0_rounds, L0, 0);
    auto trB = build_thread(1, r1_rounds, L1, 1);

    Sol sol;
    sol.B = best_B;
    sol.ops = std::move(init_ops);
    for (int t = 0; t <= best_B; ++t) {
        int cA = (t % 2 == 0) ? 1 : n;
        int cB = (t % 2 == 0) ? n : 1;
        for (int u : trA[t]) do_leaf_swap(u, cA, sol.ops);
        for (int u : trB[t]) do_leaf_swap(u, cB, sol.ops);
        if (t < best_B) sol.ops.push_back({1, n});
    }
    return sol;
}

void solve() {
    int n;
    cin >> n;
    vector<int> p(n + 1);
    for (int i = 1; i <= n; ++i) cin >> p[i];
    int m = n / 2;
    vector<int> d_val(n + 1, 0), s(n + 1, 0);
    s[1] = 0; s[n] = 1;
    for (int v = 2; v <= n - 1; ++v) {
        if (n % 2 == 1 && v == m + 1) {
            d_val[v] = m;
            s[v] = 0;
        } else if (v <= m) {
            d_val[v] = n - v;
            s[v] = 1;
        } else {
            d_val[v] = v - 1;
            s[v] = 0;
        }
    }

    Sol best = solve_fixed_side(n, p, s, d_val);
    if (n % 2 == 1 && p[m + 1] != m + 1) {
        s[m + 1] = 1;
        Sol alt = solve_fixed_side(n, p, s, d_val);
        if (alt.B < best.B) best = std::move(alt);
    }

    vector<int> a(n, 0);
    for (auto [u, v] : best.ops) ++a[v - u];
    for (int d = 1; d < n; ++d) cout << a[d] << (d + 1 == n ? '\n' : ' ');
    cout << best.ops.size() << '\n';
    for (auto [u, v] : best.ops) cout << u << ' ' << v << '\n';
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
