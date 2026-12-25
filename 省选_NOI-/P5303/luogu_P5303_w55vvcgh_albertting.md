闲话：你怎么知道我这个强迫症被逼死了。

看到题解区没有疑似这种矩阵，但是我觉得是很直观的，而且转移矩阵大小 $5\times5$，和主流大小是差不多的。

### 式子推

提示：以下默认路的列数为 $2$，行数为 $N$，所以路实际上是 $N\times2$ 的，需要转换一下方向，因为个人认为这样比较好描述。

我们首先考虑没有这两个 $1\times1$ 的砖。

那么到第 $i$ 行，我们有两种情况：

1. 有两块纵向放置的砖拼成一个 $2\times2$ 矩形并填入。
2. 有一块 $1\times2$ 的砖直接放入。

这个是比较容易理解的，不重不漏易证，大体方向是抽象成把 $N$ 长度的线段切割为 $1$ 或 $2$ 长线段的方案数。

我们发现欸这个东西不是 Fibonacci 数列吗。

式子是：

$$
F_i=\begin{cases}
F_{i-1}+F_{i-2}\ (i\ge2)\\
1\ (0\le i\le1)
\end{cases}
$$

其中 $i$ 表示考虑到第 $i$ 行。

接着我们考虑有碎砖的情况。

因为我们有“一对”$1\times1$ 的砖，所以我们着重考虑它们的关联。

偷一张题面的图：

