# [P12562 [UTS 2024] Two Trees](https://www.luogu.com.cn/problem/P12562)
## Description
给定一棵 $n$ 个点的树，你需要维护一个点集 $S$，初始 $S=\varnothing$。

有 $m$ 次操作，分为修改和查询。  
- 修改：给出点 $u$，如果 $u \in S$，将 $u$ 从 $S$ 中删除，否则将 $u$ 插入 $S$。
- 查询：给出 $u,v$，求 $\min_{x \in S}\operatorname{dis}(u,x)+\operatorname{dis}(v,x)$，$S =\varnothing$ 时输出 $-1$。

$\operatorname{dis}(u,v)$ 定义为 $u,v$ 简单路径上的边数。
## Solution
先考虑询问。

记 $y$ 为 $\operatorname{path}(u,x)\cap\operatorname{path}(v,x)\cap \operatorname{path}(u,v)$，显然这个点是唯一的。

有 $\operatorname{dis}(u,x)+\operatorname{dis}(v,x)=\operatorname{dis}(u,v)+2\operatorname{dis}(x,y)$。

所以只需要查询 $\min_{y \in\operatorname{path}(u,v)}\operatorname{dis}(x,y)$。  
考虑树剖维护。  

记 $p=\operatorname{lca}(u,v)$，分讨一下 $x$ 的位置。

### $x \in \operatorname{subtree}(p)$
此时有 $x \in \operatorname{subtree}(y)$。  
假设 $y \in \operatorname{path}(u,p)$，$y \in \operatorname{dis}(v,p)$ 的情况同理。

分讨一下 $\operatorname{path}(u,x)$ 上面 $y$ 向 $u$ 方向连出来的边 $e$ 的轻重。

#### $e$ 是轻边或 $u=y$
这样的 $e$ 只有 $O(\log n)$ 条。  
记 $x$ 到根的距离为 $dis_x$。  
可以直接使用线段树维护 $S$ 内每一个点的 $dis$，需要做单点修改子树 $\min$。  
记维护的 $dis$ 为 $dist$，原树的 $dis$ 始终不变。  
比较方便的实现是拍到 dfs 序上，把不在 $S$ 内的 $dist$ 加上 $\infty$，只用做单点加区间查。  

枚举这样的 $y$，$\min_{x \in \operatorname{subtree}_y \cap S}\operatorname{dis}(x,y)=\min_{x \in \operatorname{subtree}(y)}dist_x-dis_y$，直接在线段树上查询复杂度为 $O(\log n)$。

修改的时候只需要在线段树上做修改，复杂度 $O(\log n)$。  
查询的时候要做 $O(\log n)$ 次子树 $\min$，复杂度 $O(\log ^2 n)$。
#### $e$ 是重边
此时有 $x=y$ 或 $x$ 在 $y$ 的轻子树中。  

考虑对于每一个 $y$ 维护 $\min_{x \in \{y\}\cup\operatorname{lightsubtree}(y)\land x \in S}\operatorname{dis}(x,y)=\min_{x \in \{y\}\cup\operatorname{lightsubtree}(y)}dist_x-dis_y$。  
查询的时候只需要做路径 $\min$，树剖之后用线段树维护即可做到 $O(\log^2 n)$。

对于每一个 $x$，这样的 $y$ 显然只有 $O(\log n)$ 个，可以直接暴力更新这些 $y$ 的权值。  
由于 $\{y\}\cup\operatorname{lightsubtree}(y)$ 在树剖之后的 dfs 序上是单点并上一个区间，仍然可以使用刚才的线段树维护，复杂度 $O(\log^2 n)$。

这部分是 $O(m\log^2 n)$ 的。
### $x \not \in \operatorname{subtree}(p)$
此时有 $y=p$，考虑枚举 $q=\operatorname{lca}(x,p)$ 进行维护。  

同样可以分讨 $q$ 向 $p$ 连出的边 $e$ 的轻重。  
容易发现其实和刚才的情况是一样的，但是 $\operatorname{dis}(x,y)=\operatorname{dis}(x,q)+\operatorname{dis}(p,q)=\operatorname{dis}(x,q)+dis_p-dis_q$，需要多加上 $-dis_q$。

然后就全部一样了，复杂度同样 $O(m \log ^2n)$。


总时间复杂度 $O(n+m \log^2 n)$，空间 $O(n)$。

