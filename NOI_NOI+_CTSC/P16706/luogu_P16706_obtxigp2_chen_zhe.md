本题解为 ChatGPT-5.5 自动生成，管理组已经核验代码正确无误。

# 题意简述

本题是提交答案题。需要构造一个由 `NOT`、`OR`、`AND` 门组成的电路。

共有 $128$ 个输入，保证其中 $1$ 的个数只可能是 $1$ 或 $3$。要求最后一个逻辑门满足：

- 若恰好有 $1$ 个输入为 $1$，输出 $0$；
- 若恰好有 $3$ 个输入为 $1$，输出 $1$。

下面给出一种恰好使用 $215$ 个逻辑门的构造，因此可以获得满分。

# 思路分析

## 第一步：相邻两个输入合并

把 $128$ 个输入两两分组。对于 $0 \le i < 64$，定义：

$$
Y_i = X_{2i} \operatorname{or} X_{2i+1}。
$$

这一步需要 $64$ 个 `OR` 门。

若原输入中恰好有 $1$ 个 $1$，则 $Y$ 中也恰好有 $1$ 个 $1$。

若原输入中恰好有 $3$ 个 $1$，由于每一组只有两个输入，所以这三个 $1$ 不可能全部落在同一组中。因此 $Y$ 中至少有 $2$ 个 $1$。

于是问题变成：

> 对 $64$ 个 $Y_i$，判断其中是否至少有两个为 $1$。

## 第二步：把 $64$ 个 $Y_i$ 看成 $8 \times 8$ 的网格

将 $Y_0,Y_1,\dots,Y_{63}$ 按如下方式放入 $8 \times 8$ 网格：

$$
Y_{8r+c}
$$

位于第 $r$ 行、第 $c$ 列，其中 $0 \le r,c < 8$。

对每一行做一次或，得到 $8$ 个行标记：

$$
R_r = \bigvee_{c=0}^{7} Y_{8r+c}。
$$

对每一列做一次或，得到 $8$ 个列标记：

$$
C_c = \bigvee_{r=0}^{7} Y_{8r+c}。
$$

每个长度为 $8$ 的或需要 $7$ 个 `OR` 门，所以行标记需要 $8 \times 7 = 56$ 个门，列标记也需要 $56$ 个门。

此时已经使用：

$$
64+56+56=176
$$

个门。

## 第三步：判断 $8$ 个标记中是否至少有两个为 $1$

现在需要分别判断：

- 是否至少有两行被激活；
- 是否至少有两列被激活。

考虑 $8$ 个布尔值 $Z_0,Z_1,\dots,Z_7$。我们将下标 $0$ 到 $7$ 看成 $3$ 位二进制数。

若至少有两个不同的 $Z_i$ 为 $1$，那么这两个下标一定在某一位二进制位上不同。

因此对于每一位 $b$，检查：

- 第 $b$ 位为 $0$ 的位置中是否存在 $1$；
- 第 $b$ 位为 $1$ 的位置中是否存在 $1$。

如果二者同时成立，就说明至少有两个位置为 $1$。

对 $8$ 个数做这个判断可以使用 $19$ 个门。行标记和列标记各做一次，所以需要 $38$ 个门。

最后将“至少两行被激活”和“至少两列被激活”的结果再做一次 `OR`，需要 $1$ 个门。

总门数为：

$$
64+56+56+19+19+1=215。
$$

# 正确性证明

## 引理 1

若原输入中恰好有一个 $1$，则 $Y$ 中恰好有一个 $1$。

### 证明

原输入中唯一的 $1$ 只属于唯一一个二元组。这个二元组对应的 $Y_i$ 为 $1$，其余二元组中两个输入均为 $0$，对应的 $Y_i$ 均为 $0$。

因此 $Y$ 中恰好有一个 $1$。

引理得证。

## 引理 2

若原输入中恰好有三个 $1$，则 $Y$ 中至少有两个 $1$。

### 证明

每个二元组只包含两个原输入。三个为 $1$ 的输入不可能全部落入同一个二元组，因此它们至少覆盖两个不同的二元组。

所以 $Y$ 中至少有两个位置为 $1$。

引理得证。

## 引理 3

对于 $8$ 个布尔值 $Z_0,Z_1,\dots,Z_7$，本题中的 `at_least_two_8` 电路输出 $1$ 当且仅当至少有两个 $Z_i$ 为 $1$。

### 证明

如果恰好有一个 $Z_i$ 为 $1$，那么对于下标二进制的任意一位，这个唯一的下标只能落在这一位为 $0$ 的集合或这一位为 $1$ 的集合之一中，不可能同时落入两边。因此每一位的检测结果均为 $0$，最终输出 $0$。

