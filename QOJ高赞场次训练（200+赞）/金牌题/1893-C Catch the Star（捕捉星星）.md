---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-C"
tier: "gold"
topic: "计算几何 / 凸包切线 / 扫描线"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-C. Catch the Star（捕捉星星）

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥇 金牌题
- **核心考点**：计算几何 / 凸包切线 / 扫描线

---

### 题目描述

BaoBao 买了一架望远镜来观测夜空中的一颗星星。这颗星星被表示为一个凸多边形 $S$。然而，天空中还有 $n$ 个凸多边形形状的月亮 $M_i$，它们可能会遮挡他的视线。BaoBao 可以将他的望远镜放置在 $x$ 轴上位于 $(l, 0)$ 和 $(r, 0)$ 之间的任意位置，但不能恰好放在 $(l, 0)$ 或 $(r, 0)$ 上。

你的任务是帮助 BaoBao 求出 $x$ 轴上所有能够无遮挡观测到星星 $S$ 的合法望远镜放置位置所组成线段的总长度，并判断是否存在这样的合法位置。

“无遮挡观测”是指：从 $x$ 轴上所选点到星星 $S$ 内部或边界上任意一点的线段，均不与任何月亮 $M_i$ 严格相交（properly intersect）。线段允许触碰月亮的边界，但不能穿过月亮内部。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 2.5 \times 10^4$），表示测试数据的组数。对于每组测试数据：

- 第一行包含三个整数 $n, l, r$（$1 \le n \le 10^4$，$-10^9 \le l < r \le 10^9$），分别表示月亮的数量以及望远镜放置位置的范围。
- 第二行描述星星 $S$：首先是一个整数 $k_0$（$3 \le k_0 \le 10^5$），表示 $S$ 的顶点数；接着是 $2 \times k_0$ 个整数 $x_{0,1}, y_{0,1}, x_{0,2}, y_{0,2}, \cdots, x_{0,k_0}, y_{0,k_0}$（$-10^9 \le x_{0,j}, y_{0,j} \le 10^9$），按逆时针顺序给出 $S$ 的第 $j$ 个顶点坐标 $(x_{0,j}, y_{0,j})$。
- 接下来 $n$ 行，第 $i$ 行描述月亮 $M_i$：首先是一个整数 $k_i$（$3 \le k_i \le 10^5$），表示 $M_i$ 的顶点数；接着是 $2 \times k_i$ 个整数 $x_{i,1}, y_{i,1}, x_{i,2}, y_{i,2}, \cdots, x_{i,k_i}, y_{i,k_i}$（$-10^9 \le x_{i,j}, y_{i,j} \le 10^9$），按逆时针顺序给出 $M_i$ 的第 $j$ 个顶点坐标 $(x_{i,j}, y_{i,j})$。

保证 $S$ 和所有 $M_i$ 均为凸多边形。星星 $S$、月亮 $M_i$ 以及连接 $(l, 0)$ 和 $(r, 0)$ 的线段彼此之间既不相切也不相交。但不同的月亮 $M_i$ 之间可以相交。同一个多边形中不存在连续三个共线的顶点。

保证所有测试数据中 $\sum_{i=0}^{n} k_i$ 的总和不超过 $10^6$。同时保证所有测试数据中多边形的总数（即 $\sum (n + 1)$）不超过 $5 \times 10^4$。

### 输出格式

对于每组测试数据，输出一行，表示 $x$ 轴上严格位于 $(l, 0)$ 和 $(r, 0)$ 之间、能够使 BaoBao 无遮挡看到 $S$ 的所有合法线段的总长度。如果在 $(l, 0)$ 和 $(r, 0)$ 之间不存在任何合法的点，则输出 `-1`。

如果你的答案与标准答案的相对误差或绝对误差不超过 $10^{-9}$，则将被判定为正确。

### 样例

#### 输入 1

```
2
4 -8 8
3 -7 7 -6 8 -7 8
3 -9 -2 -7 3 -9 -1
3 -2 3 0 2 -4 5
3 5 1 5 3 4 2
3 1 -1 2 -2 3 -1
5 -8 8
5 -14 -3 -10 -2 -9 2 -10 4 -12 5
3 -16 0 -15 0 -15 1
3 -15 6 -9 5 -15 7
3 -10 5 -9 5 -10 6
3 -7 3 -3 2 -8 4
3 -6 -1 -6 -2 -5 -1
```

#### 输出 1

```
9.404761904761905
6.000000000000000
```

