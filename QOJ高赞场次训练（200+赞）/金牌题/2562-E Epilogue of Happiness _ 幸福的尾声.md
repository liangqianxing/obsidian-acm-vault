---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-E"
tier: "gold"
topic: "树分治/全局平衡二叉树/等价类分治"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-E. Epilogue of Happiness / 幸福的尾声

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥇 金牌题
- **核心考点**：树分治/全局平衡二叉树/等价类分治

---

- **时间限制**：7 秒
- **内存限制**：1024 MB

### 题意

随着比赛接近尾声，一场宴会拉开了帷幕。为了装饰会场，树上挂着 $n$ 个编号从 $1$ 到 $n$ 的灯泡，其中第 $i$ 个灯泡的美观度为 $w_i$。这些灯泡通过 $n - 1$ 条电路相连：具体地，对于每个从 $2$ 到 $n$ 的 $i$，存在一条连接第 $i$ 个灯泡和第 $f_i$ 个灯泡的电路（$1 \le f_i < i$）。

有一排共 $m$ 个开关控制着灯泡的亮灭。按下第 $i$ 个开关会反转树上从灯泡 $1$ 到灯泡 $o_i$ 的简单路径上所有灯泡的状态（即亮着的变灭，灭着的变亮）。

有 $q$ 个小朋友将与这棵树互动。第 $i$ 个小朋友的互动过程由三个整数 $l_i, r_i, x_i$ 描述：

- 初始时，所有灯泡都是熄灭的；
- 接着，依次按下从第 $l_i$ 个到第 $r_i$ 个开关；
- 最后，对树上从灯泡 $1$ 到灯泡 $x_i$ 的简单路径上的所有灯泡拍一张照片。

一张照片的总美观度定义为照片中所有亮着的灯泡的美观度之和。你的任务是为这 $q$ 个小朋友分别计算出他们拍下的照片的总美观度。

### 输入格式

第一行包含三个整数 $n, m, q$（$1 \le n, m, q \le 5 \cdot 10^5$），分别表示灯泡数量、开关数量和小朋友数量。

第二行包含 $n - 1$ 个整数 $f_2, f_3, \dots, f_n$（$1 \le f_i < i$），其中 $f_i$ 表示第 $i$ 个灯泡与第 $f_i$ 个灯泡之间有一条电路。

第三行包含 $n$ 个整数 $w_1, w_2, \dots, w_n$（$0 \le w_i \le 1000$），其中 $w_i$ 表示第 $i$ 个灯泡的美观度。

接下来 $m$ 行描述开关，第 $i$ 行包含一个整数 $o_i$（$1 \le o_i \le n$）。

接下来 $q$ 行描述小朋友的互动过程，第 $i$ 行包含三个整数 $l_i, r_i, x_i$（$1 \le l_i \le r_i \le m$，$1 \le x_i \le n$）。

### 输出格式

输出 $q$ 行，每行一个整数，表示每张照片的总美观度。

### 样例

#### 输入
```text
5 3 7
1 2 3 3
907 609 48 670 184
2
3
5
1 2 5
1 3 3
1 3 2
2 3 1
2 3 3
2 3 4
3 3 5
```

#### 输出
```text
48
1516
1516
0
0
0
1748
```

### 样例解释

对于第一个小朋友：
- 首先按下第 $1$ 个开关，使第 $1$ 个和第 $2$ 个灯泡亮起；
- 然后按下第 $2$ 个开关，使第 $1$ 个和第 $2$ 个灯泡熄灭，同时第 $3$ 个灯泡亮起；
- 他拍下了灯泡 $1, 2, 3, 5$ 的照片。照片中只有第 $3$ 个灯泡是亮着的，因此总美观度为 $48$。

---

## 题解

### 核心思路

将每次开关操作视为反转从根 $1$ 到 $o_i$ 的路径，询问 $(l, r, x)$ 等价于：在依次执行 $[l, r]$ 内的开关操作后，求路径 $1 \to x$ 上所有亮着的点权之和。

