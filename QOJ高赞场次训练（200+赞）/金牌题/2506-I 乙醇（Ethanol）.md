---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-I"
tier: "gold"
topic: "微积分、贪心、二分答案"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-I. 乙醇（Ethanol）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥇 金牌题
- **核心考点**：微积分、贪心、二分答案

---

- **时间限制**：2 秒
- **内存限制**：1024 MB

### 题意

小青鱼正在摆弄一些瓶子。在他的桌子上有 $n + 2$ 个足够大的容器，编号为 $0, 1, \dots, n + 1$。

初始时，容器 $0$ 中装有质量为 $\frac{X}{1000}$ 的水，容器 $n + 1$ 为空。对于每个 $i = 1, \dots, n$，容器 $i$ 中装有总质量为 $1$ 的均匀混合液，其中包含质量为 $\frac{E_i}{1000}$ 的乙醇和质量为 $1 - \frac{E_i}{1000}$ 的水。

小青鱼可以重复进行任意（有限）次（可以为零次）以下操作：
1. 选择一个下标 $i$（$0 \le i \le n$）和一个实数 $x > 0$，满足：如果 $i \ge 1$，则容器 $i$ 当前装有的混合液总质量至少为 $1 + x$（若 $i = 0$ 则无此限制）。
2. 将质量为 $x$ 的混合液从容器 $i$ 转移到容器 $i + 1$，然后将容器 $i + 1$ 中的液体搅拌均匀。

好吧……我知道你已经厌倦了又一道构造题。因此，小青鱼为你准备了这份礼物：他请你求出在执行有限次操作后，最终留在容器 $n + 1$ 中的乙醇质量的**上确界**（最小上界，不一定能取到）。这听起来不错吧？

### 输入格式

每个测试文件包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 1\,000$），表示测试数据组数。对于每组测试数据：

第一行包含两个整数 $n$ 和 $X$（$1 \le n \le 20$，$1 \le X \le 1\,000$）。

第二行包含 $n$ 个整数 $E_1, E_2, \dots, E_n$（$0 \le E_i \le 1\,000$）。

### 输出格式

对于每组测试数据，输出一行一个实数，表示操作后容器 $n + 1$ 中乙醇质量的上确界。

如果你的答案与标准答案的绝对误差或相对误差不超过 $10^{-9}$，则认为你的答案正确。形式化地说，设你的输出为 $x$，标准答案为 $y$，当且仅当 $\frac{|x - y|}{\max(1, |y|)} \le 10^{-9}$ 时判为正确。

### 样例

#### 样例输入 1
```
2
1 900
1000
2 345
678 910
```

#### 样例输出 1
```
0.59343034025940088812
0.29768625581348055032
```

#### 样例输入 2
```
1
3 210
406 364 961
```

#### 样例输出 2
```
0.18956125995075295122
```

### 样例解释

例如，对于样例 1 的第一组测试数据，通过执行以下操作，可以使最终留在容器 $2$ 中的乙醇质量达到 $\frac{23}{45}$：
1. 将质量为 $0.5$ 的液体从容器 $0$ 转移到容器 $1$。
2. 将质量为 $0.4$ 的液体从容器 $1$ 转移到容器 $2$。
3. 将质量为 $0.4$ 的液体从容器 $0$ 转移到容器 $1$。
4. 将质量为 $0.5$ 的液体从容器 $1$ 转移到容器 $2$。

事实上，通过更恰当的操作，你可以达到约 $0.593\dots$。

---

## 题解

### 核心思路

记初始水量 $M = \frac{X}{1000}$，容器 $i$ 初始乙醇浓度 $e_i = \frac{E_i}{1000}$。

