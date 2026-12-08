---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-G"
tier: "bronze"
topic: "Slope Trick/动态规划"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-G. Teleport

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥉 铜牌题
- **核心考点**：Slope Trick/动态规划

---

**时间限制**：4 秒

小青鱼在一条数轴上。最初，他在位置 $a_0$，而他的家在位置 $0$。

他希望按顺序访问位置 $a_1, a_2, \dots, a_n$。他可以沿数轴向任意方向行走。在任意时刻，他都可以**传送到他的家**，或者**将他的家移动到他当前所在的位置**。这两种操作都是免费的，且可以执行任意多次，包括在他行走的过程中。

请你求出按给定顺序访问所有位置所需行走的最短总距离。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T$），表示测试数据的组数。

对于每组测试数据：
- 第一行包含一个整数 $n$（$1 \le n \le 5 \times 10^5$），表示需要访问的位置数量。
- 第二行包含 $n + 1$ 个整数 $a_0, a_1, \dots, a_n$（$-10^9 \le a_i \le 10^9$），表示初始位置以及需要按顺序访问的位置。

保证所有测试数据中 $n$ 的总和不超过 $5 \times 10^5$。

### 输出格式

对于每组测试数据，输出一行一个整数，表示小青鱼需要行走的最短总距离。

### 样例

#### 样例输入 1

```text
4
1
7 0
2
0 10 5
3
0 4 2 0
3
-2 3 -2 3
```

#### 样例输出 1

```text
0
10
6
8
```

#### 样例解释

- 在第一组测试数据中，小青鱼直接传送到位于 $0$ 的家，因此不需要行走。
- 在第二组测试数据中，他从 $0$ 走到 $10$，并在途中将家移到位置 $5$，然后再传送回位置 $5$。总距离为 $10$。
- 在第三组测试数据中，他从 $0$ 走到 $4$，并在途中将家移到位置 $2$，然后传送回 $2$ 再走到 $0$。总距离为 $4 + 2 = 6$。
- 在第四组测试数据中，他先传送到 $0$，走到 $3$，并将家移到 $3$；然后走到 $-2$，再传送回 $3$。总距离为 $3 + 5 = 8$。

---

## 题解

### 核心思路

考虑**倒序动态规划**。设 $W_i(h)$ 表示当前小青鱼位于 $a_i$、家位于 $h$ 时，按顺序访问完 $a_{i+1}, \dots, a_n$ 所需的最小行走距离。边界为 $W_n(h) \equiv 0$，最终答案为 $\min(W_0(0), W_0(a_0))$（出发前可免费将家移至 $a_0$）。

