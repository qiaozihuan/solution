加深了我对矩阵快速幂加速 DP 的理解。按步推进，不是很难想。

首先列出 $f(i)$ 的状态转移方程：
$$
f(i)=\sum_{j=1}^m f(i-j)
$$
因为 $m$ 很小，因此上式很容易使用矩阵快速幂优化。设这个矩阵为 $F$，初始向量为 $V$。则 $f(i)$ 可以表示成 $V F^i$。

由上可得 $f(i+j)$ 可以表示成 $V F^{i+j}=V F^i F^j$。

考虑如何统计答案。看到题目中的“数字分段”，容易想到一个朴素的 DP：设 $G(i)$ 表示考虑了数字串的 $1\sim i$ 个字符，所有 $f$ 的矩阵表示之和。因为矩阵乘法具有分配律，因此，和的积就是积的和，符合题中所求。

转移前预处理数字串 $[l,r]$ 区间的 $f$ 的矩阵表示 $F(l,r)$。

$F(l,r)$ 的转移：已知 $F(l,r-1)$ 形如 $F^x$，则 $F(l,r)$ 形如 $F^{10x+y}=(F^{x})^{10}F^y$。

下面的转移很经典：
$$
G(i)=\sum_{j=1}^i G(j-1)F(j,i)
$$

最终的答案，只需求得 $V G(n)$ 即可。

```cpp
// P3176 [HAOI2015] 数字串拆分
#include <cstdio>
#include <iostream>
#include <cstring>
#define ll long long
#define rep(i, s, t) for(int i=s; i<=t; ++i)
#define debug(x) cerr<<#x<<":"<<x<<endl;
const int N=505, mod=998244353;
using namespace std;

char s[N]; int n, m;
struct mat
{
    ll a[6][6];
    mat() {rep(i, 1, m) rep(j, 1, m) a[i][j]=0;}
    void E() {rep(i, 1, m) a[i][i]=1;}
    ll *operator [](int i) {return a[i];}
} a, ori, pw[10], f[N][N], g[N];
mat operator *(mat a, mat b)
{
    mat c;
    rep(i, 1, m) rep(j, 1, m) rep(k, 1, m)
        c[i][j]=(c[i][j]+a[i][k]*b[k][j]%mod)%mod;
    return c;
}
mat operator +(mat a, mat b)
{
    rep(i, 1, m) rep(j, 1, m) a[i][j]=(a[i][j]+b[i][j])%mod;
    return a;
}
mat qp(mat a, ll k)
{
    mat res; res.E();
    for(; k; k>>=1, a=a*a) if(k&1) res=res*a;
    return res;
}

int main()
{
#ifdef Jerrywang
    freopen("in.txt", "r", stdin);
#endif
    scanf("%s%d", s+1, &m); n=strlen(s+1);
    rep(i, 1, m)
    {
        if(i<m) a[i+1][i]=1;
        a[i][m]=1;
    }
    pw[0].E();
    rep(i, 1, 9) pw[i]=pw[i-1]*a;
    rep(l, 1, n)
    {
        f[l][l]=pw[s[l]-'0'];
        rep(r, l+1, n)
        {
            f[l][r]=qp(f[l][r-1], 10)*pw[s[r]-'0'];
        }
    }
    g[0].E();
    rep(i, 1, n)
    {
        rep(j, 1, i)
        {
            g[i]=g[i]+g[j-1]*f[j][i];
        }
    }
    mat ori; ori[1][m]=1;
    ori=ori*g[n];
    printf("%lld", ori[1][m]);

    return 0;
}
```
