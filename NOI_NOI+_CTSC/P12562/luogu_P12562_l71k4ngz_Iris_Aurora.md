> 给定两棵**相同**的 $n$ 个节点的无向无根树 $G$ 和 $H$，相同定义为：$(u,v)\in E_G\Leftrightarrow (u,v)\in E_H$，所有的树边边权均为 $1$。
>
> 只有叶子节点可能有边 $(G_v,H_v)$。所有叶子节点初始均为**禁用**状态（不存在边 $(G_u,H_v)$），当叶子节点 $v$ 为**启用**状态时，$G_v$ 可以直接连接到顶点 $H_v$（$(G_v,H_v)$ 的边权为 $0$）。
>
> $q$ 次操作，每次操作为以下两种之一：
>
> - `1 v`：切换叶子节点 $v$ 的状态（从**禁用**变为**启用**，从**启用**变为**禁用**）。
> - `2 u v`：求节点 $G_u$ 到节点 $H_v$ 的最短路径长度，若不存在输出 $-1$。
>
> $3\le n\le 2\times 10^5,1\le q\le 2\times 10^5$。

我们考虑操作 $2$ 实际在做什么，我们要找一个离 $(u,v)$ 路径上的点最近的可用点。

一个很朴素的想法就是我们对于每个点 $u$ 维护离它最近的可用点的距离 $dis_u$，

那么离 $(u,v)$ 路径上点最近的可用点的代价可以表示为：
$$
\min\{dis_x(x\in \{u\to \mathrm{lca}(u,v)\to v\}),dis_x+(dep_{\mathrm{lca(u,v)}}-dep_x)(x\in \{\mathrm{lca}(u,v)\to 1\})\}
$$
我们很容易想到用树链剖分优化，

我们对于每个可用点，我们把它到祖先节点的距离挂在它在每条重链跳到的节点的可删堆上，然后每条重链维护线段树，

我们在线段树上，记录 $f_x=\min\{dis_x\},g_x=\min\{dis_x-dep_x\},h_x=\min\{dis_x+dep_x\}$。

则 $f_x,g_x+dep_u,h_x-dep_u$ 分别作为在路径上、向下走到路径、向上走到路径的可用点的代价（深度作差相当于在树上走的距离）。

显然这样的重链是 $\log n$ 条的，于是更新是 $\mathcal{O}(\log^2 n)$ 的，可删堆可以用两个堆来实现。

于是我们对于询问 $(u,v)$ 我们跳重链，显然只会跳 $\log n$ 条，对于当前重链：

我们对在路径上的部分查询 $f$ 的最小值（显然在路径上的部分是重链的一段前缀），

对不在路径上的部分查询 $h$ 的最小值（然后加上向上走到路径的代价 $dep_u$），

直到 $u,v$ 在 $\mathrm{lca}$ 处重合。

我们不妨令 $u=\mathrm{lca}(u,v)$。

我们再让 $u$ 继续向上跳，同时记录当前节点 $u$ 往下走回到路径上的的代价 $len$，那么相当于我们把路径延伸到了这条重链的 $u$ 点，

于是对于重链是 $u$ 的祖先的节点我们查询 $g$ 的最小值（即重链中编号 $<u$ 的节点），对于重链在 $u$ 的子树内的节点我们查询 $h$ 的最小值。

同样是拆式子，将它们走到 $u$（分别 $+dep_u$ 或 $-dep_u$），然后加上路径走到 $u$ 的代价 $len$。

最后答案就是路径长度加上 $2mn$（$mn$ 为代价的最小值）。

附上代码：

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define ull unsigned long long
#define ld long double
#define PII pair<int,int>
using namespace std;
const int MAXN = 2e5 + 10;
const int inf = 0x3f3f3f3f;

int n,Q;
int dep[MAXN],fa[MAXN],siz[MAXN],son[MAXN];
int top[MAXN],dfn[MAXN],qid[MAXN],Ed[MAXN],idx=0;
vector<int>G[MAXN];
bool val[MAXN];

struct Del_Heap{
	priority_queue<int,vector<int>,greater<int> >P,Q;
	void push(int x){
		P.push(x);
	}
	void pull(int x){
		Q.push(x);
	}
	int top(){
		while(!Q.empty()&&P.top()==Q.top()) P.pop(),Q.pop();
		if(!P.empty()) return P.top();	
		return inf;
	}
}q[MAXN];