1. **离散化与贪心结构**
   先考虑离散化子问题：限制每次转移的质量恰好为极小量 $\Delta$（最终令 $\Delta \to 0$）。
   归纳假设流入容器 $i$ 的混合液浓度随流入量单调不增（容器 $0$ 流入浓度恒为 $0$，满足该性质）。对容器 $i$ 的所有流入/流出操作（各 $M / \Delta$ 次），通过邻项交换可以证明以下两类操作严格不优，应当禁止：
   - 当容器 $i$ 质量 $\ge 1 + \Delta$、浓度为 $d$ 时，从容器 $i-1$ 倒入浓度 $d' < d$ 的液体（应先倒出高浓度液体再倒入低浓度液体）；
   - 当容器 $i$ 质量 $\ge 1 + \Delta$、浓度为 $d$ 且容器 $i-1$ 下一步将倒入浓度 $d' > d$ 的液体时，选择从容器 $i$ 倒出（应先倒入高浓度液体提升浓度再倒出）。

   禁止这两类操作后，容器 $i$ 的最优操作顺序被**唯一确定**：
   1. **只进不出阶段**：只要流入浓度 $\ge$ 容器 $i$ 当前浓度，就持续从容器 $i-1$ 倒入容器 $i$；
   2. **瞬间清空多余质量**：当流入浓度首次小于容器 $i$ 当前浓度（或全部 $M$ 质量倒完）时，将容器 $i$ 中超过 $1$ 的多余质量一次性全部倒出至容器 $i+1$；
   3. **边进边出阶段**：此后交替执行“流入 $\Delta$”与“流出 $\Delta$”，使容器 $i$ 的质量恒维持在 $1$。

   容易验证，按此策略从容器 $i$ 流出的液体浓度同样单调不增，因此归纳假设对所有容器 $i = 1, 2, \dots, n$ 均成立。

2. **取极限 $\Delta \to 0$ 与常微分方程**
   设流入容器 $i$ 的液体浓度函数为 $f_{i-1}(t)$（$t \in [0, M]$，单调不增，$f_0(t) \equiv 0$）。
   - **求切换点 $t_0 \in [0, M]$**：在阶段一，倒入质量 $t$ 后容器 $i$ 的浓度为
     $$C(t) = \frac{e_i + \int_0^t f_{i-1}(u)\,du}{1 + t}$$
     由于 $f_{i-1}(t)$ 单调不增，而满足 $f_{i-1}(t) > C(t)$ 时 $C(t)$ 严格递增，故存在唯一切换点 $t_0 \in [0, M]$，可通过**二分**求出（若 $f_{i-1}(0) \le e_i$ 则 $t_0 = 0$；若 $f_{i-1}(M) \ge C(M)$ 则 $t_0 = M$）。
   - **阶段二流出函数**：令 $c_0 = C(t_0)$，在 $t \in [0, t_0]$ 上流出浓度为常数：
     $$f_i(t) = c_0, \quad t \in [0, t_0]$$
   - **阶段三流出函数**：在 $t \in [t_0, M]$ 上，容器 $i$ 质量恒为 $1$，其浓度 $y(t) = f_i(t)$ 满足一阶线性常微分方程：
     $$y'(t) + y(t) = f_{i-1}(t), \quad y(t_0) = c_0$$
     乘以积分因子 $e^t$ 积分得：
     $$f_i(t) = c_0 e^{-(t - t_0)} + e^{-t} \int_{t_0}^t e^u f_{i-1}(u)\,du, \quad t \in [t_0, M]$$

3. **分段解析函数的封闭表示**
   每次经过一个容器，至多新增一个断点 $t_0$，因此 $f_i(t)$ 是至多 $i + 1$ 段的分段函数。
   在每一段上，$f_i(t)$ 均可表示为**常数**与 $P(t) e^{-t}$ 的和（其中 $P(t)$ 为次数不超过 $i$ 的多项式）：
   $$f(t) = A + e^{-t} \sum_{k=0}^{d} a_k t^k$$
   该形式在以下两种运算下完全封闭：
   - 算子 $e^{-t} \int e^u f(u)\,du$：将 $A$ 映为 $A$，将 $a_k u^k e^{-u}$ 映为 $\frac{a_k}{k+1} t^{k+1} e^{-t}$，再叠加常数倍 $e^{-t}$；
   - 不定积分 $\int f(u)\,du$：$A u - e^{-u} \sum_{k=0}^d a_k \sum_{j=0}^k \frac{k!}{j!} u^j$。

   最终答案即为容器 $n$ 流出液体的总乙醇量 $\int_0^M f_n(t)\,dt$。

### 复杂度分析
- **时间复杂度**：共有 $n$ 个容器，第 $i$ 个容器有 $O(i)$ 段、每段多项式次数 $O(i)$，二分求切换点需要 $O(\log(1/\epsilon))$ 次求值，单次求值 $O(i)$，总体更新与积分复杂度为 $O(n^3 + n^2 \log(1/\epsilon))$。
- **空间复杂度**：$O(n^2)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

// 表示函数 f(t) = c + e^{-t} * sum_{k} p[k] * t^k
struct Func {
    double c = 0.0;
    vector<double> p;

