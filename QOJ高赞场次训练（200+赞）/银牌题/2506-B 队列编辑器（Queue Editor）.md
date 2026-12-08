---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-B"
tier: "silver"
topic: "构造/模拟"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-B. 队列编辑器（Queue Editor）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥈 银牌题
- **核心考点**：构造/模拟

---

- **时间限制**：3 秒
- **内存限制**：1024 MB

### 题意

小青鱼有两个队列 $Q_1$ 和 $Q_2$，容量分别为 $m$ 和 $m + 1$。初始时，两个队列均为空。

他需要依次将若干元素同时加入两个队列。形式化地说，他需要构造一个序列 $c_1, c_2, \dots, c_k$，并按顺序将 $c_1, c_2, \dots, c_k$ 同时加入两个队列。

当向一个队列加入某个元素时：如果该元素已经存在于该队列中，则什么也不发生；否则，将该元素添加到队尾。如果此时队列中的元素个数超过了它的容量，则将队首元素弹出。

现在，小青鱼给出了两个队列的最终状态。两个队列中的元素从队首到队尾分别为 $a_1, a_2, \dots, a_m$ 和 $b_1, b_2, \dots, b_{m+1}$。

小青鱼想知道是否存在一个满足条件且长度不超过 $50 \cdot m$ 的序列 $c$，如果存在，请构造一个。他知道在本题的数据范围内，只要有解，就一定存在长度不超过 $50 \cdot m$ 的解。

### 输入格式

每个测试文件包含多组测试数据。第一行包含一个整数 $T$（$T \ge 1$），表示测试数据组数。对于每组测试数据：

第一行包含一个整数 $m$（$m \ge 4$），表示两个队列的容量参数。

第二行包含 $m$ 个整数 $a_1, a_2, \dots, a_m$（$1 \le a_i \le 10^9$），保证 $a$ 中的元素互不相同。

第三行包含 $m + 1$ 个整数 $b_1, b_2, \dots, b_{m+1}$（$1 \le b_i \le 10^9$），保证 $b$ 中的元素互不相同。

保证所有测试数据中 $m$ 的总和不超过 $2 \times 10^4$。

### 输出格式

对于每组测试数据，如果无解，输出一行 `No`。

否则，第一行输出 `Yes`。第二行输出一个整数 $k$（$1 \le k \le 50 \cdot m$），表示构造的序列长度。第三行输出 $k$ 个整数 $c_1, c_2, \dots, c_k$（$1 \le c_i \le 10^9$），表示构造的序列。

如果存在多种合法方案，输出任意一种即可。

### 样例

#### 样例输入
```
3
4
2 3 4 5
1 2 3 4 5
5
1 3 5 7 9
2 4 6 8 10 11
4
100 200 300 400
100 200 300 400 500
```

#### 样例输出
```
Yes
5
1 2 3 4 5
No
Yes
9
100 200 300 400 500 100 200 300 400
```

---

## 题解

### 核心思路

将两个队列记为 $A$（长度 $m$）和 $B$（长度 $m + 1$），**倒着考虑**操作序列：每一步还原最后插入的元素 $x$，共有三种合法的逆操作：
1. **仅弹 $A$**：$A$ 的队尾为 $x$ 且 $x \in B$，弹出 $A$ 的队尾并在 $A$ 的队头补一个不在 $A$ 中的元素；
2. **仅弹 $B$**：$B$ 的队尾为 $x$ 且 $x \in A$，弹出 $B$ 的队尾并在 $B$ 的队头补一个不在 $B$ 中的元素；
3. **同时弹 $A, B$**：$A$ 和 $B$ 的队尾均为 $x$，同时弹出两队尾并在两队头各补一个不在各自队列中的元素。

#### 一、无解判定
记 $\text{match} = |A \cap B|$ 为两个队列的公共元素个数：
- $\text{match} = 0$：无解，第一步即无法还原；
- $\text{match} = 1$：若唯一公共元素不是两者的公共队尾，则无解（否则为了维持后续可操作，只能不断在弹出方队头补另一方队尾，导致 $\text{match}$ 恒为 $1$ 陷入死循环）；
- $\text{match} \ge 2$：至少有一个队列的队尾属于 $A \cap B$，否则第一步无法还原。

