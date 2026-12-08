---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-A"
tier: "silver"
topic: "图论/生成树"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-A. Two Spanning Trees（两棵生成树）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥈 银牌题
- **核心考点**：图论/生成树

---

- **时间限制**：1 秒
- **内存限制**：1024 MiB

### 题意

Alice 和 Bob 正在参加一场比赛，比赛由若干个独立的回合组成。

每个回合的规则如下：两名玩家各自会得到一张包含 $n$ 个顶点和 $m$ 条边的简单（无自环、无重边）连通无向图。两名玩家的 $n$ 和 $m$ 相同，但图的结构可能不同。最先在自己的图中找到一棵生成树的玩家获胜；如果双方都很快找到了生成树，则该回合判为平局。为了简化输出，每张图的边都按 $1$ 到 $m$ 编号，玩家只需要提交他们找到的生成树所包含的边编号即可。

Alice 最近学了很多求生成树的算法，她确信这场比赛会很轻松。另一方面，Bob 根本不懂任何求生成树的算法，但他有自己的策略：他寄希望于出题人太懒，没有准备两张不同的图，所以他只需直接抄袭 Alice 的答案提交给评测机即可。过去这招一直挺管用。然而，Alice 最近开始怀疑 Bob 作弊，因此她打算揭穿 Bob 的肮脏把戏。

距离比赛结束还剩 $t$ 个回合，Alice 希望能尽可能多地获胜。为此，在每个回合中，她都想在自己的图中寻找这样一棵生成树：它对应的边编号集合在 Bob 的图中**不**构成一棵生成树。结果发现这有点困难，现在 Alice 想知道，这样的生成树是否存在。

### 输入格式

第一行包含一个整数 $t$（$1 \le t \le 2500$），表示剩余的回合数。

每个回合的描述第一行包含两个整数 $n$ 和 $m$（$2 \le n \le 5000$，$n - 1 \le m \le \min\left(5000, \frac{n(n-1)}{2}\right)$），分别表示图中的顶点数和边数。

接下来 $m$ 行描述边。其中第 $i$ 行包含四个整数 $u_A, v_A, u_B, v_B$（$1 \le u_A, v_A, u_B, v_B \le n$，$u_A \ne v_A$，$u_B \ne v_B$），表示 Alice 的图中第 $i$ 条边连接顶点 $u_A$ 和 $v_A$，而 Bob 的图中第 $i$ 条边连接顶点 $u_B$ 和 $v_B$。保证两张图均为简单连通图。

保证所有回合中 $n$ 的总和与 $m$ 的总和均不超过 $5000$。

### 输出格式

对于每个回合，判断 Alice 的图中是否存在一棵生成树，使得对应编号的边在 Bob 的图中不构成生成树。如果存在，输出一行 `YES`；否则输出一行 `NO`。

### 样例

#### 样例输入
```text
3
2 1
1 2 2 1
4 4
1 2 1 2
2 3 2 3
3 4 3 4
1 4 1 3
4 4
1 2 1 2
2 3 2 3
3 4 3 4
1 3 1 4
```

#### 样例输出
```text
NO
YES
NO
```

### 样例解释

- 第一个回合中，两名玩家得到的都是图 A（仅有一条连接顶点 $1, 2$ 的边），因此不存在满足条件的生成树。
- 第二个回合中，Alice 得到的是图 B（四元环 $1-2-3-4-1$），Bob 得到的是图 C（路径 $1-2-3-4$ 加上边 $1-3$）。此时 Alice 可以提交边集 $[1, 2, 4]$ 作为答案：这些边在图 B 中构成一棵生成树，但在图 C 中构成环 $1-2-3-1$ 而不连通顶点 $4$，不是生成树。
- 第三个回合中，Alice 得到的是图 C，Bob 得到的是图 B。图 C 的任意一棵生成树（共有 3 棵）在图 B 中也都恰好构成一棵生成树。

---

## 题解

### 核心思路

题目等价于判断：是否存在一个大小为 $n - 1$ 的边集 $T'$，在图 $A$ 中构成生成树，但在图 $B$ 中**不**构成生成树（即在图 $B$ 中包含环）。从环空间的角度看，这等价于判断图 $B$ 中是否存在一个非空环边集，在图 $A$ 中**不包含任何环**。

