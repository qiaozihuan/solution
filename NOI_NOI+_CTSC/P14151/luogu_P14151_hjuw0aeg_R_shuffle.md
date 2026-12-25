首先吐槽一下，我一部分写成暴力，还能过，希望加强数据。

------
题目大意非常简单，就是删边最短路。所以考虑删边的影响。首先我们找出一条最短路，那么只要不在这条最短路上的边被删了就无影响。如果是这条边上的最短路被删了，那么考虑影响。

这时候会把找出的那条最短路分成两部分，我们需要一条或者更多的边把这两半连起来。所以不妨把所有到 $1$ 的最短路不经过这条边和到 $n$ 的最短路不经过这条边的点划分成两部分。显然一个点一定会属于其中的一部分。即，建出从 $1$ 出发的最短路树。

然后有了最短路树后，再把这条边断掉，这时候发现如果还能连通的话，最多只需要再连一条边就可以搞出最短路，这个由最短路树的性质来说是自然的。

所以考虑用所有不在最短路树上的边更新树上的边删去的最短路。显然一条不在最短路树上的边只能使这条边的两个端点在树上的路径上的边被删去之后还连通，所以直接树链剖分维护即可。

时间复杂度是 $O(n\log^2 n)$ 的，但是数据非常水，所以不写树链剖分，暴力找链也能过。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=3e5+5,inf=1e16;
int n,m;
int head[N],to[N<<2],acc[N<<2],nxt[N<<2],tot=1;
int d1[N],dn[N],pre[N],used[N];
int fg[N];
int fn[N],rf[N];
int rev[N],dfn[N],cnt,top[N],dep[N],son[N],sze[N],f[N];
vector<pair<int,int> >gra[N];
void add(int u,int v,int w)
{
    to[++tot]=v;
    acc[tot]=w;
    nxt[tot]=head[u];
    head[u]=tot;
}
void dijkstra(int *dis,int s)
{
    for(int i=1;i<=n;i++) dis[i]=inf,pre[i]=0,used[i]=0;
    priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > >q;
    q.emplace(0,s);
    dis[s]=0;
    while(!q.empty())
    {
        pair<int,int>dq=q.top();
        q.pop();
        if(dq.first>dis[dq.second]) continue;
        for(int i=head[dq.second];i;i=nxt[i])
        {
            int v=to[i],w=acc[i];
            if(dq.first+w<dis[v])
            {
                dis[v]=dq.first+w;
                pre[v]=dq.second;
                used[v]=i>>1;
                q.emplace(dis[v],v);
            }
        }
    }
}
void dfs(int u,int fa)
{
    dep[u]=dep[fa]+1;
    sze[u]=1;
    f[u]=fa;
    for(auto x:gra[u])
    {
        int v=x.first,n=x.second;
        if(v==fa) continue;
        fn[v]=n;
        rf[n]=v;
        dfs(v,u);
        sze[u]+=sze[v];
        if(sze[v]>sze[son[u]]) son[u]=v;
    }
}
void dfs2(int u,int tp)
{
    top[u]=tp;
    rev[dfn[u]=++cnt]=u;
    if(son[u]) dfs2(son[u],tp);
    for(auto x:gra[u])
    {
        int v=x.first;
        if(v==f[u]||v==son[u]) continue;
        dfs2(v,v);
    }
}
int get_lca(int u,int v)
{
    while(top[u]!=top[v])
    {
        if(dep[top[u]]>dep[top[v]]) u=f[top[u]];
        else v=f[top[v]];
    }
    if(dep[u]<dep[v]) return u;
    return v;
}
struct SGT
{

int t[N<<2],tag[N<<2];
void push_down(int num)
{
    t[num*2]=min(t[num*2],tag[num]);
    t[num*2+1]=min(t[num*2+1],tag[num]);
    tag[num*2]=min(tag[num*2],tag[num]);
    tag[num*2+1]=min(tag[num*2+1],tag[num]);
    tag[num]=inf;
}
void build(int num,int l,int r)
{
    tag[num]=inf;
    if(l==r)
    {
        t[num]=inf;
        return ;
    }
    int mid=(l+r)>>1;
    build(num*2,l,mid);
    build(num*2+1,mid+1,r);
    t[num]=min(t[num*2],t[num*2+1]);
}
void modify(int num,int l,int r,int pl,int pr,int x)
{
    if(pl>pr) return ;
    if(l>=pl&&r<=pr)
    {
        t[num]=min(t[num],x);
        tag[num]=min(tag[num],x);
        return ;
    }
    push_down(num);
    int mid=(l+r)>>1;
    if(pl<=mid) modify(num*2,l,mid,pl,pr,x);
    if(pr>mid) modify(num*2+1,mid+1,r,pl,pr,x);
    t[num]=min(t[num*2],t[num*2+1]);
}
int query(int num,int l,int r,int pos)
{
    if(l==r) return t[num];
    push_down(num);
    int mid=(l+r)>>1;
    if(pos<=mid) return query(num*2,l,mid,pos);
    else return query(num*2+1,mid+1,r,pos);
}

}t;
void modify(int u,int tgt,int x)
{
    while(top[u]!=top[tgt])
    {
        t.modify(1,1,n,dfn[top[u]],dfn[u],x);
        u=f[top[u]];
    }
    t.modify(1,1,n,dfn[tgt]+1,dfn[u],x);
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    n=read(),m=read();
    for(int i=1;i<=m;i++)
    {
        int u=read(),v=read(),w=read();
        add(u,v,w);
        add(v,u,w);
    }
    dijkstra(dn,n);
    dijkstra(d1,1);
    if(d1[n]==inf)
    {
        for(int i=1;i<=m;i++) cout<<"T_T\n";
        return 0;
    }
    int ts=n;
    while(ts!=1)
    {
        fg[used[ts]]=2;
        ts=pre[ts];
    }
    for(int i=2;i<=n;i++)
    {
        gra[pre[i]].emplace_back(i,used[i]);
        if(!fg[used[i]]) fg[used[i]]=1;
    }
    dfs(1,0);
    dfs2(1,1);
    t.build(1,1,n);
    for(int i=1;i<=m;i++)
    {
        if(!fg[i])
        {
            int u=to[i<<1|1],v=to[i<<1];
            int lca=get_lca(u,v);
            modify(u,lca,d1[v]+acc[i<<1]+dn[u]);
            modify(v,lca,d1[u]+acc[i<<1]+dn[v]);
        }
    }
    for(int i=1;i<=m;i++)
    {
        if(fg[i]==2)
        {
            int tmp=t.query(1,1,n,dfn[rf[i]]);
            if(tmp==inf) cout<<"T_T\n";
            else cout<<tmp<<'\n';
        }
        else
        {
            if(d1[n]==inf) cout<<"T_T\n";
            else cout<<d1[n]<<'\n';
        }
    }
}
```
感觉代码不是很长，我实现的这么烂都没到 5kb。
