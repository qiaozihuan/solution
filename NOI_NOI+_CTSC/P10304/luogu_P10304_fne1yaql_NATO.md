**$\color{red}{喜报：主播已经摆脱了数据结构综合征变成了彻底的唐氏！（}$**

考前补篇一直放着没写完的题解攒攒 RP，~~一定要早考，大考，考大数据结构啊~~。

### 思路浅析：

考虑不走 $a$ 到 $b$ 这一部分路径怎么走到 $b$ 子树内的点。

发现必然是形如沿优先修建的道路从 $1$ 走到 $a$ 及其之前的某个点后借助非优先修建的道路走，最后再跳到 $b$ 的子树内。

考虑我们让“沿优先修建的道路从 $1$ 走到 $a$ 及其之前的某个点”这一段尽可能短是不劣的（我显然让这一段深度最深的点最浅才能尽可能不在 $a$ 下面），考虑对于每个点求出这个最浅深度（对于点 $u$，我们称这个深度为 $minn_u$）。

考虑一条非树边对 $v$ 的影响（假设出发点为 $u$，到达点为 $v$）。

考虑我是在考虑 $v$ 的祖先节点的某一段被干掉了，则 $u,v$ LCA 以上点是无用的，就只有 $u$ 到 $LCA(u,v)$ 这一段的点是有用的，用这一段求出的最浅点更新即可，可以通过倍增查询最浅深度。

具体实现时，考虑 $u,v$ 这样一条非树边必然是由后加入树的点指向先加入树的点的，故我们遍历树的顺序应与建树顺序相反，按题意模拟建树后把每个点的出边 `reverse` 一下即可。

考虑如何统计 $b$ 子树内的答案。

考虑一个 $b$ 子树内的点若要可以不走 $b$ 到 $a$ 这一段路径应该满足什么条件。

由于倒过来看我始终只能往上走，那么必然是走到这个点到 $b$ 的路径上某一个点后往上面跳，既这个点到 $b$ 点这一段存在一个点的 $minn$ 值小于等于 $a$ 点的深度。

考虑维护子树内每个点到子树根节点的最小 $minn$ 值。

考虑若已知一个点子树内不考虑这个点时其它点到该点的 $minn$ 值后干什么。

注意到显然我这个点是子树内所有点的祖先，故直接将到该点 $minn$ 值大于该点 $minn$ 值的点的最小 $minn$ 值赋为该点 $minn$ 值即可。

对于每个询问在 $b$ 点查询最小 $minn$ 值小于等于 $a$ 点深度的点的个数即可。

实现即一颗支持清空，单点加，区间查和，合并值域线段树即可。

时空复杂度均为 $O(n\log n)$。

