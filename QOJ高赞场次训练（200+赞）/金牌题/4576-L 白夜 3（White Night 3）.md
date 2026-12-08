---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-L"
tier: "gold"
topic: "计算几何 / 半平面交 / 二分"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-L. 白夜 3（White Night 3）

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥇 金牌题
- **核心考点**：计算几何 / 半平面交 / 二分

---

**时间限制**：3 秒

小青鱼想把 $n$ 个点分别染成青色或白色。第 $i$ 个点的坐标为 $(x_i, y_i)$。这些点两两不同，且按逆时针顺序构成一个严格凸多边形的顶点。

令 $H_c$ 表示所有青色点的凸包，$H_w$ 表示所有白色点的凸包。凸包是指包含给定点集的最小凸集。空集的凸包为空；仅由一个点或一条线段组成的凸包面积为 $0$。

请你求出 $H_c \cap H_w$（两个凸包公共区域）的最大可能面积。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试数据的组数。

对于每组测试数据：
- 第一行包含一个整数 $n$（$3 \le n \le 10^5$），表示点的数量。
- 接下来 $n$ 行，每行包含两个整数 $x_i$ 和 $y_i$（$-10^9 \le x_i, y_i \le 10^9$），表示第 $i$ 个点的坐标。

保证所有测试数据中 $n$ 的总和不超过 $10^5$。

### 输出格式

对于每组测试数据，输出一行一个实数，表示两个凸包交集的最大可能面积。

当你的输出与标准答案的绝对误差或相对误差不超过 $10^{-8}$ 时，将被判为正确。形式化地，设你的输出为 $a$，标准答案为 $b$，你的输出被接受当且仅当：

$$\frac{|a - b|}{\max(1, |b|)} \le 10^{-8}$$

### 样例

#### 样例输入 1

```text
3
7
0 0
3 0
4 1
3 3
1 4
-1 3
-1 1
5
0 0
2 0
3 1
1 3
-1 1
7
-1000000000 -1000000000
-500000001 -500000002
499999998 499999995
999999998 999999994
500000000 499999997
-499999999 -500000000
-999999999 -999999999
```

#### 样例输出 1

```text
5.944444444444444444
0
2.458333333333333404
```

#### 样例解释

- 在第一组测试数据中，小青鱼将点 $1, 2, 4, 6$ 染成青色，其余点染成白色。青色四边形与白色三角形的重叠面积为 $\frac{107}{18}$，这是可能的最大面积。
- 在第二组测试数据中，至少有一种颜色最多只有两个点，因此交集面积为 $0$。例如将点 $1, 3, 5$ 染成青色，则白色凸包为连接点 $2$ 和 $4$ 的线段。
- 在第三组测试数据中，将点 $1, 4, 6$ 染成青色，其余点染成白色，可得到最大交集面积 $\frac{59}{24}$。

---

## 题解

### 核心思路

将点按逆时针顺序记为 $p_0, p_1, \dots, p_{n-1}$（下标模 $n$）。当 $n < 6$ 时，至少有一种颜色点数不超过 $2$，交集面积必为 $0$。下面假设 $n \ge 6$。

#### 1. 最优交集的结构刻画
记 $H(p_u, p_v)$ 为有向直线 $p_u \to p_v$ 左侧的闭半平面，定义半平面交：

$$Q = \bigcap_{i=0}^{n-1} H(p_{i-1}, p_{i+1}).$$

对任意染色方案 $(C, W)$ 和任意顶点 $p_i$，不含 $p_i$ 的那种颜色的所有点均落在 $H(p_{i-1}, p_{i+1})$ 中，故其凸包包含于 $H(p_{i-1}, p_{i+1})$。因此总有 $H_c \cap H_w \subseteq Q$，且由凸四边形对角线性质可知 $Q \subseteq P$（有界）。

- **$n \ge 6$ 为偶数**：奇偶交替染色即可使 $H_c \cap H_w = Q$，答案为 $\operatorname{Area}(Q)$。
- **$n \ge 7$ 为奇数**：由奇偶性，至少存在相邻两点 $p_k, p_{k+1}$ 同色，另一颜色所有点均在 $H(p_{k-1}, p_{k+2})$ 内，故 $H_c \cap H_w \subseteq Q \cap H(p_{k-1}, p_{k+2})$。反过来，将 $p_k, p_{k+1}$ 染成青色、其余点从 $p_{k+2}$ 起交替染色恰好取到等号。因此答案为：
  $$\max_{0 \le k < n} \operatorname{Area}\bigl(Q \cap H(p_{k-1}, p_{k+2})\bigr).$$

#### 2. $O(n)$ 构造 $Q$ 与 $O(\log n)$ 查询半平面截面积
由于原多边形严格凸，方向向量 $p_{i+1} - p_{i-1}$ 天然严格按逆时针极角有序，直接用双端队列半平面交即可在 $O(n)$ 时间内求出 $Q$ 的逆时针边界直线 $E_0, \dots, E_{m-1}$（顶点 $q_j = E_{j-1} \cap E_j$）。循环移位使极角最小的边在 $E_0$ 处，预处理以 $q_0$ 为公共顶点的三角形二倍面积前缀和 $S_i$。

