# [P11330 [NOISG 2022 Finals] Grapevine](https://www.luogu.com.cn/problem/P11330)
## Description
给定一棵 $n$ 个点的有边权树，你需要维护一个点集 $S$，初始为空。  
有 $m$ 次操作，分为三种类型：  
- 查询点 $u$ 到点集中点的最短距离，$S=\varnothing$ 时输出 `-1`。
- 改变点 $u$ 的状态，如果已经在 $S$ 中则将其删除，否则将其加入 $S$。
- 修改一条边 $(u,v)$ 的边权为 $w$。

两点之间的距离定义为简单路径的边权和。
## Solution
由于有修改和查询操作，考虑使用数据结构维护。  

先关心询问如何处理。

询问是 $\min_{x \in S} \operatorname{dist}(u,x)$。  

钦定 $1$ 为根，有 $\operatorname{dist}(u,x)=dis_u+dis_x-2dis_{\operatorname{lca}(u,x)}$，可以从这三个点入手。  
其中 $dis_u$ 表示 $u$ 到 $1$ 路径上简单路径的边权和。

由于从 $u$ 和 $x$ 计算的话不好处理 $\operatorname{lca}(u,x)$，所以考虑通过 $\operatorname{lca}(u,x)$ 来计算距离。

显然 $u$ 的所有可能的 $\operatorname{lca}$ 都在 $u$ 到 $1$ 的路径上，变成了链上查询，先进行重链剖分以便维护。  

假设可能的一个 $\operatorname{lca}$ 为 $y$，那么 $y$ 的贡献就是 $\min_{\operatorname{lca}(u,x)=y}dis_x-2dis_y$。

考虑如何处理 $\operatorname{lca}(u,x)=y$ 的点。

记 $a$ 是 $u$ 到 $y$ 路径上最后一条边，$b$ 是 $x$ 到 $y$ 路径上最后一条边。    
可以分类讨论 $a,b$ 的轻重或 $u,x$ 间存在的祖先关系：
- $a$ 是重边，$b$ 是轻边或 $x=y$：$x$ 不在 $y$ 的重子树里面，可以对于每一个节点维护这个情况的答案 $g_y=\min_{x \in S \land x \in subtree_y \land x \not \in  subtree_{son_y}}dis_x-2dis_y$，查询的时候对重链的 $u$ 到链顶部分查询此类贡献。
- $a$ 是轻边或 $u=y$：这一类的 $y$ 为 $u$ 或 $u$ 到根路径上的每一个轻边的父亲，一共只有 $O(\log n)$ 个，可以直接查询 $\min_{x \in S \land x \in subtree_y}dis_x-2dis_y$。这样可能会存在 $a=b$ 的情况，也就是 $y$ 实际上是 $\operatorname{lca}(u,x)$ 的祖先，此时实际的 $\operatorname{lca}(u,x)$ 已经被查询到了，所以不会影响答案。

发现这样只有两类贡献，第一类挂在每一个节点上，第二个挂在 $S$ 的节点上。

先考虑第一类。

$g_y=\min_{x \in S \land x \not \in  subtree_{son_y}}dis_x-2dis_y$ 用线段树维护，考虑如何修改。  
$x \in S$ 的条件可以直接处理，维护每一个节点的 $dist_u=dis_u+[u \not \in S]\infty$，这样就不用考虑 $x \in S$ 的条件了。  
$x \not \in  subtree_{son_y}$ 树剖之后仍然是区间，相当于区间修改区间最值，线段树可以维护。   
由于有修改边权，$dis_u$ 也会改变，可以使用 BIT 维护。  
查询的时候对所有到根路径上的重链做前缀查询，复杂度 $O(\log^2 n)$。  
考虑修改状态：  
可以直接更新 $dist_u$，然后从 $u$ 向上跳并暴力单点更新所有贡献，由于轻边数量是 $O(\log n)$ 的所以复杂度是 $O(\log^2 n)$。  
考虑修改边权：  
把修改看成边权加 $d$ 而不是赋值，记录一下每条边当前的边权就容易做到。  
$u$ 子树内的 $dis$ 会 $+d$，需要做子树加单点查，这里使用 BIT 在 dfs 序上维护。  
$dist_u$ 也会改变，同样是子树加，可以直接在刚刚的线段树上面维护。  
$u$ 子树内的 $g_y$，显然有 $x$ 和 $y$ 也都在子树内，根据系数可以得到需要减去 $d$。  
$u$ 往上的轻边父亲只有 $O(\log n)$ 个，显然可以暴力修改，复杂度 $O(\log^2 n)$。

然后考虑第二类。  

刚刚已经用线段树维护了所有的 $dist_u$，查询可以直接查。  
这一类在查询的时候会被查 $O(\log n)$ 次，复杂度是 $O(\log^2 n)$ 的。

维护完了，时间 $O(n+m\log^2n)$，空间 $O(n)$。

