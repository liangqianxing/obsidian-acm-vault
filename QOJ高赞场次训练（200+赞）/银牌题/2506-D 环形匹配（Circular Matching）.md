---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-D"
tier: "silver"
topic: "前缀和/主席树"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-D. 环形匹配（Circular Matching）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥈 银牌题
- **核心考点**：前缀和/主席树

---

- **时间限制**：3 秒
- **内存限制**：1024 MB

### 题意

设 $U$ 是一个长度为 $2m$ 的字符串，其中恰好包含 $m$ 个 `0` 和 $m$ 个 `1`。我们定义 $f(U)$ 为以下子问题的答案：

> 考虑一个圆周上等距分布的 $2m$ 个点，按顺时针方向编号为 $1$ 到 $2m$。初始时，每个点上放有一个球：若 $U_i = 0$，则点 $i$ 上的球为红色；若 $U_i = 1$，则点 $i$ 上的球为蓝色。你可以进行任意次（包括零次）以下操作：
> - 选择一个球。假设它当前在点 $i$，你可以将其移动到点 $i + 1$ 或点 $i - 1$。
>
> 这里，点 $2m + 1$ 指代点 $1$，点 $0$ 指代点 $2m$。
>
> 你的目标是达到这样一种状态：对于每个点 $i$，该点上红球的数量与蓝球的数量相等。求达到该目标所需的最少操作次数。

现在给定一个长度为 $n$ 的仅由 `0` 和 `1` 构成的字符串 $S$，以及 $q$ 次询问。每次询问给定两个整数 $l$ 和 $r$，令 $T$ 为 $S$ 中第 $l$ 个字符到第 $r$ 个字符（包含两端）构成的子串。保证 $T$ 中 `0` 和 `1` 的数量相等。请你计算 $f(T)$。

### 输入格式

第一行包含两个整数 $n$ 和 $q$（$1 \le n, q \le 2 \times 10^5$）。

第二行包含一个长度为 $n$ 的字符串 $S$，仅由 `0` 和 `1` 组成。

接下来 $q$ 行描述所有询问。第 $i$ 行包含两个整数 $l_i$ 和 $r_i$（$1 \le l_i \le r_i \le n$），表示一次询问。保证 $S$ 中从 $l_i$ 到 $r_i$ 的子串包含相同数量的 `0` 和 `1`。

### 输出格式

对于每次询问，输出一行一个整数，表示答案。

### 样例

#### 样例输入 1
```
10 3
1101000110
2 5
6 9
1 10
```

#### 样例输出 1
```
2
2
7
```

#### 样例输入 2
```
29 10
11000001110001010001100100001
16 21
24 25
6 11
7 12
1 10
14 21
10 11
1 4
14 17
8 21
```

#### 样例输出 2
```
5
1
5
5
13
6
1
2
2
15
```

### 样例解释

以第一个样例的第一次询问为例：$T = \texttt{1010}$，考虑 $U = T$ 的子问题。以下操作序列是最优的：
- 初始时，红球在点 $2$ 和点 $4$，蓝球在点 $1$ 和点 $3$。
- 将点 $3$ 上的蓝球移动到点 $2$。
- 将点 $4$ 上的红球移动到点 $1$。

因此，$f(T) = 2$。

---

## 题解

### 核心思路

首先分析单次子问题 $f(U)$（$|U| = 2m$，恰有 $m$ 个 `0` 和 $m$ 个 `1`）。
将 `0`（红球）视为 $+1$，`1`（蓝球）视为 $-1$，记 $v_i \in \{+1, -1\}$，并定义前缀和 $s_i = \sum_{j=1}^i v_j$（显然 $s_0 = s_{2m} = 0$）。

在最终状态中，每个点上红球数等于蓝球数。考虑环上每条边 $(i, i+1)$ 上“顺时针流过的红球数减去蓝球数”的净流量 $f_i$（其中 $f_{2m}$ 为边 $(2m, 1)$ 的净流量）。由流量守恒，对于每个点 $i$ 必须满足：
$$v_i + f_{i-1} - f_i = 0 \implies f_i = f_{i-1} + v_i$$
递推可得 $f_i = f_{2m} + s_i$（对所有 $1 \le i \le 2m$）。

