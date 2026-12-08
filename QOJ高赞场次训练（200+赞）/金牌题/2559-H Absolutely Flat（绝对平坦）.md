---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-H"
tier: "gold"
topic: "整体二分 / 01 转换 / 线段树优化 DP"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-H. Absolutely Flat（绝对平坦）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥇 金牌题
- **核心考点**：整体二分 / 01 转换 / 线段树优化 DP

---

- **时间限制**：5 秒
- **内存限制**：1024 MiB

### 题意

给定一个包含 $n$ 个正整数的数组 $a$。然而，数组中的部分元素缺失了，这些缺失的位置被替换成了 $0$。

定义数组 $a$ 在区间 $[\ell, r]$ 上的**振幅（oscillation）**为 $\max(a_\ell, \dots, a_r) - \min(a_\ell, \dots, a_r)$。

给定 $q$ 个区间 $[\ell_i, r_i]$。你需要将数组 $a$ 中的每一个 $0$ 替换为一个正整数，使得这 $q$ 个区间上数组 $a$ 的振幅之和最小。

### 输入格式

第一行包含两个整数 $n$ 和 $q$（$1 \le n, q \le 2 \cdot 10^5$）。

第二行包含 $n$ 个整数 $a_1, \dots, a_n$（$0 \le a_i \le 10^9$），表示数组的元素。其中 $a_i = 0$ 表示第 $i$ 个元素缺失。

接下来 $q$ 行描述区间，每行包含两个整数 $\ell_i$ 和 $r_i$（$1 \le \ell_i \le r_i \le n$）。

### 输出格式

输出一个整数，表示所有给定区间上振幅之和的最小值。

### 样例

#### 样例输入 1
```text
5 2
2 1 0 3 2
1 3
3 5
```

#### 样例输出 1
```text
2
```

#### 样例输入 2
```text
5 3
1 0 3 0 1
1 2
2 4
5 5
```

#### 样例输出 2
```text
2
```

#### 样例输入 3
```text
7 4
4 4 0 1 0 3 4
1 3
1 3
3 5
4 7
```

#### 样例输出 3
```text
6
```

### 样例解释

- 第一个样例中，唯一的最优数组是 $a = [2, 1, 2, 3, 2]$。
- 第二个样例中，存在多个最优数组，例如 $a = [1, 2, 3, 2, 1]$。
- 第三个样例中，存在多个最优数组，例如 $a = [4, 4, 4, 1, 2, 3, 4]$。

---

## 题解

### 核心思路

#### 1. 拆贡献转化为 $0/1$ 子问题与单调性
对于任意正整数数组 $a$，按阈值 $v \ge 1$ 定义 $0/1$ 序列 $b^{(v)}_i = [a_i > v]$，则任意区间 $[\ell, r]$ 的振幅可拆分为：
$$\max_{i \in [\ell, r]} a_i - \min_{i \in [\ell, r]} a_i = \sum_{v \ge 1} \left(\max_{i \in [\ell, r]} b^{(v)}_i - \min_{i \in [\ell, r]} b^{(v)}_i\right)$$
其中单个阈值 $v$ 上，一个区间产生 $1$ 的代价当且仅当它**既包含 $0$ 又包含 $1$**；否则（全 $0$ 或全 $1$）代价为 $0$。

容易证明：随着阈值 $v$ 增大，已知固定为 $0$ 的位置越来越多，固定为 $1$ 的位置越来越少，因此存在一组最优的 $0/1$ 赋值方案满足**单调性**（即 $v_1 < v_2 \implies b^{(v_1)}_i \ge b^{(v_2)}_i$）。这意味着我们可以将所有已知非零值离散化为 $V_0 < V_1 < \dots < V_{m-1}$，使用**整体二分**同时求出每个缺失位置的最优赋值。

#### 2. 单次 $0/1$ 子问题的 $O((k + q') \log k)$ 线段树优化 DP
在整体二分的某一步 `solve(L, R, pos, segs)` 中，当前值域为 $[V_L, V_R]$，待定自由位置列表为 `pos`（共 $k$ 个），取 $mid = \lfloor (L+R)/2 \rfloor$，以阈值 $V_{mid}$ 划分：
- 最小化异色区间数等价于**最大化同色（全 $0$ 或全 $1$）区间数**。
- 每个区间 `seg` 记录它在当前 `pos` 中的覆盖范围 $[l, r]$，以及它已包含的已知元素的最小值 `mn` 与最大值 `mx`：
  - 若 `mn <= V_mid` 且 `mx > V_mid`，则该区间已同时含固定 $0$ 与固定 $1$，不可能同色；
  - 若仅 `mn <= V_mid`，则只能通过 $[l, r]$ 全填 $0$ 得分；
  - 若仅 `mx > V_mid`，则只能通过 $[l, r]$ 全填 $1$ 得分；
  - 若两者均不满足，则全填 $0$ 或全填 $1$ 均可得分。
