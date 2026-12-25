# [P9597 [JOI Open 2018] 猫或狗 / Cats or Dogs](https://www.luogu.com.cn/problem/P9597)
## Description
给定一棵 $n$ 个点的树，每个点有三种颜色：黑色、白色、无色。  
初始所有点都是无色。  

有 $q$ 次操作，每次修改一个点的颜色。  
每次修改之后，求出至少要断开几条边，使得任意黑点和白点之间不连通。

## Solution
考虑树形 DP。  
为了方便，令 $1$ 号节点为根。

定义 $f_{u,1}$ 为选择 $u$ 子树内的边，使得 $u$ 的子树合法并且 $u$ 所在连通块内没有黑点至少删去的边数。  
定义 $f_{u,2}$ 为选择 $u$ 子树内的边，使得 $u$ 的子树合法并且 $u$ 所在连通块内没有白点至少删去的边数。  

记 $c_u$ 为点 $u$ 的颜色，其中 $0$ 代表无色，$1$ 代表黑色，$2$ 代表白色。

那么有转移：  
$f_{u,1}=\sum_{v \in son_u}\min(f_{v,1},f_{v,2}+1)$。  
$f_{u,2}=\sum_{v \in son_u}\min(f_{v,1}+1,f_{v,2})$。    

特别的，当 $c_u=1$ 时，$f_{u,1}=\infty$，当 $c_u=2$ 时，$f_{u,2}=\infty$。

由于还有单点修改，考虑使用动态 DP。  

将子节点的贡献分为重儿子的和所有轻儿子的。

为 $g_{u,1}$ 为 $u$ 的所有轻儿子对 $f_{u,1}$ 的贡献，即 $g_{u,1}=\sum_{v \in lightson_u}\min(f_{v,1},f_{v,2}+1)$。  
同理，有 $g_{u,2}=\sum_{v \in lightson_u}\min(f_{v,1}+1,f_{v,2})$。

转移变成 $f_{u,1}=\min(f_{son_u,1},f_{son_u,2}+1)+g_{u,1}$，$f_{u,2}=\min(f_{son_u,1}+1,f_{son_u,2})+g_{u,2}$。

考虑使用 min-plus 矩阵维护。

由于需要特殊处理 $u$ 颜色的影响，把每个颜色构造出矩阵进行转移。

$\begin{bmatrix}f_{son_u,1}&f_{son_u,2}\end{bmatrix}(G_u+F_{col})=\begin{bmatrix}f_{u,1}&f_{u,2}\end{bmatrix}$。

其中 $G_u=\begin{bmatrix}g_{u,1}&g_{u,2}\\g_{u,1}&g_{u,2}\end{bmatrix}$。  

根据转移，可以推出：  
$F_0=\begin{bmatrix}0&1\\1&0\end{bmatrix}$，$F_1=\begin{bmatrix}\infty&1\\\infty&0\end{bmatrix}$，$F_2=\begin{bmatrix}0&\infty\\1&\infty\end{bmatrix}$。

使用树剖把树拆成序列，线段树维护矩阵即可。

