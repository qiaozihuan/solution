求进行恰 $k$ 次如下操作，$n$ 阶排列仅剩下一个元素的排列个数：将所有比任一相邻元素小的元素删去。


可以确定的一点是，留下来的一定是最大值。假设这个最大值在中间，那么我们就可以将问题划分成左右两部分，且由于最大值的限制，这两部分**相互独立**。这就成功地将原问题划分成多个子问题，考虑如何转移。粗略来说，设 $f_{i,j}$ 表示 $i$ 个元素的排列，操作 $j$ 次删完的方案数。转移式大概是形如 $f_{i,j}=\sum\limits_{u}\dbinom{i-1}{u}f_{u,p}f_{i-1-u,q}$ 的形式。

进一步思考，发现 $f_{i,j}$ 是不完全的形式：我们在实际求解中其左右端点必有其一为父区间的**全局最大值**。因此新开一个维度，$f_{i,j,1/0}$ 表示 $i$ 个元素的排列，端点处有无全局最大值，操作 $j$ 次恰好删空的方案。

- 对于 $f_{i,j,0}$，左右端点必然都不是全局最大值，我们每次是从当前的区间最大值进行转移。
	- 若 $p\not=q$，由于左右端不是全局最大值，因此在一端删空之后，被父区间的其余元素删除，故此时 $j=\max(p,q)$。
	- 若 $p=q$，则两边同时被清空。需要在基础上再一次操作，即 $j=p+1$。

- 对于 $f_{i,j,1}$，不妨设 $p$ 为全局最大值所在处删完的次数（父区间不可能有两个全局最大值）。
	- 若 $p\le q+1$，那么就会被另一侧子树的父区间内删掉，$j=q+1$。
	- 若 $p>q+1$，那么会被区间最大值删掉，$j=p$。

综上所述，我们得到了一般的转移方程：
$$f_{i,j,0}=\sum\limits_{p,q}\sum\limits_{u\in[1,i)}\dbinom{i-1}{u}f_{u,p,0}f_{i-1-u,q,0}$$
$$f_{i,j,1}=\sum\limits_{p,q}\sum\limits_{u\in[1,i)}\dbinom{i-1}{u}f_{u,p,1}f_{i-1-u,q,0}$$

我们只考虑一边的存在全局最值的情况，这是因为 $p,q$ 是对称的。

另外，每次删除的数量至少是序列的一半，即最多 $\log n$ 次就能删完。直接枚举的复杂度是 $\mathcal O(n^2\log^2n)$，前缀和优化后可以做到 $\mathcal O(n^2\log n)$。

不前缀和优化就不能过吗？少取模，用 `int128`！

```cpp
#include <iostream>

#define ll long long 

using namespace std;

const int N = 1010;

int n, k, P;
__int128 f[N][20][2]; 
ll fac[N], ifac[N];

ll comb (int n, int m) {
    if (n < 0 || m < 0 || n < m) return 0;
    return fac[n] * ifac[m] % P * ifac[n - m] % P;
}

ll qpow (ll base, int k) {
    ll ret = 1;
    while (k) {
        if (k & 1) ret = ret * base % P;
        base = base * base % P;
        k >>= 1;
    }
    return ret;
}

void prework () {
    int up = 1000; fac[0] = 1; for (int i = 1; i <= up; i ++) fac[i] = fac[i - 1] * i % P;
    ifac[up] = qpow (fac[up], P - 2); for (int i = up - 1; ~i; i --) ifac[i] = ifac[i + 1] * (i + 1) % P;
}

void add (ll& x, ll ad) {
    x += ad;
    if (x >= P) x -= P;
}

int main (void) {

    scanf ("%d%d%d", &n, &k, &P); prework ();
    if (k > 10) return puts ("0"), 0;

    f[0][0][0] = f[0][0][1] = 1;
    for (int i = 1; i < n; i ++) {
        for (int u = 0; u < i; u ++)
            for (int p = 0; p <= k; p ++)
                for (int q = 0; q <= k; q ++) {
                    int j = (p == q) ? p + 1 : max (p, q);
                    f[i][j][0] += f[u][p][0] * f[i - 1 - u][q][0] * comb (i - 1, u);
                    j = max (p, q + 1);
                    f[i][j][1] += f[u][p][1] * f[i - 1 - u][q][0] * comb (i - 1, u);
                }
        for (int j = 0; j <= k; j ++)
            f[i][j][0] %= P,
            f[i][j][1] %= P;
    }
    ll ans = 0;
    for (int i = 0; i < n; i ++) for (int p = 0; p <= k; p ++) for (int q = 0; q <= k; q ++)
        if (max (p, q) == k) add (ans, f[i][p][1] * f[n - i - 1][q][1] % P * comb (n - 1, i) % P);
    printf ("%lld\n", ans);

    return 0;
}
```
