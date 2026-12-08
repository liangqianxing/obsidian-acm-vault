---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-M"
tier: "gold"
topic: "计算几何、坐标变换、分段二次函数积分"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-M. 两个凸孔 (Two Convex Holes)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥇 金牌题
- **核心考点**：计算几何、坐标变换、分段二次函数积分

---

- **时间限制**：5 seconds
- **内存限制**：1024 megabytes

### 题目描述

考虑三维笛卡尔坐标系中的两个不透明平面 $z = z_1$ 和 $z = z_2$（$z_1 < z_2$）。每个平面上都有一个凸多边形孔洞，分别记为 $P_1$ 和 $P_2$，允许光线穿过。

有一个点光源 $L$ 在平面 $z = z_0$（$z_2 < z_0$）内沿平行于 $xOy$ 平面的方向运动。光源在 $t = 0$ 时刻从初始位置 $(x_0, y_0, z_0)$ 出发，以恒定速度 $v = (v_x, v_y, 0)$ 运动。因此，在任意时刻 $t$，光源的位置为 $(x_0 + v_x t, y_0 + v_y t, z_0)$。

对于平面 $z = 0$ 上的一个点 $A$，定义它在时刻 $t$ 被照亮，当且仅当线段 $LA$ 同时与多边形 $P_1$ 和 $P_2$ 的内部（包含边界）相交。时刻 $t$ 的被照亮面积记为 $f(t)$，即平面 $z = 0$ 上所有被照亮的点所构成的区域面积。

定义时间段 $[t_1, t_2]$ 内的平均被照亮面积为 $\mathbb{E}[f(t) \mid t \sim U(t_1, t_2)]$，即假设 $t$ 是在 $[t_1, t_2]$ 上均匀分布的随机变量时，$f(t)$ 在区间 $[t_1, t_2]$ 上的期望值。

给定多个时间段 $[t_1, t_2]$，你的任务是求出每个时间段内的平均被照亮面积。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。

对于每个测试用例：
- 第一行包含五个整数 $x_0, y_0, z_0, v_x, v_y$（$-10^5 \le x_0, y_0 \le 10^5,\ 1 \le z_0 \le 10^5,\ -10^3 \le v_x, v_y \le 10^3$），表示光源的初始位置 $(x_0, y_0, z_0)$ 及其速度向量 $v = (v_x, v_y, 0)$。保证 $v \neq (0, 0, 0)$。
- 第二行包含两个整数 $n_1$ 和 $z_1$（$3 \le n_1 \le 10^5,\ 1 \le z_1 \le 10^5$），表示多边形 $P_1$ 的顶点数和 $z_1$ 的值。接下来的 $n_1$ 行，每行包含两个整数 $x_i, y_i$（$-10^5 \le x_i, y_i \le 10^5$），按逆时针顺序描述 $P_1$ 的顶点。
- 接下来一行包含两个整数 $n_2$ 和 $z_2$（$3 \le n_2 \le 10^5,\ 1 \le z_2 \le 10^5$），表示多边形 $P_2$ 的顶点数和 $z_2$ 的值。接下来的 $n_2$ 行，每行包含两个整数 $x_j, y_j$（$-10^5 \le x_j, y_j \le 10^5$），按逆时针顺序描述 $P_2$ 的顶点。
- 保证对于 $P_1$ 和 $P_2$，均不存在三点或以上共线的情况。
- 接下来一行包含一个整数 $q$（$1 \le q \le 10^5$），表示询问数量。接下来的 $q$ 行，每行包含两个整数 $t_1$ 和 $t_2$（$0 \le t_1 \le t_2 \le 10^3$），表示一个时间段。

保证所有测试用例的 $n_1 + n_2$ 之和与 $q$ 之和分别不超过 $10^5$，且满足 $z_1 < z_2 < z_0$。

### 输出格式

