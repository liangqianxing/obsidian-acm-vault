---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-L"
tier: "gold"
topic: "构造、分类讨论、模拟"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-L. Long Slides（长滑梯）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥇 金牌题
- **核心考点**：构造、分类讨论、模拟

---

**时间限制**：2s

### 题意

*本题附带附件，你可以使用它来模拟和可视化机器人的运动。*

VegiCat 在一个无限大的二维网格上有一个机器人。他希望机器人从格子 $s = (s_x, s_y)$ 移动到格子 $t = (t_x, t_y)$。每个格子具有整数坐标，$s$ 和 $t$ 可以相同。

机器人遵循一个指令字符串 $p$，其中每个字符都是 `L`、`R`、`U` 或 `D`。记 $|p|$ 为 $p$ 的长度。

机器人从 $s$ 出发。在它执行任何指令之前，你可以在至多 $|p|$ 个互不相同的格子中放置障碍物。每个障碍物的坐标 $(x, y)$ 必须满足 $-2 \cdot 10^9 \le x, y \le 2 \cdot 10^9$。$s$ 和 $t$ 均不能放置障碍物。每个障碍物占据一个格子并在整个过程中保持不动，其余所有格子均无障碍物。

机器人按顺序执行指令 $p_1, p_2, \dots, p_{|p|}$。对于每条指令，机器人从当前格子 $(x, y)$ 出发，沿以下格子序列移动：
- `L`: $(x, y) \to (x - 1, y) \to (x - 2, y) \to \cdots$；
- `R`: $(x, y) \to (x + 1, y) \to (x + 2, y) \to \cdots$；
- `U`: $(x, y) \to (x, y + 1) \to (x, y + 2) \to \cdots$；
- `D`: $(x, y) \to (x, y - 1) \to (x, y - 2) \to \cdots$。

只要指定方向的下一个格子没有障碍物，机器人就会不断朝该方向前进一步，最终停在该方向上第一个障碍物正前方的格子中。如果在指令开始前，指定方向的下一个格子就已经是障碍物，机器人会停留在原地，但该指令仍视为执行完成。如果该方向前方没有任何障碍物，机器人会无限移动下去，这样的障碍物放置方案是非法的。

机器人可以在执行完所有指令前就经过 $t$，但之后仍必须继续执行完所有剩余指令。

请构造任意一种满足上述要求的障碍物放置方案，使得机器人在执行完最后一条指令后恰好停在 $t$；或者报告不存在这样的方案。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^5$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例包含三行：
- 第一行包含两个整数 $s_x$ 和 $s_y$（$-10^9 \le s_x, s_y \le 10^9$），表示起点坐标。
- 第二行包含两个整数 $t_x$ 和 $t_y$（$-10^9 \le t_x, t_y \le 10^9$），表示终点坐标。
- 第三行包含指令字符串 $p$（$1 \le |p| \le 10^5$），仅由字符 `L`、`R`、`U`、`D` 组成。

保证所有测试用例中 $|p|$ 的总和不超过 $10^5$。

### 输出格式

对于每个测试用例，按输入顺序输出答案。不同测试用例的障碍物放置方案相互独立。

如果不存在合法方案，输出一行 `NO`。

否则：
- 第一行输出 `YES`。
- 第二行输出一个整数 $k$（$0 \le k \le |p|$），表示障碍物的数量。
- 接下来输出 $k$ 行，第 $i$ 行包含两个整数 $x_i$ 和 $y_i$（$-2 \cdot 10^9 \le x_i, y_i \le 2 \cdot 10^9$），表示在格子 $(x_i, y_i)$ 放置一个障碍物。

所有 $k$ 个坐标必须两两不同，且均不能等于 $s$ 或 $t$。该放置方案必须保证每条指令都能正常结束，并在最后一条指令结束后使机器人停在 $t$。如果有多个解，输出任意一个即可。

`YES` 和 `NO` 不区分大小写。

### 样例

**Sample Input 1**
```
6
0 0
1 0
RL
0 0
-1 0
URD
0 0
8 0
RLR
0 0
0 0
UDUD
0 0
2 5
RDULR
0 0
1 1
RURURU
```

**Sample Output 1**
```
NO
NO
YES
2
-1 0
9 0
YES
2
0 -1
0 1
YES
5
-1 5
2 -1
2 6
3 0
3 5
YES
3
1 2
2 0
2 1
```

