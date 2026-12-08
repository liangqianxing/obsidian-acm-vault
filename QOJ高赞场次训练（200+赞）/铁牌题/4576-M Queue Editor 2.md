---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-M"
tier: "iron"
topic: "单调栈/数据结构"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-M. Queue Editor 2

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🪨 铁牌题（签到）
- **核心考点**：单调栈/数据结构

---

**时间限制**：2 秒

为了庆祝在第 3 届 Universal Cup 半决赛中没有任何队伍通过“Queue Editor”一题，小青鱼出了一道新题，涉及一个队列和……这一次，还有一个栈！

他有 $n$ 个编号从 $1$ 到 $n$ 的球。这些球最初排在一个队列中，同时他还有一个空栈。只要队列非空，他就执行以下步骤：
1. 取出队首的球，设其编号为 $x$。
2. 只要栈非空且栈顶球的编号大于 $x$，就弹出栈顶的球并将其追加到队尾。这些球按被弹出的顺序依次追加到队尾。
3. 将编号为 $x$ 的球压入栈顶。

可以证明，经过有限步后队列一定会变为空。请你求出在队列变空之前，小青鱼总共将球压入栈中多少次。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T$），表示测试数据的组数。

对于每组测试数据：
- 第一行包含一个整数 $n$（$1 \le n \le 5 \times 10^5$），表示球的数量。
- 第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$1 \le a_i \le n$），表示初始队列中从队首到队尾各个球的编号。保证 $a_1, a_2, \dots, a_n$ 是 $1, 2, \dots, n$ 的一个排列。

保证所有测试数据中 $n$ 的总和不超过 $5 \times 10^5$。

### 输出格式

对于每组测试数据，输出一行一个整数，表示球被压入栈中的总次数。

### 样例

#### 样例输入 1

```text
4
1
1
3
1 2 3
3
2 1 3
3
3 1 2
```

#### 样例输出 1

```text
1
3
5
4
```

#### 样例输入 2

```text
2
3
2 3 1
6
1 3 4 6 2 5
```

#### 样例输出 2

```text
6
15
```

#### 样例解释

- 在第一组样例的四个测试数据中，依次压入栈的球的编号序列分别为 $(1)$、$(1, 2, 3)$、$(2, 1, 3, 2, 3)$ 和 $(3, 1, 2, 3)$。
- 在第二组样例的第一个测试数据中，压入栈的编号序列为 $(2, 3, 1, 3, 2, 3)$，因此答案为 $6$；在第二个测试数据中，压入栈的编号序列为 $(1, 3, 4, 6, 2, 5, 6, 4, 3, 6, 5, 4, 6, 5, 6)$，因此答案为 $15$。

---

## 题解

### 核心思路

栈中球的编号从栈底到栈顶始终严格递增。当 $1$ 被压入栈底后永不被弹出；归纳可得，当 $1, 2, \dots, k - 1$ 依次落定在栈底后，队列中的球恰好是 $\{k, k + 1, \dots, n\}$ 的一个排列，记为 $Q_k$。

定义**第 $k$ 阶段**为从 $Q_k$ 队首依次取出球直到将球 $k$ 压栈的过程。记 $Q_k = P_k + [k] + S_k$：
- 在取出 $k$ 之前，所有弹出的球都追加到队尾（位于 $k$ 之后），因此本阶段压入栈的恰好是 $P_k$ 中的所有球以及 $k$ 本身，共产生 $|P_k| + 1$ 次压栈。
- 当 $k$ 压栈时，栈中所有大于 $k$ 的球依次弹出并追加到队尾，形成序列 $B_k$（由 $P_k$ 的元素按弹栈顺序排列），队列变为 $Q_{k+1} = S_k + B_k$。

**核心性质**：若 $P_k$ 非空，设 $y = \min(P_k)$。在依次处理 $P_k$ 时，$y$ 压栈后不会被 $P_k$ 中后续元素弹出，直到 $k$ 到达队首时才随栈中大于 $k$ 的元素按从大到小顺序弹出。由于 $y$ 位于最底端，它一定是**最后一个**被追加到队尾的球。因此，**任意由弹栈生成的非空块 $B_k$，其最小元素必然位于该块的末尾**。