![示意图](https://cdn.luogu.com.cn/upload/pic/56734.png)

（需要人脑旋转一下 qwq）

我们发现，这对 $1\times1$ 的砖中间一定是夹着一段错位放置的 $2\times1$ 砖！

这个结论也容易理解，因为两块碎砖不能相邻，所以其中一块碎砖旁边一定放着一块 $2\times1$ 砖，然后下一行又缺了一半，旁边再放一块向下一行的 $2\times1$ 砖……直到某行，我们填入另一块 $1\times1$ 的砖，然后后续又回到了普通状态。

我们考虑把 dp 分成三段：第一段是还没有放置 $1\times1$ 砖，第二段是放置了一块 $1\times1$ 砖的“错位”阶段，第三段是另一块 $1\times1$ 砖被放进去补齐了缺口，回归普通阶段。

设三段分别为 $dpa,dpb,dpc$，可以列出状态转移方程组：

$$
\left\{\begin{matrix}
dpa_i=&dpa_{i-1}&+dpa_{i-2}& \\
dpb_i=&dpb_{i-1}&&+2dpa_{i-2} \\
dpc_i=&dpc_{i-1}&+dpc_{i-2}&+dpb_{i-1}
\end{matrix}\right.
$$

（有没有看出一些巧思 qwq）

我们逐条解释一下。

对于 $dpa$，就是普通的 Fibonacci，没啥问题。

对于 $dpb$，值得注意的是我们转移到的当前这一行是缺了一个角的！于是我们式子前面部分是放入纵向 $2\times1$ 从上一个缺角行转移；后面部分是**把第一个 $1\times1$ 填入上一行，再用纵向 $2\times1$ 把上一行的缺口填上并在这一行产生一个新缺口**。至于为什么要 double 一下是因为这个 $1\times1$ 左右都可以填，共有两种情况。

对于 $dpc$，前面部分是普通的 Fibonacci，没啥问题；后面部分是**用纵向 $2\times1$ 把上一行的缺口填上并把这一行新产生的缺口用第二个 $1\times1$ 填进去，** 这样做的好处是我们转移到 $dpc$ 的时候，能够保证这一行是完整的，于是方便了后续转移！

于是我们的朴素 dp 转移式就列出来了！

:::warning[为啥不会出现连续两行在同一列出现 $1\times1$]{open}
（这就是为啥我们的转移式说起来这么复杂 awa）

因为发现就算从第一段两次连跳到第三段，填出来的东西长这样：
```
上面填了一些东西
xy
xb
ab
底下还要再一些东西
```
其中 `x` 和 `y` 是第二段开头，`a` 和 `b` 是第三段开头。完美被 $2\times1$ 的竖条隔开了。
:::
然后发现这个式子容易矩阵加速于是我们来列个矩阵：

$$
\begin{bmatrix}
1 & 1 & 0 & 0 & 0\\
1 & 0 & 0 & 0 & 0\\
0 & 2 & 1 & 0 & 0\\
0 & 0 & 1 & 1 & 1\\
0 & 0 & 0 & 1 & 0
\end{bmatrix}
$$

其中五行分别代表转移到：

$$
dpa_i,\\
dpa_{i-1},\\
dpb_i,\\
dpc_i,\\
dpc_{i-1}
$$

五列分别代表从

$$
dpa_{i-1},dpa_{i-2},dpb_{i-1},dpc_{i-1},dpc_{i-2}
$$

转移。

初始列向量为：

$$
\begin{bmatrix}
1\\
0\\
0\\
0\\
0
\end{bmatrix}
$$

代表第 $0$ 行是第一段起始的状态。

### 代码写

朴素的矩阵加速肯定是能过的，但是注意到每轮转移矩阵相同，可以预处理倍增数组，顺便抢下最优解~

时间复杂度预处理 $O(32\times5^3)$，每轮查询 $O(32\times5^2)$（因为乘的是列向量）。

~~怎么表示出来都是常数啊 ToT~~

```cpp
// Author: albertting
// Time: 2026/08/25 18:52:49
#include <bits/stdc++.h>
#define __Made return
#define in 0
#define China__ ;
#define ll long long
#define ld long double
#define lll __int128
#define pb push_back
#define uset unordered_set
#define umap unordered_map
using namespace std;

const ll P = 1000000007;

struct Matrix {
    using T = ll;

    int n, m;
    vector<vector<T> > a;

    Matrix(int _n = 5, int _m = 5, bool f = 0) : n(_n), m(_m), a(n, vector<T>(m, T(0))) {
        if(f && n == m) {
            for(int i = 0; i < n; i++)
                a[i][i] = T(1);
        }
    }

    static T mod_add(T x, T y) {
        T s = x + y;
        return s >= P ? s - P : s;
    }
    static T mod_mul(T x, T y) {
        return 1ll * x * y % P;
    }

    Matrix operator*(const Matrix& o) const {
        Matrix res(n, o.m);
        for(int i = 0; i < n; i++) {
            for(int k = 0; k < m; k++) {
                T r = a[i][k];
                if(r == T(0)) continue;
                for(int j = 0; j < o.m; j++) {
                    res.a[i][j] = mod_add(res.a[i][j], mod_mul(r, o.a[k][j]));
                }
            }
        }
        return res;
    }

    Matrix& operator*=(const Matrix& o) {
        *this = *this * o;
        return *this;
    }

    Matrix operator^(ll p) const {
        Matrix res(n, m, 1), base = *this;
        while(p > 0) {
            if(p & 1) res *= base;
            base *= base;
            p >>= 1;
        }
        return res;
    }

    Matrix& operator^=(ll p) {
        *this = (*this) ^ p;
        return *this;
    }

    vector<T>& operator[](int i) { return a[i]; }
    const vector<T>& operator[](int i) const { return a[i]; }
};

array<Matrix, 32> mats;

void init() {
    mats[0][0] = {1, 1, 0, 0, 0};
    mats[0][1] = {1, 0, 0, 0, 0};
    mats[0][2] = {0, 2, 1, 0, 0};
    mats[0][3] = {0, 0, 1, 1, 1};
    mats[0][4] = {0, 0, 0, 1, 0};
    for(ll i = 1; i < 32; i++) mats[i] = mats[i - 1] * mats[i - 1];
}

void solve() {
    ll n;
    cin >> n;
    Matrix ini(5, 1);
    ini[0][0] = 1;
    for(ll i = 0; i < 32; i++) if(n & (1 << i)) ini = mats[i] * ini;
    cout << ini[3][0] << '\n';
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0), clog.tie(0);
    
    init();
    int t; cin >> t;
    while(t--) solve();
    __Made in China__
}

```

重载运算符好用喵~
