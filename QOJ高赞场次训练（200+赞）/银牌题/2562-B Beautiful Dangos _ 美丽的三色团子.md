---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-B"
tier: "silver"
topic: "贪心/二分构造"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-B. Beautiful Dangos / 美丽的三色团子

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥈 银牌题
- **核心考点**：贪心/二分构造

---

- **时间限制**：1 秒
- **内存限制**：512 MB

### 题意

小青鱼喜欢吃三色团子！

现在有 $n$ 个团子排成一串，每个团子的颜色为青色（`C`）、白色（`W`）或粉色（`P`）。团子从 $1$ 到 $n$ 编号。

小青鱼认为一串团子是**美丽的**，当且仅当任意两个相邻的团子颜色不同。

为了让这串三色团子变得美丽，小青鱼决定选择一个区间 $[l, r]$（$1 \le l \le r \le n$），并将该区间内的所有团子任意重新排列，使得重排后整串团子变得美丽。

小青鱼希望他选择的区间长度尽可能短。你能帮帮他吗？你需要输出最优的区间，以及重排后的整串团子。

注意：原串可能本来就是美丽的，也可能无论如何重排都无法使其变得美丽。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $t$（$1 \le t \le 10^5$），表示测试数据组数。对于每组测试数据：

- 第一行包含一个整数 $n$（$1 \le n \le 2 \cdot 10^6$），表示这串团子的数量；
- 第二行包含一个长度为 $n$ 的字符串，第 $i$ 个字符表示第 $i$ 个团子的颜色，其中 `C` 表示青色，`W` 表示白色，`P` 表示粉色。

保证所有测试数据的 $n$ 之和不超过 $2 \cdot 10^6$。

### 输出格式

对于每组测试数据：

- 如果这串团子已经是美丽的，输出一行 `Beautiful`；
- 否则，如果无法通过任何重排使其变得美丽，输出一行 `Impossible`；
- 否则，输出三行：
  - 第一行输出 `Possible`；
  - 第二行输出两个整数 $l$ 和 $r$，表示选择的区间（$1 \le l \le r \le n$）；
  - 第三行输出一个长度为 $n$ 的字符串，表示重排后所有团子的颜色。

如果存在多种可行方案，你可以输出任意一种。

### 样例

#### 输入
```text
4
5
CWCWC
6
CWCCPW
3
PPP
8
CWPPCWWC
```

#### 输出
```text
Beautiful
Possible
4 5
CWCPCW
Impossible
Possible
4 6
CWPWCPWC
```

### 样例解释

在第一组测试数据中，这串团子已经是美丽的。

在第二组测试数据中，初始时第 $3$ 个和第 $4$ 个相邻团子都是青色，因此不美丽。小青鱼可以选择区间 $[4, 5]$ 并交换其中的两个团子来解决这一问题。容易证明该方案选择的区间长度是最短的。

在第三组测试数据中，小青鱼无法通过任何重排使其变得美丽。

---

## 题解

### 核心思路

首先扫描整个字符串，记录所有相邻相同的位置 $i$（满足 $s_i = s_{i+1}$）：
- 若不存在任何相邻相同位置，原串已经美丽，直接输出 `Beautiful`。
- 否则，记最左的坏对位置为 $p_L$，最右的坏对位置为 $p_R$。为了使区间 $[l, r]$ 外部（$[1, l-1]$ 与 $[r+1, n]$）本身不含坏对，必须满足：
  $$1 \le l \le p_L + 1,\qquad p_R \le r \le n$$

接下来，判断一个固定区间 $[l, r]$（长度 $L = r - l + 1$）内的字符能否重排使整串美丽：
- 记区间内三种颜色的个数分别为 $c_0, c_1, c_2$（通过前缀和 $O(1)$ 求得），左边界外侧字符为 $A = s_{l-1}$（若 $l = 1$ 则无限制），右边界外侧字符为 $B = s_{r+1}$（若 $r = n$ 则无限制）。
- 在长度为 $L$、无相邻相同字符、且首字符 $\neq A$、尾字符 $\neq B$ 的字符串中，每种颜色 $x \in \{0, 1, 2\}$ 最多能出现的次数为：
  $$\text{cap}(x) = \begin{cases} \lfloor (L + 1) / 2 \rfloor, & x \neq A \text{ 且 } x \neq B \\ \lfloor L / 2 \rfloor, & x = A \text{ 或 } x = B \text{（仅等其一）} \\ \lfloor (L - 1) / 2 \rfloor, & x = A = B \end{cases}$$
