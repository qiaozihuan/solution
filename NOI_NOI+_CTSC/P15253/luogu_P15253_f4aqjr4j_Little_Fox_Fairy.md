洛谷怎么给这个模拟赛考过的工业垃圾缝合怪搬上来了？

首先你要会 P4587，大概就是你直接主席树值域倍增做即可。

然后神秘出题人给它搬到图上来，于是你直接建圆方树刻画两点间所有路径上面的点，用主席树树上前缀和即可求出两点间的信息，然后跑上面那个算法即可。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO...
} using namespace fast_IO;
const int N=2e6+10;

int n,m;
int val[N];
int stk[N],tp,tim;
int dfn[N],low[N],DCC,col[N];
bitset<N> instk;
vector<pii> e[N];
vector<int> g[N];
vector<int> a[N];
namespace SGT {
	struct node {
		int ls,rs;
		int val;
		#define ls(u) (t[u].ls)
		#define rs(u) (t[u].rs)
		#define val(u) (t[u].val)
	}t[N<<5];
	int tot;
	inline void modify(int &u,int lst,int l,int r,int x) {
		u=++tot,t[u]=t[lst];
		val(u)+=x;
		if (l==r) return ;
		int mid=l+r>>1;
		if (x<=mid) modify(ls(u),ls(lst),l,mid,x);
		else modify(rs(u),rs(lst),mid+1,r,x);
		return ;
	}
	inline int query(int u,int p,int l,int r) {
		if (!u) return 0;
		if (r<=p) return val(u);
		int mid=l+r>>1;
		if (p>mid) return val(ls(u))+query(rs(u),p,mid+1,r);
		else return query(ls(u),p,l,mid);
	}
}using namespace SGT;
inline void Tarjan(int u,int lst) {
	stk[++tp]=u,instk[u]=1;
	dfn[u]=low[u]=++tim;
	for (auto [v,idx] : e[u]) {
		if ((lst^1)==idx) continue;
		if (!dfn[v]) {
			Tarjan(v,idx);
			low[u]=min(low[u],low[v]);
		} else low[u]=min(low[u],dfn[v]);
	}
	if (dfn[u]!=low[u])	 return ;
	int v;DCC++;
	do {
		v=stk[tp--],instk[v]=0;
		col[v]=DCC;
	} while (u!=v);
	return ;
}
int fa[N],dep[N],top[N],siz[N],son[N],rt[N];
inline void dfs(int u,int fth) {
	fa[u]=fth,dep[u]=dep[fth]+1,siz[u]=1;
	rt[u]=rt[fth];
	for (auto x : a[u]) modify(rt[u],rt[u],1,1e6,x);
	for (auto v : g[u]) {
		if (v==fth) continue;
		dfs(v,u);
		siz[u]+=siz[v];
		if (siz[v]>siz[son[u]]) son[u]=v;
	}
	return ;
}
inline void df5(int u,int tp) {
	top[u]=tp;
	if (!son[u]) return ;
	df5(son[u],tp);
	for (auto v  : g[u]) {
		if (v==fa[u] or v==son[u]) continue;
		df5(v,v);
	}
	return ;
}
inline int calcLCA(int u,int v) {
	while (top[u]!=top[v]) {
		if (dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fa[top[u]];
	}
	return (dep[u]<dep[v]?u:v);
}
signed main() {
	int _;cin>>n>>m>>_;
	rep(i,1,n) cin>>val[i];
	rep(i,1,m) {
		int u,v;cin>>u>>v;
		e[u].eb(v,i<<1),e[v].eb(u,i<<1|1);
	}
	Tarjan(1,2000000);
	rep(i,1,n) a[col[i]].eb(val[i]);
	rep(u,1,n) for (auto [v,idx] : e[u]) {
		if (col[u]==col[v]) continue;
		g[col[u]].eb(col[v]);
	}
	dfs(col[1],0),df5(col[1],col[1]);
	int q;cin>>q;
	while (q--) {
		int x,y;cin>>x>>y;
		x=col[x],y=col[y];
		int LCA=calcLCA(x,y);
		int fA=fa[LCA];
		int i=0,j=0;
		while (i!=(j=query(rt[x],i+1,1,1e6)+query(rt[y],i+1,1,1e6)-query(rt[LCA],i+1,1,1e6)-query(rt[fA],i+1,1,1e6))) i=j;
		cout<<i+1<<endl;
	}
	return (0-0);
}

```
