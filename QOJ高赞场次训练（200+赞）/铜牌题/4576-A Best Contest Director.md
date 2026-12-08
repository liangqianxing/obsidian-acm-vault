---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-A"
tier: "bronze"
topic: "贪心/优先队列"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-A. Best Contest Director

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥉 铜牌题
- **核心考点**：贪心/优先队列

---

**时间限制**：3 秒

你可能知道，小青鱼（Little Cyan Fish）每年都会出很多比赛，比如 Universal Cup、ICPC、信息学奥林匹克竞赛等等……听说小青鱼最近非常劳累，所以我想帮帮他。

具体来说，我组建了 $n$ 个出题组，编号从 $1$ 到 $n$。第 $i$ 个出题组最初有 $k_i$ 名成员，他们的实力分别为整数 $a_{i,1}, a_{i,2}, \dots, a_{i,k_i}$。一个出题组的**影响力**定义为该组所有成员的实力之和。空组的影响力为 $0$。

但小青鱼并不信任我为他挑选的成员（真令人伤心）。作为总监，他希望尽可能多地开除成员。不过，他希望做到公平：每当他开除一名成员时，这名成员必须是其所在出题组中实力最小的成员。形式化地，在一次操作中，小青鱼选择一个非空的出题组，并开除其中一名实力最小的成员。如果有多名成员并列最小，他可以任选其中一名。

你知道，成员们听说有人被开除后会非常难过，甚至……可能会揭竿而起！小青鱼非常不希望在这个过程中有任何一个出题组变得一家独大。因此，在**每一次操作之后**，每个出题组的影响力都必须不超过其他所有出题组的影响力之和。也就是说，对于每一个出题组 $i$，都有：

$$s_i \le \sum_{j \neq i} s_j$$

其中 $s_i$ 表示出题组 $i$ 当前的影响力。初始时的出题组不一定满足这一条件。

请你求出最多可以开除多少名成员，并构造一个最优的操作序列。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T$），表示测试数据的组数。

对于每组测试数据：
- 第一行包含一个整数 $n$（$1 \le n \le 5 \times 10^5$），表示出题组的数量。
- 接下来 $n$ 行描述各个出题组：第 $i$ 行首先是一个整数 $k_i$（$1 \le k_i \le 5 \times 10^5$），随后是 $k_i$ 个整数 $a_{i,1}, a_{i,2}, \dots, a_{i,k_i}$（$1 \le a_{i,j} \le 10^9$），表示第 $i$ 个出题组中各位成员的实力。

保证所有测试数据中 $n$ 的总和不超过 $5 \times 10^5$，且所有测试数据中 $k_i$ 的总和不超过 $5 \times 10^5$。

### 输出格式

对于每组测试数据，输出两行：
- 第一行包含一个整数 $m$，表示最多可以开除的成员数量。
- 第二行包含 $m$ 个整数 $b_1, b_2, \dots, b_m$（$1 \le b_i \le n$），其中 $b_i$ 表示第 $i$ 次操作选择的出题组编号。若 $m = 0$，则第二行应为空行。

如果存在多个最优操作序列，输出任意一个即可。

### 样例

#### 样例输入 1

```text
3
4
1 1
2 2 4
2 3 4
1 8
1
1 7
2
2 1 1
2 1 1
```

#### 样例输出 1

```text
4
3 2 4 1
1
1
0

```

---

## 题解

### 核心思路

记总成员数为 $K = \sum_{i=1}^n k_i$，将每个出题组内的成员实力按升序排列：$a_{i,1} \le a_{i,2} \le \dots \le a_{i,k_i}$。任意时刻每组留下的必然是某个后缀，记其影响力为 $s_i$，总影响力 $S = \sum s_i$。称状态是**平衡的**当且仅当 $2 \max_i s_i \le S$。

1. **初始预处理**：若初始状态不平衡，存在唯一占优组 $d$ 满足 $2 s_d > S$，第一步必选 $d$。先尝试对 $d$ 执行一次解雇：若仍不平衡则答案为 $0$；若全空则答案即为这 $1$ 步；否则将 $d$ 置于操作序列最前，归约到从非空平衡状态 $I$ 出发。
2. **逆向贪心与线性判定**：将合法操作序列倒过来，从平衡后缀态 $F \le I$ 出发，每次将某未满组被删成员中实力最大者 $x_i$ 放回，合法当且仅当 $2 s_i + x_i \le S$。逆向过程具有贪心汇合性：只要某步逆向恢复合法，将其提前不破坏后续合法性，因此 $F$ 可达当且仅当任意合法逆向贪心能恢复至 $I$。
   - 空组首个恢复条件为 $a_{i, k_i} \le S$，按最大实力排序后用单调指针随 $S$ 增大依次激活；
   - 非空未满组若被阻塞（$2 s_i + x_i > S$），因 $s_i \ge x_i$ 有 $s_i > S / 3$，故任意时刻被阻塞的非空未满组至多 $2$ 个！用队列与容量 $\le 2$ 的缓冲区即可在 $O(K)$ 时间内完成单次逆向贪心。
