### [P9020 [USACO23JAN] Mana Collection P](https://www.luogu.com.cn/problem/P9020)

正着不好求，我们考虑反着求。我们求一路上最少损失多少法力，然后用总的减去损失的就是获得的了。写成式子就是 $s \times \sum m_i-f$，其中 $f$ 表示损失的法力的最小值。

观察到，$n$ 的范围很小，因此考虑状压。令 $dp_{i}$ 表示经过的点的集合为 $i$ 的最小法力损失。因为题目规定了终点，所以一维是不够的。令 $dp_{i,j}$ 表示经过的点的集合为 $i$，最后一个到达的点是 $j$ 的最小法力损失。

接下来考虑转移。可以发现，从一个点到另一个点的过程中，之前已经经过的所有点都会以每秒 $m_i$ 的速度损失法力，因此可以写出转移方程：$dp[sta][i]=\min(dp[sta][i],dp[newsta][j]+dis[j][i] \times sum[newsta])$。其中 $sum_{i}$ 表示点集 $i$ 中的所有点的 $m$ 之和。

回到最开始的那个式子，可以发现，这就是一个关于 $s$ 的一次函数，因此直接用李超树就可以了。

code
```
#include <bits/stdc++.h>
using namespace std;
const int N=20,M=5e6+10;
typedef long long ll;
int n,m,tot,q;
int a[N],rt[N];
ll dis[N][N];
ll sum[1<<N];
ll dp[1<<N][N];
struct Function{
    ll k,b;
    ll operator() (const ll &x) const
    {
        return k*x+b;
    }
};
struct Tree{
    int l,r;
    Function f;
}tr[M];
void modify(int &p,int l,int r,Function h)
{
    if (!p)
    {
        p=++tot;
        tr[p].f=h;
        return;
    }
    if (l==r)
    {
        if (h(l)>tr[p].f(l)) tr[p].f=h;
        return;
    }
    int mid=l+r>>1;
    if (h(mid)>tr[p].f(mid)) swap(h,tr[p].f);
    if (h(l)>=tr[p].f(l)) modify(tr[p].l,l,mid,h);
    if (h(r)>=tr[p].f(r)) modify(tr[p].r,mid+1,r,h);
}
ll query(int p,int l,int r,int x)
{
    if (!p) return 0;
    int mid=l+r>>1;
    ll res=tr[p].f(x);
    if (x<=mid) res=max(res,query(tr[p].l,l,mid,x));
    else res=max(res,query(tr[p].r,mid+1,r,x));
    return res;
}
int main()
{
    scanf("%d%d",&n,&m);
    for (int i=1;i<=n;++i) scanf("%d",&a[i]);
    for (int i=1;i<=n;++i)
    {
        for (int j=1;j<=n;++j)
        {
            if (i^j) dis[i][j]=1e18;
        }
    }
    for (int i=1;i<=m;++i)
    {
        int u,v,w;
        scanf("%d%d%d",&u,&v,&w);
        dis[u][v]=w;
    }
    for (int k=1;k<=n;++k)
    {
        for (int i=1;i<=n;++i)
        {
            for (int j=1;j<=n;++j)
            {
                dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
            }
        }
    }
    for (int sta=0;sta<(1<<n);++sta)
    {
        for (int i=1;i<=n;++i)
        {
            dp[sta][i]=1e18;
        }
    }
    for (int sta=1;sta<(1<<n);++sta)
    {
        for (int i=1;i<=n;++i)
        {
            if (!(sta&(1<<i-1))) continue;
            sum[sta]+=a[i];
            int newsta=sta^(1<<i-1);
            if (!newsta)
            {
                dp[sta][i]=0;
                break;
            }
            for (int j=1;j<=n;++j)
            {
                if (!(newsta&(1<<j-1))) continue;
                if (dis[j][i]==1e18) continue;
                dp[sta][i]=min(dp[sta][i],dp[newsta][j]+dis[j][i]*sum[newsta]);
            }
        }
    }
    for (int sta=1;sta<(1<<n);++sta)
    {
        for (int i=1;i<=n;++i)
        {
            if (!(sta&(1<<i-1))) continue;
            if (dp[sta][i]<1e18) modify(rt[i],1,1e9,{sum[sta],-dp[sta][i]});
        }
    }
    scanf("%d",&q);
    while (q--)
    {
        int s,e;
        scanf("%d%d",&s,&e);
        printf("%lld\n",query(rt[e],1,1e9,s));
    }
    return 0;
}
```