1. **寻找公共生成树**：
   先在图 $A$ 中任取一棵生成树 $T$（含 $n - 1$ 条边）。如果 $T$ 在图 $B$ 中不构成生成树，则直接输出 `YES`。否则，$T$ 是两张图的公共生成树。记剩余 $k = m - (n - 1)$ 条非树边为 $e_1, \dots, e_k$。

2. **基本环与包含条件**：
   对每条非树边 $e$，记 $S_A(e) \subseteq T$ 为 $e$ 的两端点在图 $A$ 的生成树 $T$ 上的路径边集，$S_B(e) \subseteq T$ 为在图 $B$ 的生成树 $T$ 上的路径边集。
   - 若存在某条非树边 $e$ 满足 $S_A(e) \not\subseteq S_B(e)$，则存在树边 $f \in S_A(e) \setminus S_B(e)$。将 $T$ 中的 $f$ 替换为 $e$ 得到 $T' = (T \setminus \{f\}) \cup \{e\}$：$T'$ 在图 $A$ 中仍是生成树，但在图 $B$ 中包含基本环 $S_B(e) \cup \{e\}$，不是生成树，直接输出 `YES`。
   - 否则，必有 $\forall e,\ S_A(e) \subseteq S_B(e)$。

3. **转化为有向图含红边环判定**：
   将每条树边 $f \in T$ 和每条非树边 $e \notin T$ 各自视作一个顶点，构造二分有向图 $G$：
   - 若 $f \in S_A(e)$，连双向**蓝边** $e \leftrightarrow f$；
   - 若 $f \in S_B(e) \setminus S_A(e)$，连单向**红边** $e \to f$。

   **核心结论**：在 $\forall e,\ S_A(e) \subseteq S_B(e)$ 的前提下，存在满足条件的生成树，当且仅当图 $G$ 中存在一个**至少包含一条红边**的有向环。
   - **必要性**：在图 $B$ 中选若干条非树边异或出环，若没有红边参与，则图 $B$ 中的环在图 $A$ 中也必然包含环；若红边不在任何环中，则无法通过环上的外来边消去所有图 $A$ 中的环。
   - **充分性**：取图中一个包含红边的**最小有向环**（无弦）。环上相邻的蓝边段在图 $A$ 中构成若干互不相交的简单环，而每条红边恰好向下一个简单环贡献了至少一条“外来边”且不会与其他非树边的 $S_A$ 发生抵消，从而将所有图 $A$ 中的环全部破坏，得到一个在图 $B$ 中是环、在图 $A$ 中无环的边集。

4. **高效实现**：
   判断有向图中是否存在包含红边的环，只需对图 $G$ 求强连通分量（SCC），检查是否存在某条红边 $e \to f$ 满足 $e$ 和 $f$ 在同一个强连通分量中。
   由于 $\sum m \le 5000$，总点数 $V = m \le 5000$，可以用 `bitset<5005>` 存邻接矩阵与反图，配合 **Kosaraju 算法**在 $O(m^2 / w)$ 时间内求出所有 SCC。

### 复杂度分析
- **时间复杂度**：$O\left(\sum \left(m \cdot n + \frac{m^2}{w}\right)\right)$，其中 $w = 64$，由于 $\sum n, \sum m \le 5000$，运行速度极快。
- **空间复杂度**：$O\left(\frac{m^2}{w}\right)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXM = 5005;

struct DSU {
    vector<int> fa;
    DSU(int n) : fa(n + 1) { iota(fa.begin(), fa.end(), 0); }
    int find(int x) { return fa[x] == x ? x : fa[x] = find(fa[x]); }
    bool unite(int a, int b) {
        a = find(a);
        b = find(b);
        if (a == b) return false;
        fa[a] = b;
        return true;
    }
};

bitset<MAXM> adj[MAXM], radj[MAXM], unvis;
vector<int> order;
int scc[MAXM];

void dfs1(int u) {
    unvis.reset(u);
    while (true) {
        bitset<MAXM> nxt = adj[u] & unvis;
        int v = static_cast<int>(nxt._Find_first());
        if (v == MAXM) break;
        dfs1(v);
    }
    order.push_back(u);
}

void dfs2(int u, int cid) {
    unvis.reset(u);
    scc[u] = cid;
    while (true) {
        bitset<MAXM> nxt = radj[u] & unvis;
        int v = static_cast<int>(nxt._Find_first());
        if (v == MAXM) break;
        dfs2(v, cid);
    }
}