3. **可达性充要条件**：称无法进行任何逆向操作的平衡态 $s < I$ 为**阻塞态**，记 $S^* = \max_{s \text{ 阻塞}} \sum s_j$（无阻塞态则 $S^* = 0$），$M_{\min}$ 为所有可达态中 $\max_i A_i$ 的最小值。可证：非空平衡后缀态 $F \le I$ 可达 $\iff \sum F_j > S^* \iff \max F_j \ge M_{\min}$。
4. **二分求 $M_{\min}$ 与 $S^*$**：利用夹逼性质（若 $A$ 可达且 $A \le B \le I$ 平衡，则 $B$ 可达），对给定阈值 $M$，先每组二分取不超过 $M$ 的最长后缀，再用主/副大根堆反复缩减占优组直至平衡（总和每经过两组至少减半，缩减耗时 $O(K \log\log(KA))$），最后用 $O(K)$ 逆向贪心判定是否可达。在全部至多 $K$ 个非零后缀和中二分即得 $M_{\min}$；对 $M_{\min} - 1$ 缩减后运行一次逆向贪心，其停下的阻塞态之和即为 $S^*$。
5. **扫描线 + 权值线段树构造最优终态**：最大化删除数等价于最小化保留数。对每个非零后缀和 $M \ge M_{\min}$，在各组不超过 $M$ 的最长后缀并集 $\mathcal{P}(M)$ 中，贪心选最大的若干元素使总和 $\ge \operatorname{target}(M) = \max(2M, S^* + 1)$，所需最少元素个数 $f(M)$ 的最小值即为最优保留人数。将所有元素按所在后缀和升序扫描并插入权值线段树，对每个 $M$ 在线段树上二分即可 $O(\log K)$ 求出 $f(M)$。取最优 $(M^*, v^*)$ 构造终态 $F^*$，再做一次 $O(K)$ 逆向贪心并翻转序列即得答案。

### 复杂度分析
- **时间复杂度**：$O(\sum K \log K \log\log(KA))$，其中 $K = \sum k_i, A = \max a_{i,j}$。
- **空间复杂度**：$O(K)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct SegTree {
    int n;
    vector<int> cnt;
    vector<long long> sum;
    SegTree(int n = 0) : n(n), cnt(4 * n + 5, 0), sum(4 * n + 5, 0) {}
    void add(int u, int l, int r, int pos, long long val) {
        cnt[u] += 1;
        sum[u] += val;
        if (l == r) return;
        int mid = (l + r) >> 1;
        if (pos <= mid) add(u << 1, l, mid, pos, val);
        else add(u << 1 | 1, mid + 1, r, pos, val);
    }
    // 找最大的阈值下标 v，使 >= v 的元素和 >= target，返回 {最少元素数, v, 需选 v 的个数}
    tuple<int, int, int> query(long long target, const vector<long long>& vals) {
        if (sum[1] < target) return {INT_MAX, -1, 0};
        int u = 1, l = 0, r = n - 1;
        long long need = target;
        int taken = 0;
        while (l < r) {
            int mid = (l + r) >> 1;
            if (sum[u << 1 | 1] >= need) {
                u = u << 1 | 1;
                l = mid + 1;
            } else {
                need -= sum[u << 1 | 1];
                taken += cnt[u << 1 | 1];
                u = u << 1;
                r = mid;
            }
        }
        long long v = vals[l];
        int need_v = (int)((need + v - 1) / v);
        return {taken + need_v, l, need_v};
    }
};

