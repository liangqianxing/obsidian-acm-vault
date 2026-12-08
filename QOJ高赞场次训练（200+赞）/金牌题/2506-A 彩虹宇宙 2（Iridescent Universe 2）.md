---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-A"
tier: "gold"
topic: "计算几何、二分答案、随机化"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-A. 彩虹宇宙 2（Iridescent Universe 2）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥇 金牌题
- **核心考点**：计算几何、二分答案、随机化

---

- **时间限制**：2.5 秒
- **内存限制**：1024 MB

### 题意

杯子宇宙（Universe of Cup）是小青鱼（Little Cyan Fish）生活的地方。宇宙中最大的行星名为彩虹地球（Rainow-Earth），它是三维欧几里得空间中以 $(0, 0, 0)$ 为球心、半径为 $r$ 的球体。

小鲮鱼（Little Cirrhinus Molitorella）在彩虹地球上经营着航空公司。彩虹地球表面上有 $2n$ 座城市（视为球面上的点）。对于每个 $i = 1, 2, \dots, n$，在第 $(2i - 1)$ 座城市和第 $2i$ 座城市之间有一条沿着彩虹地球表面最短路径飞行的航线。

小青鱼打算修建一所大学——Pretty Kind University。然而，繁忙的空中交通严重打扰了小青鱼，因此他希望将大学建在尽可能远离噪音的地方。给定他的容忍度 $k$，小青鱼希望找到最大的 $d$，使得在这 $n$ 条航线中，到大学的最短距离**严格小于** $d$ 的航线数量至多为 $k$ 条。

注意，两点之间的距离定义为彩虹地球表面上的最短路径长度（球面距离），而**不是**三维欧几里得空间中的直线距离。

### 输入格式

每个测试文件包含多组测试数据。第一行包含一个整数 $T$（$T \ge 1$），表示测试数据组数。对于每组测试数据：

第一行包含三个整数 $n$（$1 \le n \le 100$）、$k$（$0 \le k < n$）和 $r$（$1 \le r \le 100$），分别表示航线数量、小青鱼的容忍度以及彩虹地球的半径。

接下来 $2n$ 行描述所有城市。其中第 $i$ 行包含三个整数 $x, y, z$（$-100 \le x, y, z \le 100$，$x^2 + y^2 + z^2 > 0$），表示第 $i$ 座城市的坐标为

$$\left( \frac{rx}{\sqrt{x^2+y^2+z^2}},\; \frac{ry}{\sqrt{x^2+y^2+z^2}},\; \frac{rz}{\sqrt{x^2+y^2+z^2}} \right)$$

保证对于每个 $i = 1, 2, \dots, n$，第 $(2i - 1)$ 座城市与第 $2i$ 座城市既不重合，也不在彩虹地球上互为对跖点（正相对）。因此，每条航线在彩虹地球表面上的最短路径是唯一确定的。

保证所有测试数据中 $n$ 的总和不超过 $100$。

### 输出格式

对于每组测试数据，输出一行一个实数，表示 $d$ 的最大值。

如果你的答案与标准答案的绝对误差或相对误差不超过 $10^{-6}$，则认为你的答案正确。形式化地说，设你的输出为 $x$，标准答案为 $y$，当且仅当 $\frac{|x - y|}{\max(1, |y|)} \le 10^{-6}$ 时判为正确。

### 样例

#### 样例输入
```
3
1 0 100
0 0 1
0 1 0
2 0 100
1 1 0
1 -1 0
-1 0 1
-1 0 -1
2 1 100
1 1 0
1 -1 0
-1 0 1
-1 0 -1
```

#### 样例输出
```
235.619449019234
117.809724509617
235.619449019234
```

### 样例解释

- 第一组测试数据的精确答案为 $75\pi$。
- 第二组测试数据的精确答案为 $\frac{75}{2}\pi$。
- 第三组测试数据的精确答案为 $75\pi$。

---

## 题解

### 核心思路

首先将所有城市坐标归一化到单位球面 $S^2$（半径 $r = 1$）上，求出单位球面上的最大球面距离 $d \in [0, \pi]$ 后，将答案乘以 $r$ 即可。

1. **二分与区域扩张**
   考虑判定性问题：给定球面距离 $d \in (0, \pi)$，是否存在单位球面上的一点 $P$，使得 $P$ 到至多 $k$ 条大圆弧（航线）的球面距离**严格小于** $d$？
   将第 $i$ 条大圆弧 $S_i = \widehat{A_i B_i}$ 向外扩张距离 $d$，得到开区域（球面“香肠形”/胶囊区域）：
   $$U_i(d) = \{P \in S^2 \mid \operatorname{dist}(P, S_i) < d\}$$
   问题等价于判断是否存在球面上一点 $P$ 至多被 $k$ 个 $U_i(d)$ 覆盖。