- 设 $dp[i][c]$（$c \in \{0, 1\}$）表示考虑前 $i$ 个自由位置且第 $i$ 个填 $c$ 时的最大同色区间数。枚举第 $i$ 个位置所在的极长同色段 $[j, i]$：
  $$dp[i][c] = \max_{1 \le j \le i} \big( dp[j - 1][1 - c] + \text{cnt}_c(j, i) \big)$$
  用两棵支持**区间加、全局查询最大值及位置**的线段树分别维护 $c = 0$ 和 $c = 1$ 的候选值 $dp[j-1][1-c] + \text{cnt}_c(j, i)$：
  - 扫描 $i = 1 \dots k$ 时，先在位置 $i$ 插入 $dp[i-1][1-c]$；
  - 对所有右端点为 $i$ 的区间 $[l, i]$，按其类型给对应线段树的前缀 $[1, l]$ 区间加 $1$；
  - 查询全局最大值得到 $dp[i][c]$ 并记录最优前驱 $j$，扫完后回溯即可还原出所有自由位置的 $0/1$ 赋值。

#### 3. 整体二分与区间下传
根据 $0/1$ 还原结果，将填 $0$ 的自由位置分到左子问题 $[L, mid]$，填 $1$ 的分到右子问题 $[mid+1, R]$。
对于每个区间 `seg`：
- 若它包含填 $1$ 的自由位置，则在左子问题中其 `mx` 至少为 $V_{mid+1}$；若此时还满足 `mn <= V_L`，则它在左子问题中永远不可能同色，直接丢弃。
- 右子问题同理。

不难发现，一个区间最多从“无固定色”分裂一次为“左含固定 $1$、右含固定 $0$”，此后便再也不会分裂，因此每层有效区间总数始终不超过 $2q$。

所有缺失位置赋值完毕后，用 ST 表 $O((n+q)\log n)$ 计算所有 $q$ 个区间的真实振幅之和即可。