#### 输入 2

```
3
1 -4 4
3 -2 6 0 5 2 6
3 -3 1 3 1 0 4
3 -2 2
3 -2 4 2 4 0 6
3 -2 2 -1 2 -2 3
3 1 2 2 2 2 3
3 -2 -1 0 -3 2 -1
1 1 2
3 -8 0 -7 0 -8 1
3 -5 0 -4 -1 -4 0
```

#### 输出 2

```
-1.000000000000000
0.000000000000000
1.000000000000000
```

#### 输入 3

```
1
1 -744567334 955216804
5
-781518205 -852078097
-781516900 -852078384
-781516392 -852076569
-781518329 -852076047
-781519925 -852077600
5
-393011614 -131855702
-393010699 -131856607
-393008846 -131856475
-393009388 -131854587
-393010201 -131854694
```

#### 输出 3

```
1699779738.691979192313738
```

### 样例解释

对于样例 1：
- 第一组测试数据中，望远镜可以放置在 $(-7, 0)$ 与 $(-\frac{3}{2}, 0)$ 之间，或者 $(\frac{7}{2}, 0)$ 与 $(\frac{46}{7}, 0)$ 之间。
- 第二组测试数据中，望远镜可以放置在 $(-8, 0)$ 与 $(-2, 0)$ 之间。

注意：样例 3 中的输入换行仅用于排版展示（因一行内无法在不超出纸张宽度的情况下打印所有坐标），实际输入格式请参考前两组样例。

---

## 题解

### 核心思路

题目中星星 $S$ 与每个月亮 $M_i$ 均为严格分离（既不相交也不相切）的凸多边形，且均不与 $x$ 轴上的线段 $(l, 0)-(r, 0)$ 相交。

考虑单个障碍月亮 $M_i$ 对 $x$ 轴上点 $P = (x, 0)$ 的遮挡条件：$P$ 被 $M_i$ 遮挡，当且仅当存在 $A \in S$ 使得线段 $PA$ 严格穿过 $M_i$ 的内部。从几何上看，这等价于从 $S$ 发光时，$P$ 落在 $M_i$ 投下的开阴影区域内：
1. 严格分离的两个凸多边形 $S$ 和 $M_i$ 存在唯一的两条**内公切线**（$S$ 与 $M_i$ 分别位于切线两侧），记两条内公切线交于 $S$ 与 $M_i$ 之间的某一点 $O$。
2. 两条内公切线中面向 $M_i$（背向 $S$）的两个开半平面的交集构成一个以 $O$ 为顶点的开锥形区域 $R$。$M_i$ 将 $R \setminus M_i$ 分为两部分：靠近 $O$ 的有界部分（不遮挡）和背向 $O$ 的无界开区域 $R_2$（严格遮挡区域）。
3. 设两条内公切线在 $M_i$ 上的切点分别为 $T_1, T_2$。由于线段 $(l, 0)-(r, 0)$ 不与 $M_i$ 相交，点 $P \in (l, r)$ 落在 $R_2$ 内等价于：$P$ 同时位于两条内公切线的 $M_i$ 侧开半平面内，且位于过 $T_1, T_2$ 的直线背向 $S$ 的那一侧（或通过比较 $P$ 与 $M_i$ 的位置关系直接判定）。因此，每个月亮 $M_i$ 在 $(l, r)$ 上遮挡的集合必然是一个开区间 $(u_i, v_i)$（可能为空）。

**如何高效求 $S$ 与 $M_i$ 的两条内公切线？**
由于 $k_0$ 可达 $10^5$ 且 $n$ 可达 $10^4$，不能对每个月亮 $O(k_0)$ 遍历 $S$。我们可以：
- 遍历月亮 $M_i$ 的每个顶点 $p$，利用凸多边形的单峰性，在 $O(\log k_0)$ 时间内**二分**求出过点 $p$ 到星星 $S$ 的两条切线（左右切点）。
- 对于“左内公切线”（$S$ 在切线右侧，$M_i$ 在切线左侧），它必然对应所有 $p \in M_i$ 到 $S$ 的右切线中，使得 $M_i$ 全部位于其左侧的那一条（即按极角/叉积取极值）；“右内公切线”同理。这样单个月亮求内公切线的复杂度为 $O(k_i \log k_0)$，总复杂度 $O\left((\sum k_i)\log k_0\right)$。

