便宜做法。

## 1. 题目分析

转换题意，建设成本本质就是 $1$ 到 $A$ 的路径上，按 $\text{dfn}$ 序从小到大，$C$ 所形成的逆序对个数。

统计路径信息可以使用树链剖分。考虑有推平操作，区间信息的统计可以使用珂朵莉树完成，逆序对就交给树状数组就可以了。在统计逆序对的时候，由于要求严格大于关系，所以相同颜色段内无法产生贡献，所以可以将颜色段合并，符合珂朵莉树的作用。

由于我们在树链剖分跳链的时候，统计的 $[top_u,u]$ 这一段的路径的 $\text{dfn}$ 序是递增的，但我们是从底部开始跳的，也就是说 $\text{dfn}$ 序大的区间会先遍历到，这会对逆序对的统计造成影响，所以我们要二次翻转，即链内部翻转，所有链一起也要进行一次翻转，因为每条链都是 $\text{dfn}$ 序内部递增，但整体每组的 $\text{dfn}$ 是从大到小的，我们想要整体递增，我们就要让每组内部翻转变成内部递减，再整体翻转一下就变成整体递增了。

由于我们进行 $\text{perform}$ 操作后立即进行了 $\text{assign}$ 操作，那么我们的复杂度是均摊 $m\log n$ 的。

> 观察到两次 $\text{split}$ 操作至多增加两个区间；一次 $\text{assign}$ 操作将删除范围内的所有区间并增加一个区间，同时遍历所删除的区间。因此，所遍历的区间数量与所删除的区间数量成线性关系，而每次操作只会增加 $O(1)$ 个区间。由此可得，操作的区间数量关于操作次数（包括初始化）成线性，时间复杂度为均摊 $O(m \log n)$，其中 $m$ 为操作次数，$n$ 为珂朵莉树中最大区间个数（可以认为 $n \leq m$）——引自 OI-Wiki 中《$\text{perform}$ 以后立即对同一区间调用 $\text{assign}$ 的复杂度分析》。

因此我们的复杂度就是 $O(n\log n+m\log^2 n)$ 的。

## 2. 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
typedef long long ll;
vector<pair<ll,ll>>Q;
ll n,idx,h[N],c[N],b[N],dfn[N],dep[N];
ll cnt,t[N],p[N],siz[N],son[N],top[N];
struct edge{ll u,v,nxt;}e[2*N];
inline void add1(ll u,ll v){e[++idx]={u,v,h[u]},h[u]=idx;}
inline ll lowbit(ll x){return x&(-x);}
inline void add2(ll x,ll y){for(ll i=x;i<=n;i+=lowbit(i))t[i]+=y;}
ll query1(ll x){ll res=0;for(ll i=x;i>0;i-=lowbit(i))res+=t[i];return res;}
struct node
{
	ll l,r;
	mutable ll v;
	node(ll a=0,ll b=-1,ll c=0):l(a),r(b),v(c){}
	friend bool operator<(node a,node b){return a.l<b.l;}
};
set<node>s;
vector<node>F;
auto split(ll pos)
{
	auto it=s.lower_bound(node(pos));
	if(it!=s.end()&&it->l==pos)return it;
	it--;ll l=it->l,r=it->r,v=it->v;
	s.erase(it),s.insert(node(l,pos-1,v));
	return s.insert(node(pos,r,v)).first;
}
void assign(ll l,ll r,ll k)
{
	auto it2=split(r+1),it1=split(l);
	s.erase(it1,it2),s.insert(node(l,r,k));
}
void query2(ll l,ll r)
{
	vector<node>G;
	auto it2=split(r+1),it1=split(l);
	for(auto it=it1;it!=it2;it++)G.emplace_back(*it);
	reverse(begin(G),end(G));
	for(auto x:G)F.emplace_back(x);
}
void dfs1(ll u,ll fa)
{
	dep[u]=dep[fa]+1,p[u]=fa,siz[u]=1;
	for(ll i=h[u];i!=-1;i=e[i].nxt)
	{
		ll v=e[i].v;
		if(v==fa)continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(!son[u]||siz[son[u]]<siz[v])son[u]=v;
	}
}
void dfs2(ll u,ll t)
{
	top[u]=t,dfn[u]=++cnt;
	if(!son[u])return;
	dfs2(son[u],t);
	for(ll i=h[u];i!=-1;i=e[i].nxt)
	{
		ll v=e[i].v;
		if(v!=p[u]&&v!=son[u])dfs2(v,v);
	}
}
void update(ll u,ll v,ll k)
{
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		assign(dfn[top[u]],dfn[u],k);
		u=p[top[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	assign(dfn[u],dfn[v],k);
}
ll query3(ll u,ll v)
{
	F.clear();
	ll res=0,pos=0;
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		query2(dfn[top[u]],dfn[u]);
		u=p[top[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	query2(dfn[u],dfn[v]),reverse(begin(F),end(F));
	for(auto x:F)pos+=x.r-x.l+1,add2(x.v,x.r-x.l+1),res+=(x.r-x.l+1)*(pos-query1(x.v));
	for(auto x:F)add2(x.v,-(x.r-x.l+1));
	return res;
}
int main()
{
	scanf("%lld",&n);
	memset(h,-1,sizeof(h));
	for(ll i=1;i<=n;i++)scanf("%lld",&c[i]),b[i]=c[i];
	sort(b+1,b+1+n);ll pos=unique(b+1,b+1+n)-b-1;
	for(ll i=1;i<=n;i++)c[i]=lower_bound(b+1,b+1+pos,c[i])-b;
	for(ll i=1;i<n;i++)
	{
		ll a,b;
		scanf("%lld%lld",&a,&b);
		add1(a,b),add1(b,a);
		Q.emplace_back(a,b);
	}
	dfs1(1,0),dfs2(1,1);
	for(ll i=1;i<=n;i++)s.insert(node(dfn[i],dfn[i],c[i]));
	s.insert(node(n+1,n+1,0));
	for(auto x:Q)printf("%lld\n",query3(1,x.first)),update(1,x.first,c[x.second]);
	return 0;
}
```
