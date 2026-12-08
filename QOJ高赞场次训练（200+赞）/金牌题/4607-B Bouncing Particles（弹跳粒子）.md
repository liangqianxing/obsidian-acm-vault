---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-B"
tier: "gold"
topic: "计算几何、周期性、线段求交"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-B. Bouncing Particles（弹跳粒子）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥇 金牌题
- **核心考点**：计算几何、周期性、线段求交

---

**时间限制**：2s

### 题意

*本题附带附件，你可以使用它来模拟和可视化粒子的运动。*

VegiCat 在一个 $n$ 行 $n$ 列的网格上观察粒子。左下角格子的坐标为 $(1, 1)$，横坐标从左到右递增，纵坐标从下到上递增。每个粒子都有一个水平方向（左或右）和一个竖直方向（上或下）。在每一步开始时，每个粒子按如下规则调整方向：

- 如果沿其水平方向的下一个格子在网格外，则反转其水平方向。
- 如果沿其竖直方向的下一个格子在网格外，则反转其竖直方向。

完成上述调整后，位于 $(x, y)$ 的粒子会分裂出两个子粒子：

- 一个位于 $(x - 1, y)$（若水平方向为左）或 $(x + 1, y)$（若水平方向为右）；
- 一个位于 $(x, y - 1)$（若竖直方向为下）或 $(x, y + 1)$（若竖直方向为上）。

两个子粒子都继承父粒子的水平方向和竖直方向，随后父粒子消失。

多个粒子可以同时占据同一个格子，无论它们的方向如何；它们之间不会相互作用，也不会改变彼此的方向。

在时刻 $0$，格子 $(x_0, y_0)$ 处有四个粒子，它们的方向组合分别为：
- 右、上；
- 左、上；
- 右、下；
- 左、下。

在每一步中，所有粒子同时调整方向，然后按上述规则分裂。

给定 $q$ 个查询。每个查询给出整数 $A, B, C$ 和一个时刻 $t$。对于每个查询，求出在时刻 $t$ 满足 $Ax + By + C = 0$ 且至少包含一个粒子的网格格子 $(x, y)$ 的数量。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^5$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例的第一行包含四个整数 $n, x_0, y_0, q$（$2 \le n \le 10^9$，$1 \le x_0, y_0 \le n$，$1 \le q \le 10^5$），分别表示网格为 $n$ 行 $n$ 列、初始格子为 $(x_0, y_0)$ 以及查询数量。

接下来的 $q$ 行，每行包含四个整数 $A, B, C, t$（$|A|, |B|, |C| \le 10^9$，$0 \le t \le 10^9$），描述一个在时刻 $t$ 对直线 $Ax + By + C = 0$ 的查询。保证 $A$ 和 $B$ 不同时为 $0$。

保证所有测试用例中 $q$ 的总和不超过 $10^5$。

### 输出格式

对于每个查询，输出一行一个整数：在时刻 $t$ 满足 $Ax + By + C = 0$ 且至少包含一个粒子的网格格子 $(x, y)$ 的数量。

### 样例

**Sample Input 1**
```
1
6 5 5 4
2 -1 -5 0
1 -1 0 1
11 45 14 2
1 0 -5 3
```

**Sample Output 1**
```
1
0
0
3
```

### 样例解释

（原题附有示意图）示意图展示了样例中粒子的演化过程以及所查询的直线，其中灰色格子表示直线经过的整点所在格子，所有分裂方向均已进行合法性调整。由于第三个查询的直线距离当前考虑的网格过远，图中省略了第三个查询的直线。

同一格子中方向组合相同的粒子在图中合并绘制为单个符号，省略了重数。

---

## 题解

### 核心思路

1. **横纵运动独立性**：
   考虑单个初始粒子从 $(x_0, y_0)$、初始方向 $(dx, dy) \in \{-1, +1\}^2$ 出发。在每一步分裂中，子粒子要么沿水平方向走 $1$ 步（碰壁则反转水平方向），要么沿竖直方向走 $1$ 步（碰壁则反转竖直方向），且两方向互不干扰。
   因此，经过 $t$ 步后，若某条演化路径恰好进行了 $k$ 次水平移动和 $t - k$ 次竖直移动（$0 \le k \le t$），无论这些移动的先后顺序如何，其最终位置唯一确定为：
   $$x(k) = \operatorname{pos}(x_0, dx, k), \qquad y(t - k) = \operatorname{pos}(y_0, dy, t - k)$$
   其中 $\operatorname{pos}(u, d, s)$ 表示从一维坐标 $u \in [1, n]$、初始方向 $d$ 出发在 $[1, n]$ 间反弹走 $s$ 步后的位置。

2. **周期性与 $45^\circ$ 折线分解**：
   一维反弹函数 $\operatorname{pos}(u, d, s)$ 具有周期 $P = 2(n - 1)$。具体地，将坐标平移至 $[0, n-1]$ 后，有
   $$\operatorname{pos}(u, d, s) = 1 + \min(r, P - r), \quad r = ((u - 1 + d \cdot s) \bmod P + P) \bmod P$$
   当 $k$ 增加 $P$ 时，$x(k)$ 和 $y(t-k)$ 同时回到原点，因此只需考虑 $k \in [0, \min(t, P - 1)]$。
   随着 $k$ 递增 $1$，$x(k)$ 每次变化 $\pm 1$，$y(t-k)$ 也每次变化 $\pm 1$，轨迹是一条在 $n \times n$ 网格内按 $45^\circ$ 方向行进并碰壁反弹的折线。在一个周期 $P = 2(n-1)$ 内，横坐标和纵坐标各至多碰壁反弹 $2$ 次，因此每组初始方向 $(dx, dy)$ 的轨迹可拆分为**至多 $5$ 条 $45^\circ$ 离散线段**，四组初始方向合计**至多 $20$ 条离散线段**。

