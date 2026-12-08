---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-A"
tier: "gold"
topic: "贪心/线段树"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-A. Azalea Garden / 杜鹃花园

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥇 金牌题
- **核心考点**：贪心/线段树

---

- **时间限制**：3 秒
- **内存限制**：512 MB

### 题意

在一座宁静的杜鹃花园中，出现了 $n$ 只危险的生物。每只生物都有各自的攻击力与防御力。初始时，第 $i$ 只生物（$1 \le i \le n$）的攻击力为 $a_i$，防御力为 $b_i$。

作为杜鹃花园的守护者，你可以在脑海中想象一场它们之间的战争。一场战争由若干次（可能为 $0$ 次）战斗组成。在每次想象的战斗中，你选择两只存活的生物 $i$ 和 $j$（$1 \le i, j \le n, i \ne j$）：

- 如果生物 $i$ 的攻击力大于或等于生物 $j$ 的防御力（即 $a_i \ge b_j$），那么 $i$ 可以在战斗中击败 $j$，$j$ 将被视为淘汰；
- 否则，什么也不会发生。

注意，这些战争只是想象出来的：在一场战争中被淘汰的生物不能参与同一场战争中后续的战斗，但在下一场战争开始时它会恢复活力，因此可以参与后续战争中的战斗。

这些生物非常不稳定，会随时间发生变异。给定 $q$ 次变异。每次变异后，某只生物的属性会发生变化。具体地，在第 $i$ 次变异中，第 $v_i$ 只生物的攻击力更新为 $x_i$，防御力更新为 $y_i$。注意变异是持久的：在第 $i$ 次变异之后，前 $i - 1$ 次变异的影响都会累积保留。

由于每只剩余的生物都会对花朵构成持续威胁，你希望求出在最优的想象战争战斗序列之后，最少能剩下多少只生物。你需要分别回答所有变异开始之前以及每次变异之后的答案。

### 输入格式

第一行包含两个整数 $n$ 和 $q$（$1 \le n \le 4 \cdot 10^5$，$0 \le q \le 4 \cdot 10^5$），分别表示生物数量和变异次数。

接下来 $n$ 行描述所有生物。第 $i$ 行包含两个整数 $a_i$ 和 $b_i$（$1 \le a_i, b_i \le 10^9$），分别表示第 $i$ 只生物的初始攻击力和防御力。

接下来 $q$ 行描述所有变异。第 $i$ 行包含三个整数 $v_i, x_i, y_i$（$1 \le v_i \le n$，$1 \le x_i, y_i \le 10^9$），表示第 $v_i$ 只生物的新攻击力为 $x_i$，新防御力为 $y_i$。

### 输出格式

输出 $q + 1$ 行，每行一个整数，依次表示所有变异前以及每次变异后的答案。

### 样例

#### 输入
```text
3 1
1 1
2 2
3 3
2 2 4
```

#### 输出
```text
1
2
```

### 样例解释

在样例中，变异开始前，第 $3$ 只生物可以击败第 $1$ 只和第 $2$ 只生物。显然这是最优的想象战斗序列，因此答案为 $1$。

第一次变异结束后，第 $2$ 只生物的攻击力变为 $2$，防御力变为 $4$。此时第 $3$ 只生物只能击败第 $1$ 只生物，剩下 $2$ 只生物。可以证明不存在更优的方案，因此答案为 $2$。

---

## 题解

### 核心思路

首先分析静态问题：给定 $n$ 只生物 $(a_i, b_i)$，最少能剩下多少只生物？

设全局最大攻击力为 $A = \max_{1 \le i \le n} a_i$，并记集合
$$S = \{i \mid b_i > A\}$$
为所有防御力严格大于最大攻击力的生物集合。显然，$S$ 中的任何生物都不可能被任何生物淘汰，它们一定会存活下来。