最少操作次数即为所有边上净流量绝对值之和：
$$f(U) = \min_{c \in \mathbb{Z}} \sum_{i=1}^{2m} |s_i + c|$$
由经典的中位数结论，当 $-c$ 取序列 $\{s_1, s_2, \dots, s_{2m}\}$ 的中位数 $\text{med}$ 时，上式取得最小值 $\sum_{i=1}^{2m} |s_i - \text{med}|$。

现在回到原串 $S$ 的多组区间询问 $[l, r]$：
设 $S$ 的全局前缀和为 $P_i = \sum_{j=1}^i v_j$（$P_0 = 0$）。对于子串 $T = S[l \dots r]$，其前缀和为 $s_k = P_{l + k - 1} - P_{l - 1}$。
将所有元素同时平移常数 $-P_{l-1}$ 并不改变它们到中位数的绝对距离之和！因此：
$$f(S[l \dots r]) = \sum_{i=l}^{r} \big|P_i - \operatorname{med}(P_l, P_{l+1}, \dots, P_r)\big|$$

这是一个标准的静态区间第 $k$ 小与区间和查询问题：
- 使用**主席树**（可持久化权值线段树），对 $P_i \in [-n, n]$ 平移 $+n+1$ 到 $[1, 2n+1]$ 后依次插入。
- 每个节点维护子树内元素个数 `cnt` 与元素值之和 `sum`。
- 对于询问 $[l, r]$，设区间长度为 $len = r - l + 1$，中位数排名为 $k = \lfloor (len + 1) / 2 \rfloor$：
  - 在主席树上二分求出第 $k$ 小的值 $M$，同时累计严格小于 $M$ 的元素个数 $c_L$ 与权值和 $s_L$；
  - 剩余元素个数 $c_R = len - c_L$，权值和 $s_R = \text{total\_sum} - s_L$；
  - 答案即为 $(c_L \cdot M - s_L) + (s_R - c_R \cdot M)$。

### 复杂度分析
- **时间复杂度**：$O((n + q) \log n)$，建树与每次查询均为 $O(\log n)$。
- **空间复杂度**：$O(n \log n)$，主席树节点数约 $20n$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

const int MAXN = 200005;
const int MAXNODE = MAXN * 22;

int rt[MAXN], ls[MAXNODE], rs[MAXNODE], cnt[MAXNODE];
ll sum[MAXNODE];
int tot = 0;

void update(int prev, int &cur, int l, int r, int pos, ll val) {
    cur = ++tot;
    ls[cur] = ls[prev];
    rs[cur] = rs[prev];
    cnt[cur] = cnt[prev] + 1;
    sum[cur] = sum[prev] + val;
    if (l == r) return;
    int mid = (l + r) >> 1;
    if (pos <= mid) update(ls[prev], ls[cur], l, mid, pos, val);
    else update(rs[prev], rs[cur], mid + 1, r, pos, val);
}

// 查询第 k 小的值，并累加严格小于它的元素个数 cL 和元素和 sL
int query(int u, int v, int l, int r, int k, ll &cL, ll &sL) {
    if (l == r) return l;
    int mid = (l + r) >> 1;
    int left_cnt = cnt[ls[v]] - cnt[ls[u]];
    if (k <= left_cnt) {
        return query(ls[u], ls[v], l, mid, k, cL, sL);
    } else {
        cL += left_cnt;
        sL += sum[ls[v]] - sum[ls[u]];
        return query(rs[u], rs[v], mid + 1, r, k - left_cnt, cL, sL);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;
    string S;
    cin >> S;

    int offset = n + 1;
    int V = 2 * n + 1;
    vector<int> P(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        P[i] = P[i - 1] + (S[i - 1] == '0' ? 1 : -1);
        update(rt[i - 1], rt[i], 1, V, P[i] + offset, P[i] + offset);
    }

    while (q--) {
        int l, r;
        cin >> l >> r;
        int len = r - l + 1;
        int k = (len + 1) / 2;
        ll cL = 0, sL = 0;
        ll M = query(rt[l - 1], rt[r], 1, V, k, cL, sL);
        ll total_sum = sum[rt[r]] - sum[rt[l - 1]];
        ll cR = len - cL;
        ll sR = total_sum - sL;
        ll ans = (cL * M - sL) + (sR - cR * M);
        cout << ans << '\n';
    }
    return 0;
}
```