- 可以证明：区间 $[l, r]$ 存在合法重排，**当且仅当**对所有 $x \in \{0, 1, 2\}$ 均有 $c_x \le \text{cap}(x)$。
  - **充分性（构造方式）**：从左到右逐位填字符，每次在满足“不等于前一个字符（第 1 位不等于 $A$）”的颜色中，选择剩余次数最多的一种；若剩余次数相同，优先选择等于 $B$ 的颜色（避免最后一位被迫填 $B$）。不难验证每填一步后剩余后缀仍满足上述容量不等式，因此一定能成功构造出合法排列。

**二分答案**：若存在长度为 $L$ 的合法区间 $[l, r]$，将其向右（或向左）扩展 $1$ 格时，由于区间外无坏对，新加入的边界字符的计数增加 $1$，而该字符对应的容量上限也恰好增加 $1$，其余字符容量不减，因此可行性关于区间长度 $L$ 具有单调性。

先特判整串 $[1, n]$ 是否合法（不合法则直接输出 `Impossible`），否则在 $[2, n]$ 上二分最小长度 $L$，每次 $O(n)$ 枚举合法的 $l \in [\max(1, p_R - L + 1), \min(p_L + 1, n - L + 1)]$ 检查即可，找到最优 $[l, r]$ 后按上述贪心规则构造输出。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$，二分长度 $O(\log n)$ 次，每次线性扫描 $O(n)$，构造 $O(n)$。
- **空间复杂度**：$O(n)$，用于存储字符串与三种字符的前缀和。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

inline int cid(char ch) {
    if (ch == 'C') return 0;
    if (ch == 'W') return 1;
    return 2;
}

void solve() {
    int n;
    string s;
    cin >> n >> s;

    int pL = -1, pR = -1;
    for (int i = 0; i + 1 < n; ++i) {
        if (s[i] == s[i + 1]) {
            if (pL == -1) pL = i;
            pR = i;
        }
    }
    if (pL == -1) {
        cout << "Beautiful\n";
        return;
    }

    // 1-indexed 前缀和
    vector<array<int, 3>> pref(n + 1, {0, 0, 0});
    for (int i = 1; i <= n; ++i) {
        pref[i] = pref[i - 1];
        ++pref[i][cid(s[i - 1])];
    }

    auto ok = [&](int l, int r) -> bool {
        int L = r - l + 1;
        int A = (l > 1) ? cid(s[l - 2]) : -1;
        int B = (r < n) ? cid(s[r]) : -1;
        for (int c = 0; c < 3; ++c) {
            int cnt = pref[r][c] - pref[l - 1][c];
            int cap = (L + 1 - (c == A) - (c == B)) / 2;
            if (cnt > cap) return false;
        }
        return true;
    };

    if (!ok(1, n)) {
        cout << "Impossible\n";
        return;
    }

    // pL, pR 转为 1-indexed：坏对在 (pL+1, pL+2) 与 (pR+1, pR+2)
    // 要求 l <= pL + 2 且 r >= pR + 1
    int maxL = pL + 2;
    int minR = pR + 1;

    int lo = 2, hi = n;
    int best_l = 1, best_r = n;
    while (lo <= hi) {
        int mid = (lo + hi) >> 1;
        int l_start = max(1, minR - mid + 1);
        int l_end = min(maxL, n - mid + 1);
        int found = -1;
        for (int l = l_start; l <= l_end; ++l) {
            if (ok(l, l + mid - 1)) {
                found = l;
                break;
            }
        }
        if (found != -1) {
            best_l = found;
            best_r = found + mid - 1;
            hi = mid - 1;
        } else {
            lo = mid + 1;
        }
    }

    // 贪心构造 [best_l, best_r]
    array<int, 3> cnt{};
    for (int c = 0; c < 3; ++c) cnt[c] = pref[best_r][c] - pref[best_l - 1][c];
    int prev = (best_l > 1) ? cid(s[best_l - 2]) : -1;
    int B = (best_r < n) ? cid(s[best_r]) : -1;
    const char chars[3] = {'C', 'W', 'P'};

    string ans = s;
    for (int i = best_l - 1; i <= best_r - 1; ++i) {
        int pick = -1;
        for (int c = 0; c < 3; ++c) {
            if (c == prev || cnt[c] == 0) continue;
            if (pick == -1 || cnt[c] > cnt[pick] || (cnt[c] == cnt[pick] && c == B)) {
                pick = c;
            }
        }
        ans[i] = chars[pick];
        --cnt[pick];
        prev = pick;
    }

    cout << "Possible\n";
    cout << best_l << ' ' << best_r << '\n';
    cout << ans << '\n';
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}
```

