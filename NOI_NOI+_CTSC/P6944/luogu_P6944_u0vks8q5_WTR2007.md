## [[ICPC2018 WF] Gem Island](https://www.luogu.com.cn/problem/P6944)

算法标签：动态规划，组合数学。

### 题目描述

有 $n$ 个人，最开始每个人手中有 $1$ 颗绿宝石，每天晚上，会随机选一个绿宝石分裂为两个，求 $d$ 个晚上后绿宝石数量最多的 $r$ 个人的绿宝石数和的期望值。

数据范围：$1 \le n,d \le 500$，$1 \le r\le n$。

### 题解

观察性质，设 $a_i$ 表示第 $i$ 个人手上有 $a_i$ 颗宝石，那么对于一种最终状态 $a_1, a_2, \dots, a_n$，我们分析这种状态出现的概率，即：

$$P = \dbinom{d}{a_1 - 1, a_2 - 1, \dots, a_n - 1} \times \dfrac{\prod\limits_{i = 1}^{n}(a_i - 1)!}{n^{\overline{d}}} = \dfrac{d!}{n^{\overline{d}}}$$

容易发现这个概率与最终状态无关，即每种最终状态的**出现概率相等**。至此，问题转为对于所有长度为 $n$ 的数组 $a$，满足 $\sum a_i = n + d$，求 $\sum\limits_c F(a) \times P$，其中 $F(a)$ 表示数组 $c$ 的最大的 $r$ 个数的和。

注意到数据范围很小，考虑用动态规划解决该问题。将所有 $a_i$ 减去 $1$，那么最终答案加 $r$，限制变为 $\sum a_i = d$。

因为最大的 $r$ 个数字难以用常规的 dp 维护，因此设计 dp 状态 $f_{i,S}/g_{i,S}$ 分别表示目前的**最大值有 $i$ 个**，现在的总和为 $S$，设 $1 \le j \le i$，容易写出转移：

$$\dbinom{i}{j} \times f_{i,S} \rightarrow f_{j, S + j}$$

$$\dbinom{i}{j} \times (g_{i,S} + \min(r, j) \times f_{i,S}) \rightarrow g_{j, S + j}$$

下面笔者将对该 dp 进行详细解读。如下图所示，我们以层为阶段自下而上的转移，最大的 $r$ 个数字的贡献只需分层加入即可。我们注意到最终的答案与第几层没有关系，我们可以将 $S$ 相同的状态合并，就可以获得更优的复杂度。

![image](https://pic.imgdb.cn/item/659261fbc458853aef6175fb.png)

若我们以另一个视角看，可以看作是一个不增序列 $c_i$，满足 $\sum c_i = d$，以 $\sum c_i$ 为阶段，每次看作往序列中加入一个数进行转移，此时 $f_{i,S}/g_{i,S}$ 的设计就显得更加合理了。

最终答案即为 $\dfrac{\sum\limits_{i = 1}^n g_{i,d}}{\sum\limits_{i = 1}^n f_{i,d}} + r$，时间复杂度为 $\mathcal{O}(n^3)$。

```cpp
#include<bits/stdc++.h>
#define MULT_TEST 0
using namespace std;
typedef long double ldb;
const int N = 505;
ldb f[N][N], g[N][N], c[N][N];
inline int read() {
    int w = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9') {
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9') {
        w = (w << 1) + (w << 3) + ch - 48;
        ch = getchar();
    }
    return w * f;
}
inline void Solve() {
    int n, d, r;
    n = read(); d = read(); r = read();
    f[n][0] = 1;
    for (int i = 0; i <= n; i++) 
        for (int j = 0; j <= i; j++)
            c[i][j] = j ? c[i - 1][j] + c[i - 1][j - 1] : 1;
    for (int S = 0; S < d; S++) 
        for (int i = 1; i <= n; i++) 
            for (int j = 1; j <= min(d - S, i); j++) {
                f[j][S + j] += f[i][S] * c[i][j];
                g[j][S + j] += c[i][j] * (g[i][S] + f[i][S] * min(r, j));
            }
    ldb A = 0, B = 0;
    for (int i = 0; i <= n; i++) A += g[i][d], B += f[i][d];
    printf("%.12Lf\n", A / B + r);
}
signed main() {
    int T = 1;
#if MULT_TEST
    T = read();
#endif 
    while (T--) Solve();
    return 0;
}
```
