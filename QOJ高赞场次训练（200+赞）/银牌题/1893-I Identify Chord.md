---
contest: "3rd UCup S25: Hangzhou (+279)"
qoj_id: "1893-I"
tier: "silver"
topic: "交互/二分"
url: "https://qoj.ac/contest/1893"
status: "todo"
---

# 1893-I. Identify Chord

- **来源**：3rd UCup S25: Hangzhou (+279)（[QOJ 原题场次](https://qoj.ac/contest/1893)）
- **分级**：🥈 银牌题
- **核心考点**：交互/二分

---

### 题目描述

**这是一道交互题。**

Grammy 有一张包含 $n$（$4 \le n \le 10^9$）个顶点的无向环图，顶点编号从 $1$ 到 $n$。无向环图是指由 $n$ 个顶点和 $n$ 条无向边组成单个环的图。具体而言，对于每个 $1 \le i \le n$，顶点 $i$ 与顶点 $((i \bmod n) + 1)$ 之间有一条双向边。

Grammy 觉得这张图太无聊了，于是她秘密选择了一对**不相邻**的顶点，并在它们之间连了一条无向边（称为一条**弦**），使得现在这张图包含 $n$ 个顶点和 $n + 1$ 条边。

你的任务是在不超过 $40$ 次询问内猜出这条弦的位置。每次询问包含两个顶点 $x$ 和 $y$，Grammy 会告诉你这两个顶点之间最短路径上的边数。

注意：交互器是非自适应的（non-adaptive），也就是说弦的位置在交互开始前就已经固定。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 10^3$），表示测试数据的组数。对于每组测试数据：

- 第一行包含一个整数 $n$（$4 \le n \le 10^9$），表示顶点数。

### 交互协议

- 发起询问：输出一行 `? x y`（$1 \le x, y \le n$），以空格分隔。刷新输出缓冲区后，你的程序应读入一个整数，表示顶点 $x$ 与 $y$ 之间最短路径上的边数。
- 提交答案：输出一行 `! u v`（$1 \le u, v \le n$），以空格分隔，表示你猜测弦连接顶点 $u$ 和 $v$。刷新输出缓冲区后，你的程序应读入一个整数 $r$（$r \in \{1, -1\}$）表示猜测结果：
  - 若 $r = 1$，说明猜测正确，你的程序应继续处理下一组测试数据；若已无更多测试数据，则立即退出。
  - 若 $r = -1$，说明猜测错误，你的程序应立即退出以获得 `Wrong Answer` 判定。
  注意：提交答案不计入询问次数。

刷新输出缓冲区可使用：
- C/C++：`fflush(stdout)`（使用 `printf` 时）或 `cout.flush()`（使用 `cout` 时）；
- Java：`System.out.flush()`；
- Python：`stdout.flush()`。

### 样例

#### 交互示例

| 标准输入 | 标准输出 |
| --- | --- |
| `2` | |
| `6` | |
| | `? 1 5` |
| `2` | |
| | `? 2 4` |
| `1` | |
| | `! 4 2` |
| `1` | |
| `4` | |
| | `? 2 4` |
| `2` | |
| | `! 1 3` |
| `1` | |
---

## 题解

### 核心思路

对于 $n \le 8$，可以直接暴力询问所有环上不相邻的点对，找到距离为 $1$ 的点对即为答案（最多询问 $\binom{8}{2} - 8 = 20$ 次）。

对于 $n > 8$，我们可以通过**定位受弦影响的对径点 + 二分端点**在不超过 $35$ 次询问内确定弦 $(u, v)$：

1. **寻找一对最短路经过弦的对径点 $(a, b)$**：
   记 $D = \lfloor n / 2 \rfloor$。任取环上距离为 $D$ 的点对 $(a, b)$，若查询结果 $d = \text{dist}(a, b) < D$，则 $a$ 到 $b$ 的最短路必然经过弦 $(u, v)$。
   我们依次尝试最多 $3$ 对均匀分布的对径点：$a \in \{0, \lfloor n/4 \rfloor, \lfloor n/3 \rfloor\}$（0-indexed），对应的 $b = (a + D) \bmod n$，必然能找到一对满足 $d < D$。

2. **确定从 $a$ 走向第一个端点 $u$ 的方向**：
   将环重新编号（0-indexed）使 $a = 0, b = D$。最短路形如 $0 \to \dots \to u \to v \to \dots \to D$，长度为 $d$。
   - 询问 `dist(1, D)`：若等于 $d - 1$，说明 $0 \to u$ 是沿顺时针方向（编号递增）走的；
   - 否则询问 `dist(n - 1, D)`：若等于 $d - 1$，说明 $0 \to u$ 是沿逆时针方向走的，此时将整个环镜像翻转（保持 $0$ 不动，$x \mapsto (n - x) \bmod n$，并令新的 $D' = n - D$？更简单：以 $0$ 为中心将顺逆时针互换即可，使得 $0 \to u$ 变为顺时针，且目标点变为 $b' = n - D$）；
   - 若两者均 $\ge d$，则说明 $u = 0$ 本身就是弦的一个端点！

3. **二分确定第一个端点 $u$**：
   在保证 $0 \to u$ 沿顺时针走的前提下，设 $u$ 位于顺时针第 $s$ 步（$1 \le s \le d - 1$）。
   对于顺时针路径上的点 $x \in [1, d - 1]$：
   - 当 $x \le s$ 时，从 $x$ 沿原最短路走到 $D$，有 $\text{dist}(x, D) = d - x$；
   - 当 $x > s$ 时，无论是不走弦还是双向走弦，由三角不等式均可严格证明 $\text{dist}(x, D) > d - x$。

   因此 $\text{dist}(x, D) == d - x$ 具有完美的单调性！在 $[1, d - 1]$ 上二分最大的满足条件的 $x$，即可在 $\lceil \log_2(n/2) \rceil \le 29$ 次询问内精确找到 $u$。

4. **确定第二个端点 $v$**：
   由 $u$ 到 $D$ 的最短路长度为 $d - s = 1 + d_0(v, D)$，可知 $v$ 与 $D$ 在环上的距离恰好为 $rem = d - s - 1$。
   环上距离 $D$ 为 $rem$ 的点至多只有两个：$v_1 = (D - rem + n) \bmod n$ 和 $v_2 = (D + rem) \bmod n$。只需再询问 $1$ 次 `dist(u, v_1)`，若结果为 $1$ 且 $v_1$ 与 $u$ 在环上不相邻，则 $v = v_1$，否则 $v = v_2$。

总询问次数最多 $3 + 2 + 29 + 1 = 35 \le 40$ 次。

### 复杂度分析
- **时间复杂度**：单组数据 $O(\log n)$ 次交互与计算。
- **空间复杂度**：$O(1)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int ask(int x, int y) {
    cout << "? " << x << " " << y << endl;
    int res;
    cin >> res;
    return res;
}

bool answer(int u, int v) {
    cout << "! " << u << " " << v << endl;
    int r;
    cin >> r;
    return r == 1;
}

int ring_dist(int n, int x, int y) {
    int d = abs(x - y);
    return min(d, n - d);
}

void solve() {
    int n;
    cin >> n;

    if (n <= 8) {
        for (int i = 1; i <= n; i++) {
            for (int j = i + 2; j <= n; j++) {
                if (i == 1 && j == n) continue;
                if (ask(i, j) == 1) {
                    if (!answer(i, j)) exit(0);
                    return;
                }
            }
        }
        return;
    }

    int D = n / 2;
    vector<int> starts = {0, n / 4, n / 3};
    int a = 0, b = D, d = D;
    for (int st : starts) {
        int nb = (st + D) % n;
        int cur = ask(st + 1, nb + 1);
        if (cur < D) {
            a = st;
            b = nb;
            d = cur;
            break;
        }
    }

    // 映射：给定相对偏移 x (0-indexed) 和方向 dir (+1 顺时针, -1 逆时针) 返回 1-indexed 顶点编号
    auto get_id = [&](int base, int dir, int step) -> int {
        int pos = (base + dir * step) % n;
        if (pos < 0) pos += n;
        return pos + 1;
    };

    int dir = 1;
    int u_step = -1;
    if (ask(get_id(a, 1, 1), b + 1) == d - 1) {
        dir = 1;
    } else if (ask(get_id(a, -1, 1), b + 1) == d - 1) {
        dir = -1;
    } else {
        u_step = 0;
    }

    if (u_step == -1) {
        int lo = 1, hi = d - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo + 1) / 2;
            if (ask(get_id(a, dir, mid), b + 1) == d - mid) {
                lo = mid;
            } else {
                hi = mid - 1;
            }
        }
        u_step = lo;
    }

    int u = get_id(a, dir, u_step);
    int rem = d - u_step - 1;
    int v1 = ((b - rem) % n + n) % n + 1;
    int v2 = (b + rem) % n + 1;

    int v = v2;
    if (ring_dist(n, u, v1) > 1 && ask(u, v1) == 1) {
        v = v1;
    }
    if (!answer(u, v)) exit(0);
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


