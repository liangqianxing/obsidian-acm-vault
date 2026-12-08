---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-E"
tier: "bronze"
topic: "计算几何/凸包"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-E. Enclose the Point（包围点）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥉 铜牌题
- **核心考点**：计算几何/凸包

---

**时间限制**：1s

### 题意

平面上有 $n$ 个点 $P_1, P_2, \dots, P_n$。VegiCat 有 $q$ 个查询，每个查询给出一个点 $P$。

对于每个查询，请使用给定的若干点作为顶点，构造一个简单多边形，使得点 $P$ **严格位于该多边形内部**，且多边形的顶点数尽可能少。如果不存在这样的多边形，输出 $-1$。

简单多边形是指至少包含三个互不相同顶点的封闭折线，其中相邻边仅在公共端点处相交，不相邻的边互不相交。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 2 \cdot 10^4$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例的第一行包含两个正整数 $n$ 和 $q$（$3 \le n \le 10^5$，$1 \le q \le 10^5$），分别表示给定点的数量和查询的数量。

接下来的 $n$ 行中，第 $i$ 行包含两个整数 $x_i$ 和 $y_i$（$-10^9 \le x_i, y_i \le 10^9$），表示点 $P_i$ 的坐标。保证这 $n$ 个点两两不同。

接下来的 $q$ 行，每行包含两个整数 $x$ 和 $y$（$-10^9 \le x, y \le 10^9$），表示查询点 $P$ 的坐标。

保证所有测试用例中 $n$ 的总和不超过 $10^5$，$q$ 的总和不超过 $10^5$。

### 输出格式

对于每个查询，如果不存在满足要求的多边形，输出一行一个整数 `-1`。

否则，输出一个顶点数最少的多边形：
- 第一行输出一个整数 $m$，表示顶点数。
- 第二行输出 $m$ 个整数 $a_1, a_2, \dots, a_m$（$1 \le a_i \le n$），按顺序表示顶点编号，即多边形为 $P_{a_1} P_{a_2} \dots P_{a_m}$。顶点可以按顺时针或逆时针顺序输出。

顶点编号必须两两不同，且输出的多边形必须是简单多边形并严格包含查询点。如果有多个解，输出任意一个即可。

### 样例

**Sample Input 1**
```
2
5 1
0 4
-3 0
-3 -3
3 -3
3 0
0 0
3 1
0 4
-3 0
3 0
0 0
```

**Sample Output 1**
```
3
4 1 2
-1
```

### 样例解释

- 在第一个测试用例中，三角形 $P_4 P_1 P_2$ 严格包含查询点 $P = (0, 0)$。由于多边形至少有三个顶点，该三角形的顶点数最少。
- 在第二个测试用例中，唯一可能的多边形是三角形 $P_1 P_2 P_3$，但查询点 $P = (0, 0)$ 位于边 $P_2 P_3$ 上，因此答案为 `-1`。

---

## 题解

### 核心思路

首先求给定点集 $S$ 的严格凸包 $H = (Q_0, Q_1, \dots, Q_{k-1})$（按逆时针顺序，不含边上共线点）。

1. **无解判定**：任意以 $S$ 中点为顶点的简单多边形都包含于 $\text{conv}(S)$ 内，因此若 $k < 3$ 或查询点 $P$ 不在 $H$ 的**严格内部**，则一定无解，输出 `-1`。
2. **定位所在三角形**：以 $Q_0$ 为锚点对凸包做扇形三角剖分，二分找到下标 $i \in [1, k - 2]$，使得 $P$ 落在 $\triangle Q_0 Q_i Q_{i+1}$ 内（含内部对角线 $Q_0 Q_i$）。
   - 若 $P$ 严格在 $\triangle Q_0 Q_i Q_{i+1}$ 内部，直接输出三角形 $(Q_0, Q_i, Q_{i+1})$，顶点数为 $3$，必然最优。
3. **$P$ 落在对角线 $Q_0 Q_i$ 上（$2 \le i \le k - 2$）**：
   此时凸四边形 $Q_0 Q_{i-1} Q_i Q_{i+1}$ 必然严格包含 $P$（顶点数为 $4$）。我们检查是否存在顶点数为 $3$ 的解：
   - 考察另一条对角线 $Q_{i-1} Q_{i+1}$：
     - 若 $P$ 与 $Q_0$ 在直线 $Q_{i-1} Q_{i+1}$ 的严格同侧，则 $P$ 严格在 $\triangle Q_0 Q_{i-1} Q_{i+1}$ 内部，输出该三角形；
     - 若 $P$ 与 $Q_i$ 在直线 $Q_{i-1} Q_{i+1}$ 的严格同侧，则 $P$ 严格在 $\triangle Q_i Q_{i+1} Q_{i-1}$ 内部，输出该三角形。
   - 若 $P$ 恰好是两条对角线 $Q_0 Q_i$ 与 $Q_{i-1} Q_{i+1}$ 的交点：
     - 两条直线将平面分成围绕 $P$ 的 $4$ 个开象限。如果点集 $S$ 中存在任意一点 $R$ **不在这两条直线上**，则 $R$ 必落入某个开象限，取 $R$ 与其对侧象限相邻的两个凸包顶点即可构成严格包含 $P$ 的三角形！
       - 若 $k \ge 5$，直接任取凸包上第 $5$ 个顶点作为 $R$ 即可（严格凸包无三点共线）；
       - 若 $k = 4$，两条对角线唯一确定，可在预处理阶段 $O(n)$ 找出任意一个不在 $Q_0 Q_2$ 且不在 $Q_1 Q_3$ 上的点 $R$。
     - 若所有点都在这两条直线上，则由抽屉原理，任意三角形必有至少两个顶点在同一条过 $P$ 的直线上，$P$ 不可能严格在其内部，此时最优解为 $4$，输出四边形 $(Q_0, Q_{i-1}, Q_i, Q_{i+1})$。