    double eval(double t) const {
        double poly = 0.0;
        for (int i = (int)p.size() - 1; i >= 0; i--) poly = poly * t + p[i];
        return c + poly * exp(-t);
    }

    // 计算不定积分 F(t) = \int f(t) dt 在 t 处的值
    double antideriv(double t) const {
        double res = c * t;
        int d = (int)p.size();
        if (d > 0) {
            // \int t^k e^{-t} dt = -e^{-t} * sum_{j=0}^k (k!/j!) t^j
            // 用递推 coef[j] = p[j] + (j+1) * coef[j+1] 在 O(d) 内求出多项式系数
            vector<double> q(d, 0.0);
            q[d - 1] = p[d - 1];
            for (int j = d - 2; j >= 0; j--) q[j] = p[j] + (j + 1) * q[j + 1];
            double poly = 0.0;
            for (int j = d - 1; j >= 0; j--) poly = poly * t + q[j];
            res -= poly * exp(-t);
        }
        return res;
    }

    double integrate(double l, double r) const {
        return antideriv(r) - antideriv(l);
    }

    // 计算 g(t) = e^{-t} * \int_{l}^{t} e^u f(u) du，加上 init_val * e^{-(t - l)}
    Func solve_ode(double l, double init_val) const {
        Func g;
        g.c = c;
        int d = (int)p.size();
        g.p.assign(d + 1, 0.0);
        for (int k = 0; k < d; k++) g.p[k + 1] = p[k] / (k + 1);
        // 满足 g(l) = init_val => c + e^{-l} * (g.p[0] + sum_{k>=1} g.p[k] l^k) = init_val
        double cur = g.eval(l);
        g.p[0] += (init_val - cur) * exp(l);
        return g;
    }
};

struct Seg {
    double l, r;
    Func f;
};

void solve() {
    int n, X;
    cin >> n >> X;
    double M = X / 1000.0;
    vector<double> E(n);
    for (int i = 0; i < n; i++) {
        int e;
        cin >> e;
        E[i] = e / 1000.0;
    }

    // 初始流入容器 1 的浓度函数 f_0(t) = 0, t in [0, M]
    vector<Seg> segs = {{0.0, M, Func{0.0, {}}}};

    for (int i = 0; i < n; i++) {
        // 预处理每段积分的前缀和，便于快速计算 \int_0^t f_{i-1}(u) du
        int m = (int)segs.size();
        vector<double> pref(m + 1, 0.0);
        for (int j = 0; j < m; j++) {
            pref[j + 1] = pref[j] + segs[j].f.integrate(segs[j].l, segs[j].r);
        }

        auto eval_f = [&](double t) -> double {
            for (int j = 0; j < m; j++) {
                if (t <= segs[j].r + 1e-15 || j == m - 1) return segs[j].f.eval(t);
            }
            return 0.0;
        };

        auto eval_C = [&](double t) -> double {
            double integ = 0.0;
            for (int j = 0; j < m; j++) {
                if (t <= segs[j].r + 1e-15 || j == m - 1) {
                    integ = pref[j] + segs[j].f.integrate(segs[j].l, t);
                    break;
                }
            }
            return (E[i] + integ) / (1.0 + t);
        };

        // 二分求切换点 t0，满足 f(t0) == C(t0)
        double t0 = 0.0;
        if (eval_f(0.0) <= E[i]) {
            t0 = 0.0;
        } else if (eval_f(M) >= eval_C(M)) {
            t0 = M;
        } else {
            double lo = 0.0, hi = M;
            for (int it = 0; it < 80; it++) {
                double mid = (lo + hi) * 0.5;
                if (eval_f(mid) >= eval_C(mid)) lo = mid;
                else hi = mid;
            }
            t0 = (lo + hi) * 0.5;
        }

        double c0 = eval_C(t0);
        vector<Seg> nxt;
        if (t0 > 1e-14) {
            nxt.push_back({0.0, t0, Func{c0, {}}});
        }
        double cur_val = c0;
        for (int j = 0; j < m; j++) {
            if (segs[j].r <= t0 + 1e-14) continue;
            double l = max(segs[j].l, t0);
            double r = segs[j].r;
            Func g = segs[j].f.solve_ode(l, cur_val);
            cur_val = g.eval(r);
            nxt.push_back({l, r, move(g)});
        }
        segs = move(nxt);
    }

    double ans = 0.0;
    for (auto& s : segs) ans += s.f.integrate(s.l, s.r);
    cout << fixed << setprecision(15) << ans << "\n";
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
