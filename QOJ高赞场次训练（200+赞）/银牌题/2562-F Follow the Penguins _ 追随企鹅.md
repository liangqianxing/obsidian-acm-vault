---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-F"
tier: "silver"
topic: "基环树/最短路"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-F. Follow the Penguins / 追随企鹅

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥈 银牌题
- **核心考点**：基环树/最短路

---

- **时间限制**：3 秒
- **内存限制**：512 MB

### 题意

数轴上站着 $n$ 只企鹅。第 $i$ 只企鹅初始位于坐标 $a_i$。保证所有 $a_i$ 两两不同。

每只企鹅都选择了一只目标企鹅，记为 $t_i$（$1 \le t_i \le n, t_i \ne i$）。在时刻 $0$，所有企鹅同时开始移动。每只企鹅都以每秒 $0.5$ 个单位的恒定速度，朝着其目标企鹅的当前位置奔跑。

当企鹅 $i$ 遇到企鹅 $t_i$ 时，企鹅 $i$ 立即停止移动。请你对每只企鹅求出它停止移动的时刻。这里，企鹅 $i$ 遇到企鹅 $t_i$ 当且仅当它们在同一时刻处于同一坐标。

可以证明，每只企鹅都会在有限时间内停止移动，且停止时刻总是一个整数。

### 输入格式

第一行包含一个整数 $n$（$2 \le n \le 5 \cdot 10^5$），表示企鹅的数量。

第二行包含 $n$ 个整数 $t_1, t_2, \dots, t_n$（$1 \le t_i \le n, t_i \ne i$），其中 $t_i$ 是第 $i$ 只企鹅选择的目标企鹅。

第三行包含 $n$ 个互不相同的整数 $a_1, a_2, \dots, a_n$（$-5 \cdot 10^8 \le a_i \le 5 \cdot 10^8$），其中 $a_i$ 是第 $i$ 只企鹅的初始坐标。

### 输出格式

输出一行，包含 $n$ 个整数，第 $i$ 个整数表示第 $i$ 只企鹅停止移动的时刻（单位：秒）。

### 样例

#### 输入 1
```text
3
2 3 1
-1 2 3
```

#### 输出 1
```text
7 1 4
```

#### 输入 2
```text
10
8 3 6 7 1 8 2 10 8 1
0 -14 5 -3 14 -12 11 8 -18 17
```

#### 输出 2
```text
25 21 17 14 14 49 29 9 61 17
```

### 样例解释

在第一个样例中，初始时由于第 $2$ 只企鹅在第 $1$ 只企鹅的正方向，第 $1$ 只企鹅向正方向奔跑；同理，第 $2$ 只企鹅向正方向奔跑，而第 $3$ 只企鹅向负方向奔跑。

在第 $1$ 秒，第 $2$ 只企鹅与第 $3$ 只企鹅在 $x = 2.5$ 处相遇，此时第 $2$ 只企鹅停止移动。

此时，第 $1$ 只企鹅位于 $-0.5$，第 $2$ 只企鹅位于 $2.5$，两者相距 $3$。由于第 $1$ 只企鹅的速度为每秒 $0.5$ 个单位，它还需要 $6$ 秒才能追上第 $2$ 只企鹅。因此，第 $1$ 只企鹅在第 $7$ 秒停止移动。

在第 $1$ 只企鹅停止之前，第 $3$ 只企鹅在第 $4$ 秒与第 $1$ 只企鹅相遇。因此答案依次为 $7, 1, 4$。

---

## 题解

### 核心思路

将所有坐标乘以 $2$（记 $x_i = 2 a_i$），则每只企鹅的移动速度变为每秒 $1$ 个单位，停止时刻不变且全程只需整数运算。

1. **方向不变性**：
   每只企鹅 $i$ 在遇到目标 $t_i$ 之前，**永远不会改变移动方向**。因为两者速率均为 $1$，$t_i$ 不可能越过 $i$ 而不与 $i$ 相遇。因此企鹅 $i$ 的方向在时刻 $0$ 就唯一确定：
   $$dir_i = \begin{cases} +1, & a_i < a_{t_i} \\ -1, & a_i > a_{t_i} \end{cases}$$

