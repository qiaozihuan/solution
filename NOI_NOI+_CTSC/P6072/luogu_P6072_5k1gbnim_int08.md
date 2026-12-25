## 前言
我能在得了痴呆症的情况下通过这道题目吗？

# Solution
由于两条链不交，总是能找到一条边使得两条链在这条边的两侧，枚举这条边。

然后简单做一个树上差分，现在题目变为：

给一棵树，点带权，对每个 $i\in[1,n]$，求出 $i$ 子树内选两点的异或最大值和 $i$ 子树外选两点的异或最大值。

首先一个集合求选两数异或最大值显然用 `0-1 Trie` 来做支持一个一个加入并动态维护答案，所以对于前者，显然可以使用 dsu on tree 的技巧配合 `0-1 Trie` 做到 $O(n\log n\log w)$。

子树外咋办啊？似乎这个最大值不太支持删除的动态维护。

考虑上 [P7124](https://www.luogu.com.cn/problem/P7124)（子树补集不删除莫队）的 Trick，就可以也在 $O(n\log n\log w)$ 时间内解决。

不过重剖然后哈夫曼树长作不可写状，故使用[那道题第一篇题解](https://www.luogu.com.cn/article/061zkdcu)分治做法，前面的子树内也改用分治解决。

最终复杂度 $O(n\log n\log w)$。
## AC Code


```cpp
#include<bits/stdc++.h>
using namespace std;
const int mx=(1<<30)-1;
#define N 514514
#define vep vector<pair<int,int> >
int rt,ls[N*61],rs[N*61],val[N*61],cnt;
#define mid (l+r>>1)
#define ca rt,0,mx
void change(int &o,int l,int r,int x,int v)
{
	if(!o) o=++cnt;
	val[o]+=v;
	if(l==r) return;
	if(x<=mid) change(ls[o],l,mid,x,v);
	if(x>mid) change(rs[o],mid+1,r,x,v);
}
int ask(int o,int l,int r,int x)
{
	if(!val[o]) return 0;
	if(l==r) return l^x;
	int b=(r-l+1)/2;
	if((x&b)&&val[ls[o]]||!(x&b)&&!val[rs[o]]) return ask(ls[o],l,mid,x);
	else return ask(rs[o],mid+1,r,x);
}
vector<pair<int,int> > ed[N];
int va[N],sz[N],dfn[N],df,nfd[N];
int n,i,T;
vep q1,q2;
void dfs(int u,int fa)
{
	sz[u]=1;
	dfn[u]=++df;nfd[df]=u;
	for(auto x:ed[u]) if(x.first!=fa)
	{
		int v=x.first,w=x.second;
		va[v]=va[u]^w;
		dfs(v,u);
		sz[u]+=sz[v]; 
	}
	q1.push_back({dfn[u],dfn[u]+sz[u]-1});q2.push_back({dfn[u],dfn[u]+sz[u]-1});
}
int ans1[N],ans2[N],ans;
#undef mid
void solve1(vep q,int l,int r)
{
	if(!q.size()) return;
	if(l==r)
	{
		ans1[nfd[l]]=ans;
		return;
	}
	int mid=(l+r)>>1;
	vep lq,rq;
	lq.clear(),rq.clear();
	int lp=l-1,rp=r+1;
	int anb=ans;
	for(auto x:q)
	{
		if(x.first>mid) rq.push_back(x);
		else if(x.second<=mid) lq.push_back(x);
		else
		{
			while(lp<x.first-1) change(ca,va[nfd[++lp]],1),ans=max(ans,ask(ca,va[nfd[lp]]));
			while(rp>x.second+1) change(ca,va[nfd[--rp]],1),ans=max(ans,ask(ca,va[nfd[rp]]));
			ans1[nfd[lp+1]]=ans;
		}
	}
	while(lp>=l) change(ca,va[nfd[lp--]],-1);
	while(rp<=r) change(ca,va[nfd[rp++]],-1);
	ans=anb;
	while(lp<mid) change(ca,va[nfd[++lp]],1),ans=max(ans,ask(ca,va[nfd[lp]]));
	solve1(rq,mid+1,r);
	while(lp>=l) change(ca,va[nfd[lp--]],-1);
	ans=anb;
	while(rp>mid+1) change(ca,va[nfd[--rp]],1),ans=max(ans,ask(ca,va[nfd[rp]]));
	solve1(lq,l,mid);
	while(rp<=r) change(ca,va[nfd[rp++]],-1);
	ans=anb;
	lq.clear(),rq.clear(),q.clear();
}
void solve2(vep q,int l,int r)
{
	if(!q.size()) return;
	if(l==r)
	{
		ans2[nfd[l]]=ans=0;
		return;
	}
	int mid=(l+r)>>1;
	vep lq,rq;
	lq.clear(),rq.clear();
	int lp=mid+1,rp=mid,ans=0;
	for(auto x:q)
	{
		if(x.first>mid) rq.push_back(x);
		else if(x.second<=mid) lq.push_back(x);
		else
		{
			while(rp<x.second) change(ca,va[nfd[++rp]],1),ans=max(ans,ask(ca,va[nfd[rp]]));
			while(lp>x.first) change(ca,va[nfd[--lp]],1),ans=max(ans,ask(ca,va[nfd[lp]]));
			ans2[nfd[lp]]=ans;
		}
	}
	while(lp<=mid) change(ca,va[nfd[lp++]],-1);
	while(rp>mid) change(ca,va[nfd[rp--]],-1);
	ans=0;
	solve2(rq,mid+1,r);
	solve2(lq,l,mid);
	lq.clear(),rq.clear(),q.clear();
}
int op;
int main()
{
	cin.tie(0)->sync_with_stdio(0);cout.tie(0);
	T=1;
	while(T--)
	{
		cin>>n;
		for(i=1;i<n;i++)
		{
			int u,v,w;
			cin>>u>>v>>w;
			ed[u].push_back({v,w}),ed[v].push_back({u,w}); 
		}
		dfs(1,0);
		sort(q1.begin(),q1.end());
		sort(q2.begin(),q2.end());reverse(q2.begin(),q2.end());
		solve1(q1,1,n);
		solve2(q2,1,n);
		int ann=0;
		for(i=2;i<=n;i++) ann=max(ann,ans1[i]+ans2[i]);
		cout<<ann<<endl;
		for(i=0;i<=n;i++) ans1[i]=ans2[i]=ans=va[i]=sz[i]=dfn[i]=df=nfd[i]=0,ed[i].clear();
		q1.clear(),q2.clear();
		for(i=0;i<=cnt;i++) ls[i]=rs[i]=val[i]=0;cnt=rt=0;
	}
}
```
# The End.
