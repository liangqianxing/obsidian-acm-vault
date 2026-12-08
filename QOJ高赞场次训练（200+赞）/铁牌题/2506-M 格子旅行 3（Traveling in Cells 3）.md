---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-M"
tier: "iron"
topic: "贪心/排序分类"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-M. 格子旅行 3（Traveling in Cells 3）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🪨 铁牌题（签到）
- **核心考点**：贪心/排序分类

---

- **时间限制**：4 秒
- **内存限制**：1024 MB

### 题意

你去过小青鱼王国吗？那是一片美丽——甚至可以说充满魔力——的土地，可以想象成一条由 $2 \times 10^{100} + 1$ 个格子组成的直线，格子从 $-10^{100}$ 到 $10^{100}$ 连续编号。王国的格言是“In Code We Trust”（我们信仰代码），体现了算法竞赛在这片可爱土地上的重要地位，而 Universal Cup 正是它的骄傲与荣耀。

王国的总统——正是小青鱼本人——即将为定于 2026 年举办的第三届 Universal Cup 总决赛选择举办城市。共有 $n$ 支晋级队伍，第 $i$ 支队伍目前位于格子 $x_i$。

在总决赛开始前，所有队伍都必须前往选定的举办格子。王国中有两种交通方式：
- **铁路**：王国有一条主干铁路，每个格子 $i$ 都与 $i - 1$ 和 $i + 1$ 直接相连。在相邻两个格子之间移动花费 $1$ 美元。
- **航班**：每个格子也都有一座机场。从格子 $i$ 出发，可以乘飞机前往 $i - a$ 或 $i + a$，每次飞行的固定花费为 $b$ 美元。

小青鱼不在乎路途耗时，但总交通费用是个大问题，因为预算有限。你的任务是求出在最优选择举办格子的情况下，小青鱼必须准备的最小总交通费用。

### 输入格式

每个测试文件包含多组测试数据。第一行包含一个整数 $T$（$T \ge 1$），表示测试数据组数。对于每组测试数据：

第一行包含三个整数 $n, a, b$（$n \ge 1$，$1 \le a, b \le 10^{12}$），分别表示晋级队伍数量和航班参数。

第二行包含 $n$ 个整数 $x_1, x_2, \dots, x_n$（$-10^{12} \le x_i \le 10^{12}$），表示每支队伍的初始位置。

保证所有测试数据中 $n$ 的总和不超过 $3 \times 10^5$。

### 输出格式

对于每组测试数据，输出一行一个整数，表示最小总交通费用。

### 样例

#### 样例输入
```
3
3 5 1
1 11 22
4 5 3
1 3 5 8
7 6 3
2 9 15 24 33 40 53
```

#### 样例输出
```
5
7
55
```

### 样例解释

对于第一组测试数据，一种最优方案是在第 $11$ 号格子举办第三届 Universal Cup 总决赛（此时 $a = 5, b = 1$）：
- 队伍 $1$：$1 \to 6 \to 11$（乘坐 $2$ 次航班），花费 $2$ 美元；
- 队伍 $2$：已在 $11$，花费 $0$ 美元；
- 队伍 $3$：$22 \to 17 \to 12 \to 11$（乘坐 $2$ 次航班 + $1$ 次铁路），花费 $3$ 美元。

总花费为 $2 + 0 + 3 = 5$ 美元。

---

## 题解

### 核心思路

首先特判 $b \ge a$ 的情况：此时航班不如铁路划算，直接全走铁路，最优举办点 $y$ 为 $x$ 的中位数，答案为 $\sum_{i=1}^n |x_i - y|$。

下面考虑 $b < a$ 的情况。设目标格子为 $y = k \cdot a + t$（其中 $k \in \mathbb{Z}$，$0 \le t < a$）。从 $x_i$ 到 $y$ 的距离为 $d = |x_i - y| = q a + r$（$0 \le r < a$），最小花费为：
$$\operatorname{cost}(x_i, y) = \min\big(qb + r,\; (q + 1)b + (a - r)\big)$$

