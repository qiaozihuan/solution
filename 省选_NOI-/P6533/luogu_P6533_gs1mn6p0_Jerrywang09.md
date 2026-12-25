比较简单的线段树优化 DP。本文中用 $m$ 表示原题中的 $c$。

看到熟悉的“单点修改”，想到线段树。线段树中的每个结点存储 $f$，$f(i)$ 其中 $i<m$ 表示区间内恰好 $i$ 人购买彩色画的方案数，$f(m)$ 表示区间内 $\ge m$ 人购买彩色画的方案数。也就是说，最终要求的答案就是 `t[1].f[m]`（C++ 代码），即根节点（区间 $1\sim n$）$\ge m$ 人购买彩色画的方案数。

剩下的也就是一个 `pushup` 了。先清空 $f$ 数组。枚举左右区间各有 $i,j$ 人购买彩色画，依据乘法原理，有：

$$
t[p].f[i+j]+=t[lc].f[i]\times t[rc].f[j]
$$

由于特殊的状态 $f(m)$，$\ge m$ 的方案都存 $f(m)$ 里，因此要取 $\min(i+j,m)$。

```cpp
#include <bits/stdc++.h>
#define rep(i, s, t) for(int i=s; i<=t; ++i)
#define F first
#define S second
#define pii pair<int, int>
#define ll long long
#define debug(x) cout<<#x<<":"<<x<<endl;
const int N=100010, M=21, mod=10007;
using namespace std;

int n, m, a[N], b[N];
struct node
{
    int l, r, f[M];
} t[N<<2];
#define lc p<<1
#define rc p<<1|1
void up(int p)
{
    rep(i, 0, m) t[p].f[i]=0;
    rep(i, 0, m) rep(j, 0, m)
    {
        int k=min(i+j, m);
        t[p].f[k]=(t[p].f[k]+t[lc].f[i]*t[rc].f[j]%mod)%mod;
    }
}
void build(int p, int l, int r)
{
    t[p]={l, r};
    if(l==r)
    {
        t[p].f[0]=b[l]%mod, t[p].f[1]=a[l]%mod;
        return;
    }
    int m=l+r>>1;
    build(lc, l, m), build(rc, m+1, r);
    up(p);
}
void modify(int p, int i)
{
    if(t[p].l==t[p].r)
    {
        t[p].f[0]=b[i]%mod, t[p].f[1]=a[i]%mod;
        return;
    }
    int m=t[p].l+t[p].r>>1;
    if(i<=m) modify(lc, i); else modify(rc, i);
    up(p);
}

int main()
{
    scanf("%d%d", &n, &m);
    rep(i, 1, n) scanf("%d", a+i);
    rep(i, 1, n) scanf("%d", b+i);
    build(1, 1, n);
    int Q; scanf("%d", &Q);
    while(Q--)
    {
        int i; scanf("%d", &i);
        scanf("%d%d", a+i, b+i);
        modify(1, i);
        printf("%d\n", t[1].f[m]);
    }

    return 0;
}
```