void solve() {
    int n, m;
    cin >> n >> m;
    vector<int> uA(m), vA(m), uB(m), vB(m);
    for (int i = 0; i < m; ++i) {
        cin >> uA[i] >> vA[i] >> uB[i] >> vB[i];
    }

    DSU dsuA(n), dsuB(n);
    vector<int> tree_edges, non_tree_edges;
    vector<vector<pair<int, int>>> gA(n + 1), gB(n + 1);

    for (int i = 0; i < m; ++i) {
        if (dsuA.unite(uA[i], vA[i])) {
            int tid = static_cast<int>(tree_edges.size());
            tree_edges.push_back(i);
            if (!dsuB.unite(uB[i], vB[i])) {
                // T 在图 B 中不是生成树
                cout << "YES\n";
                return;
            }
            gA[uA[i]].push_back({vA[i], tid});
            gA[vA[i]].push_back({uA[i], tid});
            gB[uB[i]].push_back({vB[i], tid});
            gB[vB[i]].push_back({uB[i], tid});
        } else {
            non_tree_edges.push_back(i);
        }
    }

    int nt = n - 1;
    int k = static_cast<int>(non_tree_edges.size());
    if (k == 0) {
        cout << "NO\n";
        return;
    }

    // 预处理两棵生成树的父节点、深度和父边编号
    vector<int> faA(n + 1), depA(n + 1), peA(n + 1, -1);
    vector<int> faB(n + 1), depB(n + 1), peB(n + 1, -1);

    auto build_tree = [&](const vector<vector<pair<int, int>>>& g,
                          vector<int>& fa, vector<int>& dep, vector<int>& pe) {
        vector<int> q = {1};
        fa[1] = 0;
        dep[1] = 0;
        for (size_t head = 0; head < q.size(); ++head) {
            int u = q[head];
            for (auto [v, eid] : g[u]) {
                if (v == fa[u]) continue;
                fa[v] = u;
                dep[v] = dep[u] + 1;
                pe[v] = eid;
                q.push_back(v);
            }
        }
    };

    build_tree(gA, faA, depA, peA);
    build_tree(gB, faB, depB, peB);

    for (int i = 0; i < m; ++i) {
        adj[i].reset();
        radj[i].reset();
    }

    vector<bitset<MAXM>> red_edges(k);
    for (int idx = 0; idx < k; ++idx) {
        int ei = non_tree_edges[idx];
        int node = nt + idx;

        bitset<MAXM> inA, inB;
        int x = uA[ei], y = vA[ei];
        while (x != y) {
            if (depA[x] < depA[y]) swap(x, y);
            inA.set(peA[x]);
            x = faA[x];
        }
        x = uB[ei];
        y = vB[ei];
        while (x != y) {
            if (depB[x] < depB[y]) swap(x, y);
            inB.set(peB[x]);
            x = faB[x];
        }

        // 若 S_A(e) 不是 S_B(e) 的子集，直接有解
        if ((inA & inB) != inA) {
            cout << "YES\n";
            return;
        }

        red_edges[idx] = inB ^ inA;
        adj[node] = inB; // 包含蓝边 S_A(e) 和红边 S_B(e) \ S_A(e)
        for (int f = static_cast<int>(inB._Find_first()); f != MAXM;
             f = static_cast<int>(inB._Find_next(f))) {
            radj[f].set(node);
        }
        for (int f = static_cast<int>(inA._Find_first()); f != MAXM;
             f = static_cast<int>(inA._Find_next(f))) {
            adj[f].set(node);
            radj[node].set(f);
        }
    }

    // Kosaraju 求 SCC
    order.clear();
    unvis.reset();
    for (int i = 0; i < m; ++i) unvis.set(i);
    for (int i = 0; i < m; ++i) {
        if (unvis.test(i)) dfs1(i);
    }

    unvis.reset();
    for (int i = 0; i < m; ++i) unvis.set(i);
    int cid = 0;
    for (int i = m - 1; i >= 0; --i) {
        int u = order[i];
        if (unvis.test(u)) dfs2(u, ++cid);
    }

    // 检查是否存在红边 e -> f 使得 e 和 f 在同一 SCC 中
    for (int idx = 0; idx < k; ++idx) {
        int node = nt + idx;
        for (int f = static_cast<int>(red_edges[idx]._Find_first()); f != MAXM;
             f = static_cast<int>(red_edges[idx]._Find_next(f))) {
            if (scc[node] == scc[f]) {
                cout << "YES\n";
                return;
            }
        }
    }

    cout << "NO\n";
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