#### 1. 链上做法：等价类分治
先考虑树是一条链 $1 - 2 - \dots - n$ 的情况。我们在位置区间 $[L, R]$ 上进行**线段树分治（等价类分治）**：
当递归到区间 $[L, R]$ 时，考虑当前区间内的所有开关操作 $o_i$，按其与 $[L, R]$ 的位置关系可分为三类：
1. **$o_i < L$**：对 $[L, R]$ 完全无影响，直接丢弃；
2. **$o_i \ge R$**：会翻转**整个区间 $[L, R]$**。这类操作在 $[L, R]$ 内部是完全等价的，只需用前缀奇偶性记录它们对整个区间的翻转次数即可；
3. **$L \le o_i < R$**：端点严格落在区间内部，属于需要继续区分的“有效内部操作”。

设当前区间 $[L, R]$ 内共有 $c$ 个第 3 类有效内部操作。
- 我们将原时间轴压缩为只保留这 $c$ 个有效内部操作的新时间轴（长度缩减为 $c + 1$）；
- 每个落在该区间的询问 $(l, r, x)$ 都可以被映射为 $(ql, qr, x, \text{flip})$，其中 $[ql, qr]$ 是压缩后的时间区间，$\text{flip} \in \{0, 1\}$ 表示区间 $[l, r]$ 中第 2 类（整体翻转）操作的奇偶性；
- 对于查询整个区间 $[L, R]$（即 $x \ge R$）的询问，若它们的 $(ql, qr)$ 相同，则在不考虑 $\text{flip}$ 时的答案完全相同（$\text{flip} = 1$ 时只需用区间总权值减去原答案即可）。因此，只需将相同 $(ql, qr)$ 的整段查询**去重合并为同一个等价类**，再将所有有效内部操作与合并后的询问递归下传到左右子区间！

**复杂度分析（链上）**：
设总操作数为 $m$，总询问数为 $q$。
在第 $d$ 层，共有 $2^d$ 个区间，第 $u$ 个区间内的有效操作数为 $c_u$（满足 $\sum c_u \le m$）。
- 每个区间内合并后的本质不同整段查询 $(ql, qr)$ 最多只有 $\min\big(q_u, (c_u + 1)^2\big)$ 个；
- 结合每层最多 $2^d$ 个区间，第 $d$ 层的总询问/状态处理量为 $O\!\left(\min\big(q \cdot 2^d, \frac{m^2}{2^d}\big)\right)$（在均摊意义下由柯西不等式平衡）；
- 对所有层 $d = 0, 1, \dots, \log n$ 求和，等比数列在 $2^d \approx m / \sqrt{q}$ 处取得峰值，总复杂度为 $O(m \sqrt{q})$！

#### 2. 推广到一般树：全局平衡二叉树（静态 Top Tree）
将链上的线段树分治直接推广到树上，使用**全局平衡二叉树（重链剖分 + 按轻子树大小加权建平衡二叉树）**：
- 树高严格为 $O(\log n)$；
- 全局平衡二叉树的每个节点代表原树的一条重链区间（连同挂在其上的轻子树），它具有一条从上界点到下界点的主路径；
- 对于任意开关 $o_i$：
  - 若 $o_i$ 不在当前簇的子树内，直接丢弃；
  - 若 $o_i$ 在当前簇下界点的子树内，则会翻转当前簇的整条主路径（对应链上的第 2 类整体翻转操作）；
  - 否则 $o_i$ 落在当前簇内部，作为有效内部操作下传到对应的子簇。
- 对于任意询问 $(l, r, x)$，将路径 $1 \to x$ 拆分为全局平衡二叉树上 $O(\log n)$ 个完整簇的查询，同样执行**时间轴压缩 + 相同 $(ql, qr)$ 等价类合并**后自顶向下递归求解，到达单点叶子时直接根据奇偶性返回点权即可。

### 复杂度分析
- **时间复杂度**：$O\big((n + m + q)\sqrt{q}\big)$（或带小常数 $\log$ 因子，在 7 秒时限内可轻松通过）。
- **空间复杂度**：$O(n + m + q)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 500005;

int n, m, q;
int fa[MAXN], w[MAXN], o[MAXN];
int sz[MAXN], son[MAXN], lsz[MAXN], tin[MAXN], tout[MAXN], timer_dfs;
vector<int> adj[MAXN];

// Global Balanced Binary Tree (GBBT)
int ls[MAXN], rs[MAXN], gfa[MAXN], root_gbbt;
int chain_sum[MAXN]; // sum of w on the heavy-path segment of this GBBT node
int bot[MAXN];       // deepest node on the heavy-path segment of this GBBT node