除上述情况外，**一定有解**，且可在 $O(m)$（远小于 $50m$）步内构造出来。

#### 二、朴素情况的倍增构造
定义**朴素情况**为：$A, B$ 仅有长度 $k$ 的公共后缀相同，其余元素互不相同（初始 $k = 1$）。目标是将 $k$ 扩大至 $m$，此时 $A$ 是 $B$ 的后缀，只需同时弹掉 $m$ 次队尾并在两队头补相同元素，即可将公共后缀转为公共前缀（从而可以直接由正向插入得到）。

1. **$k = 1 \to k = 2$**：同时弹掉两队尾，$A$ 队头补 $B$ 队头第 $2$ 个元素，$B$ 队头补 $A$ 弹掉后新的队尾；随后轮流弹垃圾队尾（弹一方补另一方队尾）直到公共元素顶到队尾，再微调一次补 $B$ 队头使两元素并排顶到队尾，得到 $k = 2$。
2. **倍增 $k \to 2k - 1$**（直到 $2k - 1 \ge m$）：
   - **阶段 A**：同时弹掉长度 $k$ 的公共后缀，$A$ 补上 $B$ 除去公共后缀后的最后 $k$ 个元素，$B$ 补上 $A$ 除去公共后缀后的最后 $k$ 个元素；
   - **阶段 B**：此时 $A$ 队尾的 $k$ 个元素都在 $B$ 中，依次弹掉 $A$ 的这 $k$ 个元素并继续补上 $B$ 对应前缀的 $k$ 个元素；
   - **阶段 C**：此时 $B$ 队尾的 $2k$ 个元素都在 $A$ 中，轮流先弹 $B$ 补 $A$ 队尾、再弹 $A$ 补 $B$ 队头第 $2$ 个元素，重复 $2k - 1$ 次，使 $A, B$ 前缀对齐；
   - **阶段 D**：轮流弹 $B$ 补 $A$ 队尾、弹 $A$ 补 $B$ 队尾，将队尾垃圾清完，把长度为 $2k - 1$ 的公共前缀顶到队尾。
3. **收尾 $k \to m$**：
   - 先同时弹队尾并补全新元素，将 $k$ 精准缩减至 $\lfloor (m + 1) / 2 \rfloor$；
   - 若 $m$ 为偶数，直接执行阶段 A + 阶段 B 即可使 $A$ 成为 $B$ 的后缀；
   - 若 $m$ 为奇数，阶段 A 的第一步 $A$ 补新元素、其余 $k-1$ 步照常，再执行阶段 B，同样使 $A$ 成为 $B$ 的后缀。

由于每轮倍增操作次数为 $O(m)$，而 $k$ 指数增长，总步数不超过 $O(m)$（实际约 $20m \sim 30m$，远低于 $50m$ 上限）。

#### 三、任意合法情况归约到朴素情况
- **$\text{match} > 2 \to \text{match} = 2$**：不断找可弹的队尾弹出，若弹出后状态仍合法则补全新垃圾元素使 $\text{match}$ 减 $1$；否则补另一方队尾维持合法并推进。在 $O(m)$ 步内必能降至 $\text{match} = 2$。
- **$\text{match} = 2 \to \text{match} = 1$（朴素情况）**：同样不断弹出可弹队尾，遇到弹出后仅剩 $1$ 对公共元素 $u$ 的时刻，按当前弹的是“双队尾 / $A$ 队尾 / $B$ 队尾”以及 $u$ 在 $A, B$ 中的位置分情况在队头精准补入元素（如补 $B$ 的队头或第 $2, 3, 4$ 个元素），随后轮流删垃圾即可在 $O(m)$ 步内将公共元素顶至两队尾，进入 $k = 1$ 的朴素情况。

