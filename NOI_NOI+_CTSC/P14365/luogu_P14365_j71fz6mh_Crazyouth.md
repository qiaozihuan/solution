## 分析

考虑到它是先找区间再推平的操作，不难想到有 odt。然后因为它这个建设的成本看着就很像逆序对，所以可以把 odt 每个段长度存进树状数组里面，做类似求逆序对个数的东西。这个题就只是把序列上的东西拉到树上了，所以再加一个树剖。求每次的成本是一次 odt 的 perform，之后会立刻对同一区间进行 assign，于是复杂度是 $O(n\log n)$，套上树剖，总复杂度 $O(n\log^2n)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+10;
int dfn[N],tr[N],son[N],dep[N],sz[N],fa[N],top[N],dfncnt=0,len,ori[N],c[N];
vector<int> G[N];
vector<pair<int,int>> del;
struct itv
{
	int l,r,type;
	itv(int l,int r,int type): l(l),r(r),type(type) {}
	bool operator<(const itv &b)const
	{
		if(l!=b.l) return l<b.l;
		return r<b.r;
	}
};
set<itv> st;
void dfs1(int u,int f)
{
	fa[u]=f;
	dep[u]=dep[f]+1;
	sz[u]=1;
	for(auto v:G[u])
	{
		if(v==f) continue;
		dfs1(v,u);
		sz[u]+=sz[v];
		if(sz[v]>sz[son[u]]) son[u]=v;
	}
}
void dfs2(int u,int t)
{
	dfn[u]=++dfncnt;
	top[u]=t;
	if(son[u]) dfs2(son[u],t);
	for(auto v:G[u]) if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
}
auto split(int x)
{
	auto it=st.lower_bound(itv(x,0,0));
	if(it!=st.end()&&it->l==x) return it;
	it--;
	int l=it->l,r=it->r,type=it->type;
	st.erase(it);
	st.insert(itv(l,x-1,type));
	return st.insert(itv(x,r,type)).first;
}
void assign(int l,int r,int type)
{
	auto itr=split(r+1),itl=split(l);
	if(type==prev(itl)->type) itl--,l=itl->l;
	if(type==itr->type) r=itr->r,itr++;
	st.erase(itl,itr);
	st.insert(itv(l,r,type));
}
void upd(int k,int c)
{
	while(k<=len)
	{
		tr[k]+=c;
		k+=k&-k;
	}
}
int qry(int k)
{
	int ret=0;
	while(k)
	{
		ret+=tr[k];
		k-=k&-k;
	}
	return ret;
}
int perform(int l,int r)
{
	auto itl=--st.upper_bound(itv(l,1e9,1e9)),itr=--st.upper_bound(itv(r,1e9,1e9));
	int ans=0;
	while(prev(itl)!=itr)
	{
		int nl=max(l,itr->l),nr=min(r,itr->r),ntype=itr->type;
		ans+=qry(ntype-1)*(nr-nl+1);
		upd(ntype,nr-nl+1); 
		del.push_back({ntype,nr-nl+1});
		itr--;
	}
	return ans;
}
int qtr(int x,int type)
{
	int ans=0;
	while(top[x]!=1)
	{
		ans+=perform(dfn[top[x]],dfn[x]);
		assign(dfn[top[x]],dfn[x],type);
		x=fa[top[x]];
	}
	ans+=perform(dfn[top[x]],dfn[x]);
	assign(dfn[top[x]],dfn[x],type);
	x=fa[top[x]];
	for(auto [k,v]:del) upd(k,-v);
	del.clear();
	return ans;
}
struct edge
{
	int u,v;
}e[N];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int n;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>c[i],ori[i]=c[i];
	sort(ori+1,ori+n+1);
	len=unique(ori+1,ori+n+1)-ori-1;
	for(int i=1;i<=n;i++) c[i]=lower_bound(ori+1,ori+len+1,c[i])-ori;
	st.insert(itv(1,n+1,0));
	for(int i=1;i<n;i++) cin>>e[i].u>>e[i].v,G[e[i].u].push_back(e[i].v);
	dfs1(1,0);
	dfs2(1,1);
	for(int i=1;i<=n;i++) assign(dfn[i],dfn[i],c[i]);
	for(int i=1;i<n;i++) cout<<qtr(e[i].u,c[e[i].v])<<'\n';
}
