---
contest: "3rd UCup S29: Metropolis (+208)"
qoj_id: "1913-M"
tier: "silver"
topic: "计算几何"
url: "https://qoj.ac/contest/1913"
status: "todo"
---

# 1913-M. 企鹅机器学习 (Machine Learning with Penguins)

- **来源**：3rd UCup S29: Metropolis (+208)（[QOJ 原题场次](https://qoj.ac/contest/1913)）
- **分级**：🥈 银牌题
- **核心考点**：计算几何

---

- **输入文件**：标准输入
- **输出文件**：标准输出
- **时间限制**：1 秒
- **内存限制**：256 MB

### 题意

> 近似企鹅示意图（原图由 David Stanley 拍摄，采用 CC BY 2.0 协议）。

企鹅是一种几乎只生活在南半球的海洋不会飞的鸟类。这些游泳健将一直是动物园里最受欢迎的物种之一，但不幸的是，如此可爱的生物正受到气候变化的威胁。正因如此，国际企鹅保护中心（International Conservation of Penguins Center, ICPC）启动了一项旨在拯救它们的研究项目。他们派出了最先进的自动驾驶探测车——大量经过伪装的探测车在栖息地四周巡游并采集研究图像。通过将不同视角拍摄的多张照片结合起来，人们得以在三维模型下更系统地研究这些鸟类。然而，缺点在于这样的计算显然无法靠人力完成，这正是机器学习派上用场的地方。遗憾的是，结果并不理想——机器标记并生成的全是胡言乱语。

也许模型里出了什么问题。无论如何，ICPC 需要彻底改造其训练方法。人们提出了许多方案，其中大多数都很容易实现。然而，有一个问题他们觉得格外棘手：他们希望惩罚模型标记出“不像企鹅”的形状，但究竟什么才让一个形状看起来像企鹅呢？

事实证明，物理学家们几年前就已经知道了答案：那是一个**圆柱体**！

检查是否存在一个圆柱体，其表面经过算法标记的所有点，这能有多难呢？事实上，几个月来一直没有得出有效的结果。因此，他们降低了短期目标，决定只输入站得笔直的企鹅的照片。也就是说，圆柱体被限制为一个**直圆柱体**（即侧面垂直于圆形底面的圆柱体），且其底面位于 $x$-$y$ 平面（即 $z = 0$ 平面）上。当然，企鹅既不是虚构的，也不是无限大的，因此应当排除体积为零或无穷大的圆柱体。作为享誉盛名的计算机科学家和几何大师，你能解决这个任务吗？

### 输入格式

第一行包含一个整数 $n$（$1 \le n \le 10^5$），表示模型标记的点的数量。

接下来 $n$ 行，每行包含三个整数 $x, y, z$（$-10^9 \le x, y \le 10^9$，$0 \le z \le 10^9$），表示三维空间中存在一个坐标为 $(x, y, z)$ 的点。输入中不会有重复的点。

### 输出格式

如果存在满足所有条件的直圆柱体（其表面——包括底面、顶面和侧面——经过所有给定点，且底面在 $z = 0$ 平面上、体积有限且大于零），在第一行输出 `probably`；否则输出 `not a penguin`。

### 样例

#### 样例输入 1
```
5
0 0 0
3 4 1
-3 -4 2
-3 4 3
3 -4 4
```

#### 样例输出 1
```
probably
```

#### 样例输入 2
```
4
0 6 2
3 4 1
-3 -4 1
-3 4 1
```

#### 样例输出 2
```
not a penguin
```

#### 样例输入 3
```
2
0 0 0
1 1 0
```

#### 样例输出 3
```
probably
```

---

## 题解

### 核心思路
设所有给定点的最大 $z$ 坐标为 $Z_{\max} = \max_i z_i$。
- 若 $Z_{\max} = 0$，所有点都在 $z = 0$ 平面上，取任意足够大的底面圆和任意正高度 $H > 0$ 即可，直接输出 `probably`。
- 若 $Z_{\max} > 0$，圆柱体的高度 $H$ 必然满足 $H \ge Z_{\max}$。容易看出，取 $H = Z_{\max}$ 一定是最优的（因为如果 $H > Z_{\max}$ 有解，将高度压低到 $Z_{\max}$ 时，原本在侧面的 $z = Z_{\max}$ 点依然位于顶面边界上，不会破坏合法性）。

固定 $H = Z_{\max}$ 后，将所有点投影到 $x$-$y$ 平面并划分为两个集合：
- **内部点集 $S$**：$z_i = 0$ 或 $z_i = Z_{\max}$ 的点，只需落在底面圆盘内或边界上（$\|p - O\| \le R$）。
- **圆周点集 $P$**：$0 < z_i < Z_{\max}$ 的点，必须严格落在侧面上，即投影必须严格在圆周上（$\|p - O\| = R$）。

对 $P$ 按 $(x, y)$ 坐标去重后，按 $|P|$ 分类讨论：
1. **$|P| = 0$**：无圆周点限制，取足够大的圆包住 $S$ 即可，输出 `probably`。
2. **$|P| = 1$**：设 $P = \{A\}$。存在有限半径的圆过 $A$ 且包含 $S$，当且仅当存在一条过 $A$ 的直线，使得 $S \setminus \{A\}$ 中所有点**严格位于该直线的同一侧**（否则圆半径必须趋于无穷大）。将 $S \setminus \{A\}$ 中的点以 $A$ 为原点做极角排序，检查相邻向量之间的夹角（含首尾）是否存在严格大于 $\pi$ 的空隙即可。
3. **$|P| = 2$**：设 $P = \{A, B\}$，中点 $M = \frac{A+B}{2}$，垂直于 $\vec{AB}$ 的向量 $\vec{n} = (-(y_B - y_A), x_B - x_A)$。圆心必在 $AB$ 的垂直平分线上，可参数化为 $O(t) = M + t \vec{n}$。对每个 $Q \in S$，条件 $\|Q - O(t)\|^2 \le \|A - O(t)\|^2$ 展开后 $t^2$ 项消去，化为关于 $t$ 的一元一次不等式：
   $$2 t \cdot ((Q - M) \cdot \vec{n}) \ge \|Q - M\|^2 - \|A - M\|^2$$
   求所有不等式给出的 $t$ 的区间交 $[t_{\min}, t_{\max}]$，若区间非空（且所有 $(Q-M)\cdot \vec{n}=0$ 的点均满足 $\|Q-M\|^2 \le \|A-M\|^2$），则存在有限的 $t$，输出 `probably`，否则输出 `not a penguin`。
4. **$|P| \ge 3$**：取 $P$ 中前 $3$ 个点。若三点共线则无有限圆，输出 `not a penguin`；否则三点唯一确定外接圆 $(O, R)$，直接检验 $P$ 中所有点都在圆上且 $S$ 中所有点都在圆内或圆上即可。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$，瓶颈在于对 $P$ 去重以及 $|P| = 1$ 时的极角排序。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ld = long double;
using i128 = __int128_t;

struct Pt {
    long long x, y;
    bool operator<(const Pt& o) const {
        return x != o.x ? x < o.x : y < o.y;
    }
    bool operator==(const Pt& o) const {
        return x == o.x && y == o.y;
    }
};

i128 cross(const Pt& a, const Pt& b) {
    return (i128)a.x * b.y - (i128)a.y * b.x;
}

int half(const Pt& p) {
    return (p.y > 0 || (p.y == 0 && p.x > 0)) ? 0 : 1;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;

    vector<long long> x(n), y(n), z(n);
    long long zmax = 0;
    for (int i = 0; i < n; ++i) {
        cin >> x[i] >> y[i] >> z[i];
        zmax = max(zmax, z[i]);
    }

    if (zmax == 0) {
        cout << "probably\n";
        return 0;
    }

    vector<Pt> P, S;
    for (int i = 0; i < n; ++i) {
        if (z[i] == 0 || z[i] == zmax) S.push_back({x[i], y[i]});
        else P.push_back({x[i], y[i]});
    }

    sort(P.begin(), P.end());
    P.erase(unique(P.begin(), P.end()), P.end());

    if (P.empty()) {
        cout << "probably\n";
        return 0;
    }

    if (P.size() == 1) {
        Pt A = P[0];
        vector<Pt> V;
        for (auto& q : S) {
            if (q.x == A.x && q.y == A.y) continue;
            V.push_back({q.x - A.x, q.y - A.y});
        }
        if (V.size() <= 1) {
            cout << "probably\n";
            return 0;
        }
        sort(V.begin(), V.end(), [](const Pt& a, const Pt& b) {
            int ha = half(a), hb = half(b);
            if (ha != hb) return ha < hb;
            return cross(a, b) > 0;
        });
        int m = (int)V.size();
        bool ok = false;
        for (int i = 0; i < m; ++i) {
            Pt u = V[i], v = V[(i + 1) % m];
            if (cross(u, v) < 0) {
                ok = true;
                break;
            }
        }
        cout << (ok ? "probably\n" : "not a penguin\n");
        return 0;
    }

    if (P.size() == 2) {
        Pt A = P[0], B = P[1];
        ld mx = (A.x + B.x) * 0.5L;
        ld my = (A.y + B.y) * 0.5L;
        ld nx = -(ld)(B.y - A.y);
        ld ny = (ld)(B.x - A.x);
        ld r2 = (A.x - mx) * (A.x - mx) + (A.y - my) * (A.y - my);

        ld lo = -1e100L, hi = 1e100L;
        const ld EPS = 1e-12L;
        for (auto& q : S) {
            ld dx = q.x - mx, dy = q.y - my;
            ld coef = 2.0L * (dx * nx + dy * ny);
            ld rhs = dx * dx + dy * dy - r2;
            if (fabsl(coef) < 1e-18L) {
                if (rhs > EPS * max(1.0L, r2)) {
                    cout << "not a penguin\n";
                    return 0;
                }
            } else if (coef > 0) {
                lo = max(lo, rhs / coef);
            } else {
                hi = min(hi, rhs / coef);
            }
        }
        cout << (lo <= hi + EPS * (1.0L + fabsl(lo) + fabsl(hi)) ? "probably\n" : "not a penguin\n");
        return 0;
    }

    // |P| >= 3
    Pt A = P[0], B = P[1], C = P[2];
    Pt AB = {B.x - A.x, B.y - A.y};
    Pt AC = {C.x - A.x, C.y - A.y};
    if (cross(AB, AC) == 0) {
        cout << "not a penguin\n";
        return 0;
    }

    ld ax = A.x, ay = A.y, bx = B.x, by = B.y, cx = C.x, cy = C.y;
    ld d = 2.0L * (ax * (by - cy) + bx * (cy - ay) + cx * (ay - by));
    ld a2 = ax * ax + ay * ay;
    ld b2 = bx * bx + by * by;
    ld c2 = cx * cx + cy * cy;
    ld ox = (a2 * (by - cy) + b2 * (cy - ay) + c2 * (ay - by)) / d;
    ld oy = (a2 * (cx - bx) + b2 * (ax - cx) + c2 * (bx - ax)) / d;
    ld R2 = (ax - ox) * (ax - ox) + (ay - oy) * (ay - oy);
    const ld EPS = 1e-7L * max(1.0L, R2);

    for (auto& p : P) {
        ld dist2 = (p.x - ox) * (p.x - ox) + (p.y - oy) * (p.y - oy);
        if (fabsl(dist2 - R2) > EPS) {
            cout << "not a penguin\n";
            return 0;
        }
    }
    for (auto& q : S) {
        ld dist2 = (q.x - ox) * (q.x - ox) + (q.y - oy) * (q.y - oy);
        if (dist2 > R2 + EPS) {
            cout << "not a penguin\n";
            return 0;
        }
    }
    cout << "probably\n";
    return 0;
}
```

