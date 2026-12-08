---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-B"
tier: "silver"
topic: "势能线段树/位运算"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-B. Barkley III

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥈 银牌题
- **核心考点**：势能线段树/位运算

---

### 题目描述

Pigeland 有 $n$ 只小猪。它们都非常擅长算法竞赛，其中第 $i$ 只小猪的 rating 为 $a_i$。如果 $k$ 只小猪 $p_1, p_2, \cdots, p_k$ 组成一支队伍，那么这支队伍的 rating 为 $a_{p_1} \mathbin{\&} a_{p_2} \mathbin{\&} a_{p_3} \mathbin{\&} \cdots \mathbin{\&} a_{p_k}$，其中 $\&$ 表示按位与（bitwise AND）运算。

接下来将举办若干场程序设计竞赛。Pigeland 每场比赛恰好可以派出一支队伍参赛。对于第 $i$ 场比赛，只有编号在 $l_i$ 到 $r_i$ 之间（含两端）的小猪有时间参赛。不幸的是，由于经费短缺，必须从编号在 $l_i$ 到 $r_i$ 之间的小猪中**恰好移除一只**，而区间内其余所有小猪都将参加比赛。Pigeland 的教练 Pig-head 需要合理选择不参赛的那一只小猪，以使队伍的 rating 最大化。

然而，通过训练和参加比赛，小猪们的 rating 可能会发生变化。作为 Pig-head 最好的朋友，你的任务是维护小猪们的 rating，并处理以下三种类型的共 $q$ 个事件：

- `1 l r x`：Pig-head 将编号在 $l$ 到 $r$ 之间（含两端）的每只小猪的 rating 与 $x$ 进行按位与运算。更正式地，对于所有 $l \le i \le r$，令 $a_i \leftarrow a_i \mathbin{\&} x$。
- `2 s x`：Pig-head 将第 $s$ 只小猪的 rating 修改为 $x$。
- `3 l r`：Pig-head 询问从编号在 $l$ 到 $r$ 之间（含两端）的小猪中恰好移除一只后，剩余小猪组成的队伍所能达到的最大 rating。

### 输入格式

每个测试文件仅包含一组测试数据。

- 第一行包含两个整数 $n$ 和 $q$（$2 \le n \le 10^6$，$1 \le q \le 10^6$），分别表示小猪的数量和事件的数量。
- 第二行包含 $n$ 个整数 $a_1, a_2, \cdots, a_n$（$0 \le a_i < 2^{63}$），其中 $a_i$ 表示第 $i$ 只小猪的初始 rating。
- 接下来 $q$ 行，第 $i$ 行首先包含一个整数 $op_i$（$op_i \in \{1, 2, 3\}$），表示第 $i$ 个事件的类型：
  - 若 $op_i = 1$，接下来是三个整数 $l, r, x$（$1 \le l \le r \le n$，$0 \le x < 2^{63}$）；
  - 若 $op_i = 2$，接下来是两个整数 $s, x$（$1 \le s \le n$，$0 \le x < 2^{63}$）；
  - 若 $op_i = 3$，接下来是两个整数 $l, r$（$1 \le l < r \le n$）。

### 输出格式

对于每个第三类事件，输出一行一个整数，表示队伍所能达到的最大 rating。

### 样例

#### 输入

```
5 9
7 7 7 6 7
3 1 5
2 1 3
3 1 5
3 1 3
1 1 2 3
3 1 3
2 2 8
3 1 3
3 1 2
```

#### 输出

```
7
6
7
3
3
8
```

---

## 题解

### 核心思路

本题要求支持区间按位与、单点修改，以及查询区间 $[l, r]$ 恰好移除一个元素后的最大按位与。

1. **线段树维护的信息**：
   对线段树的每个节点维护三个 64 位无符号整数：
   - `and_all`：区间内所有元素的按位与（全为 $1$ 的位集合）；
   - `or_all`：区间内所有元素的按位或（至少有一个 $1$ 的位集合）；
   - `one_zero`：区间内**恰好有一个元素为 $0$、其余全为 $1$** 的位集合。

   合并左右儿子 $L, R$ 时：
   - `and_all = L.and_all & R.and_all`
   - `or_all = L.or_all | R.or_all`
   - `one_zero = (L.one_zero & R.and_all) | (L.and_all & R.one_zero)`

2. **势能线段树处理区间按位与**：
   对于操作 `1 l r x`：
   - 若 `(or_all & x) == or_all`，说明 `x` 中为 $0$ 的位在当前区间已经全为 $0$，直接跳过；
   - 若 `((~x) & (or_all ^ and_all)) == 0`，说明 `x` 要清零的那些位在当前区间内要么全为 $0$、要么全为 $1$，即区间内所有元素被清零的位完全一致！此时可直接打懒标记 `tag &= x`，并将 `and_all &= x`、`or_all &= x`、`one_zero &= x` 后返回；
   - 否则继续递归左右儿子。每次无法打标记而继续递归时，势能 $\Phi = \sum \operatorname{popcount}(\text{or\_all} \oplus \text{and\_all})$ 至少减少 $1$，保证了均摊复杂度。

3. **回答询问（操作 3）**：
   先查询区间 $[l, r]$ 合并后的 `(and_all, one_zero)`：
   - 移除某个元素 $p \in [l, r]$ 后，能让结果比 `and_all` 多出来的位只能来自 `one_zero`（且 $a_p$ 在这些位上为 $0$）。
   - 若 `one_zero == 0`，移除任何元素都无法让任何一位从 $0$ 变 $1$，答案即为 `and_all`。
   - 否则，贪心地优先让 `one_zero` 的**最高位** $b$ 变为 $1$。在区间 $[l, r]$ 内，第 $b$ 位为 $0$ 的元素**恰好只有一个**！我们在线段树上二分（在 $[l, r]$ 中往 `(and_all >> b & 1) == 0` 的子区间走），即可在 $O(\log n)$ 时间内唯一确定该元素的位置 $p$。
   - 最终答案即为区间 $[l, p - 1]$ 与 $[p + 1, r]$ 的 `and_all` 的按位与。