void solve() {
    int n;
    cin >> n;
    vector<vector<long long>> a(n);
    long long init_S = 0;
    vector<long long> init_s(n, 0);
    for (int i = 0; i < n; ++i) {
        int k;
        cin >> k;
        a[i].resize(k);
        for (int j = 0; j < k; ++j) {
            cin >> a[i][j];
            init_s[i] += a[i][j];
        }
        sort(a[i].begin(), a[i].end());
        init_S += init_s[i];
    }

    int first_op = -1;
    int dom = -1;
    for (int i = 0; i < n; ++i) {
        if (2 * init_s[i] > init_S) {
            dom = i;
            break;
        }
    }
    if (dom != -1) {
        long long x = a[dom].front();
        init_s[dom] -= x;
        init_S -= x;
        a[dom].erase(a[dom].begin());
        if (2 * init_s[dom] > init_S) {
            cout << 0 << "\n\n";
            return;
        }
        first_op = dom;
        if (init_S == 0) {
            cout << 1 << "\n" << (first_op + 1) << "\n";
            return;
        }
    }

    // 预处理后缀和 suf[i][len] = 组 i 长度为 len 的后缀和
    vector<vector<long long>> suf(n);
    vector<long long> all_suf, vals;
    vector<int> non_empty_groups;
    int K = 0;
    for (int i = 0; i < n; ++i) {
        int k = (int)a[i].size();
        K += k;
        suf[i].assign(k + 1, 0);
        for (int len = 1; len <= k; ++len) {
            suf[i][len] = suf[i][len - 1] + a[i][k - len];
            all_suf.push_back(suf[i][len]);
            vals.push_back(a[i][k - len]);
        }
        if (k > 0) non_empty_groups.push_back(i);
    }
    sort(all_suf.begin(), all_suf.end());
    all_suf.erase(unique(all_suf.begin(), all_suf.end()), all_suf.end());
    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());

    sort(non_empty_groups.begin(), non_empty_groups.end(), [&](int i, int j) {
        return a[i].back() < a[j].back();
    });

    // O(K) 逆向贪心，返回 {是否可达 I, 最终总和}
    auto rev_greedy = [&](vector<int> len, vector<int>* ops) -> pair<bool, long long> {
        vector<long long> s(n, 0);
        long long S = 0;
        queue<int> q;
        vector<int> in_q(n, 0);
        for (int i = 0; i < n; ++i) {
            s[i] = suf[i][len[i]];
            S += s[i];
            if (len[i] > 0 && len[i] < (int)a[i].size()) {
                q.push(i);
                in_q[i] = 1;
            }
        }
        vector<int> blocked;
        int ptr = 0;
        auto wake = [&]() {
            while (ptr < (int)non_empty_groups.size()) {
                int g = non_empty_groups[ptr];
                if (len[g] > 0) {
                    ++ptr;
                    continue;
                }
                if (a[g].back() <= S) {
                    ++ptr;
                    len[g] = 1;
                    s[g] = a[g].back();
                    S += s[g];
                    if (ops) ops->push_back(g);
                    if (len[g] < (int)a[g].size() && !in_q[g]) {
                        q.push(g);
                        in_q[g] = 1;
                    }
                } else {
                    break;
                }
            }
            vector<int> nb;
            for (int g : blocked) {
                int k = (int)a[g].size();
                long long x = a[g][k - len[g] - 1];
                if (2 * s[g] + x <= S) {
                    if (!in_q[g]) {
                        q.push(g);
                        in_q[g] = 1;
                    }
                } else {
                    nb.push_back(g);
                }
            }
            blocked.swap(nb);
        };

        wake();
        while (!q.empty()) {
            int g = q.front();
            q.pop();
            in_q[g] = 0;
            int k = (int)a[g].size();
            bool grew = false;
            while (len[g] < k) {
                long long x = a[g][k - len[g] - 1];
                if (2 * s[g] + x <= S) {
                    s[g] += x;
                    S += x;
                    len[g]++;
                    grew = true;
                    if (ops) ops->push_back(g);
                } else {
                    break;
                }
            }
            if (len[g] < k) blocked.push_back(g);
            if (grew) wake();
        }
        return {S == init_S, S};
    };

    // 给定阈值 M，求满足 max <= M 的分量最大平衡后缀态
    auto get_max_balanced = [&](long long M) -> pair<bool, vector<int>> {
        vector<int> len(n, 0);
        vector<long long> s(n, 0);
        long long S = 0;
        int mx_id = 0;
        for (int i = 0; i < n; ++i) {
            int p = (int)(upper_bound(suf[i].begin(), suf[i].end(), M) - suf[i].begin()) - 1;
            len[i] = p;
            s[i] = suf[i][p];
            S += s[i];
            if (s[i] > s[mx_id]) mx_id = i;
        }
        if (S == 0) return {false, {}};
        if (2 * s[mx_id] <= S) return {true, len};

        vector<pair<long long, int>> items;
        items.reserve(n);
        for (int i = 0; i < n; ++i) items.push_back({s[i], i});
        priority_queue<pair<long long, int>> main_pq(items.begin(), items.end());
        priority_queue<pair<long long, int>> sub_pq;
        vector<char> in_sub(n, 0);

        while (S > 0) {
            while (!main_pq.empty()) {
                auto [val, id] = main_pq.top();
                if (in_sub[id]) {
                    main_pq.pop();
                    continue;
                }
                if (2 * val > S) {
                    main_pq.pop();
                    in_sub[id] = 1;
                    sub_pq.push({s[id], id});
                } else {
                    break;
                }
            }
            if (sub_pq.empty() || 2 * sub_pq.top().first <= S) break;
            auto [val, id] = sub_pq.top();
            sub_pq.pop();
            if (val != s[id]) continue;
            long long other = S - s[id];
            while (len[id] > 0 && s[id] > other) {
                int k = (int)a[id].size();
                long long rem = a[id][k - len[id]];
                s[id] -= rem;
                S -= rem;
                len[id]--;
            }
            if (s[id] > 0) sub_pq.push({s[id], id});
        }
        return {S > 0, len};
    };

    // 二分求 M_min
    int lo = 0, hi = (int)all_suf.size() - 1, best_idx = hi;
    while (lo <= hi) {
        int mid = (lo + hi) >> 1;
        auto [ok, len] = get_max_balanced(all_suf[mid]);
        if (ok && rev_greedy(len, nullptr).first) {
            best_idx = mid;
            hi = mid - 1;
        } else {
            lo = mid + 1;
        }
    }
    long long M_min = all_suf[best_idx];

    // 求 S*
    long long S_star = 0;
    if (best_idx > 0) {
        auto [ok, len] = get_max_balanced(M_min - 1);
        if (ok) {
            S_star = rev_greedy(len, nullptr).second;
        }
    }

    // 扫描线 + 权值线段树求最优 (M*, v*)
    struct Elem {
        long long suf_val;
        int val_id;
        long long val;
    };
    vector<Elem> elems;
    elems.reserve(K);
    for (int i = 0; i < n; ++i) {
        int k = (int)a[i].size();
        for (int len = 1; len <= k; ++len) {
            long long v = a[i][k - len];
            int vid = (int)(lower_bound(vals.begin(), vals.end(), v) - vals.begin());
            elems.push_back({suf[i][len], vid, v});
        }
    }
    sort(elems.begin(), elems.end(), [](const Elem& x, const Elem& y) {
        return x.suf_val < y.suf_val;
    });

    SegTree seg((int)vals.size());
    int best_keep = INT_MAX, best_v_id = -1, best_need_v = 0;
    long long best_M = -1;
    int e_ptr = 0;
    for (long long M : all_suf) {
        while (e_ptr < (int)elems.size() && elems[e_ptr].suf_val <= M) {
            seg.add(1, 0, (int)vals.size() - 1, elems[e_ptr].val_id, elems[e_ptr].val);
            ++e_ptr;
        }
        if (M < M_min) continue;
        long long target = max(2 * M, S_star + 1);
        auto [keep, vid, need_v] = seg.query(target, vals);
        if (keep < best_keep) {
            best_keep = keep;
            best_M = M;
            best_v_id = vid;
            best_need_v = need_v;
        }
    }

    // 构造最优终态 F*
    long long v_star = vals[best_v_id];
    vector<int> final_len(n, 0);
    int rem_v = best_need_v;
    for (int i = 0; i < n; ++i) {
        int p = (int)(upper_bound(suf[i].begin(), suf[i].end(), best_M) - suf[i].begin()) - 1;
        int k = (int)a[i].size();
        int gt = 0;
        while (gt < p && a[i][k - 1 - gt] > v_star) ++gt;
        final_len[i] = gt;
    }
    for (int i = 0; i < n && rem_v > 0; ++i) {
        int p = (int)(upper_bound(suf[i].begin(), suf[i].end(), best_M) - suf[i].begin()) - 1;
        int k = (int)a[i].size();
        while (final_len[i] < p && rem_v > 0 && a[i][k - 1 - final_len[i]] == v_star) {
            final_len[i]++;
            rem_v--;
        }
    }

    vector<int> ops;
    rev_greedy(final_len, &ops);
    reverse(ops.begin(), ops.end());
    if (first_op != -1) ops.insert(ops.begin(), first_op);

    cout << ops.size() << '\n';
    for (int i = 0; i < (int)ops.size(); ++i) {
        if (i) cout << ' ';
        cout << (ops[i] + 1);
    }
    cout << '\n';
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


