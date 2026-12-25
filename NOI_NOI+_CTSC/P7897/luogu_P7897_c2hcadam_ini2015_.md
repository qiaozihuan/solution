有点类似于 KTT？暑假在 xyd 做到这个题的时候一点不会，现在感觉很简单。

考虑把询问离线下来，按 $x$ 排序，问题变成支持两个操作

1. 全局点权加 $x$。
2. 查询以 $f_u$ 表示 $u$ 子树内部包含 $u$ 的最大权连通块。

不带修改的时候，我们容易写出一个 DP 式子，即
$$
f_u=a_u+\sum_v \max(f_v,0)
$$
然后你发现 $f_v$ 必定在增加，这个变化是均摊的。

类似于 KTT 的思路，我们维护对每个 $f_u$ 用一次函数 $kx+b$，表示当前连通块内有 $k$ 个点，$b$ 是当前连通块的权值和，维护一个击败时间 $lim_u$，表示经过 $lim_u$ 的时间后，$f_u$ 会大于 $0$。

假如树高是 $O(\log n)$ 之类的，我们就可以暴力 pushup，暴力修改了，但是这里不行。

考虑把 $f_v<0$ 的点染成黑色，$f_v\ge 0$ 的点染成白色，白点的 $lim_u$ 不用处理，我们需要处理的其实是一个黑点变成白点的过程。

发现黑点变白点后，我们需要一直跳 fa，直到跳到一个黑点，修改黑点的 $lim$，然后对途中的白点做链上加。

跳到黑点用并查集维护，链上加用树状数组维护。

时间复杂度 $O(n\log n)$。
::::info[code]
```
const int N=1e6+5,D=1e8+1;
int n,m,T;
struct Line{ll k,b;}f[N];
#define lowbit(x) (x&(-x))
struct Fenwick{
	ll tr[N];
	inline void modify(int x,ll v){if(!x)return ;for(;x<N;x+=lowbit(x))tr[x]+=v;}
	inline ll query(int x){
		ll v=0;
		for(;x;x-=lowbit(x))v+=tr[x];
		return v;
	}
	inline ll Query(int l,int r){return query(r)-query(l-1);}
}F,G;
vector<int> to[N];
int a[N];
struct Query{
	int u,x,id;
	bool operator<(Query t){
		return x<t.x;
	}
}q[N];
ll ans[N];
int dsu[N],fa[N]; bool col[N];
int find(int u){
	if(u==dsu[u])return u;
	return dsu[u]=find(dsu[u]);
}
inline void merge(int u){dsu[u]=find(fa[u]);}
priority_queue<pii,vector<pii>,greater<pii> > qq;
int dfn[N],sz[N],timestamp;
void dfs(int u){
	dfn[u]=++timestamp; sz[u]=1;
	for(int i=0;i<to[u].size();i++){
		int v=to[u][i];
        dfs(v);
		sz[u]+=sz[v];
	}
}
signed main(){
	n=read(),m=read();	
	for(int i=2;i<=n;i++)to[fa[i]=read()].pb(i);
	dfs(1);
	for(int i=1;i<=n;i++)a[i]=read()-D;
	for(int i=1;i<=m;i++)q[i].u=read(),q[i].x=read()+D,q[i].id=i;
	sort(q+1,q+1+m);
	for(int i=1;i<=n;i++)dsu[i]=i;
	for(int i=1;i<=n;i++)f[i].k=1,f[i].b=a[i];
	for(int i=1;i<=n;i++)qq.push(mkp(-f[i].b,i));
	for(int i=1;i<=m;i++){
		ll X=q[i].x;
		while(!qq.empty() && qq.top().fi<=X){
			int u=qq.top().se; qq.pop();
			if(col[u])continue; 
            col[u]=1;
			merge(u);
			int v=find(u);
			F.modify(dfn[u],f[u].k);
			G.modify(dfn[u],f[u].b);
			if(v)F.modify(dfn[v],-f[u].k);
			if(v)G.modify(dfn[v],-f[u].b);
			if(v){
				f[v].k+=f[u].k,f[v].b+=f[u].b;
				if(f[v].b>0)qq.push(mkp(-1,v));
				else qq.push(mkp((-f[v].b+f[v].k-1)/f[v].k,v));
			}
			f[u].k=f[u].b=0;
		}
		int U=q[i].u;
		ll K=f[U].k+F.Query(dfn[U],dfn[U]+sz[U]-1);
		ll B=f[U].b+G.Query(dfn[U],dfn[U]+sz[U]-1);
		ans[q[i].id]=K*X+B;
	}
	for(int i=1;i<=m;i++)printf("%lld\n",ans[i]);
}
```
::::
