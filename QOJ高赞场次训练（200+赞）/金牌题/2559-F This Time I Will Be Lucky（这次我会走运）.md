---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-F"
tier: "gold"
topic: "期望 DP / 概率集中性剪枝"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-F. This Time I Will Be Lucky（这次我会走运）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥇 金牌题
- **核心考点**：期望 DP / 概率集中性剪枝

---

- **时间限制**：5 秒
- **内存限制**：1024 MiB

### 题意

在一家赌场里，有一个装有 $a$ 个白球和 $b$ 个黑球的袋子。在袋子变空之前，你可以反复从袋子中等概率随机抽取一个球：如果抽到白球，你赢得 $1$ 美元；如果抽到黑球，你输掉 $1$ 美元。抽出的球会被丢弃（不放回）。你可以在任意时刻选择停止游戏，包括一个球都不抽直接停止。问你能获得的最大期望收益是多少？

### 输入格式

输入包含两个由空格分隔的整数 $a$ 和 $b$（$0 \le a, b \le 100\,000$）。

### 输出格式

输出一个实数，表示最大期望收益。当你的答案与标准答案的绝对误差或相对误差不超过 $10^{-6}$ 时，即视为正确。

### 样例

#### 样例输入 1
```text
0 0
```

#### 样例输出 1
```text
0
```

#### 样例输入 2
```text
3 4
```

#### 样例输出 2
```text
0.342857142857142857
```

#### 样例输入 3
```text
2 2
```

#### 样例输出 3
```text
0.666666666666666666
```

#### 样例输入 4
```text
3 0
```

#### 样例输出 4
```text
3
```

### 提示

如果你使用 C++，请别忘了设置输出精度（`setprecision`）。

---

## 题解

### 核心思路

设 $f(i, j)$ 表示袋中还剩 $i$ 个白球、$j$ 个黑球时能获得的最大期望收益。显然有边界条件 $f(i, 0) = i$、$f(0, j) = 0$，以及状态转移方程：
$$f(i, j) = \max\left(0,\ \frac{i}{i+j}\big(f(i-1, j) + 1\big) + \frac{j}{i+j}\big(f(i, j-1) - 1\big)\right)$$
直接进行二维 DP 的时间复杂度为 $O(ab)$，在 $a, b \le 10^5$ 时无法通过。

观察转移结构，并结合题目允许 $10^{-6}$ 的误差，我们可以利用**概率集中性（超几何分布窄带剪枝）**大幅压缩有效状态：

1. 将总球数 $s = i + j$ 视为层数，从起点 $(a, b)$ 出发一路向 $(0, 0)$ 转移时，到达第 $s$ 层状态 $(i, s - i)$ 的概率（在不提前停止的满路径下）服从超几何分布：
   $$P(i, s - i) = \frac{\binom{a}{i}\binom{b}{s-i}}{\binom{a+b}{s}}$$
2. 该分布的均值与方差分别为：
   $$\mu_s = s \cdot \frac{a}{a+b}, \qquad \sigma_s^2 = s \cdot \frac{a}{a+b} \cdot \frac{b}{a+b} \cdot \frac{a+b-s}{a+b-1} \le \frac{a+b}{4} \le 50000$$
   因此标准差最大仅 $\sigma_s \le \sqrt{50000} \approx 224$。
3. 根据超几何分布的指数级尾概率衰减（Hoeffding / Bernstein 不等式），当 $|i - \mu_s| > 8 \sigma_s + 30$ 时，从 $(a, b)$ 走到 $(i, s-i)$ 的概率小于 $10^{-13}$。即便乘上最大可能收益 $a \le 10^5$，这些远离均值带的状态对最终答案 $f(a, b)$ 的总误差贡献也远小于 $10^{-8}$，完全满足 $10^{-6}$ 的精度要求。

因此，按 $s = 1, 2, \dots, a + b$ 逐层滚动 DP，每层仅保留满足 $i \in \big[\lfloor \mu_s \rfloor - W_s,\ \lfloor \mu_s \rfloor + W_s\big]$（其中 $W_s = \lceil 8 \sigma_s \rceil + 30$）的状态。对于落在窗口外且被窗口边缘引用到的状态，直接用其渐近值 $\max(0, i - j)$ 代替即可。

### 复杂度分析
- **时间复杂度**：$O\big((a + b)^{1.5}\big)$，每层有效宽度为 $O(\sigma_s) = O(\sqrt{a + b})$，具体常数下总运算量约 $2.5 \times 10^8$ 次浮点操作，在 5 秒时限内可轻松通过。
- **空间复杂度**：$O(a + b)$（滚动数组仅保留上一层与当前层）。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int a, b;
    if (!(cin >> a >> b)) return 0;

    int N = a + b;
    if (a == 0) {
        cout << fixed << setprecision(12) << 0.0 << '\n';
        return 0;
    }
    if (b == 0) {
        cout << fixed << setprecision(12) << (double)a << '\n';
        return 0;
    }

    double p = (double)a / N;
    double q = (double)b / N;

    int prevL = 0, prevR = 0;
    vector<double> prev_dp(1, 0.0);

    auto get_prev = [&](int s_prev, int i) -> double {
        if (i >= prevL && i <= prevR) return prev_dp[i - prevL];
        int j = s_prev - i;
        return max(0.0, (double)(i - j));
    };

    for (int s = 1; s <= N; s++) {
        double mu = s * p;
        double var = (N > 1) ? (s * p * q * (double)(N - s) / (N - 1)) : 0.0;
        int W = (int)ceil(8.0 * sqrt(max(0.0, var))) + 30;

        int L = max({0, s - b, (int)floor(mu) - W});
        int R = min({a, s, (int)ceil(mu) + W});

        vector<double> cur_dp(R - L + 1, 0.0);
        double inv_s = 1.0 / s;

        for (int i = L; i <= R; i++) {
            int j = s - i;
            if (i == 0) {
                cur_dp[i - L] = 0.0;
            } else if (j == 0) {
                cur_dp[i - L] = (double)i;
            } else {
                double v1 = get_prev(s - 1, i - 1) + 1.0;
                double v2 = get_prev(s - 1, i) - 1.0;
                double val = (i * v1 + j * v2) * inv_s;
                cur_dp[i - L] = val > 0.0 ? val : 0.0;
            }
        }
        prevL = L;
        prevR = R;
        prev_dp.swap(cur_dp);
    }

    cout << fixed << setprecision(12) << prev_dp[a - prevL] << '\n';
    return 0;
}
```