当 $n$ 为奇数时，对每条割线 $L_k = (p_{k-1} \to p_{k+2})$（方向 $w_k = p_{k+2} - p_{k-1}$）：
1. 在极角有序的 $E$ 上二分找到使有向距离 $w_k \times (q - p_{k-1})$ 最小和最大的顶点 $q_r, q_l$；
2. 若 $q_r$ 在 $L_k$ 左侧/线上，面积为 $\operatorname{Area}(Q)$；若 $q_l$ 在右侧/线上，面积为 $0$；
3. 否则在两条单调凸链上各做一次二分，求出 $L_k$ 穿过的两条边 $E_a, E_b$ 及交点 $A_k, B_k$，利用前缀和 $S$ 与三个三角形面积在 $O(1)$ 时间内算出截交面积。

#### 3. 128 位整数避免精度丢失
坐标可达 $10^9$ 且多边形可能极度狭长，直接转浮点求交点会产生 $O(10^{18})$ 级相消误差。全程保持顶点为两条整点直线的交点 $A_1 + \frac{t}{d} u_1$（$d = u_1 \times u_2, t = (A_2 - A_1) \times u_2$）：
- **点在直线哪一侧**：用 `__int128` 精确计算 $d \cdot (u_3 \times (A_1 - A_3)) + t \cdot (u_3 \times u_1)$ 的符号；
- **三角形面积**：所有三角形 $\triangle(q_0, P_1, P_2)$ 中 $P_1, P_2$ 共线于整点直线 $(A, A+u)$，两倍面积写成两个分式之积，分子分母均用 `__int128` 精确计算后再转 `long double` 相除相乘，彻底消除大数相消。

