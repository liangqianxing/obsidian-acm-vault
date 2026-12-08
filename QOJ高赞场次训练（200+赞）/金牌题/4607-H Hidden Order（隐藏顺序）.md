---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-H"
tier: "gold"
topic: "交互题、双端队列、构造排序"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-H. Hidden Order（隐藏顺序）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥇 金牌题
- **核心考点**：交互题、双端队列、构造排序

---

**时间限制**：1s

### 题意

**这是一道交互题。**

VegiCat 知道一个数组 $a_1, a_2, \dots, a_n$，其中每个元素都是 $0, 1$ 或 $2$。他不想直接告诉你数组的值，但你可以向他提问。每次询问中，你选择两个下标 $i$ 和 $j$，VegiCat 会告诉你是否有 $a_i > a_j$。

VegiCat 要求你将所有下标按对应数组值的非递减顺序输出。也就是说，找到 $1, 2, \dots, n$ 的一个排列 $p_1, p_2, \dots, p_n$，使得
$$a_{p_1} \le a_{p_2} \le \cdots \le a_{p_n}$$

在每个测试用例中，你最多可以进行 $2n - 3$ 次询问。

交互器是**自适应的（adaptive）**。这意味着数组并不是预先固定的。交互器保证始终存在至少一个元素在 $\{0, 1, 2\}$ 中的数组与目前为止的所有回答一致。你最终输出的排列必须对**每一个**与所有回答一致的数组都是合法的。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 250$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例以一个整数 $n$（$2 \le n \le 500$）开始，表示数组的长度。

保证所有测试用例中 $n$ 的总和不超过 $500$。

### 交互格式

要进行一次询问，按如下格式输出一行：
```
? i j
```
其中 $1 \le i, j \le n$。每次询问后，读入一个整数：
- `1`，表示 $a_i > a_j$；
- `0`，表示 $a_i \le a_j$。

允许 $i = j$ 以及重复询问，这些都会计入询问次数。

当你确定顺序后，按如下格式输出一行：
```
! p_1 p_2 ... p_n
```
$1$ 到 $n$ 的每个下标必须恰好出现一次。输出答案不计入询问次数。

如果你的答案正确，继续读入下一个测试用例的 $n$，或者在这是最后一个测试用例时结束程序。交互器在收到答案后不会发送额外的确认信息。

每次输出询问或答案后，必须输出换行符并刷新输出缓冲区（例如 C/C++ 中的 `fflush(stdout)` 或 `cout.flush()`，Java/Kotlin 中的 `System.out.flush()`，Python 中的 `sys.stdout.flush()`）。

如果你发出了非法询问、超过询问次数限制、输出了错误答案或格式不符，将会得到 Wrong Answer，且交互器会直接终止而不发送错误提示。

### 样例

**Sample Interaction 1**
```
Read        Write
2
3
            ? 1 2
1
            ? 2 3
1
            ! 3 2 1
2
            ? 1 2
0
            ! 1 2
```

### 样例解释

- 在第一个测试用例中，询问 `? 1 2` 和 `? 2 3` 均返回 `1`，因此 $a_1 > a_2 > a_3$，所以 `(3, 2, 1)` 是正确答案。
- 在第二个测试用例中，询问 `? 1 2` 返回 `0`，因此 $a_1 \le a_2$，所以 `(1, 2)` 是正确答案。

---

## 题解

### 核心思路

记询问 `Q(i, j)` 返回 $[a_i > a_j]$。由于元素取值仅有 $\{0, 1, 2\}$，且交互器自适应，我们维护两个非递减双端队列 $L, R$ 来增量完成排序：

