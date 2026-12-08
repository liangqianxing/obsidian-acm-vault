---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-I"
tier: "gold"
topic: "通信题、树的括号序、构造"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-I. Invisible Edges（不可见边）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥇 金牌题
- **核心考点**：通信题、树的括号序、构造

---

**时间限制**：1s

### 题意

**这是一道双程（multi-pass）通信题。**

VegiCat 和 VegiDog 在一个包含 $n$ 个顶点（编号 $1$ 到 $n$）和 $m$ 条边的森林上玩游戏。森林是没有环的无向图，不一定连通。

在第一阶段，VegiCat 为每个顶点 $u$ 分配一个整数 $a_u$（$1 \le a_u \le 2n$），这些值可以重复。

VegiCat 分配完数值后，所有顶点将被重新编号。设 $p_1, p_2, \dots, p_n$ 是 $1, 2, \dots, n$ 的一个排列（每个整数恰好出现一次）。对于每个 $u$，原编号为 $u$ 的顶点现在编号为 $p_u$。每条边 $(u, v)$ 变为 $(p_u, p_v)$。每个顶点保留其被分配的值。设 $b_i$ 为重编号后顶点 $i$ 的值，即 $b_{p_u} = a_u$。

在第二阶段，VegiDog 仅收到 $n$ 和 $b_1, b_2, \dots, b_n$，不知道原森林，也不知道排列 $p$。他必须使用新的顶点编号还原出所有的边。

请为两位玩家设计策略，使其对任意合法森林和任意排列 $p$ 均能成功。

### 输入格式

你的程序将被运行两次：第一次扮演 VegiCat，第二次扮演 VegiDog。两次运行中测试用例的顺序相同。

**第一轮（First Run）**：
- 第一行包含字符串 `cat`，表示你扮演 VegiCat。
- 第二行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。接下来是各测试用例的描述。
- 每个测试用例的第一行包含两个整数 $n$ 和 $m$（$1 \le n \le 2 \cdot 10^5$，$0 \le m < n$），表示顶点数和边数。
- 接下来的 $m$ 行，每行包含两个整数 $u$ 和 $v$（$1 \le u, v \le n$，$u \ne v$），描述顶点 $u$ 和 $v$ 之间的一条无向边。
- 保证图中没有环和重边，且所有测试用例中 $n$ 的总和不超过 $2 \cdot 10^5$。

**第二轮（Second Run）**：
- 第一行包含字符串 `dog`，表示你扮演 VegiDog。
- 第二行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。接下来是各测试用例的描述。
- 每个测试用例的第一行包含一个整数 $n$（$1 \le n \le 2 \cdot 10^5$），表示顶点数。
- 第二行包含 $n$ 个整数 $b_1, b_2, \dots, b_n$（$1 \le b_i \le 2n$），表示按新顶点编号排列的分配值。
- 保证所有测试用例中 $n$ 的总和不超过 $2 \cdot 10^5$。

### 输出格式

**第一轮（First Run）**：对于每个测试用例，输出一行 $n$ 个整数 $a_1, a_2, \dots, a_n$（$1 \le a_i \le 2n$），其中 $a_i$ 是分配给顶点 $i$ 的值。

**第二轮（Second Run）**：对于每个测试用例，第一行输出一个整数 $m$，表示边数。接下来的 $m$ 行，每行输出两个整数 $u$ 和 $v$（$1 \le u, v \le n$，$u \ne v$），使用新顶点编号描述一条边。每条边恰好输出一次，顺序任意，两个端点的先后顺序也任意。如果 $m = 0$，只需输出 `0`。

### 样例

**Sample 1 - Pass 1 Input**
```
cat
4
1 0
4 3
1 2
4 3
2 3
7 2
6 4
7 1
10 7
10 9
7 9
10 5
4 8
3 7
4 10
1 2
```

**Sample 1 - Pass 1 Output**
```
1
2 5 8 5
11 11 4 11 3 7 2
10 13 12 5 3 2 16 6 19 3
```

**Sample 1 - Pass 2 Input**
```
dog
4
1
1
4
5 2 5 8
7
11 7 2 11 11 3 4
10
16 3 13 5 10 12 19 6 2 3
```

**Sample 1 - Pass 2 Output**
```
0
3
1 4
2 1
4 3
2
4 3
5 2
7
1 7
4 8
5 3
6 1
7 10
10 2
10 4
```

### 样例解释