### 复杂度分析
- **时间复杂度**：求凸包 $O(n \log n)$，每次查询二分定位 $O(\log n)$，总时间复杂度 $O((n + q) \log n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Pt {
    long long x, y;
    int id;
    bool operator<(const Pt& o) const {
        return x != o.x ? x < o.x : y < o.y;
    }
};

long long cross(const Pt& a, const Pt& b, const Pt& c) {
    return (b.x - a.x) * (c.y - a.y) - (b.y - a.y) * (c.x - a.x);
}

int sgn(long long v) {
    return v > 0 ? 1 : (v < 0 ? -1 : 0);
}

void solve() {
    int n, q;
    cin >> n >> q;
    vector<Pt> pts(n);
    for (int i = 0; i < n; ++i) {
        cin >> pts[i].x >> pts[i].y;
        pts[i].id = i + 1;
    }

    sort(pts.begin(), pts.end());
    vector<Pt> hull;
    for (int i = 0; i < n; ++i) {
        while (hull.size() >= 2 && cross(hull[hull.size() - 2], hull.back(), pts[i]) <= 0)
            hull.pop_back();
        hull.push_back(pts[i]);
    }
    size_t lower_sz = hull.size();
    for (int i = n - 2; i >= 0; --i) {
        while (hull.size() > lower_sz && cross(hull[hull.size() - 2], hull.back(), pts[i]) <= 0)
            hull.pop_back();
        hull.push_back(pts[i]);
    }
    if (hull.size() > 1) hull.pop_back();

    int k = (int)hull.size();
    int extra_id = -1;
    Pt extra_pt{};
    if (k == 4) {
        for (const auto& p : pts) {
            if (cross(hull[0], hull[2], p) != 0 && cross(hull[1], hull[3], p) != 0) {
                extra_id = p.id;
                extra_pt = p;
                break;
            }
        }
    }

    while (q--) {
        Pt P;
        cin >> P.x >> P.y;
        P.id = 0;
        if (k < 3) {
            cout << -1 << '\n';
            continue;
        }
        // 判断 P 是否严格在凸包内
        if (cross(hull[0], hull[1], P) <= 0 || cross(hull[0], hull[k - 1], P) >= 0) {
            cout << -1 << '\n';
            continue;
        }
        int lo = 1, hi = k - 2;
        while (lo < hi) {
            int mid = (lo + hi + 1) >> 1;
            if (cross(hull[0], hull[mid], P) >= 0) lo = mid;
            else hi = mid - 1;
        }
        int i = lo;
        if (cross(hull[i], hull[i + 1], P) <= 0) {
            cout << -1 << '\n';
            continue;
        }
        // P 严格在三角形 (hull[0], hull[i], hull[i+1]) 内
        if (cross(hull[0], hull[i], P) > 0) {
            cout << 3 << '\n'
                 << hull[0].id << ' ' << hull[i].id << ' ' << hull[i + 1].id << '\n';
            continue;
        }
        // P 落在对角线 (hull[0], hull[i]) 上，此时 2 <= i <= k - 2
        const Pt &A = hull[0], &B = hull[i - 1], &C = hull[i], &D = hull[i + 1];
        long long sideP = cross(B, D, P);
        if (sideP > 0) {
            // P 与 A 同侧（注意 A, B, C, D 逆时针，cross(B, D, A) > 0）
            cout << 3 << '\n' << A.id << ' ' << B.id << ' ' << D.id << '\n';
        } else if (sideP < 0) {
            cout << 3 << '\n' << C.id << ' ' << D.id << ' ' << B.id << '\n';
        } else {
            // P 恰好是 AC 与 BD 的交点
            bool found = false;
            Pt R{};
            if (k >= 5) {
                for (int j = 0; j < k; ++j) {
                    if (j != 0 && j != i - 1 && j != i && j != i + 1) {
                        R = hull[j];
                        found = true;
                        break;
                    }
                }
            } else if (extra_id != -1) {
                R = extra_pt;
                found = true;
            }
            if (!found) {
                cout << 4 << '\n'
                     << A.id << ' ' << B.id << ' ' << C.id << ' ' << D.id << '\n';
            } else {
                // 根据 R 相对 AC 和 BD 的位置选出对侧两顶点
                int s1 = sgn(cross(A, C, R));
                int s2 = sgn(cross(B, D, R));
                if (s1 < 0 && s2 > 0) {
                    cout << 3 << '\n' << R.id << ' ' << C.id << ' ' << D.id << '\n';
                } else if (s1 < 0 && s2 < 0) {
                    cout << 3 << '\n' << R.id << ' ' << D.id << ' ' << A.id << '\n';
                } else if (s1 > 0 && s2 < 0) {
                    cout << 3 << '\n' << R.id << ' ' << A.id << ' ' << B.id << '\n';
                } else {
                    cout << 3 << '\n' << R.id << ' ' << B.id << ' ' << C.id << '\n';
                }
            }
        }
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