### 复杂度分析
- **时间复杂度**：$O((n + q) \log n \log V)$（实际运行常数极小），其中 $V = 2^{63}$；单次查询为 $O(\log n)$。
- **空间复杂度**：$O(n)$，线段树开 $4n$ 个节点。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using u64 = unsigned long long;
constexpr u64 ALL = ~0ULL;

struct Node {
    u64 and_all, or_all, one_zero, tag;
};

constexpr int MAXN = 1000005;
Node tr[MAXN << 2];
u64 a[MAXN];

inline void pull(int u) {
    int lc = u << 1, rc = u << 1 | 1;
    tr[u].and_all = tr[lc].and_all & tr[rc].and_all;
    tr[u].or_all = tr[lc].or_all | tr[rc].or_all;
    tr[u].one_zero = (tr[lc].one_zero & tr[rc].and_all) | (tr[lc].and_all & tr[rc].one_zero);
}

inline void apply_and(int u, u64 x) {
    tr[u].and_all &= x;
    tr[u].or_all &= x;
    tr[u].one_zero &= x;
    tr[u].tag &= x;
}

inline void push(int u) {
    if (tr[u].tag != ALL) {
        apply_and(u << 1, tr[u].tag);
        apply_and(u << 1 | 1, tr[u].tag);
        tr[u].tag = ALL;
    }
}

void build(int u, int l, int r) {
    tr[u].tag = ALL;
    if (l == r) {
        tr[u].and_all = tr[u].or_all = a[l];
        tr[u].one_zero = ~a[l];
        return;
    }
    int mid = (l + r) >> 1;
    build(u << 1, l, mid);
    build(u << 1 | 1, mid + 1, r);
    pull(u);
}

void range_and(int u, int l, int r, int ql, int qr, u64 x) {
    if ((tr[u].or_all & x) == tr[u].or_all) return;
    if (ql <= l && r <= qr && ((~x) & (tr[u].or_all ^ tr[u].and_all)) == 0) {
        apply_and(u, x);
        return;
    }
    push(u);
    int mid = (l + r) >> 1;
    if (ql <= mid) range_and(u << 1, l, mid, ql, qr, x);
    if (qr > mid) range_and(u << 1 | 1, mid + 1, r, ql, qr, x);
    pull(u);
}

void point_set(int u, int l, int r, int pos, u64 x) {
    if (l == r) {
        tr[u].and_all = tr[u].or_all = x;
        tr[u].one_zero = ~x;
        tr[u].tag = ALL;
        return;
    }
    push(u);
    int mid = (l + r) >> 1;
    if (pos <= mid) point_set(u << 1, l, mid, pos, x);
    else point_set(u << 1 | 1, mid + 1, r, pos, x);
    pull(u);
}

struct Info {
    u64 and_all, one_zero;
};

inline Info merge_info(const Info& L, const Info& R) {
    return {L.and_all & R.and_all, (L.one_zero & R.and_all) | (L.and_all & R.one_zero)};
}

Info query_info(int u, int l, int r, int ql, int qr) {
    if (ql <= l && r <= qr) return {tr[u].and_all, tr[u].one_zero};
    push(u);
    int mid = (l + r) >> 1;
    if (qr <= mid) return query_info(u << 1, l, mid, ql, qr);
    if (ql > mid) return query_info(u << 1 | 1, mid + 1, r, ql, qr);
    return merge_info(query_info(u << 1, l, mid, ql, qr),
                      query_info(u << 1 | 1, mid + 1, r, ql, qr));
}

u64 query_and(int u, int l, int r, int ql, int qr) {
    if (ql > qr) return ALL;
    if (ql <= l && r <= qr) return tr[u].and_all;
    push(u);
    int mid = (l + r) >> 1;
    u64 res = ALL;
    if (ql <= mid) res &= query_and(u << 1, l, mid, ql, qr);
    if (qr > mid) res &= query_and(u << 1 | 1, mid + 1, r, ql, qr);
    return res;
}

int find_zero(int u, int l, int r, int ql, int qr, int bit) {
    if ((tr[u].and_all >> bit) & 1ULL) return -1;
    if (l == r) return l;
    push(u);
    int mid = (l + r) >> 1;
    if (ql <= mid) {
        int res = find_zero(u << 1, l, mid, ql, qr, bit);
        if (res != -1) return res;
    }
    if (qr > mid) {
        return find_zero(u << 1 | 1, mid + 1, r, ql, qr, bit);
    }
    return -1;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n, q;
    cin >> n >> q;
    for (int i = 1; i <= n; i++) cin >> a[i];
    build(1, 1, n);

    while (q--) {
        int op;
        cin >> op;
        if (op == 1) {
            int l, r;
            u64 x;
            cin >> l >> r >> x;
            range_and(1, 1, n, l, r, x);
        } else if (op == 2) {
            int s;
            u64 x;
            cin >> s >> x;
            point_set(1, 1, n, s, x);
        } else {
            int l, r;
            cin >> l >> r;
            Info info = query_info(1, 1, n, l, r);
            if (info.one_zero == 0) {
                cout << info.and_all << "\n";
            } else {
                int bit = 63 - __builtin_clzll(info.one_zero);
                int p = find_zero(1, 1, n, l, r, bit);
                u64 ans = query_and(1, 1, n, l, p - 1) & query_and(1, 1, n, p + 1, r);
                cout << ans << "\n";
            }
        }
    }
    return 0;
}
```


