首先考虑一种比较暴力的做法。如果一个警报器能传到另一个警报器，就在这两个警报器之间连一条有向边。所以最后答案就是入度为 $0$ 的点数。

然后不难发现大部分枚举都是没有必要的，所以不妨考虑点分树优化建图。

具体的，考虑枚举点分树上的每一个点，然后对于一个点，我们直接枚举其在点分树上的子树，按照据这个点的距离排序后，对每个点建一个虚点。然后先让每一个虚点向其前一个虚点连边，边权为两个点的距离差。最后建图的时候直接从这个点向其在点分树上的祖先跳，然后二分找出可以到达的最远前缀，建边即可。

问题是同一棵子树的点之间怎么办。实际上这里是不需要处理的，因为只要有一条边能到即可。多余的边不会影响正确性。

最后注意把无入度的虚点删去之后统计答案。时空复杂度都是 $O(n\log n)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=1e6+5;
int d[N];
vector<pair<int,int> >gra[N],vec[N];
vector<int>num[N];
int lg[N],dfn[N],dtot,st[N][25];
long long dis[N];
int tot;
int sze[N],maxn[N],rt;
bool vis[N];
int head[N<<4],to[N<<4],nxt[N<<4],etot;
int nd[N],nf[N];
int ddfn[N<<4],ddtot,low[N<<4],sta[N<<4],top;
bool vvis[N<<4],S[N<<4];
int sscc,bl[N<<4];
void add(int u,int v)
{
    to[++etot]=v;
    nxt[etot]=head[u];
    head[u]=etot;
}
void dfs(int u,int fa)
{
    st[dfn[u]=++dtot][0]=fa;
    for(auto x:gra[u])
    {
        int v=x.first,w=x.second;
        if(v==fa) continue;
        dis[v]=dis[u]+w;
        dfs(v,u);
    }
}
int get(int u,int v){return dfn[u]<dfn[v]?u:v;}
int get_lca(int u,int v)
{
    if(u==v) return u;
    u=dfn[u],v=dfn[v];
    if(u>v) swap(u,v);
    u++;
    int len=lg[v-u+1];
    return get(st[u][len],st[v-(1<<len)+1][len]);
}
int get_dis(int u,int v){return min(dis[u]+dis[v]-2*dis[get_lca(u,v)],(long long)1e9+1ll);}
void get_rt(int u,int fa,int tot)
{
    sze[u]=1;
    maxn[u]=0;
    for(auto x:gra[u])
    {
        int v=x.first;
        if(v==fa||vis[v]) continue;
        get_rt(v,u,tot);
        sze[u]+=sze[v];
        maxn[u]=max(maxn[u],sze[v]);
    }
    maxn[u]=max(maxn[u],tot-sze[u]);
    if(maxn[u]<maxn[rt]) rt=u;
}
void build(int u,int tot)
{
    vis[u]=1;
    vec[u].emplace_back(0,u);
    for(auto x:gra[u])
    {
        int v=x.first,w=x.second;
        if(vis[v]) continue;
        int ntot=(sze[v]<sze[u]?sze[v]:tot-sze[u]);
        rt=0;
        get_rt(v,u,ntot);
        nf[rt]=u;
        nd[rt]=nd[u]+1;
        int ts=rt;
        build(rt,ntot);
        for(auto x:vec[ts]) vec[u].emplace_back(get_dis(x.second,u),x.second);
    }
    sort(vec[u].begin(),vec[u].end());
    num[u].resize(vec[u].size());
    for(int i=0;i<tot;i++) num[u][i]=++(::tot);
    for(int i=0;i<tot;i++) add(num[u][i],vec[u][i].second);
    for(int i=1;i<tot;i++) add(num[u][i],num[u][i-1]);
}
void tarjan(int u)
{
    ddfn[u]=low[u]=++ddtot;
    sta[++top]=u;
    vvis[u]=1;
    for(int i=head[u];i;i=nxt[i])
    {
        int v=to[i];
        if(!ddfn[v])
        {
            tarjan(v);
            low[u]=min(low[u],low[v]);
        }
        else if(vvis[v]) low[u]=min(low[u],ddfn[v]);
    }
    if(ddfn[u]==low[u])
    {
        sscc++;
        do
        {
            int u=sta[top];
            vvis[u]=0;
            bl[u]=sscc;
        }while(sta[top--]!=u);
    }
}
void ddfs(int u)
{
    vvis[u]=1;
    for(int i=head[u];i;i=nxt[i])
    {
        int v=to[i];
        S[bl[v]]|=(bl[v]!=bl[u]);
        if(!vvis[v]) ddfs(v);
    }
}
signed main(){
#if __MY_TEST__
    freopen("warning.in","r",stdin);
    freopen("warning.out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int n=read();
    for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
    for(int i=1;i<=n;i++) d[i]=read();
    for(int i=1;i<n;i++)
    {
        int u=read(),v=read(),w=read();
        gra[u].emplace_back(v,w);
        gra[v].emplace_back(u,w);
    }
    dfs(1,0);
    for(int j=1;j<=20;j++) for(int i=1;i+(1<<j)-1<=n;i++) st[i][j]=get(st[i][j-1],st[i+(1<<(j-1))][j-1]);
    tot=n;
    maxn[0]=1e9;
    rt=0;
    get_rt(1,0,n);
    build(rt,n);
    for(int i=1;i<=n;i++)
    {
        int ts=i;
        while(ts)
        {
            int pos=lower_bound(vec[ts].begin(),vec[ts].end(),make_pair(d[i]-get_dis(i,ts)+1,-1))-vec[ts].begin();
            if(pos) add(i,num[ts][pos-1]);
            ts=nf[ts];
        }
    }
    for(int i=1;i<=tot;i++) if(!ddfn[i]) tarjan(i);
    int ans=0;
//    for(int i=1;i<=tot;i++) for(int j=head[i];j;j=nxt[j]) if(bl[i]!=bl[to[j]]) S[bl[to[j]]]=1;
    for(int i=1;i<=n;i++) if(!vvis[i]) ddfs(i);
    for(int i=1;i<=n;i++) ans+=!S[bl[i]],S[bl[i]]=1;
    cout<<ans<<'\n';
}
```