求出每个月亮对应的遮挡开区间 $(u_i, v_i) \cap (l, r)$ 后，按左端点排序进行**扫描线区间合并**：
- 合法总长度即为 $(r - l)$ 减去合并后遮挡区间的总长度。
- 特别注意 `-1` 与 `0` 的区分：因为遮挡区域是**开区间**，若存在某个点 $x \in (l, r)$ 不被任何开区间严格覆盖（例如两个遮挡开区间 $(l, x)$ 与 $(x, r)$ 恰好在 $x$ 处相接），则 $x$ 是合法的，此时合法总长度为 `0`；只有当合并后的某一个开区间严格覆盖了整个 $(l, r)$（即存在合并后开区间左端点 $\le l$ 且右端点 $\ge r$）时，才不存在任何合法点，输出 `-1`。

### 复杂度分析
- **时间复杂度**：$O\left(\left(\sum_{i=1}^n k_i\right) \log k_0 + n \log n\right)$
- **空间复杂度**：$O\left(\sum_{i=0}^n k_i\right)$

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using i128 = __int128_t;
using ld = long double;

struct Pt {
    i64 x, y;
    Pt operator-(const Pt &o) const { return {x - o.x, y - o.y}; }
};

inline i128 cross(const Pt &a, const Pt &b) {
    return (i128)a.x * b.y - (i128)a.y * b.x;
}

inline i128 cross(const Pt &a, const Pt &b, const Pt &c) {
    return cross(b - a, c - a);
}

// 在逆时针凸包 P (大小为 m) 上二分求点 p 到 P 的两条切线切点
// 返回 {left_tan, right_tan}：
// 从 p 看向 P，P 全部在射线 p -> P[right_tan] 左侧 (>=0)，全部在射线 p -> P[left_tan] 右侧 (<=0)
pair<int, int> tangent_point_polygon(const Pt &p, const vector<Pt> &P) {
    int m = (int)P.size();
    auto is_right = [&](int i) {
        int nxt = (i + 1 == m ? 0 : i + 1);
        int prv = (i == 0 ? m - 1 : i - 1);
        return cross(p, P[i], P[nxt]) >= 0 && cross(p, P[i], P[prv]) >= 0;
    };
    auto is_left = [&](int i) {
        int nxt = (i + 1 == m ? 0 : i + 1);
        int prv = (i == 0 ? m - 1 : i - 1);
        return cross(p, P[i], P[nxt]) <= 0 && cross(p, P[i], P[prv]) <= 0;
    };

    // 二分查找右切点
    auto find_right = [&]() -> int {
        if (is_right(0)) return 0;
        int lo = 0, hi = m;
        while (hi - lo > 1) {
            int mid = (lo + hi) >> 1;
            int nxt = (mid + 1 == m ? 0 : mid + 1);
            if (is_right(mid)) return mid;
            i128 c0 = cross(p, P[lo], P[(lo + 1) % m]);
            i128 cm = cross(p, P[mid], P[nxt]);
            i128 c0m = cross(p, P[lo], P[mid]);
            if (c0 < 0) {
                if (cm < 0 && c0m < 0) lo = mid;
                else hi = mid;
            } else {
                if (cm >= 0 && c0m > 0) hi = mid;
                else lo = mid;
            }
        }
        return lo;
    };

    // 二分查找左切点
    auto find_left = [&]() -> int {
        if (is_left(0)) return 0;
        int lo = 0, hi = m;
        while (hi - lo > 1) {
            int mid = (lo + hi) >> 1;
            int nxt = (mid + 1 == m ? 0 : mid + 1);
            if (is_left(mid)) return mid;
            i128 c0 = cross(p, P[lo], P[(lo + 1) % m]);
            i128 cm = cross(p, P[mid], P[nxt]);
            i128 c0m = cross(p, P[lo], P[mid]);
            if (c0 > 0) {
                if (cm > 0 && c0m > 0) lo = mid;
                else hi = mid;
            } else {
                if (cm <= 0 && c0m < 0) hi = mid;
                else lo = mid;
            }
        }
        return lo;
    };

    return {find_left(), find_right()};
}

// 切线 (a -> b) 确定的开半平面 {P : cross(a, b, P) > 0} 与 x 轴区间 (L, R) 求交
bool intersect_halfplane_xaxis(const Pt &a, const Pt &b, ld &L, ld &R) {
    // cross(a, b, (x, 0)) = (b.x - a.x) * (-a.y) - (b.y - a.y) * (x - a.x) > 0
    // => (a.y - b.y) * x > a.x * (a.y - b.y) + (b.x - a.x) * a.y = a.y * b.x - a.x * b.y
    i64 dy = a.y - b.y;
    i128 rhs = (i128)a.y * b.x - (i128)a.x * b.y;
    if (dy == 0) {
        return rhs < 0; // 0 > rhs
    }
    ld x0 = (ld)rhs / (ld)dy;
    if (dy > 0) {
        L = max(L, x0);
    } else {
        R = min(R, x0);
    }
    return L < R;
}