## Code
线段树使用了标记永久化，但是速度也没有非常快，最大点 444ms/23.19MB。  
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=1e5+5;
const ll INF=1e18,inf=1e15;
int n,m;
int a[N];
vector <pair<int,int>> g[N];
int fa[N],dep[N],sz[N],son[N];
int wt[N];
ll dis[N];
void dfs1(int u,int pr){
	dis[u]=dis[pr]+wt[u];
	fa[u]=pr;
	dep[u]=dep[pr]+1;
	sz[u]=1;
	for(auto [v,w]:g[u]) if(v!=pr){
		wt[v]=w;
		dfs1(v,u);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]) son[u]=v;
	}
}
int top[N],dfn[N],nod[N],cnt;
struct seg1node{
	ll mn,tg;
}t1[N<<2];
#define ls p<<1
#define rs p<<1|1
#define mid ((pl+pr)>>1)
void build1(int p,int pl,int pr){
	if(pl==pr){
		int u=nod[pl];
		t1[p].mn=dis[u]+INF;
		return;
	}
	build1(ls,pl,mid);
	build1(rs,mid+1,pr);
	t1[p].mn=min(t1[ls].mn,t1[rs].mn);
}
inline void add(int p,int pl,int pr,int l,int r,ll x){
	if(l<=pl&&pr<=r){t1[p].mn+=x;t1[p].tg+=x;return;}
	if(l<=mid) add(ls,pl,mid,l,r,x);
	if(r>mid) add(rs,mid+1,pr,l,r,x);
	t1[p].mn=min(t1[ls].mn,t1[rs].mn)+t1[p].tg;
}
inline ll qry(int p,int pl,int pr,int l,int r){
	if(l<=pl&&pr<=r) return t1[p].mn;
	ll res=INF;
	if(l<=mid) res=min(res,qry(ls,pl,mid,l,r));
	if(r>mid) res=min(res,qry(rs,mid+1,pr,l,r));
	return res+t1[p].tg;
}
ll tr[N];
void add(int p,ll x){
	while(p<=n) tr[p]+=x,p+=p&-p;
}
ll sm(int p){
	ll res=0;
	while(p) res+=tr[p],p&=p-1;
	return res;
}
inline ll dist(int u){
	return sm(dfn[u]);
}
struct seg2node{
	ll mn,tg;
}t[N<<2];
inline void up(int p){
	t[p].mn=min(t[ls].mn,t[rs].mn)+t[p].tg;
}
inline void build(int p,int pl,int pr){
	if(pl==pr){
		int u=nod[pl];
		t[p].mn=INF+dis[u];
		return;
	}
	build(ls,pl,mid);
	build(rs,mid+1,pr);
	up(p);
}
inline void updt(int p,int pl,int pr,int x,ll tg){
	if(pl==pr){
		int u=nod[pl];
		ll v=qry(1,1,n,pl,pl);
		int l=dfn[u]+sz[son[u]]+1,r=dfn[u]+sz[u]-1;
		if(l<=r) v=min(v,qry(1,1,n,l,r));
		t[p].mn=v-2*dist(u)-tg;
		return;
	}
	tg+=t[p].tg;
	x<=mid?updt(ls,pl,mid,x,tg):updt(rs,mid+1,pr,x,tg);
	up(p);
}
inline void upd(int p,int pl,int pr,int l,int r,ll x){
	if(l<=pl&&pr<=r){
		t[p].mn+=x;
		t[p].tg+=x;
		return;
	}
	if(l<=mid) upd(ls,pl,mid,l,r,x);
	if(r>mid) upd(rs,mid+1,pr,l,r,x);
	up(p);
}
inline ll qy(int p,int pl,int pr,int l,int r){
	if(l<=pl&&pr<=r) return t[p].mn;
	ll res=INF;
	if(l<=mid) res=min(res,qy(ls,pl,mid,l,r));
	if(r>mid) res=min(res,qy(rs,mid+1,pr,l,r));
	return res+t[p].tg;
}
void dfs2(int u,int tp){
	top[u]=tp;
	dfn[u]=++cnt;
	nod[cnt]=u;
	if(son[u]) dfs2(son[u],tp);
	for(auto [v,w]:g[u]) if(v!=fa[u]&&v!=son[u]) dfs2(v,v); 
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	rep(i,2,n){
		int u,v,w;
		cin>>u>>v>>w;
		g[u].push_back({v,w});
		g[v].push_back({u,w});
	}
	dfs1(1,0);
	dfs2(1,1);
	rep(u,1,n) add(dfn[u],wt[u]),add(dfn[u]+sz[u],-wt[u]);
	build1(1,1,n);
	build(1,1,n);
	while(m--){
		int op,u,v,w;
		cin>>op;
		if(op==1){
			cin>>u;
			ll res=INF,d=dist(u);
			while(u){
				res=min(res,qry(1,1,n,dfn[u],dfn[u]+sz[u]-1)-2*dist(u));
				res=min(res,qy(1,1,n,dfn[top[u]],dfn[u]));
				u=fa[top[u]];
			}
			res+=d;
			cout<<(res<inf?res:-1)<<'\n';
		}
		else if(op==2){
			cin>>u;
			add(1,1,n,dfn[u],dfn[u],a[u]?INF:-INF);
			a[u]^=1;
			for(;u;u=fa[top[u]]) updt(1,1,n,dfn[u],0);
		}
		else{
			cin>>u>>v>>w;
			if(fa[v]==u) swap(u,v);
			w-=wt[u];
			add(dfn[u],w),add(dfn[u]+sz[u],-w);
			add(1,1,n,dfn[u],dfn[u]+sz[u]-1,w);
			upd(1,1,n,dfn[u],dfn[u]+sz[u]-1,-w);
			wt[u]+=w;
			for(;u;u=fa[top[u]]) updt(1,1,n,dfn[u],0);
		}
	}
	return 0;
}

```