对于每个询问，输出一个实数，表示平均被照亮面积。当且仅当你的答案与标准答案的相对误差或绝对误差不超过 $10^{-4}$ 时，你的答案会被视为正确。

### 样例

**输入**
```
1
0 0 3 0 -1
4 1
1 0
3 0
3 2
1 2
4 2
0 0
1 0
1 1
0 1
3
0 10
1 2
1 1
```

**输出**
```
0.450000000
1.125000000
2.250000000
```

### 样例解释

对于该样例，在 $t = 0$ 时刻凸多边形 $P_1$ 和 $P_2$ 在 $xOy$ 平面上的投影以及这些投影的移动情况如原题附图所示（多边形 $A_1B_1C_1D_1$ 为 $P_1$ 的投影，多边形 $A_2B_2C_2D_2$ 为 $P_2$ 的投影）。

---

## 题解

### 核心思路

1. **投影与相对运动坐标变换**：
   在时刻 $t$，光源位置为 $L(t) = (x_0 + v_x t,\ y_0 + v_y t,\ z_0)$。平面 $z = z_i$（$i \in \{1, 2\}$）上的点 $(x, y, z_i)$ 在 $z = 0$ 平面上的中心投影为：
   $$A_i(t) = \left(\frac{z_0 x - z_i(x_0 + v_x t)}{z_0 - z_i},\ \frac{z_0 y - z_i(y_0 + v_y t)}{z_0 - z_i}\right)$$
   因此，$P_i$ 在 $z = 0$ 上的投影 $Q_i(t)$ 是形状固定的凸多边形，以恒定速度 $u_i = -\frac{z_i}{z_0 - z_i}(v_x, v_y)$ 做匀速直线运动。
   时刻 $t$ 的被照亮面积即交集面积 $f(t) = \text{Area}(Q_1(t) \cap Q_2(t))$。

   切换到 $Q_2$ 的参考系：$Q_2$ 保持静止，$Q_1$ 以相对速度 $\Delta u = u_1 - u_2 = \left(\frac{z_2}{z_0 - z_2} - \frac{z_1}{z_0 - z_1}\right)(v_x, v_y)$ 运动（由 $z_1 < z_2 < z_0$ 且 $v \neq 0$，必有 $|\Delta u| > 0$）。
   将坐标系旋转使 $\Delta u$ 沿 $y$ 轴正方向，并将 $y$ 坐标除以 $|\Delta u|$（面积相应缩小 $|\Delta u|$ 倍，最后乘回即可），问题等价于：
   - 静止凸多边形 $B$ 与以速度 $(0, 1)$ 运动的凸多边形 $A(t) = A_0 + (0, t)$，求 $f(t) = \text{Area}(A(t) \cap B)$ 在 $[t_1, t_2]$ 上的平均值 $\frac{1}{t_2 - t_1}\int_{t_1}^{t_2} f(t)\,dt$（当 $t_1 = t_2$ 时为 $f(t_1)$）。

2. **沿 $x$ 轴切片与 $\min$ 容斥**：
   将 $A_0$ 和 $B$ 的所有顶点按 $x$ 坐标排序去重，把 $x$ 轴划分为 $O(n_1 + n_2)$ 个垂直条带 $[x_i, x_{i+1}]$。在每个同时被 $A_0$ 和 $B$ 覆盖的条带内，两者的上下边界均为线性函数：$a_L(x) \le a_U(x)$ 与 $b_L(x) \le b_U(x)$。
   利用恒等式（对任意 $l_1 \le u_1,\ l_2 \le u_2$ 恒成立）：
   $$\max(0,\ \min(u_1, u_2) - \max(l_1, l_2)) = \min(u_1, u_2) + \min(l_1, l_2) - \min(u_1, l_2) - \min(l_1, u_2)$$
   代入 $u_1 = a_U(x) + t,\ l_1 = a_L(x) + t,\ u_2 = b_U(x),\ l_2 = b_L(x)$，每个条带对 $f(t)$ 的贡献拆分为 $4$ 个形如：
   $$I(t) = \int_{x_l}^{x_r} \min(g(x) + t,\ 0)\,dx + \text{const}(t)$$
   的积分，其中 $g(x)$ 是 $[x_l, x_r]$ 上的一次函数，端点值为 $v_l = g(x_l),\ v_r = g(x_r)$。

