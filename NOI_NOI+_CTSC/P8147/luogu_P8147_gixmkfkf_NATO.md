棒棒糖题目。

看到多模匹配直接建 AC 机搞出 fail 树，走到一个点即它祖先链加，你搞出经过点的虚树，一个点到它父亲所对应的那条链上面的所有串出现次数相同，$k$ 大直接二分答案，因为知道出现次数，所以可以算出每个点对应的链上的串需要的权值大小，差分掉链，即查一个点到根权值 $\ge $ 某个数的串数量，建个主席树完事。

时间复杂度 $n\log n\log v$，评价为 ACAM+虚树+主席树瞎几把缝起来的睡觉题。

代码：

```cpp
#include<bits/stdc++.h>
#define ll int
#define INF 1000000000
using namespace std;
const int MAXV=1000;
ll n,m;
struct SB
{
	struct ACAM
	{
		ll son[4],fail;
		vector<ll>s;
	}tr[500005];
	ll cot;
	void insert(string s,ll v)
	{
		ll now=0;
		for(ll i=0;i<s.size();++i)
		{
			if(!tr[now].son[s[i]-'a'])tr[now].son[s[i]-'a']=++cot;
			now=tr[now].son[s[i]-'a'];
		} 
		tr[now].s.emplace_back(v);
	}
	void bfs()
	{
		queue<ll>k;
		for(ll i=0;i<4;++i)
			if(tr[0].son[i])
			k.emplace(tr[0].son[i]);
		while(!k.empty())
		{
			ll id=k.front();k.pop();
			for(ll i=0;i<4;++i)
				if(tr[id].son[i])
				{
					k.emplace(tr[id].son[i]);
					tr[tr[id].son[i]].fail=tr[tr[id].fail].son[i];
				}
				else
				tr[id].son[i]=tr[tr[id].fail].son[i];
		}
	}
}s;
ll dep[500005];
ll lf[500005],f[500005];
ll rt[500005],tot;
struct tree
{
	ll son[2],sum;
}tr[10000005];
#define ls(id) tr[id].son[0]
#define rs(id) tr[id].son[1]
void update(ll &id,ll l,ll r,ll ml)
{
	ll yid=id;
	tr[id=++tot]=tr[yid];
	++tr[id].sum;
	if(l==r)return;
	ll mid=l+r>>1;
	if(ml<=mid)update(ls(id),l,mid,ml);
	else update(rs(id),1+mid,r,ml);
}
ll query(ll id,ll l,ll r,ll mr)
{
	if(mr<l)return 0;
	if(r<=mr)return tr[id].sum;
	ll mid=l+r>>1;
	if(mr<=mid)return query(ls(id),l,mid,mr);
	return tr[ls(id)].sum+query(rs(id),mid+1,r,mr);
}
vector<ll>e[500005];
ll cnt,dfn[500005];
void dfs(ll id)
{
	f[id]=s.tr[id].fail;
	dep[id]=dep[f[id]]+1;dfn[id]=++cnt;
	lf[id]=(dep[lf[f[id]]]-dep[f[id]]==dep[lf[lf[f[id]]]]-dep[lf[f[id]]])?f[id]:lf[lf[f[id]]];
	rt[id]=rt[f[id]];
	for(auto it:s.tr[id].s)update(rt[id],1,MAXV,it);
	for(auto v:e[id])dfs(v);
}
ll get_lca(ll u,ll v)
{
	if(dep[u]<dep[v])swap(u,v);
	while(dep[u]!=dep[v])
		if(dep[lf[u]]>=dep[v])
		u=lf[u];
		else u=f[u];
	if(u==v)return u;
	while(f[u]!=f[v])
		if(lf[u]!=lf[v])
		u=lf[u],v=lf[v];
		else u=f[u],v=f[v];
	return f[u];
}
ll sz[500005];
bool vis[500005];
bool cmp(ll a,ll b)
{
	return dfn[a]<dfn[b];
}
ll zk;
void dsf(ll id,ll fa)
{
	if(id)zk-=tr[rt[id]].sum-tr[rt[fa]].sum;
	for(auto v:e[id])
	dsf(v,id),sz[id]+=sz[v];
}
ll get_val(ll id,ll fa,ll val)
{
	ll res=0;
	if(id)res=query(rt[id],1,MAXV,val/sz[id])-query(rt[fa],1,MAXV,val/sz[id]);	
	for(auto v:e[id])res+=get_val(v,id,val);
	return res;
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	string sb;
	ll v,k;
	for(ll i=1;i<=n;++i)cin>>sb>>v,s.insert(sb,v);
	s.bfs();
	for(ll i=1;i<=s.cot;++i)e[s.tr[i].fail].emplace_back(i);
	dfs(0);
	for(ll i=0;i<=s.cot;++i)e[i].clear();
	while(m--)
	{
		cin>>sb>>k;
		k=m-k+1;
		vector<ll>use;
		use.emplace_back(0);
		vis[0]=1;zk=m;
		ll now=0;
		for(ll i=0;i<sb.size();++i)
		{
			while(now&&!s.tr[now].son[sb[i]-'a'])now=s.tr[now].fail;
			now=s.tr[now].son[sb[i]-'a'];
			++sz[now];
			if(!vis[now])
			vis[now]=1,use.emplace_back(now);
		}
		vector<ll>ls;
		for(auto it:use)vis[it]=0,ls.emplace_back(it);
		sort(use.begin(),use.end(),cmp);
		for(ll i=1;i<use.size();++i)ls.emplace_back(get_lca(use[i-1],use[i]));
		sort(ls.begin(),ls.end(),cmp);
		ll t=unique(ls.begin(),ls.end())-ls.begin()-1;
		for(ll i=1;i<=t;++i)
		e[get_lca(ls[i-1],ls[i])].emplace_back(ls[i]);
		dsf(0,0);
		if(k<=zk)cout<<0<<'\n';
		else
		{
			ll l=1,r=INF,res=INF;
			while(l<=r)
			{
				ll mid=l+r>>1;
				if(get_val(0,0,mid)+zk>=k)res=mid,r=mid-1;
				else l=mid+1;
			}
			cout<<res<<'\n';
		}
		for(auto it:ls)e[it].clear(),sz[it]=0;
	}
}
```