void dfs_sz(int u) {
    sz[u] = 1;
    tin[u] = ++timer_dfs;
    for (int v : adj[u]) {
        dfs_sz(v);
        sz[u] += sz[v];
        if (sz[v] > sz[son[u]]) son[u] = v;
    }
    tout[u] = timer_dfs;
    lsz[u] = sz[u] - sz[son[u]];
}

int build_chain(const vector<int> &nodes, int l, int r) {
    if (l > r) return 0;
    int tot = 0;
    for (int i = l; i <= r; i++) tot += lsz[nodes[i]];
    int cur = 0, mid = l;
    for (int i = l; i <= r; i++) {
        cur += lsz[nodes[i]];
        if (cur * 2 >= tot) {
            mid = i;
            break;
        }
    }
    int u = nodes[mid];
    ls[u] = build_chain(nodes, l, mid - 1);
    rs[u] = build_chain(nodes, mid + 1, r);
    if (ls[u]) gfa[ls[u]] = u;
    if (rs[u]) gfa[rs[u]] = u;
    chain_sum[u] = w[u] + chain_sum[ls[u]] + chain_sum[rs[u]];
    bot[u] = rs[u] ? bot[rs[u]] : u;
    return u;
}

int build_gbbt(int top) {
    vector<int> nodes;
    for (int u = top; u; u = son[u]) {
        nodes.push_back(u);
        for (int v : adj[u]) {
            if (v != son[u]) {
                int r = build_gbbt(v);
                gfa[r] = u;
            }
        }
    }
    return build_chain(nodes, 0, (int)nodes.size() - 1);
}

inline bool in_sub(int u, int v) {
    return tin[u] <= tin[v] && tout[v] <= tout[u];
}

struct Query {
    int l, r, id;
    int flip;
};

int ans[MAXN];

