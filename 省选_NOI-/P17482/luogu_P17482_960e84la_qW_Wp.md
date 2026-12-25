## 闲话

考场上被创四了。~~但是五个蒙对三个。~~

好题，但其实没有那么难。

题解看上去有点吓人，但是推导其实很简单。

## sol

要求的是

$$
\max_t \left\{\sum\limits_{i=1}^n |r_i(t) - x_i|\right\}
$$

由于 $|a| = \max(a,-a)$，考虑拆掉绝对值：

$$
\max_t \max_{c} \left\{\sum\limits_{i=1}^n c_i(r_i(t) - x_i)\right\}
$$

其中 $t$ 为答案串，$r_i(t)$ 表示答案串为 $t$ 时第 $i$ 名同学的正确数，$c_i \in \{-1,1\}$。

交换 $\max$ 变为枚举 $c$，代入 $r_i(t) = \sum\limits_{j=1}^m [s_{i,j} = t_j]$，其中 $s_{i,j}$ 为第 $i$ 名同学在第 $j$ 题的作答：

$$
\max_{c} \max_t \left\{\sum\limits_{i=1}^n c_i \left( \sum\limits_{j=1}^m [s_{i,j} = t_j] - x_i \right)\right\}
$$

考察内层 $\max$：

$$
\begin{align*}
&\max_t \left\{\sum\limits_{i=1}^n c_i \left( \sum\limits_{j=1}^m [s_{i,j} = t_j] - x_i \right)\right\} \\

&= -\sum\limits_{i=1}^n c_ix_i + \max_t \left\{\sum\limits_{i=1}^n c_i \sum\limits_{j=1}^m [s_{i,j} = t_j]\right\}
\end{align*}
$$

交换求和：

$$
-\sum\limits_{i=1}^n c_ix_i + \max_t \left\{ \sum\limits_{j=1}^m \sum\limits_{i=1}^n c_i[s_{i,j}=t_j] \right\}
$$

观察到每列独立，可以贪心了。将 $\texttt{A}$  视作 $0$，$\texttt{B}$ 视作 $1$。令 $C_{a}(j) = \sum\limits_{i=1}^n c_i[s_{i,j}=a], a \in \{0, 1\}$，转化为：

$$
-\sum\limits_{i=1}^n c_ix_i + \max_t \left\{ \sum\limits_{j=1}^m \max(C_0(j), C_1(j)) \right\}
$$

直接枚举是 $O(2^n nm)$ 的。考虑状压 dp，动态维护 $C_0,C_1, \sum\limits_{i=1}^n c_ix_i$，观察到状态 $S$ 可以由前一个状态 $S - \operatorname{lowbit}(S)$ 转移而来。时间复杂度优化为 $O(2^n m)$。

但是这样做对于每个状态 $S$ 都要存当前状态的 $C_0, C_1$ 才能转移，空间不够用。观察到 $C_0(j) + C_1(j) = \sum c_i$，所以由一个可以求出另一个。令 $cnt_1$ 表示 $S$ 在二进制下 $1$ 的数量，$cnt_0$ 同理（这里设 $S$ 的第 $i$ 位为 $1$ 表示 $c_i=1$，否则为 $-1$），则 $C_1(j) = \sum c_i - C_0 = cnt_1 - cnt_0 - C_0(j) = cnt_1 - (n - cnt_1) - C_0(j)$。这样就只需要开一个 $2^n \times m$ 的数组，刚刚好 300 多 MB 可以通过（不知道会不会收紧空间限制呢）。

更巧妙的做法是用[格雷码](https://oi-wiki.org/math/numeral-sys/gray-code/)。相邻两个数的格雷码变化位恰为 $1$。这样就可以将空间复杂度优化到 $O(2^n + m)$。

题目要求输出方案，考虑记录最优状态，比较该状态下 $C_0$ 和 $C_1$ 哪个大即可。

最终时间复杂度 $O(2^n m)$，空间复杂度 $O(2^n + m)$。

::::success[Code]

```cpp
#include <iostream>
#include <cstring>
#include <cmath>
#include <queue>
#include <vector>
#include <set>
#include <algorithm>
#include <random>
#include <map>
#include <ctime>
#include <iomanip>
// #define int long long
// #define lson (id << 1)
// #define rson (id << 1 | 1)
#define endl '\n'

using namespace std;
typedef long long ll;
typedef unsigned long long ull;

const int N = 20, M = 305;

int x[N];
bool s[N][M];
int f[(1 << 18) + 5];
int C[2][M];

const bool TEST = false;

signed main() {
    clock_t start = clock();
    // freopen("", "r", stdin);
    // freopen("", "w", stdout);
    ios::sync_with_stdio(0), cin.tie(0);
    int n, m; cin >> n >> m;
    for (int i = 0; i < n; i ++) cin >> x[i];
    for (int i = 0; i < n; i ++) {
        string t; cin >> t;
        for (int j = 0; j < m; j ++) {
            s[i][j] = t[j] - 'A';
        }
    }
    for (int i = 0; i < n; i ++) f[0] += x[i]; // -= -x[i]
    for (int j = 0; j < m; j ++) {
        for (int i = 0; i < n; i ++) {
            C[s[i][j]][j] --;
        }
        f[0] += max(C[0][j], C[1][j]);
    }
    int mxval = f[0], mxmask = 0;
    for (int i = 1; i < (1 << n); i ++) {
        int now = i ^ (i >> 1), lst = (i - 1) ^ ((i - 1) >> 1);
        int ed = __builtin_ctz(now ^ lst);
        int bit = (now & (1 << ed)) ? 1 : -1;
        f[now] = f[lst] - bit * 2 * x[ed]; // -(-1 * x_ed) -> -(1 * x_ed)
        // c_lst: -1 -> 1
        for (int j = 0; j < m; j ++) {
            int lstmx = max(C[1][j], C[0][j]);
            C[s[ed][j]][j] += bit * 2;
            f[now] += max(C[1][j], C[0][j]) - lstmx;
        }
        if (f[now] > mxval) {
            mxval = f[now], mxmask = now;
        }
    }

    for (int j = 0; j < m; j ++) {
        int val[] = {0, 0};
        for (int i = 0; i < n; i ++) {
            val[s[i][j]] += (mxmask & (1 << i)) ? 1 : -1;
        }
        cout << (val[0] > val[1] ? 'A' : 'B');
    }
    if (TEST) cerr << "time used: " << (double)(clock() - start) / 1000 << "ms\n";
    return 0;
}
```

::::

Upd：格雷码是什么东西，你可以[用 dfs 将空间复杂度优化到 $O(n+m)$](https://www.luogu.com.cn/ticket/YRWA451758)。