void solve() {
    int n;
    i64 l, r;
    cin >> n >> l >> r;
    int k0;
    cin >> k0;
    vector<Pt> S(k0);
    for (int i = 0; i < k0; i++) cin >> S[i].x >> S[i].y;

    vector<pair<ld, ld>> segs;
    segs.reserve(n);

    for (int i = 0; i < n; i++) {
        int ki;
        cin >> ki;
        vector<Pt> M(ki);
        for (int j = 0; j < ki; j++) cin >> M[j].x >> M[j].y;

        // 寻找两条内公切线：
        // L1: 从 S[s1] 指向 M[m1]，使得 S 在 L1 左侧 (>=0)，M 在 L1 右侧 (<=0)
        // L2: 从 S[s2] 指向 M[m2]，使得 S 在 L2 右侧 (<=0)，M 在 L2 左侧 (>=0)
        int s1 = -1, m1 = -1;
        int s2 = -1, m2 = -1;

        for (int j = 0; j < ki; j++) {
            auto [lt, rt] = tangent_point_polygon(M[j], S);
            // 从 M[j] 看 S，S 在 M[j]->S[lt] 右侧，即 S 在 S[lt]->M[j] 左侧
            // 要让 M 全部在 S[lt]->M[j] 右侧 (<=0)，只需检验 M[j] 相邻两点
            int prv = (j == 0 ? ki - 1 : j - 1);
            int nxt = (j + 1 == ki ? 0 : j + 1);
            if (cross(S[lt], M[j], M[prv]) <= 0 && cross(S[lt], M[j], M[nxt]) <= 0) {
                s1 = lt; m1 = j;
            }
            // 从 M[j] 看 S，S 在 M[j]->S[rt] 左侧，即 S 在 S[rt]->M[j] 右侧
            // 要让 M 全部在 S[rt]->M[j] 左侧 (>=0)
            if (cross(S[rt], M[j], M[prv]) >= 0 && cross(S[rt], M[j], M[nxt]) >= 0) {
                s2 = rt; m2 = j;
            }
        }

        // 阴影区域 R2 满足：
        // 1. 在 L1 (S[s1] -> M[m1]) 右侧：cross(M[m1], S[s1], P) > 0
        // 2. 在 L2 (S[s2] -> M[m2]) 左侧：cross(S[s2], M[m2], P) > 0
        // 3. 在过 M[m1], M[m2] 的直线背向 S 的一侧
        ld L = (ld)l, R = (ld)r;
        bool ok = true;
        ok &= intersect_halfplane_xaxis(M[m1], S[s1], L, R);
        ok &= intersect_halfplane_xaxis(S[s2], M[m2], L, R);
        // 确定 M[m1] -> M[m2] 哪一侧远离 S（即与 S[s1] 异侧）
        if (m1 != m2) {
            if (cross(M[m1], M[m2], S[s1]) > 0) {
                ok &= intersect_halfplane_xaxis(M[m2], M[m1], L, R);
            } else {
                ok &= intersect_halfplane_xaxis(M[m1], M[m2], L, R);
            }
        }
        if (ok && L < R) {
            segs.push_back({L, R});
        }
    }

    sort(segs.begin(), segs.end());
    ld covered = 0;
    bool full_covered = false;
    const ld eps = 1e-12L;

    if (!segs.empty()) {
        ld curL = segs[0].first, curR = segs[0].second;
        for (size_t i = 1; i < segs.size(); i++) {
            if (segs[i].first < curR - eps) {
                curR = max(curR, segs[i].second);
            } else {
                covered += curR - curL;
                if (curL <= (ld)l + eps && curR >= (ld)r - eps) full_covered = true;
                curL = segs[i].first;
                curR = segs[i].second;
            }
        }
        covered += curR - curL;
        if (curL <= (ld)l + eps && curR >= (ld)r - eps) full_covered = true;
    }

    if (full_covered) {
        cout << -1 << "\n";
    } else {
        ld ans = max((ld)0.0, (ld)(r - l) - covered);
        cout << fixed << setprecision(15) << ans << "\n";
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