分两种情况讨论：
1. **$S = \emptyset$**：此时所有生物的防御力都不超过 $A$。任取一只攻击力为 $A$ 的生物 $u$，让 $u$ 依次淘汰其余所有 $n - 1$ 只生物，最终只剩 $u$ 自己，因此答案为 $1$。
2. **$S \ne \emptyset$**：
   - 取一只攻击力为 $A$ 的生物 $u$。若 $u \in S$，则 $u$ 可直接淘汰所有不在 $S$ 中的生物，最终只剩 $S$，答案为 $|S|$；
   - 若 $u \notin S$，则 $u$ 至少可以淘汰所有不在 $S \cup \{u\}$ 中的生物，最终最多剩下 $|S| + 1$ 只生物。因此当 $S \ne \emptyset$ 时，答案**只能是 $|S|$ 或 $|S| + 1$**。

接下来判断答案何时为 $|S|$（即能否将 $T = V \setminus S$ 中的所有生物全部淘汰，最终只剩 $S$）。
将淘汰过程倒过来看（从最终存活集合 $S$ 开始不断“复活”被淘汰的生物）：
- 初始存活集合为 $S$，当前可用的最大攻击力为 $cur = M_S = \max_{i \in S} a_i$；
- 每一步可以复活任意一只满足 $b_j \le cur$ 的生物 $j \in T$，并将其攻击力并入当前最大值：$cur \leftarrow \max(cur, a_j)$；
- 当且仅当 $cur$ 能够一路增长并达到 $A$ 时，剩余所有 $T$ 中的生物（均满足 $b_j \le A$）都能被复活，也就是 $T$ 可以被全部淘汰。

进一步刻画“$cur$ 无法从 $M_S$ 增长到 $A$”的充要条件：
- 过程会在某个值 $x \in [M_S, A)$ 处卡住，当且仅当不存在任何生物 $i$ 满足 $b_i \le x < a_i$。
- 若把每只满足 $b_i < a_i$ 的生物视作一个半开区间 $[b_i, a_i)$，则答案为 $|S|$ **当且仅当**区间 $[M_S, A)$ 被所有 $[b_i, a_i)$ 的并集完全覆盖（特别地，若 $M_S = A$，区间为空，直接为 $|S|$）；否则答案为 $|S| + 1$。

为了支持 $q$ 次单点修改 $(v_i, x_i, y_i)$，我们将所有出现过的 $a_i, b_i, x_i, y_i$ 离线离散化（设离散化后值域为 $[1, m]$），维护以下信息：
1. **全局最大攻击力 $A$**：使用 `std::multiset` 维护。
2. **权值线段树（按 $b_i$ 建树）**：每个叶节点 $p$ 维护防御力等于 $p$ 的生物数量，以及这些生物攻击力的最大值（叶节点内可用 `std::multiset` 维护）。每次查询区间 $[A + 1, m]$ 即可在 $O(\log m)$ 内得到 $|S|$ 和 $M_S$。
3. **区间覆盖线段树**：在离散化后的基本区间 $[1, m - 1]$ 上建线段树，支持区间加减 $+1/-1$ 与区间最小值查询。每只满足 $b_i < a_i$ 的生物对应区间 $[b_i, a_i - 1]$ 上 $+1$。查询 $[M_S, A - 1]$ 的区间最小值是否 $> 0$ 即可判断是否被完全覆盖。

### 复杂度分析
- **时间复杂度**：$O((n + q) \log(n + q))$，离散化及每次修改、查询均为 $O(\log(n + q))$。
- **空间复杂度**：$O(n + q)$，用于存储离散化数组及两棵线段树。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXM = 1600005;

struct CoverSeg {
    int mn[MAXM * 4], tag[MAXM * 4];
    void apply(int p, int v) {
        mn[p] += v;
        tag[p] += v;
    }
    void pushdown(int p) {
        if (tag[p]) {
            apply(p << 1, tag[p]);
            apply(p << 1 | 1, tag[p]);
            tag[p] = 0;
        }
    }
    void update(int p, int l, int r, int ql, int qr, int v) {
        if (ql <= l && r <= qr) {
            apply(p, v);
            return;
        }
        pushdown(p);
        int mid = (l + r) >> 1;
        if (ql <= mid) update(p << 1, l, mid, ql, qr, v);
        if (qr > mid) update(p << 1 | 1, mid + 1, r, ql, qr, v);
        mn[p] = min(mn[p << 1], mn[p << 1 | 1]);
    }
    int query(int p, int l, int r, int ql, int qr) {
        if (ql <= l && r <= qr) return mn[p];
        pushdown(p);
        int mid = (l + r) >> 1, res = 1e9;
        if (ql <= mid) res = min(res, query(p << 1, l, mid, ql, qr));
        if (qr > mid) res = min(res, query(p << 1 | 1, mid + 1, r, ql, qr));
        return res;
    }
} cov;

