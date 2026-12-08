---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-D"
tier: "gold"
topic: "贪心 / 动态规划 / 子序列"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-D. Dividing Sequence（划分序列）

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥇 金牌题
- **核心考点**：贪心 / 动态规划 / 子序列

---

### 题目描述

Alice 从邻居那里得到了一个序列 $A$。由于 Alice 不喜欢长序列，她决定将这个序列划分成两个（可以为空的）序列 $B$ 和 $C$，然后还给邻居。她的划分需要满足以下条件：

- $B$ 和 $C$ 都是序列 $A$ 的子序列。
- $A$ 中的每个元素恰好属于 $B$ 或 $C$ 中的一个。
- 在字典序下满足 $B \le C$。

这里我们定义：对于长度为 $u$ 的序列 $P = p_1, p_2, \cdots, p_u$ 和长度为 $v$ 的序列 $Q = q_1, q_2, \cdots, q_v$，$P$ 的字典序小于 $Q$ 当且仅当满足以下条件之一：

- $u < v$ 且 $P$ 是 $Q$ 的前缀；
- 存在整数 $1 \le k \le \min(u, v)$，使得对所有 $1 \le i < k$ 都有 $p_i = q_i$，且 $p_k < q_k$。

作为一个公平的女孩，Alice 希望划分得尽可能公平，也就是让 $C$ 的字典序尽可能小。请你告诉 Alice 字典序最小的 $C$。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试数据的组数。对于每组测试数据：

- 第一行包含一个整数 $n$（$1 \le n \le 5 \times 10^3$），表示序列 $A$ 的长度。
- 第二行包含 $n$ 个整数 $a_1, a_2, \cdots, a_n$（$1 \le a_i \le 10^5$），其中 $a_i$ 表示序列 $A$ 的第 $i$ 个元素。

保证所有测试数据中 $n$ 的总和不超过 $10^4$。

### 输出格式

对于每组测试数据，输出两行。第一行输出一个整数 $m$，表示最优序列 $C$ 的长度。第二行输出 $m$ 个用空格分隔的整数 $c_1, c_2, \cdots, c_m$，其中 $c_i$ 表示最优序列 $C$ 的第 $i$ 个元素。

### 样例

#### 输入

```
5
5
3 1 2 3 2
3
1 1 2
3
3 3 3
5
1 3 1 3 1
5
2 2 1 3 3
```

#### 输出

```
1
3
3
1 1 2
2
3 3
3
1 3 1
4
2 1 3 3
```

---

## 题解

### 核心思路

我们需要将序列 $A$ 划分为两个子序列 $B$ 和 $C$，满足 $B \le C$ 且 $C$ 的字典序尽可能小。由于字典序具有从前往后逐位决定的性质，我们可以**按位贪心**构造答案 $C$。

假设我们已经确定了 $C$ 的前 $m$ 个元素，记为序列 $S = (s_1, s_2, \dots, s_m)$。
考虑 $B$ 与 $C$ 的最长公共前缀（LCP）。在尚未出现 $B < C$ 的严格分歧之前，对于 $A$ 的某个前缀 $A[1..i]$，如果它恰好被划分成了完整的 $S$（长度为 $m$）以及 $S$ 的一个前缀（长度为 $i - m$，因此必有 $m \le i \le 2m$），我们称前缀 $i$ 是**可达的**，记布尔状态 $f_i = 1$。

初始时 $m = 0$，$f_0 = 1$，其余 $f_i = 0$。在每一轮迭代中，我们先尝试扩展较短的序列 $B$，再决定是否需要给 $S$ 追加下一个字符：

1. **尝试扩展 $B$**：从小到大枚举 $i \in [0, n - 1]$，若 $f_i = 1$ 且 $i < 2m$，此时 $B$ 的下一个待匹配位置为 $j = i - m + 1$，比较 $a_{i+1}$ 与 $s_j$：
   - 若 $a_{i+1} < s_j$：将 $a_{i+1}$ 放入 $B$ 后，$B$ 在第 $j$ 位已经严格小于 $S$！此时可以将 $A[i+2..n]$ 全部放入 $B$，从而得到合法划分且 $C = S$。由于 $S$ 是当前能达到的字典序最小前缀，直接输出 $S$ 并结束。
   - 若 $a_{i+1} = s_j$：将 $a_{i+1}$ 放入 $B$ 后，$B$ 仍是 $S$ 的前缀，故可以转移 $f_{i+1} \leftarrow 1$。
   - 若 $a_{i+1} > s_j$：不能将 $a_{i+1}$ 放入 $B$（否则会破坏 $B \le C$）。
2. **判断结束**：若上述过程未触发提前结束，且 $f_n = 1$，说明整个序列 $A$ 已经划分完毕，且 $B$ 是 $S$ 的前缀，自然满足 $B \le S$，直接输出 $S$ 并结束。
3. **扩展 $S$**：否则，必须为 $S$ 追加第 $m + 1$ 个元素。对所有 $f_i = 1$（且 $i < n$）的状态，将 $a_{i+1}$ 追加到 $S$ 末尾均合法。为了使 $S$ 字典序最小，取
   $$x = \min_{0 \le i < n,\, f_i = 1} a_{i+1}$$
   将 $x$ 追加到 $S$ 末尾（$m \leftarrow m + 1, s_m \leftarrow x$），并更新下一轮状态 $g_{i+1} = [f_i = 1 \land a_{i+1} = x]$，令 $f \leftarrow g$，继续下一轮。

由于每轮 $m$ 至少增加 $1$，最多进行 $n$ 轮，每轮扫描 $O(n)$，总时间复杂度 $O(n^2)$。

### 复杂度分析
- **时间复杂度**：$O(n^2)$
- **空间复杂度**：$O(n)$

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    int n;
    cin >> n;
    vector<int> a(n + 1);
    for (int i = 1; i <= n; i++) cin >> a[i];

    vector<int> s;
    vector<char> f(n + 1, 0), g(n + 1, 0);
    f[0] = 1;

    while (true) {
        int m = (int)s.size();
        bool done = false;
        for (int i = 0; i < n; i++) {
            if (f[i] && i < 2 * m) {
                int j = i - m; // 0-based index in s
                if (a[i + 1] < s[j]) {
                    done = true;
                    break;
                }
                if (a[i + 1] == s[j]) {
                    f[i + 1] = 1;
                }
            }
        }
        if (done || f[n]) break;

        int mn = INT_MAX;
        for (int i = 0; i < n; i++) {
            if (f[i]) mn = min(mn, a[i + 1]);
        }
        fill(g.begin(), g.end(), 0);
        for (int i = 0; i < n; i++) {
            if (f[i] && a[i + 1] == mn) g[i + 1] = 1;
        }
        s.push_back(mn);
        f.swap(g);
    }

    cout << s.size() << "\n";
    for (size_t i = 0; i < s.size(); i++) {
        cout << s[i] << (i + 1 == s.size() ? '\n' : ' ');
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