时间复杂度 $O(a^3(n+q\log^2n))$，空间复杂度 $O(na^2)$，其中 $a$ 为矩阵边长，值为 $2$。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define edg(u,v) for(int X=head[u],v=to[X];X;X=nxt[X],v=to[X])
const int N=1e5+5,INF=0x3f3f3f3f;
struct mat{int a[2][2];};
const mat F[]={{{{0,1},{1,0}}},{{{INF,1},{INF,0}}},{{{0,INF},{1,INF}}}};
inline mat operator + (const mat &x,const mat &y){
	return {{
		{x.a[0][0]+y.a[0][0],x.a[0][1]+y.a[0][1]},
		{x.a[1][0]+y.a[1][0],x.a[1][1]+y.a[1][1]}
	}};
}
inline mat operator * (const mat &x,const mat &y){
	return {{
		{min(x.a[0][0]+y.a[0][0],x.a[0][1]+y.a[1][0]),min(x.a[0][0]+y.a[0][1],x.a[0][1]+y.a[1][1])},
		{min(x.a[1][0]+y.a[0][0],x.a[1][1]+y.a[1][0]),min(x.a[1][0]+y.a[0][1],x.a[1][1]+y.a[1][1])}
	}};
}
int g[N][2];
inline mat getmat(int u){return {{{g[u][0],g[u][1]},{g[u][0],g[u][1]}}};}
int n;
int a[N];
int head[N],nxt[N<<1],to[N<<1],cnte;
inline void addedge(int u,int v){
	nxt[++cnte]=head[u];
	head[u]=cnte;
	to[cnte]=v;
}
int fa[N],sz[N],dep[N],son[N];
void dfs1(int u,int pr){
	fa[u]=pr;
	sz[u]=1;
	dep[u]=dep[pr]+1;
	edg(u,v) if(v!=pr){
		dfs1(v,u);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]) son[u]=v;
	}
}
int top[N],bot[N],dfn[N],nod[N],cnt;
void dfs2(int u,int tp){
	top[u]=tp;
	bot[u]=u;
	dfn[u]=++cnt;
	nod[cnt]=u;
	if(!son[u]) return;
	dfs2(son[u],tp);
	bot[u]=bot[son[u]];
	edg(u,v) if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
}
struct node{
	mat mul;
	int lson,rson;
}t[N<<2];
int rt[N],ct;
#define ls(x) (t[x].lson)
#define rs(x) (t[x].rson)
#define mid ((pl+pr)>>1)
inline void build(int &p,int pl,int pr){
	p=++ct;
	if(pl==pr) return void(t[p].mul=F[0]);
	build(ls(p),pl,mid);
	build(rs(p),mid+1,pr);
	t[p].mul=t[rs(p)].mul*t[ls(p)].mul;
}
inline void upd(int p,int pl,int pr,int x){
	if(pl==pr) return void(t[p].mul=getmat(nod[pl])+F[a[nod[pl]]]);
	if(x<=mid) upd(ls(p),pl,mid,x);
	else upd(rs(p),mid+1,pr,x);
	t[p].mul=t[rs(p)].mul*t[ls(p)].mul;
}
inline mat query(int p,int pl,int pr,int l,int r){
	if(l<=pl&&pr<=r) return t[p].mul;
	if(r<=mid) return query(ls(p),pl,mid,l,r);
	if(l>mid) return query(rs(p),mid+1,pr,l,r);
	return query(rs(p),mid+1,pr,l,r)*query(ls(p),pl,mid,l,r);
}
void updt(int u,int col){
	a[u]=col;
	while(u){
		int tp=top[u],bt=bot[u],pr=fa[tp];
		mat g0=query(rt[tp],dfn[tp],dfn[bt],dfn[tp],dfn[bt]);
		upd(rt[tp],dfn[tp],dfn[bt],dfn[u]);
		mat g1=query(rt[tp],dfn[tp],dfn[bt],dfn[tp],dfn[bt]);
		int g00=min(g0.a[0][0],g0.a[1][0]);
		int g01=min(g0.a[0][1],g0.a[1][1]);
		int g10=min(g1.a[0][0],g1.a[1][0]);
		int g11=min(g1.a[0][1],g1.a[1][1]);
		g[pr][0]+=min(g10,g11+1)-min(g00,g01+1);
		g[pr][1]+=min(g10+1,g11)-min(g00+1,g01);
		u=pr;
	}
}
void initialize(int nn,vector <int> A,vector <int> B){
	n=nn;
	rep(i,0,n-2) addedge(A[i],B[i]),addedge(B[i],A[i]);
	dfs1(1,0);
	dfs2(1,1);
	rep(u,1,n) if(top[u]==u) build(rt[u],dfn[top[u]],dfn[bot[u]]);
}
int cat(int u){
	updt(u,1);
	mat res=t[rt[1]].mul;
	return min({res.a[0][0],res.a[0][1],res.a[1][0],res.a[1][1]});
}
int dog(int u){
	updt(u,2);
	mat res=t[rt[1]].mul;
	return min({res.a[0][0],res.a[0][1],res.a[1][0],res.a[1][1]});
}
int neighbor(int u){
	updt(u,0);
	mat res=t[rt[1]].mul;
	return min({res.a[0][0],res.a[0][1],res.a[1][0],res.a[1][1]});
}
```