- 在第一个测试用例中，森林只有 $1$ 个顶点且没有边。VegiCat 给该顶点分配了 $1$，VegiDog 输出 `0`。
- 在最后一个测试用例中，排列为 $p = [5, 3, 6, 4, 2, 9, 1, 8, 7, 10]$。VegiCat 分配了 $a_7 = 16$，由于 $p_7 = 1$，VegiDog 收到 $b_1 = 16$。原边 $(3, 7)$ 变为 $(p_3, p_7) = (6, 1)$；原边 $(4, 10)$ 变为 $(p_4, p_{10}) = (4, 10)$，样例中输出为 `(10, 4)`，代表同一条无向边。
- 样例仅用于说明输入输出格式。其输出对于展示的图和排列是正确的，但不保证样例中的分配方式属于一个对所有森林和排列都有效的通用策略。

---

## 题解

### 核心思路

本题的值域恰好为 $[1, 2n]$，这与 $n$ 个节点的森林的 **DFS 括号序长度 $2n$** 完美吻合！

1. **第一轮（VegiCat 编码）**：
   对森林中的每一棵连通树做一次 DFS，维护全局时间戳 `timer`（初始为 $0$）：
   - 进入节点 $u$ 时：`++timer; a[u] = timer;`（相当于在位置 `timer` 放置一个左括号 `(`）；
   - 递归访问 $u$ 的所有未访问邻居；
   - 离开节点 $u$ 时：`++timer;`（相当于在位置 `timer` 放置一个右括号 `)`）。

   每个节点恰好进入一次、离开一次，因此最终 `timer = 2n`，所有节点的权值 $a_u \in [1, 2n]$ 两两互不相同，且集合 $\{a_1, \dots, a_n\}$ 恰好标记了长度 $2n$ 的合法括号序列中全部 $n$ 个 `(` 的位置，其余 $n$ 个未出现的值即为 `)` 的位置。

2. **第二轮（VegiDog 解码）**：
   尽管顶点被任意重编号，但每个新编号 $i$ 携带的权值 $b_i$ 唯一对应了括号序列中某个 `(` 的位置。
   - 建数组 `pos[1..2n]` 初始化为 $0$，对每个 $i \in [1, n]$ 令 `pos[b[i]] = i`。
   - 维护一个栈 `st`，从小到大扫描 $t = 1, 2, \dots, 2n$：
     - 若 `pos[t] != 0`（遇到 `(`，对应节点 $u = \text{pos}[t]$）：若栈非空，则 $u$ 与栈顶 `st.back()` 之间有一条树边；然后将 $u$ 压栈。
     - 若 `pos[t] == 0`（遇到 `)`）：弹出栈顶。

   如此即可在 $O(n)$ 时间内无损还原森林中的全部边。

### 复杂度分析
- **时间复杂度**：两轮均为 $O(n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

void run_cat() {
    int T;
    cin >> T;
    while (T--) {
        int n, m;
        cin >> n >> m;
        vector<vector<int>> adj(n + 1);
        for (int i = 0; i < m; ++i) {
            int u, v;
            cin >> u >> v;
            adj[u].push_back(v);
            adj[v].push_back(u);
        }
        vector<int> a(n + 1, 0);
        int timer = 0;
        function<void(int, int)> dfs = [&](int u, int p) {
            a[u] = ++timer;
            for (int v : adj[u]) {
                if (v == p) continue;
                dfs(v, u);
            }
            ++timer;
        };
        for (int i = 1; i <= n; ++i) {
            if (!a[i]) dfs(i, 0);
        }
        for (int i = 1; i <= n; ++i) {
            cout << a[i] << (i == n ? '\n' : ' ');
        }
    }
}

void run_dog() {
    int T;
    cin >> T;
    while (T--) {
        int n;
        cin >> n;
        vector<int> pos(2 * n + 1, 0);
        for (int i = 1; i <= n; ++i) {
            int b;
            cin >> b;
            pos[b] = i;
        }
        vector<int> st;
        vector<pair<int, int>> edges;
        st.reserve(n);
        edges.reserve(n);
        for (int t = 1; t <= 2 * n; ++t) {
            if (pos[t]) {
                if (!st.empty()) {
                    edges.push_back({st.back(), pos[t]});
                }
                st.push_back(pos[t]);
            } else {
                st.pop_back();
            }
        }
        cout << edges.size() << '\n';
        for (auto [u, v] : edges) {
            cout << u << ' ' << v << '\n';
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    string role;
    cin >> role;
    if (role == "cat") run_cat();
    else run_dog();
    return 0;
}
```