3. **分段二次函数差分 + 前缀积分**：
   设 $v_{\min} = \min(v_l, v_r),\ v_{\max} = \max(v_l, v_r),\ \Delta x = x_r - x_l$。对 $h(t) = \int_{x_l}^{x_r} \min(g(x) + t, 0)\,dx$：
   - 当 $t \le -v_{\max}$ 时，$g(x) + t \le 0$ 恒成立，$h(t) = \Delta x \cdot t + \Delta x \cdot \frac{v_l + v_r}{2}$（一次函数）；
   - 当 $t \ge -v_{\min}$ 时，$g(x) + t \ge 0$ 恒成立，$h(t) = 0$；
   - 当 $-v_{\max} < t < -v_{\min}$ 时（此时 $v_{\max} > v_{\min}$），被积函数在区间一侧为负、另一侧为 $0$，形成一个直角三角形，面积为：
     $$h(t) = -\frac{\Delta x}{2(v_{\max} - v_{\min})} (t + v_{\min})^2$$
     是关于 $t$ 的**二次函数**！

   因此，每个条带至多产生 $O(1)$ 个 $t$ 轴事件点，整个 $f(t)$ 是一个至多 $O(n_1 + n_2)$ 段的分段二次函数 $a_k t^2 + b_k t + c_k$。
   用事件差分按 $t$ 排序扫描，即可得到每一段的系数 $(a_k, b_k, c_k)$，并预处理前缀积分 $F(t_k) = \int_{-\infty}^{t_k} f(t)\,dt$。
   每次询问 $(t_1, t_2)$ 时，二分定位 $t_1, t_2$ 所在分段，直接 $O(1)$ 算出 $f(t_1)$ 或 $\frac{F(t_2) - F(t_1)}{t_2 - t_1}$，最后乘回 $|\Delta u|$ 即可。

### 复杂度分析
- **时间复杂度**：$O((n_1 + n_2 + q) \log(n_1 + n_2))$。
- **空间复杂度**：$O(n_1 + n_2)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ld = long double;
const ld EPS = 1e-11L;

struct Pt {
    ld x, y;
};

struct Event {
    ld t, a, b, c;
    bool operator<(const Event& o) const {
        return t < o.t;
    }
};

// 将凸多边形分解为下凸壳和上凸壳（按 x 升序）
void split_hull(const vector<Pt>& poly, vector<Pt>& low, vector<Pt>& high) {
    int n = poly.size();
    int i_min = 0, i_max = 0;
    for (int i = 1; i < n; ++i) {
        if (poly[i].x < poly[i_min].x || (fabs(poly[i].x - poly[i_min].x) < EPS && poly[i].y < poly[i_min].y))
            i_min = i;
        if (poly[i].x > poly[i_max].x || (fabs(poly[i].x - poly[i_max].x) < EPS && poly[i].y > poly[i_max].y))
            i_max = i;
    }
    low.clear();
    for (int i = i_min; ; i = (i + 1) % n) {
        low.push_back(poly[i]);
        if (i == i_max) break;
    }
    high.clear();
    for (int i = i_min; ; i = (i - 1 + n) % n) {
        high.push_back(poly[i]);
        if (i == i_max) break;
    }
}

inline ld eval_seg(const Pt& p1, const Pt& p2, ld x) {
    if (fabs(p2.x - p1.x) < EPS) return p1.y;
    return p1.y + (p2.y - p1.y) * (x - p1.x) / (p2.x - p1.x);
}

