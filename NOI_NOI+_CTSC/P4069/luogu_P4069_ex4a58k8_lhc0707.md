[题目传送门](https://www.luogu.com.cn/problem/P4069)

### 题解

树剖再套个李超线段树即可。观察到 $a \times dis + b$ 这个形式很像一次函数，那我们把 $i$ 点到根节点的距离 $dis(i)$ 看做 $x$，结果看成 $y$，求函数解析式即可。

设 $w = lca(s,t)$，然后把 $s$ 到 $t$ 的路径拆成两段，即 $s$ 到 $w$ 与 $t$ 到 $w$ 两段。

对于 $s$ 到 $w$ 这段，$y = -a \times dis(i) + a\times dis(s) + b$。

对于 $t$ 到 $w$ 这段，$y = a \times dis(i) + a \times (dis(s)-2dis(w))+b$ 。

然后就可以上李超线段树了。注意要开 `long long` 。

```cpp
#include<iostream>
#include<cstdio>
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define int long long
using namespace std;
const int N=1e5+10;
const int INF=123456789123456789ll;
int n,m,h[N],tot;
struct edge{
    int v,w,nxt;
}e[N<<1];
void add(int u,int v,int w)
{
    e[++tot].v=v,e[tot].w=w;
    e[tot].nxt=h[u],h[u]=tot;
}
int fa[N],dep[N],siz[N],hson[N],dfn[N],top[N],Time,dis[N],w[N];
void dfs1(int u,int fath)
{
    fa[u]=fath,dep[u]=dep[fath]+1,siz[u]=1;
    for(int i=h[u];i;i=e[i].nxt)
    {
        int v=e[i].v;
        if(v==fath)continue;
        dis[v]=dis[u]+e[i].w;
        dfs1(v,u);siz[u]+=siz[v];
        if(!hson[u]||siz[v]>siz[hson[u]])hson[u]=v;
    }
}
void dfs2(int u,int tp)
{
    top[u]=tp,dfn[u]=++Time,w[Time]=u;
    if(hson[u])dfs2(hson[u],tp);   
    for(int i=h[u],v;i;i=e[i].nxt)
        if((v=e[i].v)!=fa[u]&&v!=hson[u])dfs2(v,v);
}
inline int LCA(int x,int y)
{
    while(top[x]!=top[y])
    {
        if(dep[top[x]]<dep[top[y]])swap(x,y);
        x=fa[top[x]];
    }
    return dep[x]>dep[y]?y:x;
}
int mn[N<<2],k[N<<2],b[N<<2],cnt;int t[N<<2]; 
inline int val(int id,int x){return k[id]*dis[w[x]]+b[id];}
void build(int p,int pl,int pr)
{
    mn[p]=INF,t[p]=1;
    if(pl==pr)return;
    int mid=(pl+pr)>>1;
    build(ls(p),pl,mid);
    build(rs(p),mid+1,pr);
}
inline void push_up(int p){mn[p]=min(mn[p],min(mn[ls(p)],mn[rs(p)]));}
void update(int p,int pl,int pr,int L,int R,int x)
{
	int mid=(pl+pr)>>1;
	if(L<=pl&&pr<=R)
	{
		bool fl=val(x,pl)<=val(t[p],pl);
		bool fr=val(x,pr)<=val(t[p],pr);
		if(fl&&fr){t[p]=x,mn[p]=min(mn[p],min(val(x,pl),val(x,pr)));return;}
		if(!fl&&!fr)return;
		if(k[x]<=k[t[p]])
		{
			if(val(x,mid)<=val(t[p],mid))update(ls(p),pl,mid,L,R,t[p]),t[p]=x;
			else update(rs(p),mid+1,pr,L,R,x);
		}
		else
		{
			if(val(x,mid)<=val(t[p],mid))update(rs(p),mid+1,pr,L,R,t[p]),t[p]=x;
			else update(ls(p),pl,mid,L,R,x);
		}
		mn[p]=min(mn[p],min(val(x,pl),val(x,pr)));
		push_up(p);return;
	}
	if(L<=mid)update(ls(p),pl,mid,L,R,x);
	if(R>mid)update(rs(p),mid+1,pr,L,R,x);
	push_up(p);return;
}
int query(int p,int pl,int pr,int L,int R)
{
    if(L<=pl&&pr<=R)return mn[p];
    int mid=(pl+pr)>>1,ret=INF;
    if(b[t[p]]!=INF)ret=min(val(t[p],max(pl,L)),val(t[p],min(pr,R)));
    if(L<=mid)ret=min(ret,query(ls(p),pl,mid,L,R));
    if(R>mid)ret=min(ret,query(rs(p),mid+1,pr,L,R));
    return ret;
}
void update_range(int x,int y,int id)
{
    while(top[x]!=top[y])update(1,1,n,dfn[top[x]],dfn[x],id),x=fa[top[x]];
    update(1,1,n,dfn[y],dfn[x],id);
}
int query_range(int x,int y)
{
    int ret=INF;
    while(top[x]!=top[y])
    {
        if(dep[top[x]]<dep[top[y]])swap(x,y);
        ret=min(ret,query(1,1,n,dfn[top[x]],dfn[x]));
        x=fa[top[x]];
    }
    if(dep[x]>dep[y])swap(x,y);
    ret=min(ret,query(1,1,n,dfn[x],dfn[y]));
    return ret;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<n;i++)
    {
        int u,v,w;cin>>u>>v>>w;
        add(u,v,w),add(v,u,w);
    }
    dfs1(1,0),dfs2(1,1);
    build(1,1,n);
    k[++cnt]=0,b[cnt]=INF;
    int op,s,t,x,y;
    while(m--)
    {
        cin>>op>>s>>t;
        if(op==1)
        {
            cin>>x>>y;
            int w=LCA(s,t);
            k[++cnt]=-x,b[cnt]=x*dis[s]+y;
            update_range(s,w,cnt);
            k[++cnt]=x,b[cnt]=x*(dis[s]-2*dis[w])+y;
            update_range(t,w,cnt);
        }
        else cout<<query_range(s,t)<<"\n";
    }
    return 0;
}
```