考察从 $x = a_i$ 到 $y = a_{i+1}$ 的一步转移，记 $d = |x - y|$，$W' = W_{i+1}$，$M = \min_{p \in [x, y]} W'(p)$：
- **不传送**：直接从 $x$ 走到 $y$（代价 $d$），途中可将家保持在 $h$ 或移至 $[x, y]$ 内任意一点，代价为 $d + \min(W'(h), M)$；
- **先传送到 $h$ 再走到 $y$**：代价 $|h - y|$，途中可将家移至 $[h, y]$ 内任意一点，代价为 $F(h) = |h - y| + \min_{p \in [h, y]} W'(p)$。

因此转移方程为：

$$W_i(h) = \min\bigl(W'(h) + d,\ d + M,\ F(h)\bigr)$$

**关键性质**：
1. **$1$-Lipschitz 性质**：由归纳法易证每个 $W_i(h)$ 都是 $1$-Lipschitz 函数（斜率 $\in \{-1, 0, 1\}$）。
2. **窗口与锥形结构**：不妨设 $x < y$（$x > y$ 对称），记 $x_r = y + d$，窗口 $J = [x, x_r]$，上界 $\text{cap} = d + M$。利用 $1$-Lipschitz 性质可证：
   - 全局满足 $W_i(h) \le \text{cap}$ 且 $W_i(x) = \text{cap}$；
   - $h \in J$ 时：$W_i(h) = \min(\text{cap}, F(h))$；
   - $h < x$ 时：$W_i(h) = \min(W'(h) + d, \text{cap})$；
   - $h > x_r$ 时：$W_i(h) = \min(W'(h) + d, \text{cap}, C(h))$，其中 $C(h) = F(x_r) + (h - x_r)$ 是斜率为 $+1$ 的直线（锥形覆盖）。
3. **全局懒标记形式**：维护分段线性函数 $S(h)$ 与两个标量 $(\text{off}, \text{cap})$，使得 $W(h) = \min(S(h) + \text{off}, \text{cap})$。窗口外的 $\min(W' + d, \text{cap})$ 只需令 $\text{off} \leftarrow \text{off} + d$、$\text{cap} \leftarrow d + M$ 即可 $O(1)$ 完成！
4. **Treap 维护分段线性函数**：将坐标与函数值整体乘以 $2$（消除半整数拐点），用 Treap 按坐标顺序维护 $S(h)$ 的每个线性段 $[lo, hi)$（直线 $s \cdot h + c$），支持：
   - 子树加线性函数懒标记（$s \leftarrow s + \alpha, c \leftarrow c + \beta$）；
   - 子树镜像翻转懒标记（$h \mapsto -h$，使左右两侧复用同一套扫描代码）；
   - 在窗口 $[y, y + d)$ 内按极大单调段扫描：单调不降段整体替换为斜率 $+1$ 的直线；单调不增段二分出低于当前前缀最小值 $m$ 的部分并整体加上斜率 $+1$ 的线性函数；
   - 在远端外部用斜率 $+1$ 的锥形线 $C(h)$ 覆盖高于它的前缀段（因 $W'+d$ 为 $1$-Lipschitz，至多只有一个交点）。

每步仅产生 $O(1)$ 个新的单调段，扫描过的交替段会被合并坍缩，均摊每步 $O(\log n)$ 次 Treap 操作。

### 复杂度分析
- **时间复杂度**：均摊 $O(\sum n \log n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const ll BOUND = 6000000000LL; // 放大 2 倍后的坐标边界

struct Node {
    ll lo, hi;       // 区间 [lo, hi)
    ll s, c;         // 直线 s * h + c
    ll add_s, add_c; // 线性函数加懒标记
    bool rev;        // 镜像翻转标记 h -> -h
    int min_s, max_s;
    ll first_lo, first_val, last_hi, last_val;
    uint32_t prio;
    int ls, rs;
};

static mt19937 rng(20261011);

struct Treap {
    vector<Node> t;
    int root = 0;

    Treap(int reserve_n = 0) {
        t.reserve(reserve_n);
        t.push_back({});
    }

    int new_node(ll lo, ll hi, ll s, ll c) {
        int id = (int)t.size();
        t.push_back({});
        Node& nd = t[id];
        nd.lo = lo; nd.hi = hi;
        nd.s = s; nd.c = c;
        nd.add_s = 0; nd.add_c = 0;
        nd.rev = false;
        nd.prio = rng();
        nd.ls = nd.rs = 0;
        pull(id);
        return id;
    }

    void apply_add(int u, ll ds, ll dc) {
        if (!u) return;
        Node& nd = t[u];
        nd.s += ds; nd.c += dc;
        nd.add_s += ds; nd.add_c += dc;
        nd.min_s += (int)ds; nd.max_s += (int)ds;
        nd.first_val += ds * nd.first_lo + dc;
        nd.last_val += ds * nd.last_hi + dc;
    }

    void apply_rev(int u) {
        if (!u) return;
        Node& nd = t[u];
        nd.rev ^= 1;
        swap(nd.ls, nd.rs);
        ll nlo = -nd.hi, nhi = -nd.lo;
        nd.lo = nlo; nd.hi = nhi;
        nd.s = -nd.s;
        nd.add_s = -nd.add_s;
        int nmin = -nd.max_s, nmax = -nd.min_s;
        nd.min_s = nmin; nd.max_s = nmax;
        ll nflo = -nd.last_hi, nlhi = -nd.first_lo;
        ll nfval = nd.last_val, nlval = nd.first_val;
        nd.first_lo = nflo; nd.first_val = nfval;
        nd.last_hi = nlhi; nd.last_val = nlval;
    }

    void push(int u) {
        if (!u) return;
        if (t[u].rev) {
            apply_rev(t[u].ls);
            apply_rev(t[u].rs);
            t[u].rev = false;
        }
        if (t[u].add_s != 0 || t[u].add_c != 0) {
            apply_add(t[u].ls, t[u].add_s, t[u].add_c);
            apply_add(t[u].rs, t[u].add_s, t[u].add_c);
            t[u].add_s = t[u].add_c = 0;
        }
    }

    void pull(int u) {
        Node& nd = t[u];
        nd.min_s = nd.max_s = (int)nd.s;
        nd.first_lo = nd.lo; nd.first_val = nd.s * nd.lo + nd.c;
        nd.last_hi = nd.hi; nd.last_val = nd.s * nd.hi + nd.c;
        if (nd.ls) {
            const Node& L = t[nd.ls];
            nd.min_s = min(nd.min_s, L.min_s);
            nd.max_s = max(nd.max_s, L.max_s);
            nd.first_lo = L.first_lo;
            nd.first_val = L.first_val;
        }
        if (nd.rs) {
            const Node& R = t[nd.rs];
            nd.min_s = min(nd.min_s, R.min_s);
            nd.max_s = max(nd.max_s, R.max_s);
            nd.last_hi = R.last_hi;
            nd.last_val = R.last_val;
        }
    }

    int merge(int a, int b) {
        if (!a || !b) return a | b;
        if (t[a].prio > t[b].prio) {
            push(a);
            t[a].rs = merge(t[a].rs, b);
            pull(a);
            return a;
        } else {
            push(b);
            t[b].ls = merge(a, t[b].ls);
            pull(b);
            return b;
        }
    }

    // 按坐标 x 切分为 (-inf, x) 和 [x, +inf)
    pair<int, int> split_at(int u, ll x) {
        if (!u) return {0, 0};
        push(u);
        if (x <= t[u].lo) {
            auto [a, b] = split_at(t[u].ls, x);
            t[u].ls = b;
            pull(u);
            return {a, u};
        } else if (x >= t[u].hi) {
            auto [a, b] = split_at(t[u].rs, x);
            t[u].rs = a;
            pull(u);
            return {u, b};
        } else {
            ll lo = t[u].lo, hi = t[u].hi, s = t[u].s, c = t[u].c;
            int ls = t[u].ls, rs = t[u].rs;
            int left_seg = new_node(lo, x, s, c);
            int right_seg = new_node(x, hi, s, c);
            return {merge(ls, left_seg), merge(right_seg, rs)};
        }
    }

    // 弹出最左段
    pair<int, int> pop_first(int u) {
        push(u);
        if (!t[u].ls) {
            int r = t[u].rs;
            t[u].rs = 0;
            pull(u);
            return {u, r};
        }
        auto [f, nl] = pop_first(t[u].ls);
        t[u].ls = nl;
        pull(u);
        return {f, u};
    }

    // 切出最左极大单调不降段 (所有斜率 >= 0)
    pair<int, int> split_nondec(int u) {
        if (!u) return {0, 0};
        if (t[u].min_s >= 0) return {u, 0};
        push(u);
        if (t[u].ls && t[t[u].ls].min_s < 0) {
            auto [a, b] = split_nondec(t[u].ls);
            t[u].ls = b;
            pull(u);
            return {a, u};
        }
        if (t[u].s < 0) {
            int l = t[u].ls;
            t[u].ls = 0;
            pull(u);
            return {l, u};
        }
        auto [a, b] = split_nondec(t[u].rs);
        t[u].rs = a;
        pull(u);
        return {u, b};
    }

    // 切出最左极大单调不增段 (所有斜率 <= 0)
    pair<int, int> split_noninc(int u) {
        if (!u) return {0, 0};
        if (t[u].max_s <= 0) return {u, 0};
        push(u);
        if (t[u].ls && t[t[u].ls].max_s > 0) {
            auto [a, b] = split_noninc(t[u].ls);
            t[u].ls = b;
            pull(u);
            return {a, u};
        }
        if (t[u].s > 0) {
            int l = t[u].ls;
            t[u].ls = 0;
            pull(u);
            return {l, u};
        }
        auto [a, b] = split_noninc(t[u].rs);
        t[u].rs = a;
        pull(u);
        return {u, b};
    }

    // 在单调不增子树中，切出所有值 >= thresh 的前缀与 < thresh 的后缀
    pair<int, int> split_ge_noninc(int u, ll thresh) {
        if (!u) return {0, 0};
        push(u);
        ll vl = t[u].s * t[u].lo + t[u].c;
        ll vr = t[u].s * t[u].hi + t[u].c;
        if (vr >= thresh) {
            auto [a, b] = split_ge_noninc(t[u].rs, thresh);
            t[u].rs = a;
            pull(u);
            return {u, b};
        }
        if (vl < thresh) {
            auto [a, b] = split_ge_noninc(t[u].ls, thresh);
            t[u].ls = b;
            pull(u);
            return {a, u};
        }
        // 必然 s == -1 且 vl >= thresh > vr
        ll mid_x = t[u].c - thresh; // -mid_x + c == thresh
        int ls = t[u].ls, rs = t[u].rs;
        ll lo = t[u].lo, hi = t[u].hi, s = t[u].s, c = t[u].c;
        int left_part = (mid_x > lo) ? merge(ls, new_node(lo, mid_x, s, c)) : ls;
        int right_part = (hi > mid_x) ? merge(new_node(mid_x, hi, s, c), rs) : rs;
        return {left_part, right_part};
    }

    ll eval_at(int u, ll x) {
        while (u) {
            push(u);
            if (x < t[u].lo) u = t[u].ls;
            else if (x >= t[u].hi) u = t[u].rs;
            else return t[u].s * x + t[u].c;
        }
        return 0;
    }
};

void solve() {
    int n;
    cin >> n;
    vector<ll> a(n + 1);
    for (int i = 0; i <= n; ++i) {
        cin >> a[i];
        a[i] *= 2;
    }

    Treap tp(8 * n + 100);
    tp.root = tp.new_node(-BOUND, BOUND, 0, 0);
    ll off = 0, cap = 0;

    // 处理区间 [y, y + d) 的漏斗变换，返回 {新子树, 终点运行最小值 m_end}
    auto process_side = [&](int seg, ll y, ll d) -> pair<int, ll> {
        ll m = min(tp.t[seg].first_val + off, cap);
        int res = 0;
        while (seg) {
            ll cur_lo = tp.t[seg].first_lo;
            // 取一段极大单调不降段或单调不增段
            int first_s = 0;
            {
                int p = seg;
                while (tp.t[p].ls) {
                    tp.push(p);
                    p = tp.t[p].ls;
                }
                first_s = (int)tp.t[p].s;
            }
            if (first_s >= 0) {
                auto [run, rest] = tp.split_nondec(seg);
                seg = rest;
                ll r_hi = tp.t[run].last_hi;
                // F(h) = (h - y) + m -> S(h) = h + (m - y - off - d)
                int nd = tp.new_node(cur_lo, r_hi, 1, m - y - off - d);
                res = tp.merge(res, nd);
            } else {
                auto [run, rest] = tp.split_noninc(seg);
                seg = rest;
                ll thresh = m - off;
                auto [ge_part, lt_part] = tp.split_ge_noninc(run, thresh);
                if (ge_part) {
                    ll g_lo = tp.t[ge_part].first_lo;
                    ll g_hi = tp.t[ge_part].last_hi;
                    res = tp.merge(res, tp.new_node(g_lo, g_hi, 1, m - y - off - d));
                }
                if (lt_part) {
                    m = tp.t[lt_part].last_val + off;
                    // F(h) = (h - y) + (S(h) + off) -> S_new(h) = S(h) + h - y - d
                    tp.apply_add(lt_part, 1, -y - d);
                    res = tp.merge(res, lt_part);
                }
            }
        }
        return {res, m};
    };

    // 远端锥形覆盖：在 [start_x, +inf) 上用 C(h) = (h - start_x) + F_end 覆盖
    auto apply_cone = [&](int seg, ll start_x, ll F_end, ll new_off) -> int {
        // 存入 S 后的直线为 h + (F_end - start_x - new_off)
        ll cone_c = F_end - start_x - new_off;
        ll cover_end = start_x;
        while (seg) {
            auto [f, rest] = tp.pop_first(seg);
            ll lo = tp.t[f].lo, hi = tp.t[f].hi, s = tp.t[f].s, c = tp.t[f].c;
            ll f_lo = s * lo + c, c_lo = lo + cone_c;
            ll f_hi = s * hi + c, c_hi = hi + cone_c;
            if (f_lo <= c_lo) {
                seg = tp.merge(f, rest);
                break;
            }
            if (f_hi >= c_hi) {
                cover_end = hi;
                seg = rest;
                continue;
            }
            // f_lo > c_lo 且 f_hi < c_hi，必然 s < 1，求交点
            ll cross = (c - cone_c) / (1 - s);
            cover_end = cross;
            seg = tp.merge(tp.new_node(cross, hi, s, c), rest);
            break;
        }
        if (cover_end > start_x) {
            seg = tp.merge(tp.new_node(start_x, cover_end, 1, cone_c), seg);
        }
        return seg;
    };

    for (int i = n - 1; i >= 0; --i) {
        ll x = a[i], y = a[i + 1];
        ll d = llabs(x - y);
        if (d == 0) continue;

        auto [L_all, R_all] = tp.split_at(tp.root, y);
        auto [L_out, L_in] = tp.split_at(L_all, y - d);
        auto [R_in, R_out] = tp.split_at(R_all, y + d);

        // 右侧 [y, y + d)
        auto [new_R_in, m_R] = process_side(R_in, y, d);
        // 左侧 [y - d, y) 镜像到 (-y, -y + d] 处理后再镜像回
        tp.apply_rev(L_in);
        auto [new_L_in, m_L] = process_side(L_in, -y, d);
        tp.apply_rev(new_L_in);

        ll new_off = off + d;
        ll M = (x < y) ? m_L : m_R;
        ll new_cap = d + M;

        if (x < y) {
            ll F_end = d + m_R;
            if (F_end < new_cap) {
                R_out = apply_cone(R_out, y + d, F_end, new_off);
            }
        } else {
            ll F_end = d + m_L;
            if (F_end < new_cap) {
                tp.apply_rev(L_out);
                L_out = apply_cone(L_out, -y + d, F_end, new_off);
                tp.apply_rev(L_out);
            }
        }

        tp.root = tp.merge(tp.merge(L_out, new_L_in), tp.merge(new_R_in, R_out));
        off = new_off;
        cap = new_cap;
    }

    ll ans0 = min(tp.eval_at(tp.root, 0) + off, cap);
    ll ansa = min(tp.eval_at(tp.root, a[0]) + off, cap);
    cout << min(ans0, ansa) / 2 << '\n';
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while (T--) {
        solve();
    }
    return 0;
}
```


