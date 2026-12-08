---
contest: "3rd UCup S29: Metropolis (+208)"
qoj_id: "1913-J"
tier: "gold"
topic: "扫描线 / 树链剖分 / 虚树思想 / 树状数组"
url: "https://qoj.ac/contest/1913"
status: "todo"
---

# 1913-J. 即时渲染分析 (Just-in-Time Render Analysis)

- **来源**：3rd UCup S29: Metropolis (+208)（[QOJ 原题场次](https://qoj.ac/contest/1913)）
- **分级**：🥇 金牌题
- **核心考点**：扫描线 / 树链剖分 / 虚树思想 / 树状数组

---

- **输入文件**：标准输入
- **输出文件**：标准输出
- **时间限制**：3 秒
- **内存限制**：1024 MB

### 题意

网页包含各种各样的元素，既有可见的 UI 元素，也有不可见的分组框架。正如你在 DOMjudge 队伍界面上看到的，它可以被划分为多个组件。这些区域以一种称为 DOM 树的层次树状结构组织起来，尽管它们之间并不一定直接相关。

你是一款全新浏览器项目的开发者。在该项目中，元素被建模为笛卡尔平面上的矩形，且它们是**良嵌套**的——也就是说，任意两个矩形要么一个严格包含另一个，要么完全不相交。

当前的渲染算法按轮次运行：浏览器在单轮迭代中渲染最外层的元素（即不被任何其他元素包含的元素）。这些元素随后被标记为已完成，并在后续迭代中被忽略。该过程不断重复，直到所有元素都被渲染完毕。因此，浏览器将一个元素的**渲染深度（render depth）**定义为：所有严格包含它的其他元素的最大渲染深度加 $1$；如果没有任何元素包含它，则其渲染深度为 $0$。

然而，现代网页往往包含越来越多的动画，使当前的渲染算法不堪重负。为了定位性能瓶颈，你的团队需要一个工具来实时分析网页结构。每个元素都有一个**动画开关**，控制它是否显示动画。为了更好地观察页面，一个元素的关键属性是它的任意部分是否正在显示动画。因此，如果一个元素包含某个（包括其自身在内）动画开关处于开启状态的元素，则称该元素是**动画态的（animated）**。

为了衡量渲染过程的每一轮迭代可能有多慢，你需要监控每一轮的资源消耗。具体来说，你需要处理动画开关的切换事件，并回答询问：当前渲染深度为给定值 $k$ 的动画态元素有多少个。

### 输入格式

第一行包含两个整数 $n$（$1 \le n \le 5 \times 10^5$）和 $q$（$1 \le q \le 5 \times 10^5$），其中 $n$ 表示元素数量，$q$ 表示事件总数。

接下来 $n$ 行，每行包含四个整数 $x_1, y_1, x_2, y_2$（$1 \le x_1 < x_2 \le 10^9$，$1 \le y_1 < y_2 \le 10^9$），表示该元素是一个左下角为 $(x_1, y_1)$、右上角为 $(x_2, y_2)$ 的矩形。任意两个矩形的边界永不相交，哪怕只有一个公共点也不存在。

接下来 $q$ 行，按时间顺序给出各个事件。每行格式为 `^ i` 或 `? k` 之一：
- `^ i` 表示切换第 $i$ 个元素（$1 \le i \le n$，按输入顺序编号）的动画开关状态（开变关，关变开）；
- `? k` 表示询问当前渲染深度为 $k$（$k \ge 0$）的动画态元素数量。

初始时，所有动画开关均处于关闭状态，且保证至少存在一个 `?` 类型的询问事件。询问中指定的渲染深度不会超过所有元素的最大渲染深度。

### 输出格式

对于每个询问事件，输出一行一个整数，表示给定渲染深度下的动画态元素数量。

### 样例

#### 样例输入
```
8 7
1 1 15 11
2 2 7 4
2 5 7 10
3 6 4 9
5 6 6 7
8 2 14 10
9 5 13 9
11 6 12 7
^ 4
^ 5
^ 8
? 0
? 1
? 2
? 3
```

#### 样例输出
```
1
2
3
1
```

---

## 题解

### 核心思路

本题分为两个部分：**扫描线还原 DOM 树**与**动态维护树链并的按深度计数**。

#### 1. 扫描线建树
由于所有矩形良嵌套且边界互不相交，包含关系自然构成一个森林（添加虚拟超级根 $0$ 使其成为一棵树，真实节点深度从 $0$ 开始）。
将每个矩形 $i$ 拆成左边界 $(x_{1,i}, \text{入}, i)$ 与右边界 $(x_{2,i}, \text{出}, i)$，按 $x$ 坐标升序扫描，用 `std::set` 维护当前与扫描线相交的所有矩形的上下边（下边记为 $(y_{1,i}, +i)$，上边记为 $(y_{2,i}, -i)$）：
- 遇到左边界 $i$ 时，在 `set` 中查找第一个大于 $y_{1,i}$ 的元素：
  - 若不存在，则 $i$ 是最外层矩形，$\text{fa}[i] = 0$；
  - 若该元素是矩形 $j$ 的上边（$-j$），则 $i$ 被 $j$ 直接包含，$\text{fa}[i] = j$；
  - 若该元素是矩形 $j$ 的下边（$+j$），则 $i$ 与 $j$ 为兄弟节点，$\text{fa}[i] = \text{fa}[j]$。
- 随后将 $(y_{1,i}, +i)$ 和 $(y_{2,i}, -i)$ 插入 `set`；遇到右边界时删除它们。

#### 2. 虚树 / DFS 序相邻 LCA 维护按深度计数
设当前开启了动画开关的节点集合为 $S$。一个节点 $u$ 是动画态的，当且仅当 $u$ 的子树中至少包含一个 $S$ 中的节点——换言之，所有动画态节点恰好是**$S$ 中所有节点到根路径的并**。

将 $S$ 中的节点按 DFS 序升序排列为 $v_1, v_2, \dots, v_m$。考虑任意深度为 $k$ 的节点 $u$：
- 若 $u$ 子树中无 $S$ 中节点，它不被任何 $v_i$ 覆盖；
- 若 $u$ 子树中含有 $S$ 中节点，这些节点在 DFS 序上必然构成一段连续区间 $[v_l, v_r]$。其中满足 $\text{dep}(v_i) \ge k$ 的点数为 $r - l + 1$，而相邻两点的 LCA 落在 $u$ 子树内（即 $\text{dep}(\text{lca}(v_i, v_{i+1})) \ge k$）的对数恰好为 $r - l$（跨出区间的相邻对的 LCA 深度严格小于 $k$）。

因此，深度为 $k$ 的动画态节点数量严格等于：
$$\sum_{i=1}^{m} [\text{dep}(v_i) \ge k] - \sum_{i=1}^{m-1} [\text{dep}(\text{lca}(v_i, v_{i+1})) \ge k]$$
（注意：当 $\text{lca}(v_i, v_{i+1})$ 为虚拟根 $0$ 时，其深度记为 $-1$，不计入任何 $k \ge 0$ 的贡献。）

于是我们只需：
1. 预处理树链剖分（支持 $O(\log n)$ 求 LCA 与 DFS 序）；
2. 用 `std::set` 按 DFS 序维护当前开启的节点集合 $S$；
3. 每次翻转节点 $u$ 时，在 `set` 中找到其前驱 `pre` 与后继 `nxt`，仅需对至多 $3$ 个深度位置执行单点 $\pm 1$ 更新；
4. 用**树状数组（BIT）**维护各深度的权值，查询 `? k` 即为后缀和查询（深度 $\ge k$ 的权值和）。

### 复杂度分析
- **时间复杂度**：扫描线建树 $O(n \log n)$，树链剖分 $O(n)$，每次操作在 `set`、LCA 和树状数组上耗时 $O(\log n)$，总时间复杂度 $O((n + q) \log n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Event {
    int x, type, id; // type: 1 = add, -1 = del
    bool operator<(const Event& o) const {
        return x < o.x;
    }
};

struct BIT {
    int n;
    vector<int> t;
    BIT(int n = 0) : n(n), t(n + 2, 0) {}
    void add(int i, int v) {
        if (i <= 0) return;
        for (; i <= n; i += i & -i) t[i] += v;
    }
    int sum(int i) const {
        int s = 0;
        for (; i > 0; i -= i & -i) s += t[i];
        return s;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    if (!(cin >> n >> q)) return 0;

    vector<int> y1(n + 1), y2(n + 1);
    vector<Event> evs;
    evs.reserve(2 * n);
    for (int i = 1; i <= n; ++i) {
        int x1, x2;
        cin >> x1 >> y1[i] >> x2 >> y2[i];
        evs.push_back({x1, 1, i});
        evs.push_back({x2, -1, i});
    }
    sort(evs.begin(), evs.end());

    // 1. 扫描线建树（0 为虚拟超级根）
    vector<int> fa(n + 1, 0);
    set<pair<int, int>> st; // (y, +id 表示下边, -id 表示上边)
    for (const auto& e : evs) {
        int i = e.id;
        if (e.type == 1) {
            auto it = st.upper_bound({y1[i], 0});
            if (it == st.end()) {
                fa[i] = 0;
            } else if (it->second < 0) {
                fa[i] = -it->second;
            } else {
                fa[i] = fa[it->second];
            }
            st.insert({y1[i], i});
            st.insert({y2[i], -i});
        } else {
            st.erase({y1[i], i});
            st.erase({y2[i], -i});
        }
    }

    vector<vector<int>> adj(n + 1);
    for (int i = 1; i <= n; ++i) adj[fa[i]].push_back(i);

    // 2. 树链剖分（迭代方式避免深树爆栈）
    vector<int> dep(n + 1, 0), sz(n + 1, 1), heavy(n + 1, 0);
    vector<int> order;
    order.reserve(n + 1);
    order.push_back(0);
    for (int idx = 0; idx < (int)order.size(); ++idx) {
        int u = order[idx];
        for (int v : adj[u]) {
            dep[v] = dep[u] + 1; // 虚拟根 dep[0] = 0，真实根 dep = 1（对应渲染深度 0）
            order.push_back(v);
        }
    }
    for (int idx = n; idx >= 0; --idx) {
        int u = order[idx];
        int mx = 0;
        for (int v : adj[u]) {
            sz[u] += sz[v];
            if (sz[v] > mx) {
                mx = sz[v];
                heavy[u] = v;
            }
        }
    }

    vector<int> top(n + 1, 0), dfn(n + 1, 0), id_of(n + 2, 0);
    int timer = 0;
    vector<pair<int, int>> stk;
    stk.push_back({0, 0});
    while (!stk.empty()) {
        auto [u, t] = stk.back();
        stk.pop_back();
        top[u] = t;
        dfn[u] = ++timer;
        id_of[timer] = u;
        for (int v : adj[u]) {
            if (v != heavy[u]) stk.push_back({v, v});
        }
        if (heavy[u]) stk.push_back({heavy[u], t});
    }

    auto lca = [&](int u, int v) {
        while (top[u] != top[v]) {
            if (dep[top[u]] < dep[top[v]]) swap(u, v);
            u = fa[top[u]];
        }
        return dep[u] < dep[v] ? u : v;
    };

    // 3. 动态维护集合 S 与深度树状数组
    BIT bit(n + 1);
    int total_weight = 0;
    auto update_dep = [&](int d, int delta) {
        if (d <= 0) return; // 虚拟根不计入真实渲染深度
        bit.add(d, delta);
        total_weight += delta;
    };

    set<int> active; // 存 dfn
    vector<char> on(n + 1, 0);

    while (q--) {
        char op;
        int x;
        cin >> op >> x;
        if (op == '^') {
            int d = dfn[x];
            if (!on[x]) {
                on[x] = 1;
                auto it = active.insert(d).first;
                bool has_l = (it != active.begin());
                bool has_r = (next(it) != active.end());
                int l_node = has_l ? id_of[*prev(it)] : 0;
                int r_node = has_r ? id_of[*next(it)] : 0;

                update_dep(dep[x], +1);
                if (has_l && has_r) update_dep(dep[lca(l_node, r_node)], +1);
                if (has_l) update_dep(dep[lca(l_node, x)], -1);
                if (has_r) update_dep(dep[lca(x, r_node)], -1);
            } else {
                on[x] = 0;
                auto it = active.find(d);
                bool has_l = (it != active.begin());
                bool has_r = (next(it) != active.end());
                int l_node = has_l ? id_of[*prev(it)] : 0;
                int r_node = has_r ? id_of[*next(it)] : 0;

                update_dep(dep[x], -1);
                if (has_l && has_r) update_dep(dep[lca(l_node, r_node)], -1);
                if (has_l) update_dep(dep[lca(l_node, x)], +1);
                if (has_r) update_dep(dep[lca(x, r_node)], +1);
                active.erase(it);
            }
        } else {
            // 渲染深度 k 对应树上 dep >= k + 1
            int ans = total_weight - bit.sum(x);
            cout << ans << '\n';
        }
    }
    return 0;
}
```