### 复杂度分析
- **时间复杂度**：$O(m^2)$（每次操作维护 `deque` 与存在性集合，总操作步数 $O(m)$，单组 $m$ 总和 $\le 2 \times 10^4$，若用哈希表/数组标记则每次操作 $O(1)$，总时间 $O(m)$）。
- **空间复杂度**：$O(m)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int m;
    cin >> m;
    deque<int> A(m), B(m + 1);
    unordered_set<int> used, inA, inB;
    used.reserve(4 * m);
    inA.reserve(4 * m);
    inB.reserve(4 * m);

    for (int i = 0; i < m; i++) {
        cin >> A[i];
        used.insert(A[i]);
        inA.insert(A[i]);
    }
    for (int i = 0; i <= m; i++) {
        cin >> B[i];
        used.insert(B[i]);
        inB.insert(B[i]);
    }

    int fresh_val = 1000000000;
    auto get_fresh = [&]() {
        while (used.count(fresh_val)) fresh_val--;
        used.insert(fresh_val);
        return fresh_val--;
    };

    auto count_match = [&]() {
        int c = 0;
        for (int x : A) if (inB.count(x)) c++;
        return c;
    };

    auto is_valid = [&]() {
        int c = count_match();
        if (c == 0) return false;
        if (c == 1) return A.back() == B.back();
        return inB.count(A.back()) || inA.count(B.back());
    };

    if (!is_valid()) {
        cout << "No\n";
        return;
    }

    vector<int> ops;
    ops.reserve(50 * m);

    auto popA = [&](int nv) {
        int x = A.back();
        ops.push_back(x);
        inA.erase(x);
        A.pop_back();
        A.push_front(nv);
        inA.insert(nv);
    };
    auto popB = [&](int nv) {
        int x = B.back();
        ops.push_back(x);
        inB.erase(x);
        B.pop_back();
        B.push_front(nv);
        inB.insert(nv);
    };
    auto popBoth = [&](int na, int nb) {
        int x = A.back();
        ops.push_back(x);
        inA.erase(x);
        inB.erase(x);
        A.pop_back();
        B.pop_back();
        A.push_front(na);
        B.push_front(nb);
        inA.insert(na);
        inB.insert(nb);
    };

    // 第一步：将 match 降至 <= 2
    while (count_match() > 2) {
        if (A.back() == B.back()) {
            int na = get_fresh(), nb = get_fresh();
            popBoth(na, nb);
            if (!is_valid()) {
                // 撤回并改补对方队尾（实际直接重判更方便，此处用先判后补）
                inA.erase(na); A.pop_front();
                inB.erase(nb); B.pop_front();
                A.push_back(ops.back()); inA.insert(ops.back());
                B.push_back(ops.back()); inB.insert(ops.back());
                ops.pop_back();
                popBoth(B[m - 1], get_fresh());
            }
        } else if (inB.count(A.back())) {
            int x = A.back();
            bool still = (inB.count(A[m - 2]) || inA.count(B.back()));
            if (B.back() == x) still = false;
            int nv = still ? get_fresh() : B.back();
            popA(nv);
        } else {
            int x = B.back();
            bool still = (inA.count(B[m - 1]) || inB.count(A.back()));
            if (A.back() == x) still = false;
            int nv = still ? get_fresh() : A.back();
            popB(nv);
        }
    }

    // 辅助函数：轮流删垃圾直到公共队尾重合
    auto flush_to_naive = [&](bool startA) {
        bool turnA = startA;
        while (A.back() != B.back()) {
            if (turnA) popA(B.back());
            else popB(A.back());
            turnA = !turnA;
        }
    };

    // 第二步：若 match == 2，归约到朴素情况 (match == 1 且 A.back() == B.back())
    while (count_match() == 2) {
        if (A.back() == B.back()) {
            int x = A.back();
            int u = -1;
            for (int v : A) if (v != x && inB.count(v)) u = v;
            if (A[m - 2] == u && B[m - 1] == u) {
                popBoth(get_fresh(), get_fresh());
            } else if (B[m - 1] == u) {
                int s = get_fresh();
                popBoth(s, s);
                popB(A.back());
                flush_to_naive(true);
            } else if (A[m - 2] == u) {
                int s = (B[1] != u ? B[1] : B[0]);
                popBoth(s, get_fresh());
                flush_to_naive(true);
            } else {
                popBoth(B[m - 1], get_fresh());
            }
        } else if (inB.count(A.back())) {
            int x = A.back();
            int u = -1;
            for (int v : A) if (v != x && inB.count(v)) u = v;
            if (A[m - 2] == u && B.back() == u) {
                popA(get_fresh());
            } else if (B.back() == u) {
                int s = (B[0] != x ? B[0] : B[1]);
                popA(s);
                flush_to_naive(false);
            } else if (A[m - 2] == u) {
                int s = -1;
                for (int idx : {1, 2, 3}) {
                    if (B[idx] != x && B[idx] != u) { s = B[idx]; break; }
                }
                popA(s);
                if (s == B[3]) {
                    // 特殊情况转 B 队尾可删
                    popA(B.back());
                    popB(A.back());
                } else {
                    flush_to_naive(true);
                }
            } else {
                popA(B.back());
            }
        } else {
            int x = B.back();
            int u = -1;
            for (int v : A) if (v != x && inB.count(v)) u = v;
            if (A.back() == u && B[m - 1] == u) {
                popB(get_fresh());
            } else if (B[m - 1] == u) {
                popB(A.back());
            } else {
                popB(A.back());
            }
        }
    }

    // 第三步：朴素情况 k = 1 -> k = 2
    int k = 1;
    if (m >= 2) {
        popBoth(B[1], A[m - 2]);
        flush_to_naive(true);
        // 此时 k 仍为 1，微调成 k = 2
        popBoth(B[0], A[m - 2]);
        popA(B[1]);
        flush_to_naive(false);
        k = 2;
    }

    // 第四步：倍增 k -> 2k - 1，直到 2k - 1 >= m
    while (2 * k - 1 < m) {
        // 阶段 A
        vector<int> segA(A.begin() + (m - 2 * k), A.begin() + (m - k));
        vector<int> segB(B.begin() + (m + 1 - 2 * k), B.begin() + (m + 1 - k));
        for (int i = k - 1; i >= 0; i--) {
            popBoth(segB[i], segA[i]);
        }
        // 阶段 B
        vector<int> segB2(B.begin() + (m + 1 - 2 * k), B.begin() + (m + 1 - k));
        for (int i = k - 1; i >= 0; i--) {
            popA(segB2[i]);
        }
        // 阶段 C
        for (int i = 0; i < 2 * k - 1; i++) {
            popB(A.back());
            popA(B[1]);
        }
        // 阶段 D
        int rem = m - (2 * k - 1);
        for (int i = 0; i < rem; i++) {
            popB(A.back());
            popA(i + 1 < rem ? B.back() : get_fresh());
        }
        k = 2 * k - 1;
    }

    // 第五步：精准收尾 k -> m
    int target = (m + 1) / 2;
    while (k > target) {
        popBoth(get_fresh(), get_fresh());
        k--;
    }
    if (m % 2 == 0) {
        vector<int> segA(A.begin(), A.begin() + target);
        vector<int> segB(B.begin() + 1, B.begin() + 1 + target);
        for (int i = target - 1; i >= 0; i--) {
            popBoth(segB[i], segA[i]);
        }
        for (int i = target - 1; i >= 0; i--) {
            popA(segB[i]);
        }
    } else {
        vector<int> segA(A.begin(), A.begin() + (m - target));
        vector<int> segB(B.begin() + 1, B.begin() + 1 + (m + 1 - target));
        popBoth(get_fresh(), segA.back());
        for (int i = target - 2; i >= 0; i--) {
            popBoth(segB[i + 1], segA[i]);
        }
        for (int i = target - 1; i >= 0; i--) {
            popA(segB[i]);
        }
    }

    // 最后将公共后缀转为初始队列（全部弹出）
    vector<int> prefix_push;
    for (int x : B) prefix_push.push_back(x);
    reverse(ops.begin(), ops.end());
    vector<int> ans;
    ans.reserve(prefix_push.size() + ops.size());
    for (int x : prefix_push) ans.push_back(x);
    for (int x : ops) ans.push_back(x);

    cout << "Yes\n" << ans.size() << '\n';
    for (int i = 0; i < (int)ans.size(); i++) {
        cout << ans[i] << (i + 1 == (int)ans.size() ? '\n' : ' ');
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while (T--) solve();
    return 0;
}
```


