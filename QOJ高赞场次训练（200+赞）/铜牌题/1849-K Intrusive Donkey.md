---
contest: "3rd UCup S18: SEERC (+251)"
qoj_id: "1849-K"
tier: "bronze"
topic: "线段树/模拟"
url: "https://qoj.ac/contest/1849"
status: "todo"
---

# 1849-K. Intrusive Donkey

- **来源**：3rd UCup S18: SEERC (+251)（[QOJ 原题场次](https://qoj.ac/contest/1849)）
- **分级**：🥉 铜牌题
- **核心考点**：线段树/模拟

---

- **时间限制**：2 秒
- **内存限制**：512 MB

### 题意

在遥远王国，驴子总是说个不停。有时，他觉得自己必须重复之前说过的一段话。他重复的方式很特别：将所选片段中的每个字母都重复一遍（例如，`aabcb` 会变成 `aaaabbccbb`）。给定一个长度为 $n$ 的字符串 $s$ 表示驴子最初的话，接下来会发生两种类型的事件：

- 驴子修改了他的话，重复了其中的某一部分。更具体地说，他选择从位置 $l$ 到位置 $r$ 的子串，并将其中的每个字符都变为两个（例如，如果当前字符串是 `aabc`，驴子重复了位置 $2$ 到 $3$ 的部分，那么结果字符串变为 `aaabbc`）。
- 史莱克记不住话痨驴子说的所有内容，他想知道驴子当前的话中第 $i$ 个字母是什么。

注意，第一种事件会永久改变驴子的话。请帮史莱克应对驴子没完没了的问题，让他保持内心平静！

### 输入格式

第一行包含两个整数 $n$ 和 $q$，分别表示字符串 $s$ 的初始长度和事件的数量。

第二行包含一个由小写英文字母组成的字符串 $s$，表示驴子最初的话。

接下来 $q$ 行，每行描述一个事件：
- `1 l r` — 第一种事件；
- `2 i` — 第二种事件。

### 数据范围

- $1 \le n, q \le 2 \cdot 10^5$；
- $1 \le l \le r \le 10^{18}$；
- $1 \le i \le 10^{18}$；
- 整个过程中字符串的长度不超过 $10^{18}$；
- 所有下标在询问发生时均不超过当前字符串长度 $|s|$。

### 输出格式

对于每个第二种事件，单独输出一行表示答案（对应的字母）。

### 样例

#### 样例 1 输入

```
4 7
abac
2 2
2 3
1 2 3
2 3
2 4
2 5
2 6
```

#### 样例 1 输出

```
b
a
b
a
a
c
```

#### 样例 2 输入

```
5 4
shrek
1 1 2
2 7
1 1 7
2 7
```

#### 样例 2 输出

```
k
h
```

### 样例解释

- 在第一个样例中，驴子的话从 `abac` 变为 `abbaac`。
- 在第二个样例中，驴子的话先从 `shrek` 变为 `sshhrek`，然后再变为 `sssshhhhrreekk`。

---

## 题解

### 核心思路
注意到每次操作只是把区间 $[l, r]$ 内的每个字符各复制一份，**初始字符串 $s$ 中这 $n$ 个字符的相对顺序永远不会改变**。因此，我们可以把当前字符串看作 $n$ 个块，第 $k$ 个块全由字符 $s_k$ 组成，初始长度 $c_k = 1$。

对于两种事件：
1. **查询 `2 i`**：在数组 $c$ 的前缀和中，找到最小的下标 $p$ 使得 $\sum_{k=1}^p c_k \ge i$，答案即为 $s_p$。
2. **修改 `1 l r`**：先分别找到包含位置 $l$ 的块 $p$（以及前缀和 $S_p = \sum_{k=1}^p c_k$）和包含位置 $r$ 的块 $q$（以及前缀和 $S_{q-1} = \sum_{k=1}^{q-1} c_k$）：
   - 若 $p = q$：说明整个 $[l, r]$ 都在第 $p$ 个块内，只需将 $c_p$ 加上 $r - l + 1$。
   - 若 $p < q$：
     - 第 $p$ 个块被覆盖的长度为 $S_p - l + 1$，将 $c_p$ 加上 $S_p - l + 1$；
     - 第 $q$ 个块被覆盖的长度为 $r - S_{q-1}$，将 $c_q$ 加上 $r - S_{q-1}$；
     - 中间所有块 $k \in [p+1, q-1]$ 被完整覆盖，它们的长度 $c_k$ 全部乘以 $2$。

使用一棵维护区间和与区间乘法懒标记的线段树，即可支持：
- **线段树上二分**（$O(\log n)$）：查找第 $i$ 个字符所在的块下标 $p$ 及前缀和 $S_p$；
- **单点加**（$O(\log n)$）：更新边界块 $p, q$；
- **区间乘 $2$**（$O(\log n)$）：更新中间完整覆盖的块 $[p+1, q-1]$。

题目保证整个过程中字符串总长度不超过 $10^{18}$，因此线段树中所有节点维护的 `sum` 以及有效懒标记 `mul` 均不会超过 $10^{18}$，使用 `long long` 不会溢出。

### 复杂度分析
- **时间复杂度**：$O((n + q) \log n)$，每次修改和查询均只需常数次 $O(\log n)$ 的线段树操作。
- **空间复杂度**：$O(n)$，线段树需要 $4n$ 个节点。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct SegTree {
    int n;
    vector<long long> sum, mul;

    SegTree(int n) : n(n), sum(4 * n + 5, 0), mul(4 * n + 5, 1) {
        build(1, 1, n);
    }

    void build(int p, int l, int r) {
        mul[p] = 1;
        if (l == r) {
            sum[p] = 1;
            return;
        }
        int mid = (l + r) >> 1;
        build(p << 1, l, mid);
        build(p << 1 | 1, mid + 1, r);
        sum[p] = sum[p << 1] + sum[p << 1 | 1];
    }

    void apply(int p, long long v) {
        sum[p] *= v;
        mul[p] *= v;
    }

    void push_down(int p) {
        if (mul[p] != 1) {
            apply(p << 1, mul[p]);
            apply(p << 1 | 1, mul[p]);
            mul[p] = 1;
        }
    }

    void add(int p, int l, int r, int pos, long long val) {
        if (l == r) {
            sum[p] += val;
            return;
        }
        push_down(p);
        int mid = (l + r) >> 1;
        if (pos <= mid) add(p << 1, l, mid, pos, val);
        else add(p << 1 | 1, mid + 1, r, pos, val);
        sum[p] = sum[p << 1] + sum[p << 1 | 1];
    }

    void range_double(int p, int l, int r, int ql, int qr) {
        if (ql > qr) return;
        if (ql <= l && r <= qr) {
            apply(p, 2);
            return;
        }
        push_down(p);
        int mid = (l + r) >> 1;
        if (ql <= mid) range_double(p << 1, l, mid, ql, qr);
        if (qr > mid) range_double(p << 1 | 1, mid + 1, r, ql, qr);
        sum[p] = sum[p << 1] + sum[p << 1 | 1];
    }

    // 返回 {块下标 pos, 前缀和 pref[pos - 1], 前缀和 pref[pos]}
    tuple<int, long long, long long> find_kth(int p, int l, int r, long long k, long long pref_before = 0) {
        if (l == r) {
            return {l, pref_before, pref_before + sum[p]};
        }
        push_down(p);
        int mid = (l + r) >> 1;
        if (k <= sum[p << 1]) {
            return find_kth(p << 1, l, mid, k, pref_before);
        } else {
            return find_kth(p << 1 | 1, mid + 1, r, k - sum[p << 1], pref_before + sum[p << 1]);
        }
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    if (!(cin >> n >> q)) return 0;
    string s;
    cin >> s;

    SegTree seg(n);
    while (q--) {
        int type;
        cin >> type;
        if (type == 1) {
            long long l, r;
            cin >> l >> r;
            auto [p, pref_p_prev, pref_p] = seg.find_kth(1, 1, n, l);
            auto [qr, pref_q_prev, pref_q] = seg.find_kth(1, 1, n, r);
            if (p == qr) {
                seg.add(1, 1, n, p, r - l + 1);
            } else {
                long long add_p = pref_p - l + 1;
                long long add_q = r - pref_q_prev;
                seg.add(1, 1, n, p, add_p);
                seg.add(1, 1, n, qr, add_q);
                if (p + 1 <= qr - 1) {
                    seg.range_double(1, 1, n, p + 1, qr - 1);
                }
            }
        } else {
            long long idx;
            cin >> idx;
            auto [p, pref_prev, pref_cur] = seg.find_kth(1, 1, n, idx);
            cout << s[p - 1] << '\n';
        }
    }

    return 0;
}
```


