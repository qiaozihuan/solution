点分树板子，但是我写了 3h。

首先题目相当于给出一棵树和 $k$ 个点。要求以最短的路径遍历所有给出的点，并将路径上的点放进一个集合 $S$。

显然给出 $S$ 为所有给出的点到根的路径的并集，因为从这些点中任意删除一个都会使集合 $S$ 变得不符合条件。

然后这样就解决了第一问（查询 $S$ 的大小），对于所有点顺着父节点一直往上跳，将经过的点打上标记，如果跳到了有标记的点，则直接结束即可，因为更上层的点一定也已经被标记过了。

下面着重解释第二问的做法：

首先这是点分树的经典问题（如果不会点分树，可以先做一下 P6329）。

首先最直接的想法是对于每个点，开若干棵动态开点权值线段树，分别维护点分树上这个点子树中这个到这个点各个距离的点的 $p$ 值的出现次数。然后查询时对于询问 $x,d,r$ 将点分树上 $x$ 到根
的路径上的点（设为 $v$）将 $rt_{v,d-dist(x,v)}$（定义 $rt_{u,d}$ 为距离 $u$ 距离为 $d$ 的点组成的线段树的根） 放入一个vector，然后直接查询静态第 $k$ 大的方法计算即可。

但是上面的思路是错误的：
![](https://cdn.luogu.com.cn/upload/image_hosting/7zg91vu6.png)

假设上图所示是点分树的一部分，那么在上面的方法中黄色子树的贡献会被重复计算。因此对于每个点，需要再开一些权值线段树维护该节点的子树到该节点的父亲距离为 $d$ 的节点，然后查询时在减去这些权值线段树的贡献即可。

上代码：

```cpp
#include <algorithm>
#include <iostream>
#include <utility>
#include <cstring>
#include <vector>
#include <string>
#include <queue>
#include <cmath>
#include <map>
#include <set>

using namespace std;

typedef pair<int,int> pii;

const int N=1e5+10,M=6e7+10;
int n,k,q,siz[N],mx[N],rt,a[N],p[N],fa[N],id[N];
int sum[M],lc[M],rc[M],tot;
bool vis[N],vis2[N];
vector<int> g[N];


void dfs_fa(int u,int father)
{
    fa[u]=father;
    for(int v:g[u])
    {
        if(v==father) continue;
        dfs_fa(v,u);
    }
}

struct Seg
{
    int root;
    Seg(){root=0;}
    void modify(int &u,int l,int r,int p,int c)
    {
        if(!u) u=++tot;
        sum[u]+=c;
        if(l==r) return;
        int mid=l+r>>1;
        if(p<=mid) modify(lc[u],l,mid,p,c);
        else modify(rc[u],mid+1,r,p,c);
    }
    void add(int P,int c)
    {
        modify(root,0,n+1,P,c);
    }
};

int query(vector<pii> &roots,int l,int r,int rk)
{
    if(l==r) return l;
    int Size=0;
    for(pii p:roots) Size+=p.second*sum[lc[p.first]];
    int mid=l+r>>1;
    if(Size>=rk)
    {
        for(pii &p:roots) p.first=lc[p.first];
        return query(roots,l,mid,rk);
    }
    else
    {
        for(pii &p:roots) p.first=rc[p.first];
        return query(roots,mid+1,r,rk-Size);
    }
}

vector<Seg> tr1[N],tr2[N];
vector<int> an[N],dis[N];

void getrt(int u,int father,int S)
{
    siz[u]=1;mx[u]=0;
    for(int v:g[u])
    {
        if(v==father||vis2[v]) continue;
        getrt(v,u,S);
        siz[u]+=siz[v];
        mx[u]=max(mx[u],siz[v]);
    }
    mx[u]=max(mx[u],S-siz[u]);
    if(rt==-1||mx[u]<mx[rt]) rt=u;
}

void getdis(int u,int father,int dep)
{
    dis[u].push_back(dep);
    an[u].push_back(rt);
    siz[u]=1;
    for(int v:g[u])
    {
        if(v==father||vis2[v]) continue;
        getdis(v,u,dep+1);
        siz[u]+=siz[v];
    }
}

void solve(int u,int S)
{
    rt=-1;
    getrt(u,-1,S);
    vis2[rt]=1;
    getdis(rt,-1,0);
    tr1[rt].resize(mx[rt]+1);
    tr2[rt].resize(S+1);
    for(int v:g[rt])
    {
        if(vis2[v]) continue;
        solve(v,siz[v]);
    }
}

void update(int u,int P)
{
    for(int i=0;i<an[u].size();i++)
    {
        int d=dis[u][i],anc=an[u][i],son=i>0?an[u][i-1]:-1;                                                          
        tr1[anc][d].add(P,1); 
        if(son!=-1) tr2[son][d].add(P,1);
    }
}

void getv(int u,int d,vector<pii> &vv)
{
    for(int i=0;i<an[u].size();i++)
    {
        int dd=dis[u][i],anc=an[u][i],son=i>0?an[u][i-1]:-1;
        if(d-dd>=0)
        {
            if(d-dd<tr1[anc].size()) vv.push_back({tr1[anc][d-dd].root,1});
            if(son!=-1&&(d-dd<tr2[son].size())) vv.push_back({tr2[son][d-dd].root,-1});
        }
    }
}

int Query(int u,int d,int r)
{
    vector<pii> vv;
    getv(u,d,vv);
    return query(vv,0,n+1,r);
}

signed main()
{
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>k>>q;
    for(int i=0;i<=n;i++) cin>>p[i];
    vector<int> v;
    for(int i=0;i<=n;i++) v.push_back(p[i]);
    sort(v.begin(),v.end());
    for(int i=0;i<=n;i++) p[i]=lower_bound(v.begin(),v.end(),p[i])-v.begin(),id[p[i]]=i;
    for(int i=1;i<=k;i++) cin>>a[i];
    for(int i=1;i<=n;i++)
    {
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs_fa(n,-1);
    for(int i=1;i<=k;i++)
    {
        int u=a[i];
        while(u!=-1&&!vis[u])
        {
            vis[u]=1;
            u=fa[u];
        }
    }
    int cnt=0;
    for(int i=0;i<=n;i++) cnt+=(vis[i]==true);
    solve(0,n+1);
    for(int u=0;u<=n;u++) 
    {
        reverse(an[u].begin(),an[u].end());
        reverse(dis[u].begin(),dis[u].end());
    }
    for(int i=0;i<=n;i++) update(i,p[i]);
    while(q--)
    {
        int opt;
        cin>>opt;
        if(opt==1) cout<<cnt<<"\n";
        else 
        {
            int x,d,r;
            cin>>x>>d>>r;
            cout<<id[Query(x,d,r)]<<"\n";
        }
    }
    return 0;
}

```

注意事项：
1、线段树点数要开到 $6\times 10^7$。
2、一定不要忘记 $0$ 号点。