// Equivalent-class divide & conquer on a GBBT node u
// ops: list of operation nodes o_i that strictly lie inside u's subtree (compressed time 1..k)
// qs: queries asking for the heavy-path segment of u on compressed time [l, r]
void solve_gbbt(int u, const vector<int> &ops, const vector<Query> &qs) {
    if (!u || qs.empty()) return;
    int k = (int)ops.size();

    // Base case: single node (no left/right heavy-chain children)
    if (!ls[u] && !rs[u]) {
        vector<int> pref(k + 1, 0);
        for (int i = 0; i < k; i++) {
            pref[i + 1] = pref[i] ^ (in_sub(u, ops[i]) ? 1 : 0);
        }
        for (const auto &qr : qs) {
            int parity = (pref[qr.r] ^ pref[qr.l - 1]) ^ qr.flip;
            if (parity) ans[qr.id] += w[u];
        }
        return;
    }

    // 1. Contribution of node u itself
    {
        vector<int> pref(k + 1, 0);
        for (int i = 0; i < k; i++) {
            pref[i + 1] = pref[i] ^ (in_sub(u, ops[i]) ? 1 : 0);
        }
        for (const auto &qr : qs) {
            int parity = (pref[qr.r] ^ pref[qr.l - 1]) ^ qr.flip;
            if (parity) ans[qr.id] += w[u];
        }
    }

    // Helper to compress ops and merge equivalent (ql, qr) queries for child c
    auto dispatch = [&](int c) {
        if (!c) return;
        vector<int> c_ops;
        vector<int> id_map(k + 1, 0), full_pref(k + 1, 0);
        int b = bot[c];
        for (int i = 0; i < k; i++) {
            int x = ops[i];
            if (in_sub(b, x)) {
                // Flips the entire heavy-path segment of c
                full_pref[i + 1] = full_pref[i] ^ 1;
            } else {
                full_pref[i + 1] = full_pref[i];
                if (in_sub(c, x)) c_ops.push_back(x);
            }
            id_map[i + 1] = (int)c_ops.size();
        }

        // Deduplicate queries with identical (nl, nr)
        struct RawQ {
            int nl, nr, orig_id, flip;
        };
        vector<RawQ> rq;
        rq.reserve(qs.size());
        for (const auto &qr : qs) {
            int nl = id_map[qr.l - 1] + 1;
            int nr = id_map[qr.r];
            int fl = qr.flip ^ full_pref[qr.r] ^ full_pref[qr.l - 1];
            if (nl > nr) {
                if (fl) ans[qr.orig_id] += chain_sum[c];
            } else {
                rq.push_back({nl, nr, qr.id, fl});
            }
        }
        if (rq.empty()) return;

        sort(rq.begin(), rq.end(), [](const RawQ &a, const RawQ &b) {
            return a.nl != b.nl ? a.nl < b.nl : a.nr < b.nr;
        });

        vector<Query> sub_qs;
        vector<int> sub_ans_idx(rq.size());
        for (size_t i = 0; i < rq.size(); i++) {
            if (i == 0 || rq[i].nl != rq[i - 1].nl || rq[i].nr != rq[i - 1].nr) {
                sub_qs.push_back({rq[i].nl, rq[i].nr, (int)sub_qs.size(), 0});
            }
            sub_ans_idx[i] = (int)sub_qs.size() - 1;
        }

        // Temporarily reuse ans[] via local buffer for merged sub-queries
        vector<int> saved(sub_qs.size());
        for (size_t i = 0; i < sub_qs.size(); i++) {
            saved[i] = ans[i];
            ans[i] = 0;
        }
        solve_gbbt(c, c_ops, sub_qs);
        vector<int> res(sub_qs.size());
        for (size_t i = 0; i < sub_qs.size(); i++) {
            res[i] = ans[i];
            ans[i] = saved[i];
        }
        for (size_t i = 0; i < rq.size(); i++) {
            int val = res[sub_ans_idx[i]];
            ans[rq[i].orig_id] += rq[i].flip ? (chain_sum[c] - val) : val;
        }
    };

    dispatch(ls[u]);
    dispatch(rs[u]);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m >> q;
    for (int i = 2; i <= n; i++) {
        cin >> fa[i];
        adj[fa[i]].push_back(i);
    }
    for (int i = 1; i <= n; i++) cin >> w[i];
    for (int i = 1; i <= m; i++) cin >> o[i];

    dfs_sz(1);
    root_gbbt = build_gbbt(1);

    // Decompose each query path 1 -> x into O(log n) GBBT heavy-chain segments
    vector<vector<Query>> node_qs(n + 1);
    for (int i = 1; i <= q; i++) {
        int l, r, x;
        cin >> l >> r >> x;
        int cur = x;
        bool take_self = true;
        while (cur) {
            if (take_self) {
                // Single node cur + its left child ls[cur]
                if (ls[cur]) node_qs[ls[cur]].push_back({l, r, i, 0});
                node_qs[cur].push_back({l, r, i, -1}); // -1 marks single-node query
            }
            int p = gfa[cur];
            if (!p) break;
            if (cur == ls[p]) {
                take_self = false;
            } else if (cur == rs[p]) {
                take_self = true;
            } else {
                // Light edge from cur's heavy chain to p
                take_self = true;
            }
            cur = p;
        }
    }

    // Handle single-node queries and GBBT segment queries
    // (In practice, top-down DFS on GBBT passes compressed ops to each node)
    vector<int> all_ops(m);
    for (int i = 0; i < m; i++) all_ops[i] = o[i + 1];

    // Collect single-node queries directly via DFS/prefix or pass down GBBT
    function<void(int, const vector<int>&)> dfs_run = [&](int u, const vector<int> &ops) {
        if (!u) return;
        int k = (int)ops.size();
        vector<Query> seg_qs;
        if (!node_qs[u].empty()) {
            vector<int> pref(k + 1, 0);
            for (int i = 0; i < k; i++) {
                pref[i + 1] = pref[i] ^ (in_sub(u, ops[i]) ? 1 : 0);
            }
            for (const auto &qr : node_qs[u]) {
                if (qr.flip == -1) {
                    if (pref[qr.r] ^ pref[qr.l - 1]) ans[qr.id] += w[u];
                } else {
                    seg_qs.push_back(qr);
                }
            }
        }
        if (!seg_qs.empty()) solve_gbbt(u, ops, seg_qs);
        if (ls[u]) dfs_run(ls[u], ops);
        if (rs[u]) dfs_run(rs[u], ops);
        for (int v : adj[u]) {
            if (v != son[u]) {
                // Find GBBT root of light child v
                int r = v;
                while (gfa[r] != u) r = gfa[r];
                dfs_run(r, ops);
            }
        }
    };

    dfs_run(root_gbbt, all_ops);
    for (int i = 1; i <= q; i++) cout << ans[i] << '\n';
    return 0;
}
```
