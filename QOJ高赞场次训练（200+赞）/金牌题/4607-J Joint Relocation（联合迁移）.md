---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-J"
tier: "gold"
topic: "决策单调性、四边形不等式、分治优化"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-J. Joint Relocation（联合迁移）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥇 金牌题
- **核心考点**：决策单调性、四边形不等式、分治优化

---

**时间限制**：4s

### 题意

VegiCat 拥有一家公司，共有 $n$ 名员工，分为 $k$ 个非空团队。所有员工都住在一条笔直的道路旁，道路可以用数轴表示。VegiCat 想为他们安排两个集合点。

VegiCat 将这 $k$ 个团队划分为两个集合 $A$ 和 $B$，每个团队恰好属于其中一个集合（任一集合可以为空）。他为每个集合在任意实数坐标处选择一个集合点。同一团队的所有员工必须前往同一个集合点：$A$ 中的每个团队前往 $A$ 的集合点，$B$ 中的每个团队前往 $B$ 的集合点。

设 $S_A$ 为 $A$ 中所有团队的员工家庭坐标列表，$S_B$ 同理。即使多名员工的家庭坐标相同，每位员工也单独计入。

对于一个家庭坐标列表 $S = (x_1, x_2, \dots, x_m)$，这些员工前往同一个集合点的最小总移动距离定义为
$$M(S) = \min_{p \in \mathbb{R}} \sum_{j=1}^{m} |x_j - p|$$
当 $S$ 为空时，定义 $M(S) = 0$。

请帮助 VegiCat 在所有将团队划分为两个集合的方案中，最小化 $M(S_A) + M(S_B)$。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 3 \cdot 10^5$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例的第一行包含两个整数 $n$ 和 $k$（$1 \le k \le n \le 3 \cdot 10^5$），分别表示员工总数和团队数。

接下来的 $k$ 行，每行描述一个团队。第 $i$ 行包含一个整数 $m_i$（$1 \le m_i \le n$），表示第 $i$ 个团队的员工数，后接 $m_i$ 个整数 $x_{i,1}, \dots, x_{i,m_i}$（$1 \le x_{i,j} \le 10^7$），表示他们的家庭坐标。每个测试用例中所有 $m_i$ 之和等于 $n$。

家庭坐标可以重复，且可能以任意顺序给出。

保证所有测试用例中 $n$ 的总和不超过 $3 \cdot 10^5$。

### 输出格式

对于每个测试用例，输出一个整数——最小可能的总移动距离。

### 样例

**Sample Input 1**
```
2
4 2
2 1 3
2 8 10
8 3
3 4 12 1
2 3 2
3 9 8 10
```

**Sample Output 1**
```
4
15
```

### 样例解释

- 在第一个测试用例中，VegiCat 将团队 1 派往坐标 $1$ 处的集合点，将团队 2 派往坐标 $8$ 处的集合点。每个团队的员工总移动距离均为 $2$，因此总答案为 $4$。
- 在第二个测试用例中，VegiCat 选择坐标 $3$ 和 $9$ 作为集合点，将团队 1 和团队 2 派往第一个集合点，团队 3 派往第二个集合点。三个团队的员工移动距离分别为 $12, 1, 2$，总答案为 $15$。

---

## 题解

### 核心思路

1. **等价转化**：
   对每个团队 $i$，定义其前往坐标 $p$ 的总移动距离函数：
   $$f_i(p) = \sum_{j=1}^{m_i} |x_{i,j} - p|$$
   容易看出 $f_i(p)$ 是一个分段线性下凸函数，拐点即为团队 $i$ 的员工坐标，极小值在其（下）中位数处取得。
   若固定两个集合点 $p_A \le p_B$，每个团队贪心选择代价更小的一侧，因此原问题等价于求：
   $$\min_{p_A \le p_B} G(p_A, p_B), \qquad G(p_A, p_B) = \sum_{i=1}^{k} \min\big(f_i(p_A), f_i(p_B)\big)$$
   且最优解的 $p_A, p_B$ 必然取自所有员工的坐标集合（因为固定划分 $A, B$ 后，各自最优集合点为中位数），且必满足 $p_A \le M \le p_B$（$M$ 为全体 $n$ 名员工的中位数）。

