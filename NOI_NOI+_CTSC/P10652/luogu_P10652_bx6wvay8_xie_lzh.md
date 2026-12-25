#### 题意简述

给你一个带权有向图，图上有一些铁路，你可以走一条铁路上的边，或者从当前站点换乘同样经过该站的另一条铁路。要求在使从起点到终点最短路最小的前提下，所有在同一条铁路上行进的连续段长度的平方和最大。


容易发现可以先跑最短路，求得原图的最短路图，只有在最短路图上的边可能有贡献，所以现在我们只需要使得平方和最大。

故所有原本的铁路可能在最短路图上被拆分为了若干个连续段。我们可以发现位于同一铁路上不同连续段的两点不能产生贡献。

所以我们可以重新划分铁路，将每条铁路的不同连续段视作一条独立的铁路，则我们只会在铁路内部转移。


设 $f_x$ 表示最大平方和，转移可以由所有和 $x$ 在同一条新划分铁路上的距离终点比自己更近的点转移。按到终点距离从小到大地枚举点转移即可。这样直接做是 $\Theta(n^2)$ 的。

考虑决策单调性，我们发现平方和这种贡献方式有着反向的决策单调性，即随着距离的增大，本来比较靠近终点的点有更优秀的贡献，即包含大于相交。我们可以用二分栈维护决策点贡献的区间，具体而言，每条铁路开个栈直接维护就行。这样做是 $\Theta(n\log n)$ 的。

这里插一句，有人认为包含大于相交这种不能叫做决策单调性，因为这个的决策点确实是不单调的。但是个人认为他们具有相似的性质，将其称为反向决策单调性更便于理解。

既然都能决策单调性了，那我们可以想想，能不能再优化一点呢？

考虑斜率优化。

定义 $dis_i$ 表示从起点到 $i$ 的距离。

对于在同一新划分铁路上的两点 $i$ $j$，当他们要贡献到 $k$ 时。我们钦定 $i$ 更优秀，则可以列出如下式子。

$$f_i +(dis_i-dis_k)^2>f_j+(dis_j-dis_i)^2$$

$$f_i +{dis_i}^2-2dis_idis_k>f_j+{dis_j}^2-2dis_jdis_k$$

$$\frac{(f_i+{dis_i}^2)-(f_j+{dis_j}^2)}{dis_i-dis_j}>2dis_k$$

由于我们的枚举顺序使得 $dis_k$ 单调不升，所以直接有单调栈维护以下即可。

复杂度 $\Theta(n+sum)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
#define pii pair<int,int>
int n,m,k[N],dis[N],tot,hd[N],id[N];
#define ll long long 
ll f[N];
bool vis[N],visl[N];
vector<int> vec[N],vl[N],bel[N];
vector<pii> pre[N];
int head[N],to[N],nxt[N],val[N],cnt;
void add(int u,int v,int w) { to[++cnt]=v; nxt[cnt]=head[u]; head[u]=cnt; val[cnt]=w; }
double calc(int x,int y) { return 1.0*(f[x]+1.0*dis[x]*dis[x]-f[y]-1.0*dis[y]*dis[y])/2.0/(dis[x]-dis[y]); }
void dij()
{
    priority_queue<pii,vector<pii>,greater<pii>> q;
    q.push({0,1}); memset(dis,0x3f,sizeof dis); dis[1]=0;
    while(!q.empty())
    {
        int u=q.top().second; q.pop();
        if(vis[u]) continue; vis[u]=1;
        for(int i=head[u];i;i=nxt[i])
        {
            int v=to[i],w=val[i];
            if(dis[v]<dis[u]+w) continue;
            if(dis[v]==dis[u]+w) pre[v].push_back({u,i});
            else
            {
                // while(pre[v].size()) visl[pre[v].back()]=1,pre[v].pop_back();
                pre[v].clear(); pre[v].push_back({u,i});
                dis[v]=dis[u]+w; q.push({dis[v],v});
            }
        }
    }
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=m;i++)
    {
        cin>>k[i]; int x,y,w;cin>>x; vec[i].push_back(x);
        for(int j=1;j<=k[i];j++)
        {
            cin>>w>>y,add(x,y,w),vl[i].push_back(cnt);
            x=y; vec[i].push_back(x);
        }
    }
    dij(); memset(vis,0,sizeof vis); memset(visl,1,sizeof visl);
    queue<int> q; q.push(n); vis[n]=1;
    while(!q.empty())
    {
        int u=q.front(); q.pop();
        for(auto [v,i]:pre[u])
        {
            visl[i]=0;
            if(!vis[v]) q.push(v),vis[v]=1;
        }
    }
    for(int i=1;i<=m;i++)
    {
        for(int j=0;j<vl[i].size();j++)
        {
            if(!visl[vl[i][j]])
            {
                if(j==0||visl[vl[i][j-1]])
                    ++tot,bel[vec[i][j]].push_back(tot);
                bel[vec[i][j+1]].push_back(tot);
            }
        }
        vec[i].clear();
    }
    iota(id+1,id+1+n,1); sort(id+1,id+1+n,[](int x,int y){return dis[x]>dis[y];});
    for(int i=1;i<=n;i++)
    {
        int x=id[i];
        f[x]=0;
        for(int p:bel[x])
        {
            if(vec[p].empty()) continue;
            while(vec[p].size()>1&&calc(vec[p][vec[p].size()-2],vec[p].back())>dis[x])
                vec[p].pop_back();
            int j=vec[p].back();
            f[x]=max(f[x],f[j]+1ll*(dis[j]-dis[x])*(dis[j]-dis[x]));
        }
        for(int p:bel[x])
        {
            while(vec[p].size()>1&&calc(vec[p][vec[p].size()-2],vec[p].back())>calc(vec[p].back(),x))
                vec[p].pop_back();
            vec[p].push_back(x);
        }
    }
    cout<<dis[n]<<' ';
    cout<<f[1]<<'\n';
}
```