3. **直线与离散线段求交及区间合并**：
   每条离散线段可参数化为 $x = x_s + \sigma_x i,\; y = y_s + \sigma_y i$（$0 \le i \le L$，$\sigma_x, \sigma_y \in \{-1, +1\}$）。代入直线方程 $Ax + By + C = 0$：
   $$(A\sigma_x + B\sigma_y) i + (Ax_s + By_s + C) = 0$$
   - 若 $A\sigma_x + B\sigma_y \ne 0$：至多有一个整数解 $i$，检验是否整除且 $0 \le i \le L$ 即可得交点。
   - 若 $A\sigma_x + B\sigma_y = 0$：若 $Ax_s + By_s + C = 0$，则整条线段均在直线上；否则无交点。

   将所有合法交点（视为单点区间）与重合线段投影到 $x$ 轴（当 $B = 0$ 时投影到 $y$ 轴），做一次排序与区间合并，区间长度总和即为去重后的格子总数。

### 复杂度分析
- **时间复杂度**：每次查询拆出至多 $20$ 条线段并排序合并，单次查询 $O(1)$，总时间复杂度 $O(q)$。
- **空间复杂度**：$O(1)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
using i128 = __int128_t;

struct Seg {
    i64 x, y, dx, dy, len;
};

// 返回一维坐标 u in [1, n] 初始方向 d 走 s 步后的 (位置, 下一步方向)
pair<i64, i64> get_state(i64 n, i64 u, i64 d, i64 s) {
    i64 P = 2 * (n - 1);
    if (u == 1 && d == -1) d = 1;
    if (u == n && d == 1) d = -1;
    i64 r = ((u - 1 + d * s) % P + P) % P;
    i64 pos = (r <= n - 1) ? (r + 1) : (P - r + 1);
    i64 r2 = ((r + d) % P + P) % P;
    i64 pos2 = (r2 <= n - 1) ? (r2 + 1) : (P - r2 + 1);
    return {pos, pos2 - pos};
}

void add_segments(i64 n, i64 x0, i64 y0, i64 dx0, i64 dy0, i64 t, vector<Seg>& segs) {
    i64 P = 2 * (n - 1);
    i64 rem = min(t, P - 1);
    auto [cx, vx] = get_state(n, x0, dx0, 0);
    auto [cy, _] = get_state(n, y0, dy0, t);
    if (rem == 0) {
        segs.push_back({cx, cy, 1, 1, 0});
        return;
    }
    auto [cy1, __] = get_state(n, y0, dy0, t - 1);
    i64 vy = cy1 - cy;
    while (rem > 0) {
        if (cx == 1 && vx == -1) vx = 1;
        if (cx == n && vx == 1) vx = -1;
        if (cy == 1 && vy == -1) vy = 1;
        if (cy == n && vy == 1) vy = -1;
        i64 step_x = (vx == 1) ? (n - cx) : (cx - 1);
        i64 step_y = (vy == 1) ? (n - cy) : (cy - 1);
        i64 step = min({rem, step_x, step_y});
        segs.push_back({cx, cy, vx, vy, step});
        cx += vx * step;
        cy += vy * step;
        rem -= step;
    }
}

void solve() {
    i64 n, x0, y0;
    int q;
    cin >> n >> x0 >> y0 >> q;
    while (q--) {
        i64 A, B, C, t;
        cin >> A >> B >> C >> t;
        vector<Seg> segs;
        segs.reserve(24);
        for (i64 dx : {-1, 1}) {
            for (i64 dy : {-1, 1}) {
                add_segments(n, x0, y0, dx, dy, t, segs);
            }
        }
        vector<pair<i64, i64>> intervals;
        intervals.reserve(24);
        for (const auto& s : segs) {
            i128 k1 = (i128)A * s.dx + (i128)B * s.dy;
            i128 k0 = (i128)A * s.x + (i128)B * s.y + C;
            if (k1 == 0) {
                if (k0 == 0) {
                    i64 p1 = (B != 0) ? s.x : s.y;
                    i64 p2 = (B != 0) ? (s.x + s.dx * s.len) : (s.y + s.dy * s.len);
                    if (p1 > p2) swap(p1, p2);
                    intervals.push_back({p1, p2});
                }
            } else {
                if ((-k0) % k1 == 0) {
                    i128 idx = (-k0) / k1;
                    if (idx >= 0 && idx <= s.len) {
                        i64 p = (B != 0) ? (s.x + s.dx * (i64)idx) : (s.y + s.dy * (i64)idx);
                        intervals.push_back({p, p});
                    }
                }
            }
        }
        if (intervals.empty()) {
            cout << 0 << '\n';
            continue;
        }
        sort(intervals.begin(), intervals.end());
        i64 ans = 0, curL = intervals[0].first, curR = intervals[0].second;
        for (size_t i = 1; i < intervals.size(); ++i) {
            if (intervals[i].first <= curR + 1) {
                curR = max(curR, intervals[i].second);
            } else {
                ans += curR - curL + 1;
                curL = intervals[i].first;
                curR = intervals[i].second;
            }
        }
        ans += curR - curL + 1;
        cout << ans << '\n';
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
