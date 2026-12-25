# Solution

首先对所有 $s$ 建出 $\text{AC}$ 自动机，对于查询，我们先把这个串在 $\text{AC}$ 自动机上走一遍，对于经过的每个点，都会对 $\text{fail}$ 树上这个点到根的路径的 $cnt$ 都会产生 $1$ 的贡献，最后我们要查询的就是 $cnt\times w$ 的第 $k$ 大值，考虑如何维护这个东西。这个 $cnt$ 我们其实不需要用数据结构来维护，可以直接把虚树建出来，然后在虚树上差分一下就行了，此时我们可以注意到对于虚树上的一条 $x$ 到 $y$ 的边，原树上 $x$ 到 $y$ 的路径上（不包括 $x$）的所有点的 $cnt$ 都是相同的。

我们可以先通过二分答案将 $\text{kth}$ 问题转化为 $\text{nlt}$ 问题，我们对于虚树上的每条边都单独处理一下，由于此时 $cnt$ 和 $mid$ 都是固定的，那么我们只需要查询原树这条链上点权大于等于 $\lceil\dfrac{mid}{cnt}\rceil$ 的个数，这个东西用主席树维护一下就行了，时间复杂度 $O(L\log ans\log v)$。

# Code
```c++
//when you use vector or deque,pay attention to the size of it.
//by OldDirverTree
#include<bits/stdc++.h>
//#include<atcoder/all>
#define P pair<int,int>
#define int long long
#define mid (l+r>>1)
using namespace std;
//using namespace atcoder;
const int N=5e5+2,M=1000;
struct node { int son[4],fail; }T[N];
struct Node { int ls,rs,cnt; }ODT[N*10];
int n,m,cnt,tot,dep[N],dfn[N],st[N][19];
vector<int> g[N],w[N],pos,a;
int qwq,ans,root[N],val[N];

void insert(string s,int v)
{
	int rt=0;
	for (char c:s) {
		int &p=T[rt].son[c-'a'];
		if (!p) p=++tot; rt=p;
	}
	w[rt].push_back(v);
}
void build()
{
	queue<int> q; for (int i=0;i<4;i++)
	if (T[0].son[i]) q.push(T[0].son[i]);
	while (!q.empty() ) {
		int u=q.front(); q.pop();
		g[T[u].fail].push_back(u); for (int i=0;i<4;i++)
		if (T[u].son[i]) T[T[u].son[i] ].fail=T[T[u].fail].son[i],
		q.push(T[u].son[i]); else T[u].son[i]=T[T[u].fail].son[i];
	}
}
void update(int &rt,int p,int l,int r,int x) {
	rt=++cnt,ODT[rt]=ODT[p],ODT[rt].cnt++; if (l==r) return;
	if (x<=mid) update(ODT[rt].ls,ODT[p].ls,l,mid,x);
	else update(ODT[rt].rs,ODT[p].rs,mid+1,r,x);
}
int query(int rt,int l,int r,int x) {
	if (!rt) return 0; if (x<=l) return ODT[rt].cnt;
	if (x<=mid) return query(ODT[rt].ls,l,mid,x)+query(ODT[rt].rs,mid+1,r,x);
	else return query(ODT[rt].rs,mid+1,r,x);
}
void dfs(int u,int fa) {
	dep[u]=dep[fa]+1,root[u]=root[fa],st[dfn[u]=++tot][0]=fa;
	for (int x:w[u]) update(root[u],root[u],1,M,x); for (int v:g[u]) dfs(v,u);
}
int LCA(int x,int y) {
	if (x==y) return x; x=dfn[x],y=dfn[y];
	if (x>y) swap(x,y); int k=__lg(y-x);
	x=st[x+1][k],y=st[y-(1<<k)+1][k];
	return dep[x]<dep[y]?x:y;
}
void calc(int u) {
	for (int v:g[u])
	calc(v),val[u]+=val[v];
}
void solve(int u)
{
	for (int v:g[u]) {
		solve(v); int w=(qwq+val[v]-1)/val[v]; if (w<=M)
		ans+=query(root[v],1,M,w)-query(root[u],1,M,w);
	}
}
main()
{
	cin.tie(0),cin>>n>>m;
	while (n--) {
		string s; int w;
		cin>>s>>w,insert(s,w);
	}
	build(),tot=0,dfs(0,0);
	for (int i=0;i<tot;i++) g[i].clear();
	for (int j=1;(1<<j)<=tot;j++)
		for (int i=1,x,y;i+(1<<j)-1<=tot;i++)
			x=st[i][j-1],y=st[i+(1<<j-1)][j-1],
			st[i][j]=dep[x]<dep[y]?x:y;
	
	while (m--)
	{
		string s; int k,rt=0; cin>>s>>k;
		pos.push_back(0),a.push_back(0);
		for (char c:s) {
			rt=T[rt].son[c-'a'],val[rt]++;
			pos.push_back(rt),a.push_back(rt);
		}
		sort(pos.begin(),pos.end(),[&](int x,int y){ return dfn[x]<dfn[y]; });
		for (int i=1;i<pos.size();i++) a.push_back(LCA(pos[i-1],pos[i]) );
		sort(a.begin(),a.end(),[&](int x,int y){ return dfn[x]<dfn[y]; });
		a.erase(unique(a.begin(),a.end() ),a.end() );
		for (int i=1;i<a.size();i++) g[LCA(a[i-1],a[i])].push_back(a[i]);
		calc(0); int l=1,r=5e8; while (l<=r) qwq=mid,ans=0,solve(0),ans>=k?l=mid+1:r=mid-1;
		printf("%lld\n",r); for (int x:a) val[x]=0,g[x].clear(); a.clear(),pos.clear();
	}
	return 0;
}
```