如果至少有两个 $Z_i$ 为 $1$，取其中两个不同的位置 $p,q$。因为 $p \ne q$，所以 $p$ 和 $q$ 的三位二进制表示至少有一位不同。设这一位为 $b$。那么在第 $b$ 位为 $0$ 的集合和第 $b$ 位为 $1$ 的集合中都存在被激活的位置，因此第 $b$ 位的检测结果为 $1$，最终输出 $1$。

引理得证。

## 引理 4

若 $Y$ 中至少有两个 $1$，则至少有两行被激活或至少有两列被激活。

### 证明

取 $Y$ 中两个不同的为 $1$ 的位置。它们在 $8 \times 8$ 网格中是两个不同格子。

如果它们行号不同，则至少有两行被激活。

如果它们行号相同，由于两个格子不同，它们的列号一定不同，因此至少有两列被激活。

所以至少有两行被激活或至少有两列被激活。

引理得证。

## 定理

该电路对所有合法输入均输出正确答案。

### 证明

若原输入中恰好有一个 $1$，由引理 1，$Y$ 中恰好有一个 $1$。此时恰好有一行和一列被激活。由引理 3，行标记和列标记的“至少两个为 $1$”检测均输出 $0$，最终输出 $0$。

若原输入中恰好有三个 $1$，由引理 2，$Y$ 中至少有两个 $1$。由引理 4，至少有两行被激活或至少有两列被激活。由引理 3，对应的检测电路会输出 $1$，最终输出 $1$。

因此该电路正确。

# 门数分析

各部分门数如下：

| 部分 | 门数 |
|:-:|:-:|
| 相邻输入合并为 $64$ 个 $Y_i$ | $64$ |
| 计算 $8$ 个行标记 | $56$ |
| 计算 $8$ 个列标记 | $56$ |
| 判断行标记中是否至少两个为 $1$ | $19$ |
| 判断列标记中是否至少两个为 $1$ | $19$ |
| 合并两个判断结果 | $1$ |

总门数为：

$$
64+56+56+19+19+1=215。
$$

满足满分条件。

# 参考代码