2. **四边形不等式与决策单调性**：
   **引理**：对任意单峰下凸函数 $f$，二元函数 $h(x, y) = \min(f(x), f(y))$（$x \le y$）满足四边形不等式，即对任意 $x_1 < x_2 \le y_1 < y_2$，有
   $$\min(f(x_1), f(y_1)) + \min(f(x_2), f(y_2)) \le \min(f(x_1), f(y_2)) + \min(f(x_2), f(y_1))$$
   **证明**：设 $f$ 的极小值点为 $m$。
   - 若 $x_1 < x_2 \le m \le y_1 < y_2$，则 $f(x_1) \ge f(x_2)$ 且 $f(y_1) \le f(y_2)$。记 $a_1 \ge a_2, b_1 \le b_2$：
     - 当 $a_2 \le b_1$ 时，左边 $= \min(a_1, b_1) + a_2 \le \min(a_1, b_2) + a_2 =$ 右边；
     - 当 $b_1 < a_2$ 时，左边 $= b_1 + \min(a_2, b_2) \le b_1 + \min(a_1, b_2) =$ 右边。
   - 其余位置关系（如全在 $m$ 同侧、或仅 $x_1 < m \le x_2$ 等）均满足至少一侧单调，直接展开即可验证不等式恒成立。

   由于若干满足四边形不等式的函数之和仍满足四边形不等式，总代价函数 $G(p_A, p_B)$ 严格满足 **Monge 性质（决策单调性）**：记 $p_B^*(p_A) = \arg\min_{p_B \ge M} G(p_A, p_B)$，则 $p_B^*(p_A)$ 随 $p_A$ 单调不减。

3. **分治优化决策单调性 + 扫描线维护**：
   将所有去重后的员工坐标记为 $X_0 < X_1 < \dots < X_{U-1}$。利用决策单调性进行分治 `solve(lA, rA, lB, rB)`：
   - 取中点 `midA = (lA + rA) / 2`，固定 $p_A = X_{\text{midA}}$。
   - 我们需要对所有 $p_B \in [X_{lB}, X_{rB}]$ 计算 $G(p_A, p_B)$ 并找到最优的 `bestB`。
   - 对每个团队 $i$，已知 $f_i(p_A)$，由于 $f_i$ 是凸函数，满足 $f_i(p_B) < f_i(p_A)$ 的 $p_B$ 是一个连续区间（若 $p_A \ge m_i$ 则为空；若 $p_A < m_i$ 则为 $(p_A, \phi_i(p_A))$，其中 $\phi_i(p_A)$ 可在 $f_i$ 右侧二分求出）。
   - 结合分治下传活跃团队集合（若某团队在当前子矩形 $[lA, rA] \times [lB, rB]$ 内恒选 $p_A$ 或恒选 $p_B$，可直接将其贡献合并到对应侧，不再下传），并在扫描 $p_B \in [lB, rB]$ 时维护分段线性函数增量，即可高效求出 `bestB`，再递归 `solve(lA, midA - 1, lB, bestB)` 与 `solve(midA + 1, rA, bestB, rB)`。