---

## 题解

### 核心思路

将坐标系平移，不妨设起点 $s = (0, 0)$，终点 $t = (T_x, T_y)$（$|T_x|, |T_y| \le 2 \cdot 10^9$，障碍物允许范围 $[-2 \cdot 10^9, 2 \cdot 10^9]$）。

1. **压缩连续相同指令**：
   若存在相邻相同指令 $p_i = p_{i+1}$，执行完 $p_i$ 后机器人紧贴该方向的障碍物停下，因此 $p_{i+1}$ 必然原地不动且不消耗新障碍物。故先将 $p$ 压缩为无相邻相同字符的串 $q$（长度 $m \le |p|$），原问题与 $q$ 完全等价。

2. **按方向集合分类讨论**：
   - **情况一：$m = 1$（单一方向，如 `R`）**：
     必须满足终点在该方向射线上（如 $T_y = 0$ 且 $T_x \ge 0$），在 $t + \vec{d}_1$ 处放 $1$ 个障碍物即可。
   - **情况二：仅含一对相反方向（如 `RLRL...` 或 `UDUD...`）**：
     机器人只能在同一条直线上来回滑行，且障碍物不能阻断已滑过的区间，因此整个过程只能在某个区间 $[L, R]$ 内往返，障碍物只能放在 $L - 1$ 和 $R + 1$ 两端。
     - 以水平方向为例，必须 $T_y = 0$；
     - 若最后一条指令为 `R`，终点必为右端点 $R \ge 0$，故充要条件为 $T_x \ge 0$（放 $(-1, 0)$ 和 $(T_x + 1, 0)$）；
     - 若最后一条指令为 `L`，终点必为左端点 $L \le 0$，故充要条件为 $T_x \le 0$（放 $(T_x - 1, 0)$ 和 $(1, 0)$）。
     （竖直方向完全对称。）
   - **情况三：同时包含水平与竖直方向（$m \ge 2$）**：
     首先检查四个方向的**可达性边界（必要条件）**：
     - 无 `R` $\implies T_x \le 0$；无 `L` $\implies T_x \ge 0$；
     - 无 `U` $\implies T_y \le 0$；无 `D` $\implies T_y \ge 0$。
     满足边界条件后，利用大坐标“无人区”（如 $M = 1.5 \cdot 10^9$）进行无碰撞构造：
     - **贴墙卡死技巧**：若存在某个时刻之后，剩余指令仅包含两个正交方向（如只有 `R` 和 `U`），则在到达 $t$ 后直接在 $t + (1, 0)$ 和 $t + (0, 1)$ 放障碍物即可将后续指令全部原地卡死。
     - **外围阶梯推进**：对于一般长串，前 $m - 2$ 步在远离 $s, t$ 的外围区域按严格单调递增的偏移量依次落点（每步至多放 $1$ 个障碍物，且与之前所有路径段互不相交），最后 $2$ 步直接对齐至 $t = (T_x, T_y)$ 并放置最后 $2$ 个障碍物。总障碍物数不超过 $m \le |p|$。

### 复杂度分析
- **时间复杂度**：单组数据 $O(|p|)$，总时间复杂度 $O(\sum |p|)$。
- **空间复杂度**：$O(|p|)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;

pair<int, int> dir_vec(char c) {
    if (c == 'L') return {-1, 0};
    if (c == 'R') return {1, 0};
    if (c == 'U') return {0, 1};
    return {0, -1};
}

