#### solve:

题目要求删除 $b$ 到祖先 $a$ 的树边后，$b$ 子树内有多少节点可达。

考虑 $a$ 至多是 $b$ 的几级祖先时 $b$ 仍是可达的，用 $low$ 数组记录这个 $a$ 的深度，$dp$ 数组记录每个节点的深度。

为什么要求这个 $low$  呢？

首先 $b$ 为叶子结点时，答案显然就是 $low_w>dp_a$。

然后我们考虑 $b$ 的父亲，此时 $b$ 到父节点的边会长出来，所以 $low_b$ 会被 $low_{b's father}$ 更新，然后答案就是更新完后子树内 $low>dp_a$ 的个数。

这就是一个先处理叶子结点，然后一步步往上处理的过程，发现可以用线段树合并维护。

对每个节点开一个值域线段树记录子树内所有的 $low$，合并每个子节点的线段树，更新就是将大于这个节点的 $low$ 都推到这个节点的 $low$，子树内 $low>dp_a$ 的个数就可以直接区间查询了。

怎么求这个 $low$ 呢？

先考虑树的情况，此时没有非树边到达 $b$ 时，显然 $low_b$ 只能是他本身的深度了。

我们再加入一个非树边从 $x$ 到 $b$，也就是基环树的情况。此时只要 $x$ 可达，$b$ 就可达，$x$ 是从祖先走下来的，我们反过来从 $x$ 向上走，看看什么时候可能受阻。发现当走到 $lca(x,b)$ 时，向上的树边就可能已经被删除了，为了保证 $x$ 可达，$a$ 最高就只能是 $lca(x,b)$ 了。$low_b=dp_{lca(x,b)}$。

可如果还存在其他非树边呢？

我们发现从 $x$ 到 $lca(x,b)$ 路径上的树边是完全不受影响的，此时只要哪个非树边能到这个路径上的点，那么就一定能沿着树边向下到达 $x$ 点。我们发现其实就是可以用 $x$ 到 $lca(x,b)$ 路径上所有节点的 $low$ 更新 $low_b$ 。我们考虑这个更新充要性，设这个节点为 $u$。

如果 $low_u$ 可以更新 $low_b$，那么 $low_u$ 一定小于 $dp_{lca(x,b)=lca(u,b)}$，我们发现他们两个对应的 $a$ 是相同的，如果删除 $a$ 到 $u$ 的树边后 $u$ 都是可达的，那么删除 $a$ 到 $b$ 的树边后其实只有 $a\to lca(u,b)$ 对 $u$ 有影响，$a\to lca(u,b)\subset a\to u$，所以这是必要的。

因为其余删除 $lca(u,b)\to u$ 只会影响 $u$ 能否到达 $lca(u,b)\to u$ 上其他节点。而我们同时用这条路径所有节点更新了 $low_b$，所以这个影响就消除了，最后的更新也就是充分的了。

最后就充要地得到了 $low_b$。我们发现可以更新 $low_b$ 的节点一定是可以到达 $b$ 的，所以我们可以用拓扑排序依次求得 $low$ 保证充分性。

#### code：

```cpp
#include<bits/stdc++.h>
#define il inline
#define all(x) 	  (x).begin(),(x).end()
#define mem(x,y)  memset((x),(y),sizeof((x)))
#define input(x)  freopen(x,"r",stdin)
#define output(x) freopen(x,"w",stdout)
using namespace std;
using db=double;
using ll=long long;
using ull=unsigned long long;
const int N=2e5+10;
vector<int>tu[N],son[N];
int fa[N][20],dp[N],low[N];
il int lca(int x,int y)
{
	if(dp[x]<dp[y]) swap(x,y);
	for(int i=19;~i;--i) if(dp[fa[x][i]]>=dp[y]) x=fa[x][i];
	if(x==y) return x;
	for(int i=19;~i;--i) if(fa[x][i]^fa[y][i]) x=fa[x][i],y=fa[y][i];
	return fa[x][0];
}
il void dfs(int u)
{
	low[u]=dp[u]=dp[fa[u][0]]+1;
	for(int i=1;i<20;++i) fa[u][i]=fa[fa[u][i-1]][i-1];
	for(auto v:tu[u])
	{
		if(fa[v][0]) continue;
		son[u].push_back(v);
		fa[v][0]=u;
		dfs(v);
	}
}
#define ls (t[i].l)
#define rs (t[i].r)
struct node{int l,r,w;}t[N*30];
int gen[N],cnt=0,n;
il void merge(int &x,int y)
{
	if(!x||!y) return x^=y,void();
	merge(t[x].l,t[y].l);
	merge(t[x].r,t[y].r);
	t[x].w+=t[y].w;
}
il int ask(int q,int w,int l,int r,int i)
{
	if(!i) return 0;
	if(q<=l&&r<=w) return t[i].w;
	int mid=l+r>>1,ans=0;
	if(q<=mid) ans+=ask(q,w,l,mid,ls);
	if(w> mid) ans+=ask(q,w,mid+1,r,rs);
	return ans;
}
il void push(int &i)
{
	if(!ls&&!rs) return i=0,void();
	if(ls&&rs) t[i].w=t[ls].w+t[rs].w;
	else if(ls)t[i].w=t[ls].w;
	else	   t[i].w=t[rs].w;
}
il void del(int q,int w,int l,int r,int &i)
{
	if(!i) return;
	if(q<=l&&r<=w) return i=0,void();
	int mid=l+r>>1;
	if(q<=mid) del(q,w,l,mid,ls);
	if(w> mid) del(q,w,mid+1,r,rs);
	push(i);
}
il void ins(int q,int k,int l,int r,int &i)
{
	if(!i) i=++cnt;
	t[i].w+=k;
	if(l==r) return;
	int mid=l+r>>1;
	if(q<=mid) ins(q,k,l,mid,ls);
	else	   ins(q,k,mid+1,r,rs);	
}
int a[N],ans[N];
vector<int>qwq[N];
il void solve(int u)
{
	for(auto v:son[u])
	{
		solve(v);
		merge(gen[u],gen[v]);
	}
	int tmp=ask(low[u],n,1,n,gen[u]);
	del(low[u],n,1,n,gen[u]);
	ins(low[u],tmp+1,1,n,gen[u]);
	for(auto i:qwq[u]) ans[i]=ask(a[i]+1,n,1,n,gen[u]);
}
int in[N],mn[N][20];
il int Low(int x,int y)
{
	int ans=N;
	if(dp[x]<dp[y]) swap(x,y);
	for(int i=19;~i;--i) if(dp[fa[x][i]]>=dp[y]) ans=min(ans,mn[x][i]),x=fa[x][i];
	return ans;
}
vector<int>tp[N];
il void topu()
{
	queue<int>q;
	q.push(1);
	while(!q.empty())
	{
		int u=q.front();q.pop();
		mn[u][0]=min(low[u],low[fa[u][0]]);
		for(int i=1;i<=19;++i) mn[u][i]=min(mn[u][i-1],mn[fa[u][i-1]][i-1]);
		for(auto v:tp[u]) if(v!=fa[u][0]) low[u]=min(min(low[u],low[v]),Low(v,lca(u,v)));//cout<<v<<' '<<u<<'\n';;
		for(auto v:tu[u]) if(!--in[v]) 	q.push(v);
	}
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	int m,q,x,y;
	cin>>n>>m>>q;
	for(int i=1;i<=m;++i)
	{
		cin>>x>>y;
		tu[x].push_back(y);
		tp[y].push_back(x);
		++in[y];
	}
	for(int i=1;i<=n;++i) sort(all(tu[i]));
	fa[1][0]=1;dfs(1);
	mn[1][0]=1;
	topu();
	for(int i=1;i<=q;++i)
	{
		cin>>a[i]>>x;
		a[i]=dp[a[i]];
		qwq[x].push_back(i);
	}
	solve(1);
	for(int i=1;i<=q;++i) cout<<ans[i]<<'\n';
	return 0;
}
```
