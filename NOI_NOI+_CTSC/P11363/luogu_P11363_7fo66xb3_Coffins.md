一篇题解来记录第一道正式比赛**想**出来的紫吧。

直接跟着考场思路来讲一讲吧。

首先进行一些初步思考：某些生成树不能被生成是因为在遍历过程中你第一次遍历到某个点旁边的一条边 $e$，只能向其他这个点旁边的边连一条边。

然后就可以发现，一个点旁边的所有边在生成的树中是一条链结构，不妨称点 $u$ 旁边的链为 $L(u)$。

考虑 $k=1$ 的时候，对于一个点 $u$，在唯一关键边那一侧的边 $e_u$ 一定是 $L(u)$ 的一个端点，其它的边顺序可以随意排，于是 $k=1$ 就完成了。

然后一个很容易想到的思路是直接求每个 $L(u)$ 有多少种形态，然后直接乘起来。

然而这其实不对，因为可能存在一种 $L_0(u),L_0(v)$ 无法同时取到。

于是自然想到去做树形 dp 去解决性质问题。

不妨设 $f_u$ 表示 $u$ 子树内如果关键点在子树外可以有多少种方案数，$g_u$ 表示 $u$ 子树如果关键点在子树内有多少种方案数。

于是我写写写，然后就 WA 了。

原因也很简单，因为可能有一些方案既在 $f_u,g_u$ 中同时被取到。

于是自然想到再设一个 $h_u$ 表示既能在 $f_u$ 中算到又能在 $g_u$ 中算到的方案数。

考场在还剩 1h 的时候想到这里，按道理来讲应该能切掉。

但是出于各种原因，包括对自己做法的不自信，本身码力比较弱，因为担心又假了的紧张，以及还没有打暴力担心此题爆蛋的担忧，总之我甚至自己就觉得我的做法是错的。

然后写出来，简单 debug 又无果。

于是我更加没自信了。

最后还剩 20min 放弃了，写了 $k=1$ 跑路，因为各种原因甚至没注意到 链/菊花 等等简单部分分。

遗憾离场。

其实就是有一个地方忘记减掉算重了。

无话可说，技不如人，省选再战。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define beg begin
#define All(x) A.beg(),A.end()
#define pb(x,y) x.push_back(y)
#define fst first
#define sec second
using ull=unsigned long long;
using ll=long long;
using ld=long double;
using pii=pair<int,int>;
using vi=vector<int>;
using gi=greater<int>;
using str=string;
using bqi=priority_queue<int>;
using lqi=priority_queue<int,vi,gi>;
using qi=queue<int>;
using si=set<int>;
const int N=1e5+5;
const int p=1e9+7;
int n,k,d[N],deg[N];
vi edge[N];int X[N],Y[N];
void dfs1(int u,int f)
{
    d[u]=d[f]+1;
    for(int v:edge[u])
    if(v^f)dfs1(v,u);
}bool tg[N];
ll fc[N],f[N],g[N],h[N];
ll ksm(ll a,ll b)
{
    ll ans=1;while(b)
    {
        if(b&1)ans=ans*a%p;
        a=a*a%p,b>>=1;
    }return ans;
}
void dfs2(int u,int fa)
{
    f[u]=1,g[u]=h[u]=0;ll s=0;
    if(fa&&deg[u]==1)
    {
        if(tg[u])g[u]=h[u]=1;
        return;
    }if(deg[u]==1)
    {
        int v=edge[u][0];dfs2(v,u);
        f[u]=f[v],g[u]=g[v],h[u]=h[v];
        return;
    }for(int v:edge[u])
    {
        if(v==fa)continue;dfs2(v,u);
        f[u]=f[u]*f[v]%p;
        h[u]=(h[u]+h[v]*ksm(f[v],p-2))%p;
        g[u]=(g[u]+g[v]*ksm(f[v],p-2))%p;
    }h[u]=h[u]*f[u]%p*fc[deg[u]-2]%p;
    g[u]=g[u]*f[u]%p*fc[deg[u]-1]%p;
    for(int v:edge[u])
    {
        if(v==fa)continue;ll iv=ksm(f[v],p-2);
        g[u]=(g[u]+p-h[v]*iv%p
        *s%p*fc[deg[u]-2]%p*f[u]%p)%p;
        s=(s+h[v]*iv)%p;
    }if(tg[u]){
    ll d=0;
    for(auto v:edge[u])
    {
        if(v==fa)continue;
        d=(d+h[v]*ksm(f[v],p-2)%p
           *fc[deg[u]-2]%p*f[u])%p;
    }d=(f[u]*fc[deg[u]-1]+p-d)%p;
    g[u]=(g[u]+d)%p,h[u]=(h[u]+d)%p;
    }f[u]=f[u]*fc[deg[u]-1]%p;
}
void solve()
{
    cin>>n>>k;
    for(int i=1;i<=n;i++)
    edge[i].clear(),deg[i]=tg[i]=0;
    for(int i=1;i<n;i++)
    {
        int x,y;cin>>x>>y;
        pb(edge[x],y),pb(edge[y],x);
        deg[x]++,deg[y]++;
        X[i]=x,Y[i]=y;
    }dfs1(1,0);for(int i=1;i<=k;i++)
    {
        int id;cin>>id;
        int x=X[id],y=Y[id];
        if(d[x]<d[y])swap(x,y);
        tg[x]=1;
    }fc[0]=1;for(int i=1;i<=n;i++)
    fc[i]=fc[i-1]*i%p;dfs2(1,0);
    cout<<g[1]<<'\n';
}
int main()
{
    freopen("traverse.in","r",stdin);
    freopen("traverse.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int o,t=1;cin>>o>>t;while(t--)solve();return 0;
}

```

赛后也一度认为自己假掉了（因为没有相同思路），直到看到 Union_of_Britain 的同思路题解才重新思考，复刻一遍。

赛时因为考虑不周到所以 $f_u,g_u$ 的定义是减掉 $h_u$ 的，进一步增加了代码难度，可能也是没调出来的原因之一？总之还是菜了，希望不要再有这样的遗憾了。