1. **寻找首个严格下降对**：
   依次询问 $Q(1, 2), Q(2, 3), \dots, Q(n - 1, n)$，直到第一次返回 `1`。
   - 若全部返回 `0`，则 $a_1 \le a_2 \le \cdots \le a_n$，直接输出 `1 2 ... n`。共询问 $n - 1 \le 2n - 3$ 次（对 $n \ge 2$ 恒成立）。
   - 否则，设首次返回 `1` 的位置为 $r$，记 $p = r + 1$。此时已用 $r$ 次询问，且满足：
     $$a_1 \le a_2 \le \cdots \le a_r \quad \text{且} \quad a_r > a_p$$
     由值域 $\{0, 1, 2\}$ 立即推得 $a_p \in \{0, 1\}$ 且 $a_r \in \{1, 2\}$。

2. **划分前 $r + 1$ 个元素到双端队列 $L, R$**：
   对 $i = 1, \dots, r - 1$ 依次询问 $Q(i, p)$（共 $r - 1$ 次）：
   - 若 $Q(i, p) = 0$（即 $a_i \le a_p$），将 $i$ 追加到 $L$ 的队尾；
   - 若 $Q(i, p) = 1$（即 $a_i > a_p$），将 $i$ 追加到 $R$ 的队尾。
   最后将 $p$ 追加到 $L$ 的队尾，将 $r$ 追加到 $R$ 的队尾。
   此时满足核心不变式：
   - $L$ 非空且内部非递减，所有元素满足 $\le a_p \in \{0, 1\}$；
   - $R$ 非空且内部非递减，所有元素满足 $> a_p$（从而都在 $\{1, 2\}$ 中）；
   - $L$ 中任意元素严格小于 $R$ 中任意元素。

3. **逐个插入剩余元素 $x = r + 2, \dots, n$（每个元素恰好 $2$ 次询问）**：
   先询问 $Q(x, p)$：
   - 若 $Q(x, p) = 0$（即 $a_x \le a_p$）：再询问 $Q(p, x)$：
     - 若返回 `1`（$a_x < a_p \le 1 \implies a_x = 0$），则 $a_x$ 是全局最小值，插入 $L$ 的**队首**；
     - 若返回 `0`（$a_x = a_p$），插入 $L$ 的**队尾**。
   - 若 $Q(x, p) = 1$（即 $a_x > a_p$）：再询问 $Q(x, R.\text{front}())$：
     - 若返回 `1`（$a_x > a_{R.\text{front}()} \ge 1 \implies a_x = 2$），则 $a_x$ 是全局最大值，插入 $R$ 的**队尾**；
     - 若返回 `0`（$a_x \le a_{R.\text{front}()}$），则 $a_x$ 不大于 $R$ 中所有元素，插入 $R$ 的**队首**。

   容易验证，上述操作对任意合法的 $\{0, 1, 2\}$ 数组（包括自适应交互器）均严格保持不变式。最后依次输出 $L$ 和 $R$ 中的元素即可。
   总询问次数为 $r + (r - 1) + 2(n - r - 1) = 2n - 3$。

### 复杂度分析
- **时间复杂度**：$O(n)$，询问次数严格不超过 $2n - 3$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int ask(int i, int j) {
    cout << "? " << i << " " << j << endl;
    int res;
    if (!(cin >> res)) exit(0);
    return res;
}

void solve() {
    int n;
    cin >> n;
    int r = -1;
    for (int i = 1; i < n; ++i) {
        if (ask(i, i + 1) == 1) {
            r = i;
            break;
        }
    }
    if (r == -1) {
        cout << "!";
        for (int i = 1; i <= n; ++i) cout << " " << i;
        cout << endl;
        return;
    }
    int p = r + 1;
    deque<int> L, R;
    for (int i = 1; i < r; ++i) {
        if (ask(i, p) == 0) L.push_back(i);
        else R.push_back(i);
    }
    L.push_back(p);
    R.push_back(r);

    for (int x = r + 2; x <= n; ++x) {
        if (ask(x, p) == 0) {
            if (ask(p, x) == 1) L.push_front(x);
            else L.push_back(x);
        } else {
            if (ask(x, R.front()) == 1) R.push_back(x);
            else R.push_front(x);
        }
    }

    cout << "!";
    for (int x : L) cout << " " << x;
    for (int x : R) cout << " " << x;
    cout << endl;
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
