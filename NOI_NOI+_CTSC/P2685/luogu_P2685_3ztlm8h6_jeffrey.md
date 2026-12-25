[题目传送门](https://www.luogu.com.cn/problem/P2685)

这道题其实就是求删边完的最短路。

我们将 $1$ 到 $n$ 的最短路比拟为一条线段树。![](https://cdn.luogu.com.cn/upload/image_hosting/ihxa0p0t.png)

那么只有 $1$ 到 $n$ 的最短路上的边删掉才会对答案产生影响。我们假设删了 $(u,v,w)$ 这条边，那么就要走一条最短路以外的点，设为 $(x,y,z)$。![](https://cdn.luogu.com.cn/upload/image_hosting/ik1w68iv.png)

这个图中的 $p$ 和 $q$ 为与最短路最大覆盖的边数所对应的点，这不就是一个最短路树吗？不会的可以看一下[这个视频](https://www.bilibili.com/video/BV11ohDeREJb/?spm_id_from=333.999.0.0\&vd_source=f6d8113d63d465fb52921da524d843ac)。

那么可以得知 $p$ 为以 $1$ 为根的最短路树中 $x$ 和 $n$ 的 最近公共最先吗？$q$ 同理，就不描述了。

这样我们可以发现，$p$ 到 $q$ 中间每一条边被删了都可以走 $(x,y,z)$ 这条边从 $1$ 到 $n$，这相当于将这中间的所有边都会产生贡献，贡献应为 $dis_{1,x}+z+dis_{y,n}$，贡献是做 $\min$ 运算。

这不一眼线段树吗？但这还有一个更好写的做法，可以用并！查！集！
我们可以这样做，我们设并查集元素的父亲的定义为他所在的连续的已经被修改的最后一个元素的下一个元素，可以理解为，修改 $x$ 时，不修改 $x$，而是修改他右边第一个没被修改的地方。而我们可以发现这样修改，每个数只会被修改一次，我们只要按贡献从小到大排序即可求出。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e6+10;
ll n,m;
ll head[N],nxt[N],to[N],w[N],tot=1,id[N];
ll dis1[N],disn[N];
ll dl[N],dr[N],cn;
ll v[N],vis[N],a[N],p=0,d[N];
void add(ll x,ll y,ll z)
{
    nxt[++tot]=head[x];
    head[x]=tot;
    to[tot]=y;
    w[tot]=z;
}
struct st
{
    ll x,d;
    friend bool operator<(st a,st b)
    {
        return b.d<a.d;
    }
};
struct tree
{
    ll x,l,r;
}t[N];
ll cnt=0;
bool cmp(tree a,tree b)
{
    return a.x<b.x;
}
priority_queue<st> q;
queue<ll> g;
void dijksra(ll s,ll *dis)
{
    q.push({s,0});
    memset(v,0,sizeof(v));
    while(!q.empty())
    {
        ll x=q.top().x,d=q.top().d;q.pop();
        if(v[x]) continue;
        v[x]=1;
        dis[x]=d;
        for(int i=head[x];i;i=nxt[i])
            q.push({to[i],d+w[i]});
    }
}
void bfs(ll *dl,ll *dis)
{
    for(int i=1;i<=p;i++)
    {
        g.push(a[i]);
        dl[a[i]]=a[i];//更快算lca的方法，我儿子的lca由我来推出
    }
    while(!g.empty())
    {
        ll x=g.front();g.pop();
        for(ll i=head[x];i;i=nxt[i])
        {
            ll y=to[i],z=w[i];
            if(dis[x]+z==dis[y]&&dl[y]==0)//算过了就不再算了
            {
                dl[y]=dl[x];
                g.push(y);
            }
        }
    }
}
ll f[N];
ll find(ll x)
{
    if(f[x]==x) return x;
    return f[x]=find(f[x]);//并查集
}
int main()
{
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=m;i++)
    {
        ll x,y,z;
        scanf("%lld%lld%lld",&x,&y,&z);
        add(x,y,z);
        add(y,x,z);
    }
    dijksra(1,dis1);
    dijksra(n,disn);
    
    ll x=1;
    a[++p]=1;
    //求出最短路径
    while(x!=n)
    {
        for(int i=head[x];i;i=nxt[i])
        {
            ll y=to[i],z=w[i];
            if(disn[x]==disn[y]+z)
            {
                x=y;
                a[++p]=y;
                vis[i]=vis[i^1]=1;
                break;
            }
        }
    }
    for(int i=1;i<=p;i++) id[a[i]]=i;
    bfs(dl,dis1);
    bfs(dr,disn);
    for(int i=1;i<=p+5;i++) f[i]=i;
    for(int i=2;i<=tot;i++)
    {
        if(vis[i]) continue;
        ll b=to[i],a=to[i^1];
        //答案的贡献
        if(dis1[a]<dis1[b])
        {
            t[++cn]={dis1[a]+w[i]+disn[b],id[dl[a]],id[dr[b]]-1};
            //这里要注意因为我们算的是边，而不是点，所以右端点-1
        }
    }
    sort(t+1,t+1+cn,cmp);
    ll ans=0,cnt=0;
    for(int i=1;i<=cn;i++)
    {
        ll x=find(t[i].l);
        while(x<=t[i].r&&x<=p-1)
        {
            d[x]=t[i].x;
            f[find(x)]=find(x+1);
            x=find(x+1);
        }//并查集部分
    }
    for(int i=1;i<=p-1;i++)
    {
        if(ans<d[i]) ans=d[i],cnt=1;
        else if(ans==d[i]) cnt++;
        //统计答案
    }
    if(ans==dis1[n]) cnt=m;//特判若删掉边答案不变，直接输出m
    cout<<ans<<' '<<cnt;
    return 0;
}
```