本题是提交答案题，下面的程序用于生成输出文件。运行该程序后，将其标准输出保存为答案文件即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    const int N = 128;

    vector<string> gates;

    auto add_or = [&](int a, int b) {
        int id = N + (int)gates.size();
        gates.push_back("OR " + to_string(a) + " " + to_string(b));
        return id;
    };

    auto add_and = [&](int a, int b) {
        int id = N + (int)gates.size();
        gates.push_back("AND " + to_string(a) + " " + to_string(b));
        return id;
    };

    auto make_or_list = [&](const vector<int> &nodes) {
        int cur = nodes[0];

        for (int i = 1; i < (int)nodes.size(); ++i) {
            cur = add_or(cur, nodes[i]);
        }

        return cur;
    };

    auto at_least_two_8 = [&](const vector<int> &z) {
        // p[i] = z[2i] OR z[2i+1]
        vector<int> p(4);
        for (int i = 0; i < 4; ++i) {
            p[i] = add_or(z[2 * i], z[2 * i + 1]);
        }

        // q[0] = z[0] OR z[1] OR z[2] OR z[3]
        // q[1] = z[4] OR z[5] OR z[6] OR z[7]
        int q0 = add_or(p[0], p[1]);
        int q1 = add_or(p[2], p[3]);

        // 第 0 位不同：偶数下标与奇数下标两边均有 1。
        int even_a = add_or(z[0], z[2]);
        int even_b = add_or(z[4], z[6]);
        int even = add_or(even_a, even_b);

        int odd_a = add_or(z[1], z[3]);
        int odd_b = add_or(z[5], z[7]);
        int odd = add_or(odd_a, odd_b);

        int sep0 = add_and(even, odd);

        // 第 1 位不同：{0,1,4,5} 与 {2,3,6,7} 两边均有 1。
        int bit1_zero = add_or(p[0], p[2]);
        int bit1_one = add_or(p[1], p[3]);
        int sep1 = add_and(bit1_zero, bit1_one);

        // 第 2 位不同：{0,1,2,3} 与 {4,5,6,7} 两边均有 1。
        int sep2 = add_and(q0, q1);

        int tmp = add_or(sep0, sep1);
        return add_or(tmp, sep2);
    };

    // 第一步：Y[i] = X[2i] OR X[2i+1]。
    vector<int> y(64);
    for (int i = 0; i < 64; ++i) {
        y[i] = add_or(2 * i, 2 * i + 1);
    }

    // 第二步：计算 8 个行标记。
    vector<int> row(8);
    for (int r = 0; r < 8; ++r) {
        vector<int> nodes;
        for (int c = 0; c < 8; ++c) {
            nodes.push_back(y[8 * r + c]);
        }
        row[r] = make_or_list(nodes);
    }

    // 第三步：计算 8 个列标记。
    vector<int> col(8);
    for (int c = 0; c < 8; ++c) {
        vector<int> nodes;
        for (int r = 0; r < 8; ++r) {
            nodes.push_back(y[8 * r + c]);
        }
        col[c] = make_or_list(nodes);
    }

    int row_bad = at_least_two_8(row);
    int col_bad = at_least_two_8(col);

    add_or(row_bad, col_bad);

    cout << gates.size() << '\n';
    for (const string &gate : gates) {
        cout << gate << '\n';
    }

    return 0;
}
```

---

# 做法 2

GPT 5.5 Thinking 大人成功地爆了这个题的标。

下面给出一种使用 $213$ 个逻辑门的构造。

## 构造

首先将原来的 $128$ 个输入两两合并。记原输入为 $x_0,x_1,\dots,x_{127}$，令

$$
p_i=x_{2i}\lor x_{2i+1}\quad(0\le i<64).
$$

这一步需要 $64$ 个 `OR` 门。

若原输入中恰好有一个 $1$，则 $p_0,p_1,\dots,p_{63}$ 中也恰好有一个 $1$。

若原输入中恰好有三个 $1$，由于每个 $p_i$ 最多覆盖两个原输入，所以这三个 $1$ 不可能全部落在同一个 $p_i$ 中。因此，$p_0,p_1,\dots,p_{63}$ 中至少有两个 $1$。

于是问题转化为：判断 $64$ 个变量 $p_i$ 中是否至少有两个为 $1$。

下面将这 $64$ 个变量看作完全三部图 $K_{4,4,6}$ 的 $64$ 条边。

设三个点集分别为

$$
A=\{A_0,A_1,A_2,A_3\},
$$

$$
B=\{B_0,B_1,B_2,B_3\},
$$

$$
C=\{C_0,C_1,C_2,C_3,C_4,C_5\}.
$$

三类边的数量分别为

$$
4\times 4,\quad 4\times 6,\quad 4\times 6,
$$

总数正好为

$$
4\times 4+4\times 6+4\times 6=64.
$$

编号方式如下。

- 当 $0\le t<16$ 时，$p_t$ 表示边

  $$
  A_{\lfloor t/4\rfloor}B_{t\bmod 4}.
  $$

- 当 $16\le t<40$ 时，$p_t$ 表示边

  $$
  A_{\lfloor (t-16)/6\rfloor}C_{(t-16)\bmod 6}.
  $$

- 当 $40\le t<64$ 时，$p_t$ 表示边

  $$
  B_{\lfloor (t-40)/6\rfloor}C_{(t-40)\bmod 6}.
  $$

对于每个点，计算它是否与至少一条被选中的边相连，也就是将所有与它相关的 $p_i$ 取 `OR`。

记三个部分中被选中的点数分别为 $cnt_A,cnt_B,cnt_C$。最终判断条件为

$$
(cnt_A\ge 2)\lor(cnt_B\ge 2)\lor(cnt_C\ge 2)\lor
\bigl((cnt_A\ge 1)\land(cnt_B\ge 1)\land(cnt_C\ge 1)\bigr).
$$

实际构造时不需要真的计算 $cnt_A,cnt_B,cnt_C$，只需要用若干个 `OR` 和 `AND` 门判断“是否至少一个”和“是否至少两个”。

## 正确性证明

若原输入中恰好有一个 $1$，则 $p_0,p_1,\dots,p_{63}$ 中恰好有一个 $1$。这等价于图中只有一条边被选中。

一条边只连接两个不同的点集，因此在三个点集 $A,B,C$ 中，至多有两个点集存在被选中的点。同时，每个点集中最多只有一个点被选中。

所以此时

$$
cnt_A\ge 2,\quad cnt_B\ge 2,\quad cnt_C\ge 2
$$

均不成立，并且

$$
(cnt_A\ge 1)\land(cnt_B\ge 1)\land(cnt_C\ge 1)
$$

也不成立。因此电路输出 $0$。

---

若原输入中恰好有三个 $1$，则 $p_0,p_1,\dots,p_{63}$ 中至少有两个 $1$。这等价于图中至少有两条不同的边被选中。

考虑这些被选中的边。

如果某个点集中至少有两个不同的点被选中，那么 $cnt_A\ge 2$、$cnt_B\ge 2$、$cnt_C\ge 2$ 中至少有一个成立，电路输出 $1$。

否则，每个点集中至多有一个点被选中。由于图中至少有两条不同的边，而任意两个确定的点之间至多只有一条边，所以这两条边不可能只涉及同两个点。于是它们一定会使 $A,B,C$ 三个点集中都至少有一个点被选中。

因此

$$
cnt_A\ge 1,\quad cnt_B\ge 1,\quad cnt_C\ge 1
$$

同时成立，电路输出 $1$。

综上，该构造在题目保证的两种输入情况下均能得到正确输出。

## 门数统计

首先，两两合并输入需要

$$
64
$$

个 `OR` 门。

接下来计算每个点是否被选中。

对于 $A$ 中的每个点，它连接 $4+6=10$ 条边，需要 $9$ 个 `OR` 门。共有 $4$ 个这样的点，因此需要

$$
4\times 9=36
$$

个门。

对于 $B$ 中的每个点同理，也需要

$$
4\times 9=36
$$

个门。

对于 $C$ 中的每个点，它连接 $4+4=8$ 条边，需要 $7$ 个 `OR` 门。共有 $6$ 个这样的点，因此需要

$$
6\times 7=42
$$

个门。

这一部分共需要

$$
36+36+42=114
$$

个门。

最后判断三个部分中“是否至少一个”和“是否至少两个”。

- 对 $A$ 的 $4$ 个点进行判断，需要 $8$ 个门。
- 对 $B$ 的 $4$ 个点进行判断，需要 $8$ 个门。
- 对 $C$ 的 $6$ 个点进行判断，需要 $14$ 个门。
- 合并最终答案，需要 $5$ 个门。

最后一部分共需要

$$
8+8+14+5=35
$$

个门。

因此总门数为

$$
64+114+35=213.
$$

## 生成程序

本题为 output-only。下面的程序用于生成需要提交的输出文件。

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<string> g;

    auto emit = [&](const string &op, int x, int y) -> int {
        g.push_back(op + " " + to_string(x) + " " + to_string(y));
        return 127 + (int)g.size();
    };

    auto add_or = [&](int x, int y) -> int {
        return emit("OR", x, y);
    };

    auto add_and = [&](int x, int y) -> int {
        return emit("AND", x, y);
    };

    for (int i = 0; i < 64; i++) {
        add_or(2 * i, 2 * i + 1);
    }

    auto chain_or = [&](const vector<int> &v) -> int {
        int cur = v[0];
        for (int i = 1; i < (int)v.size(); i++) {
            cur = add_or(cur, v[i]);
        }
        return cur;
    };

    vector<int> A, B, C;

    for (int i = 0; i < 4; i++) {
        vector<int> v;
        for (int j = 0; j < 4; j++) {
            v.push_back(128 + 4 * i + j);
        }
        for (int k = 0; k < 6; k++) {
            v.push_back(144 + 6 * i + k);
        }
        A.push_back(chain_or(v));
    }

    for (int j = 0; j < 4; j++) {
        vector<int> v;
        for (int i = 0; i < 4; i++) {
            v.push_back(128 + 4 * i + j);
        }
        for (int k = 0; k < 6; k++) {
            v.push_back(168 + 6 * j + k);
        }
        B.push_back(chain_or(v));
    }

    for (int k = 0; k < 6; k++) {
        vector<int> v;
        for (int i = 0; i < 4; i++) {
            v.push_back(144 + 6 * i + k);
        }
        for (int j = 0; j < 4; j++) {
            v.push_back(168 + 6 * j + k);
        }
        C.push_back(chain_or(v));
    }

    auto calc4 = [&](array<int, 4> v) -> pair<int, int> {
        int p = add_or(v[0], v[1]);
        int q = add_and(v[0], v[1]);

        int r = add_or(v[2], v[3]);
        int s = add_and(v[2], v[3]);

        int any = add_or(p, r);
        int cross = add_and(p, r);

        int inside = add_or(q, s);
        int two = add_or(inside, cross);

        return {any, two};
    };

    auto calc3 = [&](array<int, 3> v) -> pair<int, int> {
        int p = add_or(v[0], v[1]);
        int q = add_and(v[0], v[1]);

        int any = add_or(p, v[2]);
        int tmp = add_and(p, v[2]);

        int two = add_or(q, tmp);

        return {any, two};
    };

    auto [A_any, A_two] = calc4({A[0], A[1], A[2], A[3]});
    auto [B_any, B_two] = calc4({B[0], B[1], B[2], B[3]});

    auto [C_any_1, C_two_1] = calc3({C[0], C[1], C[2]});
    auto [C_any_2, C_two_2] = calc3({C[3], C[4], C[5]});

    int C_any = add_or(C_any_1, C_any_2);
    int C_cross = add_and(C_any_1, C_any_2);
    int C_inside = add_or(C_two_1, C_two_2);
    int C_two = add_or(C_inside, C_cross);

    int all_ab = add_and(A_any, B_any);
    int all_abc = add_and(all_ab, C_any);

    int ans = add_or(A_two, B_two);
    ans = add_or(ans, C_two);
    ans = add_or(ans, all_abc);

    assert((int)g.size() == 213);
    (void)ans;

    cout << g.size() << '\n';
    for (const string &s : g) {
        cout << s << '\n';
    }

    return 0;
}
```