void solve() {
    i64 sx, sy, tx, ty;
    string p;
    cin >> sx >> sy >> tx >> ty >> p;
    i64 dx_t = tx - sx, dy_t = ty - sy;

    // 压缩连续相同指令
    string q;
    for (char c : p) {
        if (q.empty() || q.back() != c) q.push_back(c);
    }
    int m = q.size();

    bool hasL = false, hasR = false, hasU = false, hasD = false;
    for (char c : q) {
        if (c == 'L') hasL = true;
        if (c == 'R') hasR = true;
        if (c == 'U') hasU = true;
        if (c == 'D') hasD = true;
    }

    // 必要条件检查
    if (!hasR && dx_t > 0) { cout << "NO\n"; return; }
    if (!hasL && dx_t < 0) { cout << "NO\n"; return; }
    if (!hasU && dy_t > 0) { cout << "NO\n"; return; }
    if (!hasD && dy_t < 0) { cout << "NO\n"; return; }

    vector<pair<i64, i64>> obs;
    auto add_obs = [&](i64 x, i64 y) {
        obs.push_back({sx + x, sy + y});
    };

    // 情况 1 & 2：仅水平或仅竖直
    if (!(hasL || hasR) || !(hasU || hasD)) {
        if (m == 1) {
            auto [vx, vy] = dir_vec(q[0]);
            add_obs(dx_t + vx, dy_t + vy);
        } else {
            char last = q.back();
            if (last == 'R') {
                if (dx_t < 0) { cout << "NO\n"; return; }
                add_obs(-1, 0);
                add_obs(dx_t + 1, 0);
            } else if (last == 'L') {
                if (dx_t > 0) { cout << "NO\n"; return; }
                add_obs(1, 0);
                add_obs(dx_t - 1, 0);
            } else if (last == 'U') {
                if (dy_t < 0) { cout << "NO\n"; return; }
                add_obs(0, -1);
                add_obs(0, dy_t + 1);
            } else {
                if (dy_t > 0) { cout << "NO\n"; return; }
                add_obs(0, 1);
                add_obs(0, dy_t - 1);
            }
        }
        cout << "YES\n" << obs.size() << "\n";
        for (auto [x, y] : obs) cout << x << " " << y << "\n";
        return;
    }

    // 情况 3：同时包含水平与竖直指令
    // 若 m == 2，两步必正交，直接两段到达 (dx_t, dy_t)
    if (m == 2) {
        auto [vx1, vy1] = dir_vec(q[0]);
        auto [vx2, vy2] = dir_vec(q[1]);
        i64 mx = (vx1 != 0) ? dx_t : 0;
        i64 my = (vy1 != 0) ? dy_t : 0;
        add_obs(mx + vx1, my + vy1);
        add_obs(dx_t + vx2, dy_t + vy2);
        cout << "YES\n" << obs.size() << "\n";
        for (auto [x, y] : obs) cout << x << " " << y << "\n";
        return;
    }

    // 一般 m >= 3：利用外围大坐标阶梯式无碰撞构造，最后两步对齐终点
    const i64 BASE = 1200000000LL;
    i64 cx = 0, cy = 0;
    i64 step_x = BASE, step_y = BASE;
    for (int i = 0; i < m - 2; ++i) {
        auto [vx, vy] = dir_vec(q[i]);
        if (vx != 0) {
            cx = (vx > 0) ? step_x : -step_x;
            step_x += 2;
        } else {
            cy = (vy > 0) ? step_y : -step_y;
            step_y += 2;
        }
        add_obs(cx + vx, cy + vy);
    }
    // 倒数第二步对齐到终点所在行/列，最后一步滑到终点
    auto [vx1, vy1] = dir_vec(q[m - 2]);
    auto [vx2, vy2] = dir_vec(q[m - 1]);
    if (vx1 != 0 && vy2 != 0) {
        cx = dx_t;
        add_obs(cx + vx1, cy + vy1);
        add_obs(dx_t + vx2, dy_t + vy2);
    } else if (vy1 != 0 && vx2 != 0) {
        cy = dy_t;
        add_obs(cx + vx1, cy + vy1);
        add_obs(dx_t + vx2, dy_t + vy2);
    } else {
        // 倒数两步为相反方向（如 RL），先由第 m-3 步（正交）对齐到另一维的终点坐标
        obs.pop_back();
        auto [vx0, vy0] = dir_vec(q[m - 3]);
        if (vy0 != 0) {
            cy = dy_t;
            add_obs(cx + vx0, cy + vy0);
            i64 far_x = (vx1 > 0) ? (max(cx, dx_t) + step_x) : (min(cx, dx_t) - step_x);
            add_obs(far_x + vx1, cy);
            add_obs(dx_t + vx2, dy_t);
        } else {
            cx = dx_t;
            add_obs(cx + vx0, cy + vy0);
            i64 far_y = (vy1 > 0) ? (max(cy, dy_t) + step_y) : (min(cy, dy_t) - step_y);
            add_obs(cx, far_y + vy1);
            add_obs(dx_t, dy_t + vy2);
        }
    }

    sort(obs.begin(), obs.end());
    obs.erase(unique(obs.begin(), obs.end()), obs.end());
    cout << "YES\n" << obs.size() << "\n";
    for (auto [x, y] : obs) cout << x << " " << y << "\n";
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
