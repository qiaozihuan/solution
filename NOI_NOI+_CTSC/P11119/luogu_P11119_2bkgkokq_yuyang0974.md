看了很多题解，但感觉每一篇都有所抽象，有些东西得结合多篇才能理解。这里尽量给出充分描述，写题解就当写补题报告吧。

# 思路历程

## $x = 0$

### 原答案的概述

这个 $x$ 太烦人了，我们先把它放在一边。

计算每两点的贡献，有一种套路是枚举左端点或者右端点求解，我们这里以**枚举左端点**举例。

对于一个以 $i$ 开头，以 $j \in \left[ i + 1, n \right]$ 结尾的“重新连接的次数”之和，我们记作 $g_i$，即：

$$
g_i = \sum\limits_{j=i+1}^{n}f_{i, j}
$$

那么原本的答案是什么？是不是就是对于所有左端点的和？也就是：

$$
\sum\limits_{i=1}^{n}g_i
$$

### $g_i$ 的求解

接下来，我们该考虑如何求解 $g_i$ 了。

我们先定义 $i$ 往右走且未重新连接的最远端点，再往后走一个点的位置，为 $r_i$（也就是包含 $i$ 点的区间中，最远右端点再加一的位置）。

$r_i$ 怎么求呢？我们考虑把所有区间存在左端点处，然后从左往右扫的时候实时记录最大的 $r$ 点，就可以线性求出所有点的 $r_i$ 了。

对于 $g_i$，我们可以从后往前，线性求解，这里给出式子：

$$
g_i = g_{r_i} + n - r_i + 1
$$

:::info[$g_i$ 递推式的推导]
考虑 $i$ 在走到 $\left[ i + 1, r_i - 1 \right]$ 这些点时，不需要任何重新连接的次数；而如果走到了 $r_i$ 及以后，就会需要重新连接，且次数呈一个递增的样子（如图）：