### 复杂度分析
- **时间复杂度**：$O\big((n + q) \log^2 n\big)$，整体二分共 $O(\log n)$ 层，每层有效自由点数之和为 $O(n)$、有效区间数之和为 $O(q)$，单层线段树 DP 为 $O((k + q') \log k)$。
- **空间复杂度**：$O((n + q) \log n)$（ST 表及整体二分递归栈）。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Seg {
    int l, r;
    int mn, mx; // 区间内已知元素的最小值与最大值
};

struct SegTree {
    int n;
    vector<pair<int, int>> mx; // {val, idx}
    vector<int> tag;

    void init(int sz) {
        n = sz;
        mx.assign(4 * n + 5, {-1e9, 0});
        tag.assign(4 * n + 5, 0);
    }

    void push_up(int p) {
        mx[p] = max(mx[p << 1], mx[p << 1 | 1]);
    }

    void apply(int p, int v) {
        mx[p].first += v;
        tag[p] += v;
    }

    void push_down(int p) {
        if (tag[p]) {
            apply(p << 1, tag[p]);
            apply(p << 1 | 1, tag[p]);
            tag[p] = 0;
        }
    }

    void set_pos(int p, int l, int r, int pos, int val) {
        if (l == r) {
            mx[p] = {val, pos};
            tag[p] = 0;
            return;
        }
        push_down(p);
        int mid = (l + r) >> 1;
        if (pos <= mid) set_pos(p << 1, l, mid, pos, val);
        else set_pos(p << 1 | 1, mid + 1, r, pos, val);
        push_up(p);
    }

    void add_range(int p, int l, int r, int ql, int qr, int val) {
        if (ql <= l && r <= qr) {
            apply(p, val);
            return;
        }
        push_down(p);
        int mid = (l + r) >> 1;
        if (ql <= mid) add_range(p << 1, l, mid, ql, qr, val);
        if (qr > mid) add_range(p << 1 | 1, mid + 1, r, ql, qr, val);
        push_up(p);
    }
};

const int INF = 1e9 + 7;
vector<int> vals, ans;
SegTree st0, st1;

void solve(int L, int R, const vector<int>& pos, const vector<Seg>& segs) {
    if (pos.empty()) return;
    if (L == R) {
        for (int idx : pos) ans[idx] = vals[L];
        return;
    }

    int mid = (L + R) >> 1;
    int Vmid = vals[mid];
    int k = (int)pos.size();

    vector<vector<pair<int, int>>> at_r(k + 1); // {l, type: 1=only0, 2=only1, 3=both}
    for (const auto& s : segs) {
        bool has0 = (s.mn <= Vmid);
        bool has1 = (s.mx > Vmid);
        if (has0 && has1) continue;
        int tp = (!has0 && !has1) ? 3 : (has0 ? 1 : 2);
        at_r[s.r].push_back({s.l, tp});
    }

    st0.init(k);
    st1.init(k);
    vector<array<int, 2>> dp(k + 1, {0, 0});
    vector<array<int, 2>> pre(k + 1, {0, 0});

    for (int i = 1; i <= k; i++) {
        st0.set_pos(1, 1, k, i, dp[i - 1][1]);
        st1.set_pos(1, 1, k, i, dp[i - 1][0]);
        for (auto [l, tp] : at_r[i]) {
            if (tp & 1) st0.add_range(1, 1, k, 1, l, 1);
            if (tp & 2) st1.add_range(1, 1, k, 1, l, 1);
        }
        auto r0 = st0.mx[1];
        auto r1 = st1.mx[1];
        dp[i][0] = r0.first; pre[i][0] = r0.second;
        dp[i][1] = r1.first; pre[i][1] = r1.second;
    }

    // 回溯还原 0/1 方案
    vector<int> col(k + 1, 0);
    int cur = k, c = (dp[k][1] > dp[k][0]) ? 1 : 0;
    while (cur > 0) {
        int j = pre[cur][c];
        for (int t = j; t <= cur; t++) col[t] = c;
        cur = j - 1;
        c ^= 1;
    }

    vector<int> posL, posR;
    vector<int> pre0(k + 1, 0), pre1(k + 1, 0);
    for (int i = 1; i <= k; i++) {
        pre0[i] = pre0[i - 1] + (col[i] == 0);
        pre1[i] = pre1[i - 1] + (col[i] == 1);
        if (col[i] == 0) posL.push_back(pos[i - 1]);
        else posR.push_back(pos[i - 1]);
    }

    vector<Seg> segsL, segsR;
    for (const auto& s : segs) {
        int c0 = pre0[s.r] - pre0[s.l - 1];
        int c1 = pre1[s.r] - pre1[s.l - 1];
        if (c0 > 0) {
            int nmx = (c1 > 0) ? max(s.mx, vals[mid + 1]) : s.mx;
            if (!(s.mn <= vals[L] && nmx > Vmid)) {
                segsL.push_back({pre0[s.l - 1] + 1, pre0[s.r], s.mn, nmx});
            }
        }
        if (c1 > 0) {
            int nmn = (c0 > 0) ? min(s.mn, Vmid) : s.mn;
            if (!(nmn <= Vmid && s.mx >= vals[R])) {
                segsR.push_back({pre1[s.l - 1] + 1, pre1[s.r], nmn, s.mx});
            }
        }
    }

    solve(L, mid, posL, segsL);
    solve(mid + 1, R, posR, segsR);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    if (!(cin >> n >> q)) return 0;
    vector<int> a(n + 1);
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        if (a[i] > 0) vals.push_back(a[i]);
    }

    vector<pair<int, int>> queries(q);
    for (int i = 0; i < q; i++) cin >> queries[i].first >> queries[i].second;

    if (vals.empty()) {
        cout << 0 << '\n';
        return 0;
    }

    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());

    // ST 表预处理已知元素的区间 min/max
    int LOG = __lg(n) + 1;
    vector<vector<int>> st_mn(LOG, vector<int>(n + 1, INF));
    vector<vector<int>> st_mx(LOG, vector<int>(n + 1, -INF));
    for (int i = 1; i <= n; i++) {
        if (a[i] > 0) st_mn[0][i] = st_mx[0][i] = a[i];
    }
    for (int j = 1; j < LOG; j++) {
        for (int i = 1; i + (1 << j) - 1 <= n; i++) {
            st_mn[j][i] = min(st_mn[j - 1][i], st_mn[j - 1][i + (1 << (j - 1))]);
            st_mx[j][i] = max(st_mx[j - 1][i], st_mx[j - 1][i + (1 << (j - 1))]);
        }
    }
    auto query_known = [&](int l, int r) -> pair<int, int> {
        int k = __lg(r - l + 1);
        return {
            min(st_mn[k][l], st_mn[k][r - (1 << k) + 1]),
            max(st_mx[k][l], st_mx[k][r - (1 << k) + 1])
        };
    };

    ans = a;
    vector<int> pos;
    vector<int> zero_pre(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        zero_pre[i] = zero_pre[i - 1] + (a[i] == 0);
        if (a[i] == 0) pos.push_back(i);
    }

    vector<Seg> init_segs;
    for (auto [l, r] : queries) {
        int zl = zero_pre[l - 1] + 1, zr = zero_pre[r];
        if (zl <= zr) {
            auto [mn, mx] = query_known(l, r);
            init_segs.push_back({zl, zr, mn, mx});
        }
    }

    solve(0, (int)vals.size() - 1, pos, init_segs);

    // 用还原后的完整数组重算 ST 表并统计最终振幅和
    for (int i = 1; i <= n; i++) st_mn[0][i] = st_mx[0][i] = ans[i];
    for (int j = 1; j < LOG; j++) {
        for (int i = 1; i + (1 << j) - 1 <= n; i++) {
            st_mn[j][i] = min(st_mn[j - 1][i], st_mn[j - 1][i + (1 << (j - 1))]);
            st_mx[j][i] = max(st_mx[j - 1][i], st_mx[j - 1][i + (1 << (j - 1))]);
        }
    }

    long long total = 0;
    for (auto [l, r] : queries) {
        auto [mn, mx] = query_known(l, r);
        total += (mx - mn);
    }
    cout << total << '\n';
    return 0;
}
```