考虑固定余数 $t \in [0, a)$，将每个 $x_i$ 写为 $x_i = c_i a + r_i$（其中 $c_i = \lfloor \frac{x_i - t}{a} \rfloor$，$0 \le r_i < a$，注意这里 $r_i = (x_i - t) \bmod a$）：
- 当 $k \le c_i$ 时，$\operatorname{cost}(x_i, ka + t) = (c_i - k)b + \min(r_i, b + a - r_i)$，关于 $k$ 的斜率为 $-b$；
- 当 $k \ge c_i + 1$ 时，$\operatorname{cost}(x_i, ka + t) = (k - c_i - 1)b + \min(a - r_i, b + r_i)$，关于 $k$ 的斜率为 $+b$；
- 从 $k = c_i$ 到 $k = c_i + 1$ 的变化量 $\Delta_i \in [-b, b]$。

因此，总花费 $F_t(k) = \sum_{i=1}^n \operatorname{cost}(x_i, ka + t)$ 是关于 $k$ 的**下凸函数**，且将 $x_i$ 升序排列后 $c_i$ 单调不减，故最优的 $k$ 一定落在中位数 $x_{\lfloor n/2 \rfloor}$ 对应的商附近：设 $q_m = \lfloor x_{\lfloor n/2 \rfloor} / a \rfloor$（向下取整），则无论 $t$ 取何值，最优的 $k$ 必在 $\{q_m - 1, q_m, q_m + 1\}$ 这 $3$ 个整数之中！

于是我们只需分别枚举 $k \in \{q_m - 1, q_m, q_m + 1\}$，令 $L = k \cdot a$，求：
$$\min_{t \in [0, a)} \sum_{i=1}^{n} \operatorname{cost}(x_i, L + t)$$

对于固定的 $L$ 和每个点 $x_i$，令 $f_i(t) = \operatorname{cost}(x_i, L + t)$（$t \in [0, a)$）。容易发现 $f_i(t)$ 是定义在 $[0, a)$ 上的**分段一次函数**，每段斜率只可能是 $+1$ 或 $-1$，且只有至多 $3$ 个断点：
- 令 $x_i - L = q a + r$（$0 \le r < a$，$q = \lfloor (x_i - L)/a \rfloor$）：
  - 若 $q \ge 0$（即 $x_i \ge L$）：
    - 当 $t \in [0, r]$ 时，距离为 $qa + (r - t)$，花费为 $qb + \min(r - t, b + a - (r - t))$；
    - 当 $t \in [r, a)$ 时，距离为 $(q - 1)a + (a + r - t)$（若 $q = 0$ 则距离为 $t - r$，花费为 $\min(t - r, b + a - (t - r))$）。
  - 若 $q < 0$（即 $x_i < L$）：对称地，距离为 $(-q - 1)a + (a - r + t)$，花费为 $(-q - 1)b + \min(a - r + t, \dots)$（注意当 $a - r + t \ge a$ 时会跨过一个 $a$）。

将每个 $f_i(t)$ 在 $[0, a)$ 上拆分成若干个形如 $k_0 \cdot t + b_0$ 的线性区间（每个点至多 $4$ 段），利用差分数组记录斜率和截距的变化事件点，按 $t$ 排序后从 $0$ 到 $a-1$ 扫描，在每个事件点处更新最小值即可。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$，枚举 $3$ 个候选 $k$，每次扫描排序 $O(n)$ 个事件点。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using i128 = __int128_t;

ll floor_div(ll a, ll b) {
    ll q = a / b, r = a % b;
    if (r < 0) q--;
    return q;
}

