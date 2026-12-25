没事闲的写个题解。

我们记 $P(u,v)$ 为 $u$ 到 $v$ 的路径，$dis(u,v)$ 为 $u$ 到 $v$ 的距离。

首先由一个经典结论是：若两棵树的直径分别为 $P(x_1,y_1)$ 和 $P(x_2,y_2)$，那么如果我们通过一条边将两棵树连接起来，得到的新树的一定存在一条直径 $P(x_3,y_3)$ 使得 $x_3,y_3\in \{x_1,y_1,x_2,y_2\}$。

证明也是简单的。先设新加的边是 $(u,v)$，考虑新树的每一条路径，如果不过新加的边那么一定没有 $P(x_1,y_1),P(x_2,y_2)$ 之一优，如果过新加的边的话我们考虑到 $u,v$ 最远的点也都是 $x_1,y_1,x_2,y_2$ 之一，所以此时也有 $x_3,y_3\in\{x_1,y_1,x_2,y_2\}$。

于是我们考虑枚举断边，不妨设此时两棵断开的树直径长度分别为 $x,y$。那么如果想让最终直径最短，我们就应该把两边直径的重点串起来，此时答案是 $\max\{x,y,\lceil\frac x 2\rceil+\lceil\frac y 2\rceil+1\}$。如果想让最终直径最短那么就直接把两边的直径串起来，这样答案就是 $x+y$。

于是我们只需要求出每一棵子树以及子树补的直径即可。

子树是容易的，我们对于每一棵子树维护他的直径是什么，因为直接合并两个联通块就是 $O(1)$ 的（如果倍增求 lca），所以转移的时候直接合并即可。

然后子树补也不难，直接上一个换根 dp，由于直径信息显然有结合律，所以每次预处理前缀后缀即可。

这样就做完了，复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,d[N],fa[N];
int lg[N],f[20][N];
vector<int> edge[N];
void init(int u,int f)
{
    fa[u]=f,d[u]=d[f]+1;
    for(int v:edge[u])
    if(v^f)init(v,u);
}int lca(int x,int y)
{
    if(d[x]<d[y])swap(x,y);
    for(int i=lg[d[x]-d[y]];i>=0;i--)
    if(d[x]-d[y]>=(1<<i))x=f[i][x];
    if(x==y)return x;
    for(int i=lg[d[x]];i>=0;i--)
    if(f[i][x]^f[i][y])
    x=f[i][x],y=f[i][y];
    return fa[x];
}int dis(int x,int y)
{return d[x]+d[y]-2*d[lca(x,y)];}
int gt(int x,int y)
{
    if(d[x]<d[y])swap(x,y);
    int k=dis(x,y)/2;
    for(int i=lg[k];i>=0;i--)
    if((k>>i)&1)x=f[i][x];
    return x;
}using Node=array<int,2>;
Node g[N],h[N];
Node mg(Node x,Node y)
{
    int a[4]={x[0],x[1],y[0],y[1]};
    int u=0,v=0,d=-1;
    for(int i=0;i<4;i++)
    for(int j=0;j<i;j++)
    {
        int c=dis(a[i],a[j]);
        if(c>d)u=a[i],v=a[j],d=c;
    }return {u,v};
}
void dfs1(int u,int f)
{
    g[u]={u,u};
    for(int v:edge[u])
    {
        if(v==f)continue;
        dfs1(v,u),g[u]=mg(g[u],g[v]);
    }
}void dfs2(int u,int f)
{
    vector<int> vc;
    vector<Node> pr,sf;
    for(int v:edge[u])
    {
        if(v==f)continue;
        vc.push_back(v);
    }if(vc.empty())return;
    pr.resize(vc.size());
    sf.resize(vc.size());
    const int m=vc.size();
    pr[0]=g[vc[0]];
    for(int i=1;i<m;i++)
    pr[i]=mg(pr[i-1],g[vc[i]]);
    sf[m-1]=g[vc[m-1]];
    for(int i=m-2;i>=0;i--)
    sf[i]=mg(sf[i+1],g[vc[i]]);
    for(int i=0;i<m;i++)
    {
        int v=vc[i];h[v]=mg(h[u],{u,u});
        if(i-1>=0)h[v]=mg(h[v],pr[i-1]);
        if(i+1<m)h[v]=mg(h[v],sf[i+1]);
    }for(int v:vc)dfs2(v,u);
}
int main()
{
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n;for(int i=2;i<=n;i++)
    {
        int x,y;cin>>x>>y;
        edge[x].push_back(y);
        edge[y].push_back(x);
    }init(1,0);for(int i=1;i<=n;i++)
    lg[i]=lg[i>>1]+1,f[0][i]=fa[i];
    for(int i=1;i<=lg[n];i++)
    for(int j=1;j<=n;j++)
    f[i][j]=f[i-1][f[i-1][j]];
    dfs1(1,0);h[1]={1,1};dfs2(1,0);
    int mx=0,mn=1e9+7;
    int ax,bx,cx,dx;
    int ay,by,cy,dy;
    for(int i=2;i<=n;i++)
    {
        int x=dis(g[i][0],g[i][1]);
        int y=dis(h[i][0],h[i][1]);
        if(x+y+1>mx)
        {
            mx=x+y+1;
            ax=i,bx=fa[i];
            cx=g[i][0],dx=h[i][0];
        }if(max({x,y,(x+1)/2+(y+1)/2+1})<mn)
        {
            mn=max({x,y,(x+1)/2+(y+1)/2+1});
            ay=i,by=fa[i];
            cy=gt(g[i][0],g[i][1]);
            dy=gt(h[i][0],h[i][1]);
        }
    }cout<<mn<<' '<<ay<<' '<<by<<' '<<cy<<' '<<dy<<'\n';
    cout<<mx<<' '<<ax<<' '<<bx<<' '<<cx<<' '<<dx<<'\n';
    return 0;
}

```