![](https://cdn.luogu.com.cn/upload/image_hosting/7snc19tt.png)

重新审视 $i$ 的式子，并列出 $r_i$ 的式子。

对于 $i$：

$$
\begin{aligned}
g_i
&=
\sum\limits_{j=i+1}^{n}f_{i, j}
\\
&=
\sum\limits_{j=r_i}^{n}f_{i,j}
\end{aligned}
$$

（第二行是因为前面几项为 $0$）。

对于 $r_i$：

$$
\begin{aligned}
g_{r_i}
&=
\sum\limits_{j=r_i+1}^{n}f_{r_i, j}
\\ 
&=
\sum\limits_{j=r_i+1}^{n}(f_{i,j} - 1)
\\
&=
r_i - n
+
\sum\limits_{j=r_i+1}^{n}f_{i,j}
\end{aligned}
$$

这就有：

$$
\begin{aligned}
g_i
&=
g_{r_i} + n - r_i + f_{i,r_i}
\\
&=
g_{r_i} + n - r_i + 1
\end{aligned}
$$

好了，现在我们可以 $O(n)$ 求出所有 $g_i$ 了，具体就是从后往前扫一遍。
:::

## $x \ne 0$

### $x$ 怎么放

考虑从小到大枚举放 $x$ 的位置 $i$。

首先，我们看哪些点可以放 $x$。

我们期望答案变小，那么对于那些 $a_i \ge x$，我们放过去一定是不优的。

所以，我们只找 $a_i < x$ 的点进行替换（但是这里在下文被省略，因为会被代码自然判断到，具体结合下文双指针思考）。

### 贡献怎么变

放完 $x$ 后，这个区间会有什么影响？

我们先考虑证明一下所有点的 $r_i$ 具备单调不降的性质。

:::info[证明]
假设存在点对 $i,j$，使得 $i < j$ 且 $r_i > r_j$。

我们考虑 $i$ 号点的 $r_i$ 是如何取到的。

这必然是有一个区间，其左右端点为 $l,r$，满足 $l \le i$ 且 $r = r_i - 1$。

而这个区间，显然包含了 $j$ 号点。

所以，必然有 $r_j \ge r_i$，矛盾！

故原假设不成立，所有点的 $r_i$ 具备单调不降的性质，证毕。
:::

证明完力！我们考虑对于 $i$，我们给它以 $x$ 会产生什么效果。

首先，我们设左端点 $l_0 = \max(1, i - x)$，右端点 $r_0 = \min(n, i + x)$，那么这个 $\left[ l_0,r_0\right]$ 的区间**有可能**会被改变 $r_i$ 的值。

为什么是有可能？因为有一部分点不会被改变，这部分就是那些 $r_i \ge r_0 + 1$ 的点。

而由于我们证明的单调性，这部分只可能是这个区间的右边一段连续位置（也可能整个区间的 $r_i$ 都 $\ge r_0 + 1$，当然这个直接特判掉就好啦）。

我们把这部分从区间里“挪出去”后，记新的区间为 $\left[ L,R \right]$。

然后，我们考虑，哪些点的 $g_i$ 会被影响呢？难道只有区间内的点吗？

我们复习一下 $g_i$ 的定义：

> 对于一个以 $i$ 开头，以 $j \in \left[ i + 1, n \right]$ 结尾的“重新连接的次数”之和，我们记作 $g_i$。

如果某个点往后走，走到了这个区间内部，也会被间接影响到！

所以，这里变化的不止有区间内的点，还有所有**直接指向**或者**间接指向**这个区间内的所有点！

那我们记原答案为 $F_0$，新的答案，就是先减去这些点的总贡献，再加上这些点的新贡献。这相当于是求出每个点贡献的变化量，然后求解。

对于一个在区间内的点，它的变化量是什么呢？

变化之前，是：

$$
g_i = g_{r_i} + n - r_i + 1
$$

变化之后，是：

$$
g_i = g_{r_0 + 1} + n - r_0;
$$

我们尝试得到变化量（末减初）：

$$
\begin{aligned}
\Delta
&=
(g_{r_0 + 1} + n - r_0) - (g_{r_i} + n - r_i + 1)
\\
&=
(g_{r_0 + 1} - r_0) - (g_{r_i} - r_i + 1)
\end{aligned}
$$

这个式子有点对称，我们不妨令 $h_i = g_i - i + 1$，原式化为：

$$
\Delta = h_{r_0 + 1} - h_{r_i}
$$

我们发现，后一部分就是区间和，前一部分区间内所有点相等，所以两部分在确定区间后都可以轻松用 $\log{n}$ 时间维护（这里只是在当下如此，下文找区间用到了**双指针**，所以这里也可以线性维护，详见下文【区间怎么找】、【$siz$ 怎么维护】和【贡献怎么维护】）。

考虑在左边指过来的点，我们可以发现他们的变化量，与它们最终指到的第一个处于区间内的点**相同**：

:::info[证明]
先放一张图片。

![](https://cdn.luogu.com.cn/upload/image_hosting/dcfvedgx.png)

那么根据上面的推导，对于点 $C$，有：

$$
\Delta_C = h_{r_0 + 1} - h_{r_C}
$$

再看点 $B$，这个点的变化量是多少？

列一下式子看看:

$$
\begin{aligned}
\Delta_B
&=
g_B'- g_B
\\
&=
(g_C' + n - C + 1) - (g_C + n - C + 1)
\\
&=
\Delta_C
\end{aligned}
$$

我们惊人地发现，它们的变化量相等！

再观察一下点 $A$ 呢？

$$
\begin{aligned}
\Delta_A
&=
g_A'- g_A
\\
&=
(g_B' + n - B + 1) - (g_B + n - B + 1)
\\
&=
\Delta_B
\\
&=
\Delta_C
\end{aligned}
$$

多么优美的式子！
:::

### 区间怎么找

首先，$l_0$ 和 $r_0$ 可以直接算出来（根据上面的定义）。所以，关键在于怎么删掉那部分 $r_i \ge r_0 + 1$ 的点。

考虑我们上面证明的单调性，这个最终区间的 $R$ 一定是递增的（因为 $r_0$ 在增长，相对应的，满足条件的点的分界线越来越靠右）。

所以，这里可以用一个 $R$ 的指针扫过去，结合 $L$ 可以理解为一个双指针（因为 $L$ 必定单调，由于 $L = l_0$，而 $l_0$ 的计算式单调不减）。

### $siz$ 怎么维护

我们不妨设区间外直接**或**间接指到 $i$ 的点的总数为 $siz_i$（**不包括自己**）。

那么根据区间的双指针扫的过程，我们可以在左端点 $L$ 移动之前，将 $L$ 点的 $siz_L$ 传给 $siz_{r_L}$，并且要加一（因为 $siz$ 不包含自身，所以要加上它自己的 $1$）。

为啥不记录右边点的信息？因为右边不可能指向左边吧。

### 贡献怎么维护

根据我们的结论：

> 他们的变化量，与它们最终指到的第一个处于区间内的点**相同**

就可以得到这个计算总变化量的式子，记作 $\Delta_0$：

$$
\begin{aligned}
\Delta_0
&=
\sum\limits_{i=L}^{R}\Delta_i \times (siz_i + 1)
\\
&=
\sum\limits_{i=L}^{R}
(
h_{r_0 + 1} \times (siz_i + 1)
-
h_{r_i} \times (siz_i + 1)
)
\\
&=
\sum\limits_{i=L}^{R}
h_{r_0 + 1} \times (siz_i + 1)
-
\sum\limits_{i=L}^{R}
h_{r_i} \times (siz_i + 1)
\\
&=
h_{r_0 + 1} \times
\sum\limits_{i=L}^{R}(siz_i + 1)
- 
\sum\limits_{i=L}^{R}
h_{r_i} \times (siz_i + 1)
\end{aligned}
$$

由于我们找区间做了双指针，我们可以顺便记录区间 $siz_i$ 的和。而对于每个放 $x$ 的位置，我们的 $r_0$ 是直接根据计算式算出来的（$r_0 = \min(n, i + x)$）。这些就可以维护第一个求和式。

而在双指针过程中，前面 $j$ 的 $siz_j$ 传到区间内时，可以在传完 $siz_j$ 后，顺便对于总贡献加上 $h_{r_{r_j}} \times (siz_j + 1)$，这样就可以维护第二个求和式。

# 总结梳理

- 我们先从后往前扫一遍，解决每个点的 $g_i$ 以及初始答案 $F_0$。
- 然后我们从小到大枚举 $x$ 放在哪。
- 双指针实时维护变化的区间 $\left[ L,R \right]$。
- 维护区间同时，在 $L$ 变化的时候向 $r_L$ 传 $siz_L$ 以及更新总贡献。
- 答案就是所有答案和原答案取最小值（因为可能出现没有地方可以放 $x$）。
- 双指针能让你 $O(1)$ 查询答案，所以总时间复杂度 $O(n)$。

# AC 代码

:::success[无注释版]
```cpp
#include<bits/stdc++.h>
using namespace std;

#define tp template<typename T>
#define tpp template<typename T, typename ...T1>
#define tpvoid tp void
#define tppvoid tpp void
#define bug(x) {cout << #x":" << x << "   ";}
#define _n {putchar('\n');}
#define _b {putchar(' ');}
#define _t(x) {cout << x;}

tpvoid read(T &x) {
	x = 0;
	char c = getchar(), f = 'a';
	while(c < '0' || c > '9') {
		if(!(c ^ '-')) f = 'b';
		c = getchar();
	}
	while(c >= '0' && c <= '9') {
		x = (x << 1) + (x << 3) + (c ^ '0');
		c = getchar();
	}
	if(f ^ 'a') x = -x;
}
tppvoid read(T &x, T1 &...x1) {read(x); read(x1...);}

int n, x;
const int maxn = 1e6 + 5;
typedef long long ll;
int a[maxn];

vector<int> line[maxn];
int r[maxn];
ll g[maxn];

ll siz[maxn];
#define h(x) (g[x] - (x) + 1)
ll Solve() {
    for(int i = 1, l, r; i <= n; i ++) {
        l = max(1, i - a[i]), r = min(n, i + a[i]);
        line[l].push_back(r);
    }
    int maxR = 0;
    for(int i = 1; i <= n; i ++) {
        for(int tmp_r : line[i]) maxR = max(maxR, tmp_r);
        r[i] = maxR + 1;
    }
    r[n + 1] = n + 1;
    ll original = 0;
    for(int i = n; i; i --) {
        g[i] = g[r[i]] + n - r[i] + 1;
        original += g[i];
    }
    ll ans = original, tmp;
    ll sum_siz = 0, sum_val = 0;
    for(int i = 1, L = 1, R = 0, l_0, r_0; i <= n; i ++) {
        l_0 = max(1, i - x), r_0 = min(n, i + x);
        while(R < r_0 && r[R + 1] < r_0 + 1) {
            R ++;
            sum_val += h(r[R]) * (siz[R] + 1);
            sum_siz += siz[R] + 1;
        }
        while(R - L + 1 && L < l_0) {
            sum_val -= h(r[L]) * (siz[L] + 1);
            sum_siz -= siz[L] + 1;
            siz[r[L]] += siz[L] + 1;
            if(r[L] <= R) {
                sum_siz += siz[L] + 1;
                sum_val += h(r[r[L]]) * (siz[L] + 1);
            }
            L ++;
        }
        tmp = original + h(r_0 + 1) * sum_siz - sum_val;
        ans = min(ans, tmp);
    }
    return ans;
}

int main() {
    //freopen("azusa.in", "r", stdin);
    //freopen("azusa.out", "w", stdout);
    read(n, x);
    for(int i = 1; i <= n; i ++) read(a[i]);
    printf("%lld\n", Solve());
	return 0;
}
```
:::

:::success[带注释版]
```cpp
#include<bits/stdc++.h>
using namespace std;

#define tp template<typename T>
#define tpp template<typename T, typename ...T1>
#define tpvoid tp void
#define tppvoid tpp void
#define bug(x) {cout << #x":" << x << "   ";}
#define _n {putchar('\n');}
#define _b {putchar(' ');}
#define _t(x) {cout << x;}

tpvoid read(T &x) {
	x = 0;
	char c = getchar(), f = 'a';
	while(c < '0' || c > '9') {
		if(!(c ^ '-')) f = 'b';
		c = getchar();
	}
	while(c >= '0' && c <= '9') {
		x = (x << 1) + (x << 3) + (c ^ '0');
		c = getchar();
	}
	if(f ^ 'a') x = -x;
}
tppvoid read(T &x, T1 &...x1) {read(x); read(x1...);}

int n, x;
const int maxn = 1e6 + 5;
typedef long long ll;
int a[maxn];

vector<int> line[maxn]; // 存左端点的所有右端点
int r[maxn]; // i 往后跳到的点
ll g[maxn]; // 以 i 往后走的总贡献

ll siz[maxn]; // 实时处理的 siz
#define h(x) (g[x] - (x) + 1) // 简化代码复杂度的产物
ll Solve() {
    for(int i = 1, l, r; i <= n; i ++) {
        l = max(1, i - a[i]), r = min(n, i + a[i]);
        line[l].push_back(r);
    }
    int maxR = 0;
    for(int i = 1; i <= n; i ++) {
        for(int tmp_r : line[i]) maxR = max(maxR, tmp_r);
        r[i] = maxR + 1;
    }
    r[n + 1] = n + 1; // 减少特判的码量
    ll original = 0; // 初始答案
    for(int i = n; i; i --) {
        g[i] = g[r[i]] + n - r[i] + 1;
        original += g[i];
    }
    ll ans = original, tmp;
    ll sum_siz = 0, sum_val = 0;
    // sum_siz 是这个双指针区间 以及 指向他们的点 的 siz
    // sum_val 是这个双指针区间 以及 指向他们的点 的 总贡献（h_{r_i} * (siz_i + 1)）
    for(int i = 1, L = 1, R = 0, l_0, r_0; i <= n; i ++) {
        l_0 = max(1, i - x), r_0 = min(n, i + x);
        // 无需特判 (x < a_i)，这个会在双指针过程中自然地判断到
        while(R < r_0 && r[R + 1] < r_0 + 1) {
            R ++;
            // 计入自己
            sum_val += h(r[R]) * (siz[R] + 1);
            sum_siz += siz[R] + 1;
        }
        while(R - L + 1 && L < l_0) {
            // 先删去自己
            sum_val -= h(r[L]) * (siz[L] + 1);
            sum_siz -= siz[L] + 1;
            siz[r[L]] += siz[L] + 1; // 往后转移
            if(r[L] <= R) { // 当能挑到的点在双指针内时，得重新更新一下总贡献
                sum_siz += siz[L] + 1;
                sum_val += h(r[r[L]]) * (siz[L] + 1);
            }
            L ++;
        }
        // 算答案
        tmp = original + h(r_0 + 1) * sum_siz - sum_val;
        ans = min(ans, tmp);
    }
    return ans;
}

int main() {
    //freopen("azusa.in", "r", stdin);
    //freopen("azusa.out", "w", stdout);
    read(n, x);
    for(int i = 1; i <= n; i ++) read(a[i]);
    printf("%lld\n", Solve());
	return 0;
}
```
:::