void solve() {
    int n;
    ll a, b;
    cin >> n >> a >> b;
    vector<ll> x(n);
    for (int i = 0; i < n; i++) cin >> x[i];
    sort(x.begin(), x.end());

    if (b >= a) {
        ll mid = x[n / 2];
        i128 ans = 0;
        for (ll v : x) ans += llabs(v - mid);
        cout << (ll)ans << '\n';
        return;
    }

    // 添加区间 [l, r] 上的分段函数 min(s1*t + c1, s2*t + c2)，其中 s1 = +1, s2 = -1
    struct Event {
        ll pos;
        ll dk;
        i128 db;
        bool operator<(const Event& o) const { return pos < o.pos; }
    };

    auto eval_k = [&](ll k) -> i128 {
        ll L = k * a;
        vector<Event> ev;
        ev.reserve(n * 6 + 4);
        ll cur_k = 0;
        i128 cur_b = 0;

        auto add_seg = [&](ll l, ll r, ll sl, i128 ic) {
            if (l > r) return;
            if (l == 0) {
                cur_k += sl;
                cur_b += ic;
            } else {
                ev.push_back({l, sl, ic});
            }
            if (r + 1 < a) {
                ev.push_back({r + 1, -sl, -ic});
            }
        };

        // 添加 min(base + d(t), base + b + a - d(t))，其中 d(t) = sign * t + off ∈ [0, a]
        auto add_min_dist = [&](ll l, ll r, ll sign, ll off, i128 base) {
            if (l > r) return;
            // d(t) <= (a + b) / 2 时选 base + d(t)，否则选 base + b + a - d(t)
            ll half = (a + b) / 2;
            if (sign == 1) {
                // t + off <= half => t <= half - off
                ll mid = half - off;
                add_seg(l, min(r, mid), 1, base + off);
                add_seg(max(l, mid + 1), r, -1, base + b + a - off);
            } else {
                // -t + off <= half => t >= off - half
                ll mid = off - half;
                add_seg(l, min(r, mid - 1), 1, base + b + a - off);
                add_seg(max(l, mid), r, -1, base + off);
            }
        };

        for (ll xi : x) {
            ll q = floor_div(xi - L, a);
            ll r = (xi - L) - q * a; // 0 <= r < a
            if (q >= 0) {
                // t in [0, r]: dist = q*a + (r - t)
                add_min_dist(0, r, -1, r, (i128)q * b);
                // t in [r+1, a-1]:
                if (q == 0) {
                    // dist = t - r
                    add_min_dist(r + 1, a - 1, 1, -r, 0);
                } else {
                    // dist = (q-1)*a + (a + r - t)
                    add_min_dist(r + 1, a - 1, -1, a + r, (i128)(q - 1) * b);
                }
            } else {
                // q < 0: L + t > xi
                // t in [0, r]: dist = (-q - 1)*a + (a - r + t)
                add_min_dist(0, r, 1, a - r, (i128)(-q - 1) * b);
                // t in [r+1, a-1]: dist = (-q)*a + (t - r)
                add_min_dist(r + 1, a - 1, 1, -r, (i128)(-q) * b);
            }
        }

        sort(ev.begin(), ev.end());
        i128 best = cur_b; // t = 0
        int m = ev.size();
        for (int i = 0; i < m; ) {
            ll pos = ev[i].pos;
            while (i < m && ev[i].pos == pos) {
                cur_k += ev[i].dk;
                cur_b += ev[i].db;
                i++;
            }
            best = min(best, (i128)cur_k * pos + cur_b);
            ll nxt = (i < m ? ev[i].pos - 1 : a - 1);
            if (nxt >= pos) {
                best = min(best, (i128)cur_k * nxt + cur_b);
            }
        }
        best = min(best, (i128)cur_k * (a - 1) + cur_b);
        return best;
    };

    ll qm = floor_div(x[n / 2], a);
    i128 ans = eval_k(qm);
    ans = min(ans, eval_k(qm - 1));
    ans = min(ans, eval_k(qm + 1));
    cout << (ll)ans << '\n';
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


