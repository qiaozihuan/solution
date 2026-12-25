简单的小 DS，用来练手很不错。

### 思路浅析：

显然每个市民都是一个询问，即修改一些 $u,v$ 路径上的边
满足花费小于等于某个值的前提下最大化最小边权。

显然边放到点上。

然后看到最大化最小值，想到二分答案，上界显然是 $u,v$ 路径上全部升级后的最大值。

判断是否合法也是平凡的，暴力就是找到 $u,v$ 路径上所有小于二分的 $mid$ 的 $v$，这些显然是必须要改的，统计这些的花费之和是否小于等于花费上限即可。

直观地想到树剖优化该过程，即开值域线段树，二分一个答案后跳链统计小于等于二分下界所需的修改花费之和。

~~完结撒花~~，很遗憾，芝士 $O(q\log^3n)$ 的。

优化是简单的，发现不带修，主席树维护每个点到根的值域线段树，查的时候将 $u,v$ 和 $\operatorname{lca}(u,v)$ 的查询结果差分一下即可。

时间复杂度 $O(n\log^2n)$，轻松解决~~。

### 参考代码：


```cpp
#include<bits/stdc++.h>
#define ll long long
#define INF 214748364719260817ll
using namespace std;
ll n;
ll cnt,head[100005],a[100005];	
ll tot;
set<ll>all_w;
map<ll,ll>tow,to_back;
struct ed
{
	ll v,next;
	ll w,c,cw;
}edge[200005];
void add(ll u,ll v,ll w,ll c,ll cw)
{
	edge[++cnt].v=v;edge[cnt].c=c;edge[cnt].next=head[u];head[u]=cnt;edge[cnt].cw=cw;edge[cnt].w=w;
	edge[++cnt].v=u;edge[cnt].c=c;edge[cnt].next=head[v];head[v]=cnt;edge[cnt].cw=cw;edge[cnt].w=w;
}
struct chairman
{
	int rt[100005],cnt;
	struct tree
	{
		int son[2];
		ll sum;
		
	}tr[4000005];
	#define ls(id) tr[id].son[0]
	#define rs(id) tr[id].son[1]
	void pushup(ll id)
	{
		tr[id].sum=tr[ls(id)].sum+tr[rs(id)].sum;
	}
	void update(int &id,ll l,ll r,ll ml,ll val)
	{
		ll yid=id;
		id=++cnt;tr[id]=tr[yid];
		if(l==r)
		{
			tr[id].sum+=val;return;
		}
		ll mid=l+r>>1;
		if(ml<=mid)update(ls(id),l,mid,ml,val);
		else update(rs(id),1+mid,r,ml,val);
		pushup(id);
	}
	ll query(ll id,ll l,ll r,ll ml,ll mr)
	{
		if(ml>mr)return 0;
		if(!id)return 0;
		if(ml<=l&&r<=mr)return tr[id].sum;
		ll mid=l+r>>1,res=0;
		if(ml<=mid)res+=query(ls(id),l,mid,ml,mr);
		if(mr>mid)res+=query(rs(id),1+mid,r,ml,mr);
		return res;
	}
	#undef ls
	#undef rs
}trx;
ll sz[100005],son[100005],dep[100005];
ll dfn[100005],tp[100005],to[100005],sum,f[100005];
struct SGT
{
	ll tr[400005];
	#define ls(id) id*2
	#define rs(id) id*2+1
	void build(ll id,ll l,ll r)
	{
		if(l==r)
		{
			tr[id]=a[to[l]];return;
		}
		ll mid=l+r>>1;
		build(ls(id),l,mid);
		build(rs(id),1+mid,r);
		tr[id]=min(tr[ls(id)],tr[rs(id)]);
	}
	ll query(ll id,ll l,ll r,ll ml,ll mr)
	{
		if(ml<=l&&r<=mr)return tr[id];
		ll mid=l+r>>1,res=INF;
		if(ml<=mid)res=min(res,query(ls(id),l,mid,ml,mr));
		if(mr>mid)res=min(res,query(rs(id),1+mid,r,ml,mr));
		return res;
	}
}tr;
void dfs(ll id,ll fa)
{
	sz[id]=1;dep[id]=dep[fa]+1;
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v,w=edge[i].w,c=edge[i].c,cw=edge[i].cw;
		if(v==fa)continue;
		trx.rt[v]=trx.rt[id];a[v]=tow[cw];
		f[v]=id;
		trx.update(trx.rt[v],1,tot,tow[w],c);
		dfs(v,id);
		sz[id]+=sz[v];
		if(sz[son[id]]<sz[v])son[id]=v;
	}
}
void dfs2(ll id,ll top)
{
	dfn[id]=++sum;to[sum]=id;tp[id]=top;
	if(son[id])dfs2(son[id],top);
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v;
		if(!dfn[v])dfs2(v,v);
	}
}
ll c;
ll lca(ll u,ll v)
{
	ll minn=INF;
	while(tp[u]!=tp[v])
	{
		if(dep[tp[u]]<dep[tp[v]])swap(u,v);
		minn=min(minn,tr.query(1,1,n,dfn[tp[u]],dfn[u]));
		u=f[tp[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	c=u;
	if(u==v)return minn;
	return min(minn,tr.query(1,1,n,dfn[u]+1,dfn[v]));
}
ll q;
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	ll u,v,w,cc,cw;
	for(ll i=1;i<n;++i)
	{
		cin>>u>>v>>w>>cc>>cw;
		add(u,v,w,cc,cw);
		all_w.insert(w);
		all_w.insert(cw);
	}
	for(auto it:all_w)tow[it]=++tot,to_back[tot]=it;
	dfs(1,0);
	dfs2(1,1);
	tr.build(1,1,n);
	ll a,b,e;
	cin>>q;
	while(q--)
	{
		cin>>a>>b>>e;
		ll l=1,r=lca(a,b),res=1;
		while(l<=r)
		{
			ll mid=l+r>>1;
			if(trx.query(trx.rt[a],1,tot,1,mid-1)+trx.query(trx.rt[b],1,tot,1,mid-1)-2*trx.query(trx.rt[c],1,tot,1,mid-1)<=e)
			res=mid,l=mid+1;
			else r=mid-1;
		}
		cout<<to_back[res]<<'\n';
	}
}
```