据此，对 $k = 1, 2, \dots, n$ 维护队列的分块结构 $Q_k = R_k + C_1 + C_2 + \dots + C_q$，其中 $R_k$ 是原排列 $a$ 尚未扫描的后缀（可为空），每个非空块 $C_i$ 满足“最小元素在块尾”。初始 $R_1 = a, q = 0$：
1. **情形一：$k$ 位于 $R_k$ 中**。记 $R_k = U + [k] + R_{k+1}$，则本阶段贡献 $|U| + 1$ 次压栈；若 $U$ 非空，将 $U$ 记为一个新块追加到块队列末尾。
2. **情形二：$k$ 不在 $R_k$ 中**。此时 $k$ 必位于某个块 $C_r$ 的末尾（因为 $k$ 是 $Q_k$ 的全局最小值，从而是 $C_r$ 的最小值）。因此 $P_k$ 包含整个 $R_k$、完整的 $C_1, \dots, C_{r-1}$ 以及 $C_r \setminus \{k\}$，本阶段贡献 $|R_k| + \sum_{i=1}^r |C_i|$ 次压栈；转移后 $R_{k+1}$ 变为空，$C_1, \dots, C_r$ 从队首弹出并与 $R_k$ 合并、删去 $k$，若非空则作为新块追加到队尾。

**数据结构维护**：
- 首次进入情形二前，每当 $k \in R_k$ 且 $U$ 非空，给 $U$ 分配递增的初始块编号 $1, 2, \dots, m$，记录每个元素所属的初始块编号 `blk[x]`。
- 首次进入情形二时，若剩余后缀 $R_k$ 非空，将其记为初始块 $0$ 并置于块队列最前端；此后 $R$ 恒为空。
- 将初始块 $0, 1, \dots, m$ 顺时针排成圆环，队列中每个块对应环上互不相交的顺时针弧 $[L_i, R_i]$（含大小 `sz`）。
- 情形二中，若队列只剩 $1$ 个块，则剩余阶段 $k, k+1, \dots, n$ 会依次压栈该块全部元素，直接累加 $\frac{(n - k + 1)(n - k + 2)}{2}$ 并结束。否则不断从队首弹出块并累加大小，直到某块 $[L, R]$ 覆盖 `blk[k]`（$L \le R$ 时 $L \le b \le R$；$L > R$ 时 $b \ge L$ 或 $b \le R$），将弹出的块合并为新弧 $[L_1, R_r]$（大小减 $1$），若非空则压回队尾。

每次弹出 $r$ 个块最多压回 $1$ 个块，队列长度至少减少 $r - 1$，故总出入队次数为 $O(n)$。

### 复杂度分析
- **时间复杂度**：$O(\sum n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Block {
    int l, r, sz;
};

void solve() {
    int n;
    cin >> n;
    vector<int> a(n + 1), pos(n + 1);
    for (int i = 1; i <= n; ++i) {
        cin >> a[i];
        pos[a[i]] = i;
    }

    vector<int> blk(n + 1, -1);
    deque<Block> dq;
    int ptr = 1; // R_k 的起始下标
    int m = 0;   // 已分配的初始块编号 1..m
    bool in_case2 = false;
    long long ans = 0;

    auto contains = [](const Block& b, int x) {
        if (b.l <= b.r) return b.l <= x && x <= b.r;
        return x >= b.l || x <= b.r;
    };

    for (int k = 1; k <= n; ++k) {
        if (!in_case2 && pos[k] >= ptr) {
            int len = pos[k] - ptr;
            ans += len + 1;
            if (len > 0) {
                ++m;
                for (int i = ptr; i < pos[k]; ++i) {
                    blk[a[i]] = m;
                }
                dq.push_back({m, m, len});
            }
            ptr = pos[k] + 1;
        } else {
            if (!in_case2) {
                in_case2 = true;
                if (ptr <= n) {
                    int len = n - ptr + 1;
                    for (int i = ptr; i <= n; ++i) {
                        blk[a[i]] = 0;
                    }
                    dq.push_front({0, 0, len});
                    ptr = n + 1;
                }
            }
            if (dq.size() == 1) {
                long long rem = n - k + 1;
                ans += rem * (rem + 1) / 2;
                break;
            }
            int target = blk[k];
            int first_l = dq.front().l;
            int last_r = -1;
            int sum_sz = 0;
            while (!dq.empty()) {
                Block cur = dq.front();
                dq.pop_front();
                sum_sz += cur.sz;
                last_r = cur.r;
                if (contains(cur, target)) break;
            }
            ans += sum_sz;
            if (sum_sz - 1 > 0) {
                dq.push_back({first_l, last_r, sum_sz - 1});
            }
        }
    }

    cout << ans << '\n';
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