struct ValSeg {
    int cnt[MAXM * 4], mx[MAXM * 4];
    multiset<int> S[MAXM];
    void modify(int p, int l, int r, int pos, int val, int op) {
        if (l == r) {
            if (op == 1) {
                S[pos].insert(val);
                cnt[p]++;
            } else {
                S[pos].erase(S[pos].find(val));
                cnt[p]--;
            }
            mx[p] = S[pos].empty() ? 0 : *S[pos].rbegin();
            return;
        }
        int mid = (l + r) >> 1;
        if (pos <= mid) modify(p << 1, l, mid, pos, val, op);
        else modify(p << 1 | 1, mid + 1, r, pos, val, op);
        cnt[p] = cnt[p << 1] + cnt[p << 1 | 1];
        mx[p] = max(mx[p << 1], mx[p << 1 | 1]);
    }
    pair<int, int> query(int p, int l, int r, int ql, int qr) {
        if (ql > qr) return {0, 0};
        if (ql <= l && r <= qr) return {cnt[p], mx[p]};
        int mid = (l + r) >> 1;
        pair<int, int> res = {0, 0};
        if (ql <= mid) {
            auto t = query(p << 1, l, mid, ql, qr);
            res.first += t.first;
            res.second = max(res.second, t.second);
        }
        if (qr > mid) {
            auto t = query(p << 1 | 1, mid + 1, r, ql, qr);
            res.first += t.first;
            res.second = max(res.second, t.second);
        }
        return res;
    }
} valSeg;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;
    vector<int> a(n + 1), b(n + 1);
    vector<int> coords;
    coords.reserve(2 * (n + q));
    for (int i = 1; i <= n; i++) {
        cin >> a[i] >> b[i];
        coords.push_back(a[i]);
        coords.push_back(b[i]);
    }
    vector<tuple<int, int, int>> ops(q);
    for (int i = 0; i < q; i++) {
        int v, x, y;
        cin >> v >> x >> y;
        ops[i] = {v, x, y};
        coords.push_back(x);
        coords.push_back(y);
    }
    sort(coords.begin(), coords.end());
    coords.erase(unique(coords.begin(), coords.end()), coords.end());
    int m = (int)coords.size();
    auto getId = [&](int x) {
        return (int)(lower_bound(coords.begin(), coords.end(), x) - coords.begin()) + 1;
    };

    multiset<int> allA;
    auto addItem = [&](int ai, int bi) {
        allA.insert(ai);
        valSeg.modify(1, 1, m, bi, ai, 1);
        if (bi < ai) cov.update(1, 1, m, bi, ai - 1, 1);
    };
    auto delItem = [&](int ai, int bi) {
        allA.erase(allA.find(ai));
        valSeg.modify(1, 1, m, bi, ai, -1);
        if (bi < ai) cov.update(1, 1, m, bi, ai - 1, -1);
    };

    for (int i = 1; i <= n; i++) {
        a[i] = getId(a[i]);
        b[i] = getId(b[i]);
        addItem(a[i], b[i]);
    }

    auto solve = [&]() -> int {
        int A = *allA.rbegin();
        auto [sz, ms] = valSeg.query(1, 1, m, A + 1, m);
        if (sz == 0) return 1;
        if (ms >= A) return sz;
        return cov.query(1, 1, m, ms, A - 1) > 0 ? sz : sz + 1;
    };

    cout << solve() << '\n';
    for (auto &[v, x, y] : ops) {
        delItem(a[v], b[v]);
        a[v] = getId(x);
        b[v] = getId(y);
        addItem(a[v], b[v]);
        cout << solve() << '\n';
    }
    return 0;
}
```