### 复杂度分析
- **时间复杂度**：$n$ 为偶数时 $O(n)$，$n$ 为奇数时 $O(n \log n)$；总时间复杂度 $O(\sum n \log n)$。
- **空间复杂度**：$O(\max n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using i128 = __int128_t;
using ld = long double;

struct Pt {
    i64 x, y;
    Pt operator-(const Pt& o) const { return {x - o.x, y - o.y}; }
};

inline i64 cross(const Pt& a, const Pt& b) { return a.x * b.y - a.y * b.x; }

struct Line {
    Pt a, u; // point a, direction u
};

inline int half(const Pt& p) {
    return (p.y > 0 || (p.y == 0 && p.x > 0)) ? 0 : 1;
}

inline bool polar_less(const Pt& a, const Pt& b) {
    int ha = half(a), hb = half(b);
    if (ha != hb) return ha < hb;
    return cross(a, b) > 0;
}

// Sign of u3 x (inter(L1, L2) - A3): >0 left, 0 on, <0 right
inline int side_of_inter(const Line& l1, const Line& l2, const Line& l3) {
    i64 d = cross(l1.u, l2.u);
    i64 t = cross(l2.a - l1.a, l2.u);
    i128 num = (i128)d * cross(l3.u, l1.a - l3.a) + (i128)t * cross(l3.u, l1.u);
    if (d < 0) num = -num;
    return (num > 0) - (num < 0);
}

// 2 * signed area of triangle (q0, P1, P2) where:
// q0 = inter(q0_l1, q0_l2), P1 = inter(base, p1_other), P2 = inter(base, p2_other)
inline ld tri2_area(const Line& q0_l1, const Line& q0_l2,
                    const Line& base, const Line& p1_other, const Line& p2_other) {
    i64 d1 = cross(base.u, p1_other.u), t1 = cross(p1_other.a - base.a, p1_other.u);
    i64 d2 = cross(base.u, p2_other.u), t2 = cross(p2_other.a - base.a, p2_other.u);
    i64 d0 = cross(q0_l1.u, q0_l2.u), t0 = cross(q0_l2.a - q0_l1.a, q0_l2.u);

    i128 num1 = (i128)t2 * d1 - (i128)t1 * d2;
    i128 den1 = (i128)d1 * d2;
    i128 num2 = (i128)d0 * cross(base.a - q0_l1.a, base.u) - (i128)t0 * cross(q0_l1.u, base.u);
    ld res = ((ld)num1 / (ld)den1) * ((ld)num2 / (ld)d0);
    return fabsl(res);
}

void solve() {
    int n;
    cin >> n;
    vector<Pt> p(n);
    for (int i = 0; i < n; ++i) cin >> p[i].x >> p[i].y;
    if (n < 6) {
        cout << "0\n";
        return;
    }

    // Build half-planes H(p_{i-1}, p_{i+1}) already in CCW polar order
    vector<Line> hp(n);
    for (int i = 0; i < n; ++i) {
        Pt a = p[(i - 1 + n) % n];
        Pt b = p[(i + 1) % n];
        hp[i] = {a, b - a};
    }

    // Deque half-plane intersection
    deque<Line> dq;
    for (int i = 0; i < n; ++i) {
        while (dq.size() >= 2 && side_of_inter(dq[dq.size() - 2], dq.back(), hp[i]) <= 0)
            dq.pop_back();
        while (dq.size() >= 2 && side_of_inter(dq[0], dq[1], hp[i]) <= 0)
            dq.pop_front();
        dq.push_back(hp[i]);
    }
    while (dq.size() >= 3 && side_of_inter(dq[dq.size() - 2], dq.back(), dq[0]) <= 0)
        dq.pop_back();
    while (dq.size() >= 3 && side_of_inter(dq[0], dq[1], dq.back()) <= 0)
        dq.pop_front();

    int m = (int)dq.size();
    vector<Line> E(dq.begin(), dq.end());
    // Rotate so E[0] has smallest polar angle
    int min_idx = 0;
    for (int i = 1; i < m; ++i) {
        if (polar_less(E[i].u, E[min_idx].u)) min_idx = i;
    }
    rotate(E.begin(), E.begin() + min_idx, E.end());

    // Prefix sum of 2*Area(q0, q_j, q_{j+1}), where q_j = E_{j-1} cap E_j
    vector<ld> S(m + 1, 0);
    for (int j = 0; j < m; ++j) {
        ld a = (j == 0 || j == m - 1) ? 0.0L
               : tri2_area(E[m - 1], E[0], E[j], E[j - 1], E[j + 1]);
        S[j + 1] = S[j] + a;
    }
    ld total2 = S[m];
    if (n % 2 == 0) {
        cout << fixed << setprecision(12) << (double)(total2 * 0.5L) << '\n';
        return;
    }

    auto find_first_ge = [&](const Pt& dir) -> int {
        int lo = 0, hi = m;
        while (lo < hi) {
            int mid = (lo + hi) >> 1;
            if (polar_less(E[mid].u, dir)) lo = mid + 1;
            else hi = mid;
        }
        return lo == m ? 0 : lo;
    };

    auto side_q = [&](int idx, const Line& L) -> int {
        return side_of_inter(E[(idx - 1 + m) % m], E[idx], L);
    };

    ld best2 = 0;
    for (int k = 0; k < n; ++k) {
        Pt a = p[(k - 1 + n) % n];
        Pt b = p[(k + 2) % n];
        Line L = {a, b - a};
        Pt neg_w = {-L.u.x, -L.u.y};

        int r = find_first_ge(L.u);    // minimizes w x (q - a)
        int l = find_first_ge(neg_w);  // maximizes w x (q - a)

        if (side_q(r, L) >= 0) {
            best2 = max(best2, total2);
            continue;
        }
        if (side_q(l, L) <= 0) {
            continue;
        }

        // Binary search on chain l -> r (strictly decreasing signed dist): find last >= 0
        int len1 = (r - l + m) % m;
        int lo = 0, hi = len1 - 1;
        while (lo < hi) {
            int mid = (lo + hi + 1) >> 1;
            if (side_q((l + mid) % m, L) >= 0) lo = mid;
            else hi = mid - 1;
        }
        int ea = (l + lo) % m; // q_{ea} >= 0, q_{ea+1} < 0

        // Binary search on chain r -> l (strictly increasing signed dist): find last < 0
        int len2 = (l - r + m) % m;
        lo = 0, hi = len2 - 1;
        while (lo < hi) {
            int mid = (lo + hi + 1) >> 1;
            if (side_q((r + mid) % m, L) < 0) lo = mid;
            else hi = mid - 1;
        }
        int eb = (r + lo) % m; // q_{eb} < 0, q_{eb+1} >= 0

        int s0 = side_q(0, L);
        if (s0 >= 0) {
            // Keep q0..q_{ea}, Ak, Bk, q_{eb+1}..q_{m-1}
            ld area2 = S[ea] + (S[m] - S[eb + 1]);
            area2 += tri2_area(E[m - 1], E[0], E[ea], E[(ea - 1 + m) % m], L);
            area2 += tri2_area(E[m - 1], E[0], L, E[ea], E[eb]);
            area2 += tri2_area(E[m - 1], E[0], E[eb], L, E[(eb + 1) % m]);
            best2 = max(best2, area2);
        } else {
            // Cut off q0..q_{eb}, Bk, Ak, q_{ea+1}..q_{m-1}
            ld cut2 = S[eb] + (S[m] - S[ea + 1]);
            cut2 += tri2_area(E[m - 1], E[0], E[eb], E[(eb - 1 + m) % m], L);
            cut2 += tri2_area(E[m - 1], E[0], L, E[eb], E[ea]);
            cut2 += tri2_area(E[m - 1], E[0], E[ea], L, E[(ea + 1) % m]);
            best2 = max(best2, total2 - cut2);
        }
    }

    cout << fixed << setprecision(12) << (double)(best2 * 0.5L) << '\n';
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
