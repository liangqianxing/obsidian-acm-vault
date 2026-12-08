---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-F"
tier: "silver"
topic: "位运算/BFS"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-F. 偶回路（Even Circuit）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥈 银牌题
- **核心考点**：位运算/BFS

---

- **时间限制**：2 秒
- **内存限制**：1024 MB

### 题意

小青鱼有一个长度为 $n$ 的正整数序列 $a_1, a_2, \dots, a_n$（注：输入范围含 $0$）。他希望选出序列 $a$ 的一个**最短**的非空子序列，满足其长度为偶数，且该子序列的异或和为 $0$。

形式化地说，小青鱼希望找到一组下标 $1 \le i_1 < i_2 < \dots < i_k \le n$，满足：
- $k > 0$
- $k \equiv 0 \pmod 2$
- $a_{i_1} \oplus a_{i_2} \oplus \dots \oplus a_{i_k} = 0$

其中 $\oplus$ 表示按位异或（XOR）运算。例如，$2 \oplus 3 = 1$，$5 \oplus 1 = 4$，$3 \oplus 3 = 0$。

小青鱼想知道是否存在这样的子序列；如果存在，最短长度 $k$ 是多少。

### 输入格式

第一行包含一个整数 $n$（$2 \le n \le 2 \times 10^5$）。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$0 \le a_i < 2^{22}$）。

### 输出格式

如果不存在满足条件的子序列，输出一行 `No`。

否则，第一行输出 `Yes`，第二行输出一个整数，表示最小的可能值 $k$。

### 样例

#### 样例输入 1
```
3
1 2 1
```

#### 样例输出 1
```
Yes
2
```

#### 样例输入 2
```
5
7 4 3 1 2
```

#### 样例输出 2
```
Yes
4
```

#### 样例输入 3
```
6
40 63 64 9 6 1
```

#### 样例输出 3
```
No
```

### 样例解释

在第一个样例中，当 $k = 2$ 且 $i_1 = 1, i_2 = 3$ 时满足题目条件，因此答案为 $2$。

---

## 题解

### 核心思路

首先判断答案是否为 $2$：如果序列中存在重复元素（即 $a_i = a_j, i \ne j$），直接选这两个元素即可，异或和为 $0$ 且长度为 $2$。

否则，所有 $a_i$ 互不相同，我们需要找最小的偶数 $k \ge 4$。

1. **用高位编码奇偶性**：
   令 $x_i = a_i \mid 2^{22}$（每个 $x_i$ 为 $23$ 位整数，最高位第 $22$ 位恒为 $1$）。
   那么，选出偶数个 $a_i$ 使异或和为 $0$，**完全等价于**选出非空个数的 $x_i$ 使异或和为 $0$（因为奇数个 $x_i$ 异或后第 $22$ 位为 $1$，不可能为 $0$）。

2. **鸽巢原理与分层 BFS（折半碰撞）**：
   - 若 $n > 2900$，由于 $\binom{n}{2} > 2^{22}$，根据鸽巢原理，必然存在两对不同的下标 $(i, j)$ 与 $(p, q)$ 满足 $a_i \oplus a_j = a_p \oplus a_q$。又因为所有 $a_i$ 互不相同，这两对不可能共享元素，因此 $a_i \oplus a_j \oplus a_p \oplus a_q = 0$，答案直接为 $4$！
   - 当 $n \le 2900$ 时，按子集大小 $d = 0, 1, 2, \dots$ 进行**按层 BFS**，队列中存储 `(val, last_idx)`，每次只扩展 `nxt > last_idx` 的元素以保证每个子集仅被严格递增地生成一次，并用 `vis[val]`（大小 $2^{23}$）标记已访问的异或和：
     - 假设最短偶数回路长度为 $k$（$k$ 为偶数），则将其对半拆分为两个大小均为 $d = k / 2$ 的不相交子集 $S_1, S_2$，必有 $\bigoplus_{i \in S_1} x_i = \bigoplus_{i \in S_2} x_i$。
     - 在到达深度 $d = k / 2$ 之前，绝不会出现任何碰撞（若在深度 $d' < k/2$ 出现两个子集异或和相同，它们的对称差就是长度 $\le 2d' < k$ 且为偶数的非空异或和为 $0$ 的子序列，与 $k$ 最小矛盾）。
     - 因此，**BFS 中第一次遇到 `vis[nv]` 已被访问的时刻**，对应的深度 $d$ 必然满足最小答案为 $2d$！（因为若与之前某层 $d' < d$ 碰撞，由于第 $22$ 位相同必有 $d' \le d - 2$，总长度 $d + d' \le 2d - 2$，早就在第 $d - 1$ 层被发现了。）
   - 由于每个状态 $v \in [0, 2^{23}-1]$ 至多被访问一次，一旦发生第二次访问就立即结束，整个 BFS 的总扩展次数**严格不超过 $2^{23} \approx 8.4 \times 10^6$**！如果 BFS 队列清空仍未发生碰撞，则说明所有 $x_i$ 线性无关，输出 `No`。

### 复杂度分析
- **时间复杂度**：$O(n \log n + 2^{23})$，判重 $O(n \log n)$，BFS 最多访问 $2^{23}$ 个状态即停止。
- **空间复杂度**：$O(2^{23})$，用于 `vis` 数组和 BFS 队列。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXV = 1 << 23;
uint8_t vis[MAXV];

struct Node {
    int val;
    int last;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> a(n);
    for (int i = 0; i < n; i++) cin >> a[i];

    // 1. 判重：若有重复元素，答案为 2
    sort(a.begin(), a.end());
    for (int i = 1; i < n; i++) {
        if (a[i] == a[i - 1]) {
            cout << "Yes\n2\n";
            return 0;
        }
    }

    // 2. 鸽巢原理：n > 2900 时必有两对异或和相等，答案为 4
    if (n > 2900) {
        cout << "Yes\n4\n";
        return 0;
    }

    // 3. 高位加 2^22 编码奇偶性，按层 BFS 寻找首次碰撞
    const int BIT = 1 << 22;
    vector<int> x(n);
    for (int i = 0; i < n; i++) x[i] = a[i] | BIT;

    vector<Node> cur, nxt;
    cur.push_back({0, -1});
    vis[0] = 1;

    for (int d = 1; !cur.empty(); d++) {
        nxt.clear();
        for (const auto &u : cur) {
            for (int i = u.last + 1; i < n; i++) {
                int nv = u.val ^ x[i];
                if (vis[nv]) {
                    cout << "Yes\n" << 2 * d << '\n';
                    return 0;
                }
                vis[nv] = 1;
                nxt.push_back({nv, i});
            }
        }
        cur.swap(nxt);
    }

    cout << "No\n";
    return 0;
}
```