struct Segment_Tree{
	#define ls (x<<1)
	#define rs (x<<1|1)
	struct node{
		int l,r;
		int f,g,h;
	}t[MAXN<<2];
	void pushup(int x){
		t[x].f=min(t[ls].f,t[rs].f);
		t[x].g=min(t[ls].g,t[rs].g);
		t[x].h=min(t[ls].h,t[rs].h);
	}
	void build(int x,int l,int r){
		t[x].l=l,t[x].r=r;
		if(l==r){
			t[x].f=q[qid[l]].top();
			t[x].g=q[qid[l]].top()-dep[qid[l]];
			t[x].h=q[qid[l]].top()+dep[qid[l]];
			return ;
		}
		int mid=(l+r)>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
	} 
	void update(int x,int p){
		if(t[x].l==t[x].r){
			t[x].f=q[qid[t[x].l]].top();
			t[x].g=q[qid[t[x].l]].top()-dep[qid[t[x].l]];
			t[x].h=q[qid[t[x].l]].top()+dep[qid[t[x].l]];
			return ;
		}
		int mid=(t[x].l+t[x].r)>>1; 
		if(p<=mid) update(ls,p);
		else update(rs,p);
		pushup(x);
	}
	int Qryf(int x,int l,int r){
		if(l>r) return inf;
		if(l<=t[x].l&&t[x].r<=r) return t[x].f;
		int mid=(t[x].l+t[x].r)>>1;
		if(r<=mid) return Qryf(ls,l,r);
		else if(l>mid) return Qryf(rs,l,r);
		else return min(Qryf(ls,l,r),Qryf(rs,l,r));
	}
	int Qryg(int x,int l,int r){
		if(l>r) return inf;
		if(l<=t[x].l&&t[x].r<=r) return t[x].g;
		int mid=(t[x].l+t[x].r)>>1;
		if(r<=mid) return Qryg(ls,l,r);
		else if(l>mid) return Qryg(rs,l,r);
		else return min(Qryg(ls,l,r),Qryg(rs,l,r));
	}
	int Qryh(int x,int l,int r){
		if(l>r) return inf;
		if(l<=t[x].l&&t[x].r<=r) return t[x].h;
		int mid=(t[x].l+t[x].r)>>1;
		if(r<=mid) return Qryh(ls,l,r);
		else if(l>mid) return Qryh(rs,l,r);
		else return min(Qryh(ls,l,r),Qryh(rs,l,r));
	}
}T;

void dfs1(int u,int fth){
	fa[u]=fth;
	dep[u]=dep[fth]+1;
	siz[u]=1,son[u]=0;
	for(int v:G[u]){
		if(v==fth) continue;
		dfs1(v,u);
		if(siz[v]>siz[son[u]]) son[u]=v;
		siz[u]+=siz[v];
	}
} 
void dfs2(int u,int tp){
	top[u]=tp,dfn[u]=++idx,qid[idx]=u,Ed[tp]=idx;
	if(son[u]) dfs2(son[u],tp);
	for(int v:G[u]){
		if(v==fa[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}

void Add(int u){
	int len=0;
	while(u){
		q[u].push(len);
		T.update(1,dfn[u]);
		len+=dep[u]-dep[fa[top[u]]];
		u=fa[top[u]];
	}
} 
void Del(int u){
	int len=0;
	while(u){
		q[u].pull(len);
		T.update(1,dfn[u]);
		len+=dep[u]-dep[fa[top[u]]];
		u=fa[top[u]];
	}
}

int Qry(int u,int v){
	int mn=inf,prv=0;
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		mn=min({mn,T.Qryf(1,dfn[top[u]],dfn[u]),T.Qryh(1,dfn[u],Ed[top[u]])-dep[u]});
		prv+=dep[u]-dep[fa[top[u]]];
		u=fa[top[u]];
	}
	if(dep[u]>dep[v]) swap(u,v);
	prv+=dep[v]-dep[u];
	mn=min({mn,T.Qryf(1,dfn[u],dfn[v]),T.Qryh(1,dfn[v],Ed[top[u]])-dep[v]});
	int len=0;
	while(u){
		mn=min({mn,T.Qryg(1,dfn[top[u]],dfn[u])+dep[u]+len,T.Qryh(1,dfn[u],Ed[top[u]])-dep[u]+len});
		len+=dep[u]-dep[fa[top[u]]];
		u=fa[top[u]];
	}
	return (mn<<1)+prv;
}

int main(){
	freopen("trees.in","r",stdin);
	freopen("trees.out","w",stdout); 
	scanf("%d%d",&n,&Q);
	FL(i,1,n-1){
		int u,v;
		scanf("%d%d",&u,&v);
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dfs1(1,0);
	dfs2(1,1);
	T.build(1,1,n);
	while(Q--){
		int op,x,y;
		scanf("%d%d",&op,&x);
		if(op==1){
			if(val[x]) Del(x);
			else Add(x);
			val[x]^=1;
		}
		else{
			scanf("%d",&y);
			int ans=Qry(x,y);
			printf("%d\n",(ans>(n<<1)?-1:ans));
		}
	} 
} 
```