2. **边界结构分析**
   若球面上存在合法点，则要么任意给定点（例如 $(1, 0, 0)$）已经合法，要么在某个区域的边界 $\partial U_i(d)$ 上存在合法点（向任意方向移动直到撞上边界，因 $U_i(d)$ 为开集，边界上被覆盖次数不会增加）；进一步地，在边界圆弧被其他边界圆切分出的端点与交点中必然存在合法点。
   分析 $\partial U_i(d)$ 的构成（设 $A_i, B_i$ 所在大圆的单位法向量为 $\vec{n}_i = \frac{A_i \times B_i}{|A_i \times B_i|}$）：
   - 当 $d < \frac{\pi}{2}$ 时，$\partial U_i(d)$ 由 **$4$ 条小圆弧**组成：
     - 以 $A_i, B_i$ 为球面圆心、半径为 $d$ 的两个小圆（方程 $P \cdot A_i = \cos d$，$P \cdot B_i = \cos d$）；
     - 以 $\vec{n}_i, -\vec{n}_i$ 为球面圆心、半径为 $\frac{\pi}{2} - d$ 的两个小圆（方程 $P \cdot \vec{n}_i = \pm \sin d$）。
   - 当 $d \ge \frac{\pi}{2}$ 时，若 $P$ 到 $A_i$ 和 $B_i$ 的距离均 $\ge d \ge \frac{\pi}{2}$，则 $P \cdot A_i \le 0$ 且 $P \cdot B_i \le 0$，此时 $P$ 在大圆上的投影不可能落在劣弧 $A_i B_i$ 上。因此 $\operatorname{dist}(P, S_i) < d \iff \operatorname{dist}(P, A_i) < d \lor \operatorname{dist}(P, B_i) < d$，边界仅由以 $A_i, B_i$ 为圆心、半径为 $d$ 的 **$2$ 个小圆**组成。

3. **随机增量优化**
   直接二分并求所有 $O(n)$ 个小圆两两交点再逐一验证，时间复杂度为 $O(n^3 \log(1/\epsilon))$。
   利用**随机化**可以大幅加速：
   - 将 $n$ 条航线随机打乱顺序，维护当前最优答案 `ans`。
   - 依次考虑第 $i$ 条航线：先在当前距离 $d = \text{ans}$ 下，检查第 $i$ 条航线的边界小圆与其他所有航线边界小圆的交点（以及边界小圆上的一个代表点）是否存在合法点。
   - 只有当存在合法点时，才以第 $i$ 条航线的边界为约束，二分更新 `ans`。
   - 由随机增量法分析，期望只有 $O(\log n)$ 条航线会触发二分，从而将期望时间复杂度降至 $O(n^3 + n^2 \log n \log(1/\epsilon))$。

### 复杂度分析
- **时间复杂度**：期望 $O(n^3 + n^2 \log n \log(1/\epsilon))$，在 $\sum n \le 100$ 下运行非常快。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const double PI = acos(-1.0);
const double EPS = 1e-10;

struct Vec {
    double x, y, z;
    Vec(double x = 0, double y = 0, double z = 0) : x(x), y(y), z(z) {}
    Vec operator+(const Vec& o) const { return {x + o.x, y + o.y, z + o.z}; }
    Vec operator-(const Vec& o) const { return {x - o.x, y - o.y, z - o.z}; }
    Vec operator*(double k) const { return {x * k, y * k, z * k}; }
    double dot(const Vec& o) const { return x * o.x + y * o.y + z * o.z; }
    Vec cross(const Vec& o) const {
        return {y * o.z - z * o.y, z * o.x - x * o.z, x * o.y - y * o.x};
    }
    double norm() const { return sqrt(x * x + y * y + z * z); }
    Vec unit() const {
        double l = norm();
        return {x / l, y / l, z / l};
    }
};

struct Arc {
    Vec a, b, n;   // 端点 a, b 及大圆单位法向量 n
    Vec na, nb;    // 过 a, b 垂直于大圆的法向量，用于判断投影是否落入弧内
};

