---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-H"
tier: "silver"
topic: "图论/贪心"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-H. Idols and Fans

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥈 银牌题
- **核心考点**：图论/贪心

---

**时间限制**：4 秒

你猜怎么着？在 6202 年，小青鱼的服务器迎来了它的第 $10^6$ 名成员！没听说过？好吧，这个服务器也被称为“青鱼群”，是他的朋友们聚在一起聊算法竞赛（CP）、非算法竞赛、北大笑话、北京美食以及几乎所有话题的地方。但最重要的是，群里每天都在讨论谁是谁的偶像。

按照传统，小青鱼正在组织一场有 $n$ 名成员参加的偶像派对，成员编号从 $1$ 到 $n$。这些成员之间有 $m$ 对粉丝—偶像关系：在第 $i$ 对关系中，成员 $u_i$ 是成员 $v_i$ 的粉丝，且由 $u_i$ 送给 $v_i$ 一份礼物的花费为 $w_i$。在派对上，每位成员必须向自己的**某一位偶像**送出恰好一份特别礼物。

然而，两名成员互相送礼物会很尴尬（虽然听起来挺甜的 :p），因此**任意两名成员之间不能互相送礼物**。

请你求出礼物的最小总花费，或者判断不存在合法的安排方案。

### 输入格式

第一行包含一个整数 $T$（$1 \le T$），表示测试数据的组数。接下来是各组测试数据的描述。

对于每组测试数据：
- 第一行包含两个整数 $n$ 和 $m$（$1 \le n \le 10^6$，$0 \le m \le 10^6$），分别表示成员数量和粉丝—偶像关系的数量。
- 接下来 $m$ 行，第 $i$ 行包含三个整数 $u_i, v_i, w_i$（$1 \le u_i, v_i \le n$，$u_i \neq v_i$，$0 \le w_i \le 10^9$），表示成员 $u_i$ 是成员 $v_i$ 的粉丝，且 $u_i$ 送给 $v_i$ 礼物的花费为 $w_i$。

保证所有测试数据中 $n$ 的总和不超过 $10^6$，$m$ 的总和不超过 $10^6$。保证在每组测试数据中，每个有序对 $(u_i, v_i)$ 最多出现一次。两名成员可以互为粉丝。

### 输出格式

对于每组测试数据，输出一行一个整数，表示礼物的最小可能总花费；如果无解，输出 `-1`。

### 样例

#### 样例输入 1

```text
3
3 3
1 2 1
2 3 2
3 1 3
2 2
1 2 0
2 1 0
3 4
1 2 0
1 3 1
2 1 0
3 2 0
```

#### 样例输出 1

```text
6
-1
1
```

#### 样例解释

- 在第一组测试数据中，成员 $1$ 送给成员 $2$，成员 $2$ 送给成员 $3$，成员 $3$ 送给成员 $1$。总花费为 $1 + 2 + 3 = 6$。
- 在第二组测试数据中，成员 $1$ 和 $2$ 不得不互相送礼物，因此不存在合法方案。
- 在第三组测试数据中，成员 $1$ 送给成员 $3$，成员 $2$ 送给成员 $1$，成员 $3$ 送给成员 $2$。总花费为 $1$。

---

## 题解

### 核心思路

将 $n$ 名成员看作左部点集 $V$，将每对关系建成右部点集 $R$ 构成二分图 $B = (V, R)$：
- 若 $(u, v)$ 与 $(v, u)$ 同时存在，称它们对应同一条**双向边** $e = \{u, v\}$，在 $R$ 中建一个度数为 $2$ 的节点，分别与 $u, v$ 连边，边权为 $w(u, v), w(v, u)$；
- 若仅 $(u, v)$ 存在，称其为**单向边**，在 $R$ 中建一个度数为 $1$ 的节点，仅与 $u$ 连边，边权为 $w(u, v)$。

合法送礼方案与 $B$ 中覆盖全部左部点 $V$ 的匹配 $M$ 一一对应，且总花费相同。由于右部每个节点度数不超过 $2$，我们可以用**原始—对偶（Primal-Dual）**算法高效求解。

引入对偶变量 $y_u$（$u \in V$）与 $z_e \ge 0$（$e \in R$），满足 $y_u - z_e \le w(u, e)$。称等号成立的边为**紧边**，双向边两侧均紧称为**双紧边**。算法将 $V$ 划分为若干两两不交的连通块，每个块处于以下三种状态之一：
- **活跃块 $C$**：含 $|C| - 1$ 条内部双紧匹配边 $T(C)$ 构成生成树，恰有 $1$ 个未匹配点 $r_C$，其余点沿树边指向 $r_C$ 匹配。
- **等待块 $C$**：含 $|C| - 1$ 条内部双紧树边 $T(C)$，以及唯一一条伸出块外的匹配边 $e_{\text{root}}(C) = \{x, y\}$（$x \in C, y \notin C$，匹配给 $x$），且 $z_{e_{\text{root}}(C)} = 0$。
- **完成块 $C$**：全部 $|C|$ 个顶点均已匹配，且所用匹配边均在块内或为单向边。