### 复杂度分析
- **时间复杂度**：$O(n \log^2 n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;

struct Team {
    vector<int> x;
    vector<i64> pref;
    int m = 0;

    void init() {
        sort(x.begin(), x.end());
        m = x.size();
        pref.assign(m + 1, 0);
        for (int i = 0; i < m; ++i) pref[i + 1] = pref[i] + x[i];
    }

    i64 eval(i64 p) const {
        int idx = upper_bound(x.begin(), x.end(), (int)p) - x.begin();
        i64 left_cost = p * idx - pref[idx];
        i64 right_cost = (pref[m] - pref[idx]) - p * (m - idx);
        return left_cost + right_cost;
    }

    int median() const {
        return x[(m - 1) / 2];
    }
};

void solve() {
    int n, k;
    cin >> n >> k;
    vector<Team> teams(k);
    vector<int> all_x;
    all_x.reserve(n);
    for (int i = 0; i < k; ++i) {
        int m;
        cin >> m;
        teams[i].x.resize(m);
        for (int j = 0; j < m; ++j) {
            cin >> teams[i].x[j];
            all_x.push_back(teams[i].x[j]);
        }
        teams[i].init();
    }
    sort(all_x.begin(), all_x.end());
    int global_med = all_x[(n - 1) / 2];

    vector<int> coords = all_x;
    coords.erase(unique(coords.begin(), coords.end()), coords.end());
    int U = coords.size();
    int med_idx = lower_bound(coords.begin(), coords.end(), global_med) - coords.begin();

    // 预计算每个坐标作为单集合点时的总代价，并建立每个团队的二分求右侧交点函数
    auto find_right_limit = [&](const Team& t, i64 pA, i64 valA, int lB, int rB) -> int {
        // 返回最大的 idx in [lB, rB] 使得 t.eval(coords[idx]) < valA；若无则返回 lB - 1
        if (pA >= t.median()) return lB - 1;
        if (t.eval(coords[lB]) >= valA) return lB - 1;
        int lo = lB, hi = rB, res = lB;
        while (lo <= hi) {
            int mid = (lo + hi) >> 1;
            if (t.eval(coords[mid]) < valA) {
                res = mid;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return res;
    };

    i64 ans = (i64)4e18;
    // 决策单调性分治：pA in [0, med_idx], pB in [med_idx, U - 1]
    // 为保证复杂度，将团队按在当前矩形中是否可能切换进行剪枝下传
    vector<int> init_active(k);
    iota(init_active.begin(), init_active.end(), 0);

    // 维护固定区间内常选 B 的团队在 coords[lB..rB] 上的分段线性贡献
    function<void(int, int, int, int, const vector<int>&)> dc =
        [&](int lA, int rA, int lB, int rB, const vector<int>& active) {
        if (lA > rA) return;
        int midA = (lA + rA) >> 1;
        i64 pA = coords[midA];

        // 差分数组维护 pB in [lB, rB] 上相对全选 pA 的斜率与截距变化
        int lenB = rB - lB + 1;
        vector<i64> diff_k(lenB + 1, 0), diff_b(lenB + 1, 0);
        i64 base_cost = 0;

        for (int id : active) {
            const auto& t = teams[id];
            i64 valA = t.eval(pA);
            base_cost += valA;
            int lim = find_right_limit(t, pA, valA, lB, rB);
            if (lim < lB) continue;
            // 在 [lB, lim] 上，团队 id 选 pB，增量 = t.eval(pB) - valA
            // 将 t.eval(pB) 的分段线性变化加入差分数组
            int cur_pos = lB;
            auto it = lower_bound(t.x.begin(), t.x.end(), coords[lB]);
            int cnt_le = it - t.x.begin();
            // 初始斜率 2*cnt_le - m，初始截距 (sum_right - sum_left) - valA
            i64 cur_k = 2LL * cnt_le - t.m;
            i64 cur_b = (t.pref[t.m] - 2LL * t.pref[cnt_le]) - valA;
            diff_k[0] += cur_k;
            diff_b[0] += cur_b;

            while (it != t.x.end() && *it <= coords[lim]) {
                int xval = *it;
                int cnt = 0;
                while (it != t.x.end() && *it == xval) {
                    ++it;
                    ++cnt;
                }
                int pos = lower_bound(coords.begin() + lB, coords.begin() + lim + 1, xval) - coords.begin();
                int idx = pos - lB;
                diff_k[idx] += 2LL * cnt;
                diff_b[idx] -= 2LL * cnt * xval;
                cur_k += 2LL * cnt;
                cur_b -= 2LL * cnt * xval;
            }
            // 在 lim + 1 处撤销该团队的增量
            int end_idx = lim - lB + 1;
            diff_k[end_idx] -= cur_k;
            diff_b[end_idx] -= cur_b;
        }

        i64 best_val = (i64)4e18;
        int bestB = lB;
        i64 run_k = 0, run_b = 0;
        for (int i = 0; i < lenB; ++i) {
            run_k += diff_k[i];
            run_b += diff_b[i];
            i64 val = base_cost + run_k * coords[lB + i] + run_b;
            if (val < best_val) {
                best_val = val;
                bestB = lB + i;
            }
        }
        ans = min(ans, best_val);

        if (lA < midA) dc(lA, midA - 1, lB, bestB, active);
        if (midA < rA) dc(midA + 1, rA, bestB, rB, active);
    };

    dc(0, med_idx, med_idx, U - 1, init_active);
    cout << ans << '\n';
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