#### 参考代码：


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll n,m,q;
vector<ll>te[200005],be[200005];
set<ll>ue[200005];
bool vis[200005];
ll fa[200005];
ll f[200005][20],fminn[200005][20],lg[200005],dep[200005];
ll d[200005];
ll get_lca(ll u,ll v)
{
	if(u==v)return u;
	if(dep[u]<dep[v])swap(u,v);
	for(ll j=lg[dep[u]];j>=0;--j)
		if(dep[f[u][j]]>=dep[v])u=f[u][j];
	if(u==v)return u;
	for(ll j=lg[dep[u]];j>=0;--j)
		if(f[u][j]!=f[v][j])u=f[u][j],v=f[v][j];
	return f[u][0];
}
ll get_min(ll u,ll s)
{
	ll res=d[u];
	for(ll j=lg[dep[u]];j>=0;--j)
		if(dep[f[u][j]]>=dep[s])
		{
			res=min(res,fminn[u][j]);
			u=f[u][j];
		}
	return res;
}
void dfs(ll id)
{
	for(auto v:te[id])
	{
		d[v]=dep[v]=dep[id]+1;
		f[v][0]=id;
		for(ll i=1;i<=lg[dep[v]];++i)f[v][i]=f[f[v][i-1]][i-1];
		for(auto u:be[v])d[v]=min(d[v],get_min(u,get_lca(u,v)));
		fminn[v][0]=min(d[v],d[id]);
		for(ll i=1;i<=lg[dep[v]];++i)fminn[v][i]=min(fminn[v][i-1],fminn[f[v][i-1]][i-1]);
		dfs(v);
	}
}
struct px
{
	ll u,uid;
};
vector<px>ask[200005];
ll ans[200005],sz[200005];
int rt[200005],cot;
struct tree
{
	int son[2];
	ll sz;
	bool clear;
}tr[6400005];
#define ls(id) tr[id].son[0]
#define rs(id) tr[id].son[1]
void clean(ll id)
{
	tr[id].sz=0;tr[id].clear=1;
}
void pushdown(ll id)
{
	if(!tr[id].clear)return;
	if(ls(id))clean(ls(id));
	if(rs(id))clean(rs(id));
	tr[id].clear=0;
}
void pushup(ll id)
{
	tr[id].sz=tr[ls(id)].sz+tr[rs(id)].sz;
}
void gc(int id,ll l,ll r,ll ml,ll mr)
{
	if(!id||ml>mr)return;
	if(ml<=l&&r<=mr)
	{
		clean(id);return;
	}
	pushdown(id);
	ll mid=l+r>>1;
	if(ml<=mid)gc(ls(id),l,mid,ml,mr);
	if(mr>mid)gc(rs(id),1+mid,r,ml,mr);
	pushup(id);
}
void update(int &id,ll l,ll r,ll ml,ll val)
{
	if(!id)id=++cot;
	if(l==r)
	{
		tr[id].sz+=val;return;
	}
	pushdown(id);
	ll mid=l+r>>1;
	if(ml<=mid)update(ls(id),l,mid,ml,val);
	else update(rs(id),1+mid,r,ml,val);
	pushup(id);
}
ll query(ll id,ll l,ll r,ll ml,ll mr)
{
	if(!id||ml>mr)return 0;
	if(ml<=l&&r<=mr)return tr[id].sz;
	ll mid=l+r>>1,res;
	pushdown(id);
	if(mr<=mid)res=query(ls(id),l,mid,ml,mr);
	else if(ml>mid)res=query(rs(id),1+mid,r,ml,mr);
	else res=query(ls(id),l,mid,ml,mr)+query(rs(id),1+mid,r,ml,mr);
	pushup(id);
	return res;
}
ll merge(ll id1,ll id2,ll l,ll r)
{
	if(!id1||!id2)return id1+id2;
	if(l==r)
	{
		tr[id1].sz+=tr[id2].sz;return id1;
	}
	pushdown(id1);pushdown(id2);
	ll mid=l+r>>1;
	if(!ls(id1)||!ls(id2))ls(id1)=(ls(id1)+ls(id2));else ls(id1)=merge(ls(id1),ls(id2),l,mid);
	if(!rs(id1)||!rs(id2))rs(id1)=(rs(id1)+rs(id2));else rs(id1)=merge(rs(id1),rs(id2),1+mid,r);
	pushup(id1);
	return id1;
}
void get_res(ll id)
{
	sz[id]=1;
	for(auto v:te[id])
	{
		get_res(v);
		rt[id]=merge(rt[id],rt[v],1,n);
		sz[id]+=sz[v];
	}
	update(rt[id],1,n,d[id],1+query(rt[id],1,n,d[id]+1,n));
	gc(rt[id],1,n,d[id]+1,n);
	for(auto u:ask[id])
	ans[u.uid]=sz[id]-query(rt[id],1,n,1,dep[u.u]);
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	for(ll i=1;i<=n;++i)lg[i]=lg[i>>1]+1;
	ll u,v;
	for(ll i=1;i<=m;++i)cin>>u>>v,ue[u].insert(v);
	ll x=1;
	while(x)
	{
		if(!ue[x].size())x=fa[x];
		else
		{
			ll v=*ue[x].begin();
			if(!vis[v])
			{
				vis[v]=1;fa[v]=x;
				ue[x].erase(v);
				te[x].emplace_back(v);
				x=v;
			}
			else be[v].emplace_back(x),ue[x].erase(v);
		}
	}
	for(ll i=1;i<=n;++i)
	reverse(te[i].begin(),te[i].end());
	dep[1]=d[1]=1;
	dfs(1);
	for(ll i=1;i<=q;++i)cin>>u>>v,ask[v].emplace_back((px){u,i});
	get_res(1);
	for(ll i=1;i<=q;++i)cout<<ans[i]<<'\n';
}//此去泉台招旧部，旌旗十万斩阎罗！
```