// 点 p 到大圆弧 s 的球面距离的余弦值（越大距离越小）
double dist_arc(const Vec& p, const Arc& s) {
    double d = min(acos(clamp(p.dot(s.a), -1.0, 1.0)),
                   acos(clamp(p.dot(s.b), -1.0, 1.0)));
    if (p.dot(s.na) >= -EPS && p.dot(s.nb) >= -EPS) {
        double h = fabs(p.dot(s.n));
        d = min(d, asin(clamp(h, 0.0, 1.0)));
    }
    return d;
}

struct Circle {
    Vec c;      // 球面圆心（单位向量）
    double h;   // 平面方程 p · c = h
};

// 求两个球面小圆的交点（0、1 或 2 个）
void intersect(const Circle& c1, const Circle& c2, vector<Vec>& res) {
    double d = c1.c.dot(c2.c);
    double det = 1.0 - d * d;
    if (det < 1e-12) return;
    double a = (c1.h - c2.h * d) / det;
    double b = (c2.h - c1.h * d) / det;
    Vec p0 = c1.c * a + c2.c * b;
    double r2 = 1.0 - p0.dot(p0);
    if (r2 < -1e-10) return;
    double r = sqrt(max(0.0, r2));
    Vec dir = c1.c.cross(c2.c).unit();
    res.push_back((p0 + dir * r).unit());
    if (r > 1e-11) res.push_back((p0 - dir * r).unit());
}

// 获取小圆上任意一点
Vec sample_point(const Circle& c) {
    Vec t = (fabs(c.c.x) < 0.9) ? Vec(1, 0, 0) : Vec(0, 1, 0);
    Vec u = c.c.cross(t).unit();
    double r = sqrt(max(0.0, 1.0 - c.h * c.h));
    return (c.c * c.h + u * r).unit();
}

void add_circles(const Arc& s, double d, vector<Circle>& cs) {
    double cd = cos(d);
    cs.push_back({s.a, cd});
    cs.push_back({s.b, cd});
    if (d < PI / 2.0 - 1e-11) {
        double sd = sin(d);
        cs.push_back({s.n, sd});
        cs.push_back({s.n * (-1.0), sd});
    }
}

void solve() {
    int n, k;
    double R;
    cin >> n >> k >> R;
    vector<Arc> arcs(n);
    for (int i = 0; i < n; i++) {
        double x, y, z;
        cin >> x >> y >> z;
        arcs[i].a = Vec(x, y, z).unit();
        cin >> x >> y >> z;
        arcs[i].b = Vec(x, y, z).unit();
        arcs[i].n = arcs[i].a.cross(arcs[i].b).unit();
        arcs[i].na = arcs[i].n.cross(arcs[i].a).unit();
        arcs[i].nb = arcs[i].b.cross(arcs[i].n).unit();
    }

    auto valid = [&](const Vec& p, double d) -> bool {
        int cnt = 0;
        for (int i = 0; i < n; i++) {
            if (dist_arc(p, arcs[i]) < d - 1e-9) {
                if (++cnt > k) return false;
            }
        }
        return true;
    };

    // 检查第 idx 条航线边界上（或全局默认点）在距离 d 下是否存在合法点
    auto check_on_arc = [&](int idx, double d) -> bool {
        if (valid(Vec(1, 0, 0), d)) return true;
        vector<Circle> c_self, c_all;
        add_circles(arcs[idx], d, c_self);
        for (int i = 0; i < n; i++) {
            if (i == idx) continue;
            add_circles(arcs[i], d, c_all);
        }
        vector<Vec> pts;
        pts.reserve(c_self.size() * (c_all.size() * 2 + 2));
        for (auto& c : c_self) pts.push_back(sample_point(c));
        for (int i = 0; i < (int)c_self.size(); i++) {
            for (int j = i + 1; j < (int)c_self.size(); j++)
                intersect(c_self[i], c_self[j], pts);
            for (auto& o : c_all)
                intersect(c_self[i], o, pts);
        }
        for (auto& p : pts) {
            if (valid(p, d)) return true;
        }
        return false;
    };

    vector<int> ord(n);
    iota(ord.begin(), ord.end(), 0);
    mt19937 rng(2506);
    shuffle(ord.begin(), ord.end(), rng);

    double ans = 0.0;
    for (int idx : ord) {
        if (!check_on_arc(idx, ans + 1e-9)) continue;
        double l = ans, r = PI;
        for (int it = 0; it < 42; it++) {
            double mid = (l + r) * 0.5;
            if (check_on_arc(idx, mid)) l = mid;
            else r = mid;
        }
        ans = l;
    }

    cout << fixed << setprecision(12) << ans * R << "\n";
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
