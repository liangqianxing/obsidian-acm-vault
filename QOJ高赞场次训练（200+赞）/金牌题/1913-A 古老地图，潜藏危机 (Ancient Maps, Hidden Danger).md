---
contest: "3rd UCup S29: Metropolis (+208)"
qoj_id: "1913-A"
tier: "gold"
topic: "计算几何 / 极角扫描线 / 多边形面积并"
url: "https://qoj.ac/contest/1913"
status: "todo"
---

# 1913-A. 古老地图，潜藏危机 (Ancient Maps, Hidden Danger)

- **来源**：3rd UCup S29: Metropolis (+208)（[QOJ 原题场次](https://qoj.ac/contest/1913)）
- **分级**：🥇 金牌题
- **核心考点**：计算几何 / 极角扫描线 / 多边形面积并

---

- **输入文件**：标准输入
- **输出文件**：标准输出
- **时间限制**：5 秒
- **内存限制**：1024 MB

### 题意

看哪，冒险者！切勿未经审视便踏入深渊。

传说迷宫中总有一只牛头怪。但究竟什么才算作迷宫？惨痛的事故接连发生，伟大的战士 Alan 决定亲自出手解决。作为镇上最负盛名的战士之一，有一天，他根据以往的经验提出了一些猜想：当你只能停留在建筑外部时，视线无法看到的区域可能才是真正的危险源头。他在酒馆里召集了朋友们讨论这个新想法。经过讨论，他们得出了科学衡量这一性质的方法。

在脑海中想象一张建筑的二维地图。该建筑由多面墙组成，这些墙可以用多边形来描述。这些墙既阻挡移动，也阻挡视线——也就是说，你既不能穿过墙，也不能看穿墙。墙上没有任何洞（Alan 是战士，不是法师），因此，只要一个点不在墙内，就可以从外部到达。讨论的核心洞察是：如果某个可到达的位置在建筑外部是可见的，那么对于任意距离，都应该存在某个角度，使得在该距离处能够看到这个位置。用数学语言来说，对于任意半径 $r$，我们都可以在以该位置为圆心、半径为 $r$ 的圆上选取一点，使得该点与该位置之间的线段不与任何墙相交。任何在外部不可见的点都被称为**隐藏点**，他们关心的是**可到达但隐藏的区域**的面积。

> 图 A.1：样例输入 1 的迷宫地图。墙用棕色阴影表示，可到达但隐藏的区域用灰色阴影表示。

那天晚上晚些时候，大家困惑地盯着地图，毫无进展。除了亲自前往实地之外，他们谁也没有好办法来测量这片面积。当然，这太危险且不切实际，因为 Alan 无法同时保护所有同伴。或许你能帮上忙？请帮他们求出地图中可到达且隐藏的区域面积，以验证他们的猜想。

### 输入格式

第一行包含一个整数 $n$（$1 \le n \le 30$），表示描述建筑中墙体的多边形数量。

接下来 $n$ 行，每行包含若干个整数。每行的第一个整数为第 $i$ 个多边形的顶点数 $k_i$（$3 \le k_i \le 90$）。紧接着有 $2k_i$ 个整数 $x_1, y_1, x_2, y_2, \dots, x_{k_i}, y_{k_i}$（$-10^4 \le x_j, y_j \le 10^4$），按顺时针或逆时针顺序给出该多边形各顶点的坐标。

输入中不会有重复顶点。给定的多边形都是简单多边形，即没有洞且不自交。任意两个多边形在任何点都不会重叠。所有多边形的顶点数之和不超过 $90$。

### 输出格式

输出一个浮点数，表示地图中可到达且隐藏的区域面积。你的答案与标准答案的绝对误差或相对误差应不超过 $10^{-6}$。

### 样例

#### 样例输入 1
```
2
8 0 0 7 0 7 7 6 7 6 1 1 1 1 7 0 7
4 2 7 5 7 5 6 2 6
```

#### 样例输出 1
```
2.25
```

#### 样例输入 2
```
2
4 2 4 5 8 9 4 5 7
4 4 5 5 1 6 5 5 4
```

#### 样例输出 2
```
1.4
```

---

## 题解

### 核心思路

题目等价于：给定 $n$（$n \le 30$）个互不相交的简单多边形（总顶点数 $V = \sum k_i \le 90$），从无穷远处的各个方向打光（一个点 $P$ 在外部可见，当且仅当存在一条以 $P$ 为端点的射线不与任何墙体相交），求墙体外部且无法被照亮（隐藏）的区域面积。

直接求隐藏区域较困难，考虑**补集转化**：
1. 任何位于所有多边形构成的**凸包**之外的点，显然可以沿远离凸包的方向直接看到无穷远，因此所有隐藏点一定落在凸包内部。
2. 于是答案等于：
   $$\text{Area}(\text{ConvexHull}) - \text{Area}\left(\text{所有多边形} \cup \text{被照亮的区域}\right)$$
   （将原多边形一并加入求并集，可以自动消除退化三角形或边界重合带来的重复计数问题。）

接下来如何刻画**被照亮的区域**？
如果点 $P$ 能被某条来自无穷远的光线照亮，我们可以将这条射线绕 $P$ 微调旋转，直到它恰好擦过某个多边形的顶点 $A$。此时直线 $AP$ 满足两个条件：
- 线段 $AP$ 不与任何多边形边相交，且不经过任何多边形内部；
- 射线 $\overrightarrow{AP'}$（其中 $P'$ 是 $P$ 关于 $A$ 的对称点）不与任何多边形边相交，且不经过任何多边形内部。

因此，枚举每个多边形顶点 $A$ 作为旋转中心，将所有其他顶点 $B$ 及其关于 $A$ 的对称点 $B'$ 以 $A$ 为原点进行**极角排序**。相邻两条极角射线 $\overrightarrow{AB}, \overrightarrow{AC}$ 夹成的极角扇形是“原子区间”——扇形内反向射线要么全部无遮挡，要么全部被遮挡：
1. 取该极角区间的角平分方向 $\vec{d}$，判断反向射线 $-\vec{d}$ 是否与任何多边形相交或进入多边形内部（可在反向取足够远的点转为判断线段是否在所有多边形外部）。
2. 若反向无遮挡，则在正向射线 $\overrightarrow{AB}, \overrightarrow{AC}$ 上，找到离 $A$ 最近且同时与两条射线相交的多边形边（或凸包边），设交点为 $E, F$。若线段 $AE, AF$ 均在多边形外部，则 $\triangle AEF$ 即为一块被 $A$ 照亮的区域。

对所有顶点 $A$ 枚举完毕后，共产生 $O(V^2)$ 个被照亮的三角形。将这些三角形与原多边形一起，利用**扫描线求多边形面积并**（将所有边的交点横坐标离散化，对每个相邻 $x$ 区间内的梯形条带求 $y$ 方向区间并），最后用凸包面积减去总面积并即可得到答案。

### 复杂度分析
- **时间复杂度**：枚举每个顶点做极角排序并找最近交边耗时 $O(V^3)$，生成 $O(V^2)$ 个三角形；扫描线求 $O(V^2)$ 个多边形的面积并耗时 $O(V^4 \log V)$（$V \le 90$，实测常数较小，在 5s 时限内可通过）。
- **空间复杂度**：$O(V^2)$，用于存储生成的三角形与扫描线事件。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const double EPS = 1e-9;
const double INF = 1e9;

int sgn(double x) {
    if (fabs(x) < EPS) return 0;
    return x < 0 ? -1 : 1;
}

struct Point {
    double x, y;
    Point(double x = 0, double y = 0) : x(x), y(y) {}
    Point operator+(const Point& b) const { return {x + b.x, y + b.y}; }
    Point operator-(const Point& b) const { return {x - b.x, y - b.y}; }
    Point operator*(double k) const { return {x * k, y * k}; }
    double operator^(const Point& b) const { return x * b.y - y * b.x; }
    double operator*(const Point& b) const { return x * b.x + y * b.y; }
    double len() const { return hypot(x, y); }
    bool operator<(const Point& b) const {
        return sgn(x - b.x) ? x < b.x : y < b.y;
    }
};

double cross(const Point& a, const Point& b, const Point& c) {
    return (b - a) ^ (c - a);
}

bool on_seg(const Point& p, const Point& a, const Point& b) {
    return sgn(cross(a, b, p)) == 0 && sgn((a - p) * (b - p)) <= 0;
}

bool seg_proper_inter(const Point& a, const Point& b, const Point& c, const Point& d) {
    int c1 = sgn(cross(a, b, c)), c2 = sgn(cross(a, b, d));
    int c3 = sgn(cross(c, d, a)), c4 = sgn(cross(c, d, b));
    return c1 * c2 < 0 && c3 * c4 < 0;
}

Point line_inter(const Point& a, const Point& b, const Point& c, const Point& d) {
    double s1 = (b - a) ^ (c - a);
    double s2 = (b - a) ^ (d - a);
    return (c * s2 - d * s1) * (1.0 / (s2 - s1));
}

double poly_area(const vector<Point>& p) {
    double res = 0;
    int m = p.size();
    for (int i = 0; i < m; ++i) res += p[i] ^ p[(i + 1) % m];
    return fabs(res) * 0.5;
}

bool point_in_poly_strict(const Point& p, const vector<Point>& poly) {
    int wn = 0, m = poly.size();
    for (int i = 0; i < m; ++i) {
        const Point &a = poly[i], &b = poly[(i + 1) % m];
        if (on_seg(p, a, b)) return false;
        int k = sgn(cross(a, b, p));
        int d1 = sgn(a.y - p.y), d2 = sgn(b.y - p.y);
        if (k > 0 && d1 <= 0 && d2 > 0) ++wn;
        if (k < 0 && d2 <= 0 && d1 > 0) --wn;
    }
    return wn != 0;
}

// 判断开线段 (a, b) 是否完全在所有多边形外部（不穿过任何边，也不进入任何多边形内部）
bool seg_outside_all(const Point& a, const Point& b, const vector<vector<Point>>& polys) {
    vector<double> ts = {0.0, 1.0};
    for (const auto& poly : polys) {
        int m = poly.size();
        for (int i = 0; i < m; ++i) {
            const Point &c = poly[i], &d = poly[(i + 1) % m];
            if (seg_proper_inter(a, b, c, d)) return false;
            if (on_seg(c, a, b)) {
                double t = ((c - a) * (b - a)) / ((b - a) * (b - a));
                if (t > EPS && t < 1.0 - EPS) ts.push_back(t);
            }
        }
    }
    sort(ts.begin(), ts.end());
    for (size_t i = 0; i + 1 < ts.size(); ++i) {
        if (ts[i + 1] - ts[i] < EPS) continue;
        Point mid = a + (b - a) * ((ts[i] + ts[i + 1]) * 0.5);
        for (const auto& poly : polys) {
            if (point_in_poly_strict(mid, poly)) return false;
        }
    }
    return true;
}

vector<Point> convex_hull(vector<Point> pts) {
    sort(pts.begin(), pts.end());
    vector<Point> h;
    for (const auto& p : pts) {
        while (h.size() >= 2 && sgn(cross(h[h.size() - 2], h.back(), p)) <= 0) h.pop_back();
        h.push_back(p);
    }
    size_t t = h.size() + 1;
    for (int i = (int)pts.size() - 2; i >= 0; --i) {
        while (h.size() >= t && sgn(cross(h[h.size() - 2], h.back(), pts[i])) <= 0) h.pop_back();
        h.push_back(pts[i]);
    }
    h.pop_back();
    return h;
}

// 扫描线求简单多边形（均逆时针）的面积并
double union_area(const vector<vector<Point>>& polys) {
    vector<pair<Point, Point>> segs;
    vector<double> xs;
    for (const auto& poly : polys) {
        int m = poly.size();
        for (int i = 0; i < m; ++i) {
            Point a = poly[i], b = poly[(i + 1) % m];
            if (sgn(a.x - b.x) == 0) continue;
            segs.push_back({a, b});
            xs.push_back(a.x);
            xs.push_back(b.x);
        }
    }
    int S = segs.size();
    for (int i = 0; i < S; ++i) {
        for (int j = i + 1; j < S; ++j) {
            if (seg_proper_inter(segs[i].first, segs[i].second, segs[j].first, segs[j].second)) {
                xs.push_back(line_inter(segs[i].first, segs[i].second, segs[j].first, segs[j].second).x);
            }
        }
    }
    sort(xs.begin(), xs.end());
    xs.erase(unique(xs.begin(), xs.end(), [](double a, double b) { return fabs(a - b) < EPS; }), xs.end());

    double total = 0;
    for (size_t i = 0; i + 1 < xs.size(); ++i) {
        double xl = xs[i], xr = xs[i + 1];
        if (xr - xl < EPS) continue;
        double xm = (xl + xr) * 0.5;
        vector<pair<double, int>> ev;
        for (const auto& poly : polys) {
            int m = poly.size();
            for (int j = 0; j < m; ++j) {
                Point a = poly[j], b = poly[(j + 1) % m];
                if (sgn(a.x - b.x) == 0) continue;
                double lx = min(a.x, b.x), rx = max(a.x, b.x);
                if (lx <= xm && xm <= rx) {
                    double y = a.y + (b.y - a.y) * (xm - a.x) / (b.x - a.x);
                    ev.push_back({y, a.x < b.x ? 1 : -1});
                }
            }
        }
        sort(ev.begin(), ev.end());
        int cnt = 0;
        double len = 0, last_y = 0;
        for (const auto& [y, d] : ev) {
            if (cnt > 0) len += y - last_y;
            cnt += d;
            last_y = y;
        }
        total += len * (xr - xl);
    }
    return total;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;
    vector<vector<Point>> polys(n);
    vector<Point> all_pts;
    for (int i = 0; i < n; ++i) {
        int k;
        cin >> k;
        polys[i].resize(k);
        double area2 = 0;
        for (int j = 0; j < k; ++j) {
            cin >> polys[i][j].x >> polys[i][j].y;
            all_pts.push_back(polys[i][j]);
        }
        for (int j = 0; j < k; ++j) area2 += polys[i][j] ^ polys[i][(j + 1) % k];
        if (area2 < 0) reverse(polys[i].begin(), polys[i].end()); // 统一转为逆时针
    }

    vector<Point> hull = convex_hull(all_pts);
    vector<pair<Point, Point>> all_edges;
    for (const auto& poly : polys) {
        int m = poly.size();
        for (int i = 0; i < m; ++i) all_edges.push_back({poly[i], poly[(i + 1) % m]});
    }
    for (size_t i = 0; i < hull.size(); ++i) {
        all_edges.push_back({hull[i], hull[(i + 1) % hull.size()]});
    }

    vector<vector<Point>> lit_and_walls = polys;
    for (const auto& A : all_pts) {
        vector<double> angs;
        for (const auto& B : all_pts) {
            if (sgn((B - A).len()) == 0) continue;
            angs.push_back(atan2(B.y - A.y, B.x - A.x));
            angs.push_back(atan2(A.y - B.y, A.x - B.x));
        }
        sort(angs.begin(), angs.end());
        angs.erase(unique(angs.begin(), angs.end(), [](double a, double b) { return fabs(a - b) < EPS; }), angs.end());
        int m = angs.size();
        for (int i = 0; i < m; ++i) {
            double a1 = angs[i], a2 = (i + 1 < m) ? angs[i + 1] : angs[0] + 2 * M_PI;
            if (a2 - a1 < EPS || a2 - a1 > M_PI - EPS) continue;
            double am = (a1 + a2) * 0.5;
            Point dir_m(cos(am), sin(am));
            // 反向射线不能被遮挡
            if (!seg_outside_all(A, A - dir_m * 1e5, polys)) continue;

            Point d1(cos(a1), sin(a1)), d2(cos(a2), sin(a2));
            double best_t = INF;
            Point best_E, best_F;
            for (const auto& [u, v] : all_edges) {
                double c1 = d1 ^ (v - u), c2 = d2 ^ (v - u), cm = dir_m ^ (v - u);
                if (sgn(c1) == 0 || sgn(c2) == 0 || sgn(cm) == 0) continue;
                Point Pm = line_inter(A, A + dir_m, u, v);
                double tm = (Pm - A) * dir_m;
                if (tm <= EPS || tm >= best_t) continue;
                if (!on_seg(Pm, u, v)) continue;
                Point E = line_inter(A, A + d1, u, v);
                Point F = line_inter(A, A + d2, u, v);
                if (((E - A) * d1) > EPS && ((F - A) * d2) > EPS && on_seg(E, u, v) && on_seg(F, u, v)) {
                    best_t = tm;
                    best_E = E;
                    best_F = F;
                }
            }
            if (best_t < INF * 0.5) {
                Point Pm = (best_E + best_F) * 0.5;
                if (seg_outside_all(A, Pm, polys)) {
                    vector<Point> tri = {A, best_E, best_F};
                    if (sgn(cross(A, best_E, best_F)) < 0) swap(tri[1], tri[2]);
                    if (poly_area(tri) > EPS) lit_and_walls.push_back(tri);
                }
            }
        }
    }

    double ans = poly_area(hull) - union_area(lit_and_walls);
    cout << fixed << setprecision(10) << max(0.0, ans) << '\n';
    return 0;
}
```