初始时每个点自成一个活跃块，$y_u = 0, z_e = 0$。依次处理 $i = 1, 2, \dots, n$（此时 $i$ 仍是单点活跃块）：
只要当前活跃块 $C$ 未退出活跃状态，考察所有满足 $u \in C$ 且 $e \notin T(C)$ 的出边 $(u, e)$（此类边必满足 $z_e = 0$，松弛量为 $w(u, e) - y_u \ge 0$）：
- 若不存在这样的出边，则违反 Hall 条件，无解输出 `-1`；
- 否则取松弛量最小的边 $(u, e)$，记 $\Delta = w(u, e) - y_u$。将 $C$ 中所有点的 $y_x$ 与 $T(C)$ 中所有边的 $z_{e'}$ 同时增加 $\Delta$，对偶目标函数增加 $(|C| - |T(C)|)\Delta = \Delta$。随后：
  1. **$e$ 未匹配**：沿 $C$ 内从 $r_C$ 到 $u$ 的紧交错路增广并令 $u$ 匹配 $e$。若 $e$ 是单向边或另一端点在 $C$ 内，则 $C$ 变为**完成**；否则 $C$ 变为**等待**，以 $e$ 为边界边。退出当前循环。
  2. **$e$ 已匹配**：此时 $e$ 必是某个等待块 $C' \ne C$ 的边界边，且 $e$ 现已成为双紧边。将 $C'$ 合并入 $C$，将 $e$ 加入 $T(C)$，合并后的块仍是以 $r_C$ 为唯一未匹配点的活跃块，继续循环。

**实现优化**：无需显式维护匹配与 $y, z$，只需为每个连通块维护一棵**带全局减法懒标记的左偏树（可并最小堆）**，存储块内所有尚未弹出的出边。每次弹出堆顶即得最小 $\Delta$，累加到答案并对剩余堆打上 $-\Delta$ 标记；若遇到已被另一端点 $v$ 占有的双向边，则用并查集合并两连通块并合并两棵左偏树。由于 $T(C)$ 中的双向边两端均已弹出，堆中无需任何惰性删除。

### 复杂度分析
- **时间复杂度**：$O(\sum (n + m) \log m)$，包含边排序配对及最多 $m$ 次插入、$n - 1$ 次合并、$2n - 1$ 次弹出。
- **空间复杂度**：$O(n + m)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct RawEdge {
    int a, b, u, w;
    bool operator<(const RawEdge& o) const {
        if (a != o.a) return a < o.a;
        return b < o.b;
    }
};

struct Node {
    long long val, lazy;
    int bid, u;
    int ls, rs, dist;
};

struct DSU {
    vector<int> p;
    DSU(int n = 0) : p(n + 1) { iota(p.begin(), p.end(), 0); }
    int find(int x) { return p[x] == x ? x : p[x] = find(p[x]); }
};

void solve() {
    int n, m;
    cin >> n >> m;
    vector<RawEdge> raw(m);
    for (int i = 0; i < m; ++i) {
        int u, v, w;
        cin >> u >> v >> w;
        raw[i] = {min(u, v), max(u, v), u, w};
    }
    sort(raw.begin(), raw.end());

    vector<Node> tr(m + 1);
    tr[0] = {0, 0, -1, 0, 0, 0, 0};
    int tot = 0;

    auto apply = [&](int x, long long d) {
        if (!x) return;
        tr[x].val += d;
        tr[x].lazy += d;
    };
    auto pushdown = [&](int x) {
        if (tr[x].lazy != 0) {
            apply(tr[x].ls, tr[x].lazy);
            apply(tr[x].rs, tr[x].lazy);
            tr[x].lazy = 0;
        }
    };
    function<int(int, int)> merge = [&](int x, int y) -> int {
        if (!x || !y) return x | y;
        if (tr[x].val > tr[y].val) swap(x, y);
        pushdown(x);
        tr[x].rs = merge(tr[x].rs, y);
        if (tr[tr[x].ls].dist < tr[tr[x].rs].dist) swap(tr[x].ls, tr[x].rs);
        tr[x].dist = tr[tr[x].rs].dist + 1;
        return x;
    };

    vector<int> root(n + 1, 0);
    auto add_edge = [&](int u, long long w, int bid) {
        int id = ++tot;
        tr[id] = {w, 0, bid, u, 0, 0, 1};
        root[u] = merge(root[u], id);
    };

    int bid_cnt = 0;
    for (int i = 0; i < m; ) {
        if (i + 1 < m && raw[i].a == raw[i + 1].a && raw[i].b == raw[i + 1].b) {
            int bid = bid_cnt++;
            add_edge(raw[i].u, raw[i].w, bid);
            add_edge(raw[i + 1].u, raw[i + 1].w, bid);
            i += 2;
        } else {
            add_edge(raw[i].u, raw[i].w, -1);
            i += 1;
        }
    }

    DSU dsu(n);
    vector<int> owner(bid_cnt, 0);
    long long ans = 0;

    for (int i = 1; i <= n; ++i) {
        int r = dsu.find(i);
        while (true) {
            if (!root[r]) {
                cout << -1 << '\n';
                return;
            }
            int x = root[r];
            pushdown(x);
            long long delta = tr[x].val;
            int bid = tr[x].bid;
            int u = tr[x].u;
            root[r] = merge(tr[x].ls, tr[x].rs);

            ans += delta;
            apply(root[r], -delta);

            if (bid == -1) {
                break;
            }
            if (owner[bid] == 0) {
                owner[bid] = u;
                break;
            }
            int v = owner[bid];
            int rv = dsu.find(v);
            if (rv != r) {
                dsu.p[rv] = r;
                root[r] = merge(root[r], root[rv]);
                root[rv] = 0;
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