如果用全局平衡二叉树或许可以维护子树 $\min$ 做到 $O((n+m)\log n)$，但是可能不太好做或者只能做到 $O(m\log^2 n)$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=2e5+5,INF=1e9;
int n,q;
int ins[N];
vector <int> g[N];
int fa[N],dep[N],sz[N],son[N];
void dfs1(int u,int pr){
	fa[u]=pr;
	dep[u]=dep[pr]+1;
	sz[u]=1;
	for(int v:g[u]) if(v!=pr){
		dfs1(v,u);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]) son[u]=v;
	}
}
int top[N],bot[N],dfn[N],nod[N],cnt;
int lca(int u,int v){
	for(;top[u]!=top[v];u=fa[top[u]]) if(dep[top[u]]<dep[top[v]]) swap(u,v);
	return dep[u]<dep[v]?u:v;
}
namespace sgt1{
	int t[N<<2];
	#define ls p<<1
	#define rs p<<1|1
	#define mid ((pl+pr)>>1)
	#define up(p) t[p]=min(t[ls],t[rs])
	void build(int p,int pl,int pr){
		if(pl==pr) return void(t[p]=dep[nod[pl]]+INF);
		build(ls,pl,mid),build(rs,mid+1,pr),up(p);
	}
	void build(){build(1,1,n);}
	void add(int p,int pl,int pr,int x,int d){
		if(pl==pr) return void(t[p]+=d);
		x<=mid?add(ls,pl,mid,x,d):add(rs,mid+1,pr,x,d);
		up(p);
	}
	void add(int u,int d){add(1,1,n,dfn[u],d);}
	int query(int p,int pl,int pr,int l,int r){
		if(l<=pl&&pr<=r) return t[p];
		if(r<=mid) return query(ls,pl,mid,l,r);
		if(l>mid) return query(rs,mid+1,pr,l,r);
		return min(query(ls,pl,mid,l,r),query(rs,mid+1,pr,l,r));
	}
	int qy(int u){return query(1,1,n,dfn[u],dfn[u]+sz[u]-1);}
	int qry(int u){return min(dep[u]+(ins[u]?0:INF),(sz[u]==sz[son[u]]+1?INF:query(1,1,n,dfn[u]+sz[son[u]]+1,dfn[u]+sz[u]-1)));}
	#undef ls
	#undef rs
	#undef mid
	#undef up
}
namespace sgt2{
	struct node{
		int lson,rson;
		int f,g;
	}t[N<<2];
	int rt[N],ct;
	#define ls t[p].lson
	#define rs t[p].rson
	#define mid ((pl+pr)>>1)
	#define up(p) t[p].f=min(t[ls].f,t[rs].f),t[p].g=min(t[ls].g,t[rs].g)
	void build(int &p,int pl,int pr){
		p=++ct;
		if(pl==pr) return void(t[p]={0,0,INF,INF-dep[nod[pl]]});
		build(ls,pl,mid),build(rs,mid+1,pr),up(p);
	}
	void build(){rep(u,1,n) if(u==top[u]) build(rt[u],dfn[u],dfn[bot[u]]);}
	void upd(int p,int pl,int pr,int x){
		if(pl==pr){
			int u=nod[pl];
			t[p].f=sgt1::qry(u)-dep[u];
			t[p].g=t[p].f-dep[u];
			return;
		}
		x<=mid?upd(ls,pl,mid,x):upd(rs,mid+1,pr,x);
		up(p);
	}
	void upd(int u){upd(rt[top[u]],dfn[top[u]],dfn[bot[u]],dfn[u]);}
	int queryf(int p,int pl,int pr,int l,int r){
		if(l<=pl&&pr<=r) return t[p].f;
		if(r<=mid) return queryf(ls,pl,mid,l,r);
		if(l>mid) return queryf(rs,mid+1,pr,l,r);
		return min(queryf(ls,pl,mid,l,r),queryf(rs,mid+1,pr,l,r));
	}
	int F(int u,int l,int r){return queryf(rt[u],dfn[u],dfn[bot[u]],l,r);};
	int queryg(int p,int pl,int pr,int l,int r){
		if(l<=pl&&pr<=r) return t[p].g;
		if(r<=mid) return queryg(ls,pl,mid,l,r);
		if(l>mid) return queryg(rs,mid+1,pr,l,r);
		return min(queryg(ls,pl,mid,l,r),queryg(rs,mid+1,pr,l,r));
	}
	int G(int u,int l,int r){return queryg(rt[u],dfn[u],dfn[bot[u]],l,r);};
	void updt(int u){
		sgt1::add(u,ins[u]?INF:-INF);
		ins[u]^=1;
		for(;u;u=fa[top[u]]) upd(u);
	}
	void query(int u,int v){
		int x=lca(u,v);
		int res=INF,d=dep[u]+dep[v]-2*dep[x];
		for(int tp;top[u]!=top[v];u=fa[tp]){
			if(dep[top[u]]<dep[top[v]]) swap(u,v);
			tp=top[u];
			res=min(res,sgt1::qy(u)-dep[u]);
			res=min(res,F(tp,dfn[tp],dfn[u]));
		}
		if(dep[u]>dep[v]) swap(u,v);
		res=min(res,sgt1::qy(v)-dep[v]);
		res=min(res,F(top[u],dfn[u],dfn[v]));
		for(int y=fa[x],tp;y;y=fa[tp]){
			tp=top[y];
			res=min(res,sgt1::qy(y)+dep[x]-2*dep[y]);
			res=min(res,dep[x]+G(tp,dfn[tp],dfn[y]));
		}
		res=res*2+d;
		if(res<=n*2) cout<<res<<'\n';
		else cout<<"-1\n";
	}
	#undef ls
	#undef rs
	#undef mid
	#undef up
}
int dfs2(int u,int tp){
	top[u]=tp;
	bot[u]=u;
	dfn[u]=++cnt;
	nod[cnt]=u;
	if(son[u]) bot[u]=dfs2(son[u],tp);
	for(int v:g[u]) if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
	return bot[u];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1,u,v;i<n;++i) cin>>u>>v,g[u].push_back(v),g[v].push_back(u);
	dfs1(1,0);
	dfs2(1,1);
	sgt1::build();
	sgt2::build();
	for(int op,x,y;q--;){
		cin>>op;
		if(op==1) cin>>x,sgt2::updt(x);
		else cin>>x>>y,sgt2::query(x,y);
	}
	return 0;
}

```