2. **停止时刻转移关系**：
   记企鹅 $i$ 的停止时刻为 $T_i$，其目标为 $j = t_i$，初始距离 $d = |a_i - a_j|$（乘 $2$ 后距离为 $2d$）：
   - **情况 1（相向而行，$dir_i \neq dir_j$）**：
     - 若在 $j$ 停止前两者相遇（即 $T_j \ge d$），则相遇时刻为 $T_i = d$；
     - 若 $j$ 先停止（即 $T_j < d$），则 $j$ 停在 $x_j + dir_j \cdot T_j$，此后 $i$ 继续以速度 $1$ 追上，总路程为 $2d - T_j$，故 $T_i = 2d - T_j$。
   - **情况 2（同向而行，$dir_i = dir_j$）**：
     - 在 $j$ 停止前两者间距不变，必在 $j$ 停止后 $i$ 才追上 $j$，此时 $j$ 停在 $x_j + dir_j \cdot T_j$，总路程为 $2d + T_j$，故 $T_i = 2d + T_j$。

3. **类似 Dijkstra 的按时间顺序求解**：
   建立反向边 $t_i \to i$，并用小根堆维护当前已知的最小候选停止时刻：
   - 初始时，对所有与目标相向而行（$dir_i \neq dir_{t_i}$）的企鹅 $i$，令 `ans[i] = |a[i] - a[t[i]]|` 并入堆；其余企鹅 `ans[i] = INF`。
   - 每次从堆顶取出时刻最小的未确定企鹅 $j$（若堆顶时刻与当前 `ans[j]` 不符则跳过），此时 $T_j = \text{ans}[j]$ 必为其真实停止时刻（因为若 $t_j$ 先于 $j$ 停止，$t_j$ 早已先出堆并更新了 $j$）。
   - 确定 $T_j$ 后，遍历所有以 $j$ 为目标（$t_i = j$）且尚未确定的企鹅 $i$：
     - 若 $dir_i = dir_j$：更新 `ans[i] = 2 * |a[i] - a[j]| + T_j` 并入堆；
     - 若 $dir_i \neq dir_j$：由于 $i$ 尚未出堆，必有 $T_j \le |a_i - a_j|$，此时 $i$ 的真实停止时刻修正为 `ans[i] = 2 * |a[i] - a[j]| - T_j` 并重新入堆（旧的较小值弹出时会因 `d != ans[i]` 被自动忽略，且新值 $\ge T_j$ 保持堆的单调性）。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$，每只企鹅至多入堆两次，每次堆操作 $O(\log n)$。
- **空间复杂度**：$O(n)$，用于存储反向图、答案数组与优先队列。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;

    vector<int> t(n + 1);
    vector<long long> a(n + 1);
    vector<vector<int>> rev(n + 1);
    for (int i = 1; i <= n; ++i) {
        cin >> t[i];
        rev[t[i]].push_back(i);
    }
    for (int i = 1; i <= n; ++i) cin >> a[i];

    vector<int> dir(n + 1);
    for (int i = 1; i <= n; ++i) {
        dir[i] = (a[i] < a[t[i]]) ? 1 : -1;
    }

    const long long INF = 4e18;
    vector<long long> ans(n + 1, INF);
    vector<bool> fixed(n + 1, false);
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> pq;

    for (int i = 1; i <= n; ++i) {
        if (dir[i] != dir[t[i]]) {
            ans[i] = llabs(a[i] - a[t[i]]);
            pq.push({ans[i], i});
        }
    }

    while (!pq.empty()) {
        auto [cur_t, j] = pq.top();
        pq.pop();
        if (fixed[j] || cur_t != ans[j]) continue;
        fixed[j] = true;

        for (int i : rev[j]) {
            if (fixed[i]) continue;
            long long dist = llabs(a[i] - a[j]);
            long long nt = (dir[i] == dir[j]) ? (2 * dist + cur_t) : (2 * dist - cur_t);
            ans[i] = nt;
            pq.push({nt, i});
        }
    }

    for (int i = 1; i <= n; ++i) {
        cout << ans[i] << (i == n ? '\n' : ' ');
    }
    return 0;
}
```