void solve() {
    ld x0, y0, z0, vx, vy;
    cin >> x0 >> y0 >> z0 >> vx >> vy;

    auto read_proj = [&](ld& zi) -> vector<Pt> {
        int n;
        cin >> n >> zi;
        vector<Pt> res(n);
        ld scale = z0 / (z0 - zi);
        ld sx = -zi * x0 / (z0 - zi);
        ld sy = -zi * y0 / (z0 - zi);
        for (int i = 0; i < n; ++i) {
            ld x, y;
            cin >> x >> y;
            res[i] = {x * scale + sx, y * scale + sy};
        }
        return res;
    };

    ld z1, z2;
    vector<Pt> P1 = read_proj(z1);
    vector<Pt> P2 = read_proj(z2);

    // 相对速度 du = u1 - u2 = (z2/(z0-z2) - z1/(z0-z1)) * (vx, vy)
    ld coef = z2 / (z0 - z2) - z1 / (z0 - z1);
    ld ux = coef * vx, uy = coef * vy;
    ld speed = hypotl(ux, uy);

    // 旋转使 (ux, uy) 变为 (0, speed)，再将 y 除以 speed
    // 新基：e_y = (ux/speed, uy/speed), e_x = (uy/speed, -ux/speed)（保持右手系）
    ld exx = uy / speed, exy = -ux / speed;
    ld eyx = ux / speed, eyy = uy / speed;

    auto transform = [&](vector<Pt>& P) {
        for (auto& p : P) {
            ld nx = p.x * exx + p.y * exy;
            ld ny = (p.x * eyx + p.y * eyy) / speed;
            p = {nx, ny};
        }
    };
    transform(P1);
    transform(P2);

    vector<Pt> aL, aU, bL, bU;
    split_hull(P1, aL, aU);
    split_hull(P2, bL, bU);

    vector<ld> xs;
    xs.reserve(P1.size() + P2.size());
    for (auto& p : P1) xs.push_back(p.x);
    for (auto& p : P2) xs.push_back(p.x);
    sort(xs.begin(), xs.end());

    vector<ld> uxs;
    for (ld x : xs) {
        if (uxs.empty() || x - uxs.back() > EPS) uxs.push_back(x);
    }

    vector<Event> evs;
    evs.reserve(uxs.size() * 12);

    // 加入 sgn * \int_{xl}^{xr} min(g(x) + t, 0) dx 的差分事件
    // 注意：min(A+t, B) = B + min(A - B + t, 0)，其中 B 的积分在 4 项容斥中相互抵消！
    // 验证：bU + bL - bL - bU = 0，因此只需对 min(g(x) + t, 0) 积分即可！
    auto add_min_term = [&](ld dx, ld vl, ld vr, ld sgn) {
        ld vmin = min(vl, vr), vmax = max(vl, vr);
        // t in (-inf, -vmax]: sgn * (dx * t + dx * (vl + vr) / 2)
        // t in (-vmax, -vmin): sgn * (-dx / (2 * (vmax - vmin))) * (t + vmin)^2
        // t in [-vmin, +inf): 0
        ld b0 = sgn * dx;
        ld c0 = sgn * dx * (vl + vr) * 0.5L;
        evs.push_back({-1e18L, 0, b0, c0});
        if (vmax - vmin < EPS) {
            evs.push_back({-vmax, 0, -b0, -c0});
        } else {
            ld k = -sgn * dx / (2.0L * (vmax - vmin));
            ld a1 = k, b1 = 2.0L * k * vmin, c1 = k * vmin * vmin;
            evs.push_back({-vmax, a1, b1 - b0, c1 - c0});
            evs.push_back({-vmin, -a1, -b1, -c1});
        }
    };

    int iaL = 0, iaU = 0, ibL = 0, ibU = 0;
    ld minA = aL.front().x, maxA = aL.back().x;
    ld minB = bL.front().x, maxB = bL.back().x;

    for (size_t i = 0; i + 1 < uxs.size(); ++i) {
        ld xl = uxs[i], xr = uxs[i + 1];
        ld xm = (xl + xr) * 0.5L;
        if (xm < minA || xm > maxA || xm < minB || xm > maxB) continue;

        while (iaL + 2 < (int)aL.size() && aL[iaL + 1].x < xm) iaL++;
        while (iaU + 2 < (int)aU.size() && aU[iaU + 1].x < xm) iaU++;
        while (ibL + 2 < (int)bL.size() && bL[ibL + 1].x < xm) ibL++;
        while (ibU + 2 < (int)bU.size() && bU[ibU + 1].x < xm) ibU++;

        ld aUl = eval_seg(aU[iaU], aU[iaU + 1], xl), aUr = eval_seg(aU[iaU], aU[iaU + 1], xr);
        ld aLl = eval_seg(aL[iaL], aL[iaL + 1], xl), aLr = eval_seg(aL[iaL], aL[iaL + 1], xr);
        ld bUl = eval_seg(bU[ibU], bU[ibU + 1], xl), bUr = eval_seg(bU[ibU], bU[ibU + 1], xr);
        ld bLl = eval_seg(bL[ibL], bL[ibL + 1], xl), bLr = eval_seg(bL[ibL], bL[ibL + 1], xr);

        ld dx = xr - xl;
        add_min_term(dx, aUl - bUl, aUr - bUr, +1.0L);
        add_min_term(dx, aLl - bLl, aLr - bLr, +1.0L);
        add_min_term(dx, aUl - bLl, aUr - bLr, -1.0L);
        add_min_term(dx, aLl - bUl, aLr - bUr, -1.0L);
    }

    sort(evs.begin(), evs.end());

    struct Seg {
        ld t, a, b, c, pref;
    };
    vector<Seg> segs;
    ld ca = 0, cb = 0, cc = 0;
    for (size_t i = 0; i < evs.size(); ) {
        size_t j = i;
        while (j < evs.size() && evs[j].t - evs[i].t < EPS) {
            ca += evs[j].a;
            cb += evs[j].b;
            cc += evs[j].c;
            j++;
        }
        segs.push_back({evs[i].t, ca, cb, cc, 0});
        i = j;
    }

    auto poly_int = [](ld a, ld b, ld c, ld x) -> ld {
        return ((a / 3.0L * x + b * 0.5L) * x + c) * x;
    };

    for (size_t i = 1; i < segs.size(); ++i) {
        auto& prev = segs[i - 1];
        segs[i].pref = prev.pref + poly_int(prev.a, prev.b, prev.c, segs[i].t)
                                 - poly_int(prev.a, prev.b, prev.c, prev.t);
    }

    auto find_seg = [&](ld t) -> int {
        int lo = 0, hi = (int)segs.size() - 1, res = 0;
        while (lo <= hi) {
            int mid = (lo + hi) >> 1;
            if (segs[mid].t <= t) {
                res = mid;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return res;
    };

    auto eval_f = [&](ld t) -> ld {
        if (segs.empty()) return 0;
        int idx = find_seg(t);
        auto& s = segs[idx];
        ld val = (s.a * t + s.b) * t + s.c;
        return max(0.0L, val * speed);
    };

    auto eval_F = [&](ld t) -> ld {
        if (segs.empty()) return 0;
        int idx = find_seg(t);
        auto& s = segs[idx];
        return s.pref + poly_int(s.a, s.b, s.c, t) - poly_int(s.a, s.b, s.c, s.t);
    };

    int q;
    cin >> q;
    while (q--) {
        ld t1, t2;
        cin >> t1 >> t2;
        ld ans = 0;
        if (fabsl(t2 - t1) < EPS) {
            ans = eval_f(t1);
        } else {
            ans = max(0.0L, (eval_F(t2) - eval_F(t1)) * speed / (t2 - t1));
        }
        cout << fixed << setprecision(9) << ans << "\n";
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
