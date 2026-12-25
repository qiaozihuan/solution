出题人因为搞了些奇异搞笑的线性假算造了一万年本题。

首先你会发现每颗树的根是很特别的，如果它被选入了，这颗树就不能选点了，考虑你后面选的点的后面必须有它的祖先，递归考虑下去你会发现你必须要根在后面，然而你的根已经用掉了。

其次考虑如何快速维护序列加入新的点它对应的树当前是否合法。除了放入数量合法以外，维护没有祖先或有祖先在后面的条件就相当于是单点赋不合法，子树除子树根外清空不合法，使用线段树按 dfs 序维护即可。检查当前点是否需要赋不合法标记考虑看线段树上到它这里是否存在清空标记即可（存在意味着它至少有一个祖先在它之前入选）。

在下面过程中每放入一个新的点就用上述手段维护插入序列点已经合法的树的数量，达到树的总数就立马结束。

既然是字典序最小，考虑直接按编号从 $1\sim n$ 扫看每个点是否可以放入。

如果当前点 $i$ 是根且对应树 $t$ 放置点数在此之前 $<l_s-1$ 则跳过，等到树 $t$ 放置点数达到 $l_s-1$ 时放入 $i$ 并不再放入这棵树的点；否则直接放入并不再放入这棵树的点。


若不是根且放置点数 $<r_s-1$ 直接放入即可，否则暴力扫整颗树找到最小的放入后可以让整颗树变得合法的点 $x$（祖先没有点选入，自己没有被选，子树内包含所有当前不合法的点），跳过中间所有这颗树的点，等到扫到 $x$ 的时放入 $x$ 并不再放入这棵树的点。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=500000;
ll n,ts;
vector<ll>rt,e[MAXN+5];
ll l[MAXN+5],r[MAXN+5],cs[MAXN+5],wc[MAXN+5];
ll dfn[MAXN+5],cot,dep[MAXN+5],f[MAXN+5],to[MAXN+5],from[MAXN+5],s[MAXN+5];
bool bk[MAXN+5],mc[MAXN+5];
void dfs(ll id,ll rt)
{
	dep[id]=dep[f[id]]+1;to[dfn[id]=++cot]=id;from[id]=rt;s[id]=1;
	for(auto v:e[id])f[v]=id,dfs(v,rt),s[id]+=s[v];
}
vector<ll>ls;
ll sz[MAXN+5];
void dfs2(ll id,ll mt)
{
	sz[id]=0;
	if(wc[id])sz[id]=(mt?(mt<wc[id]):0);
	else if(!mt)ls.emplace_back(id);
	mt=max(mt,wc[id]);
	for(auto v:e[id])dfs2(v,mt),sz[id]+=sz[v];
}
#define ls(id) id*2
#define rs(id) id*2+1
bool cl[MAXN*4+5],tr[MAXN*4+5];
void pushup(ll id)
{
	tr[id]=tr[ls(id)]|tr[rs(id)];
}
void add_tag(ll id)
{
	tr[id]=0;cl[id]=1;
}
void pushdown(ll id)
{
	if(!cl[id])return;
	add_tag(ls(id));
	add_tag(rs(id));
	cl[id]=0;
}
void update(ll id,ll l,ll r,ll ml)
{
	if(l==r)
	{
		if(cl[id])tr[id]=1;
		return;
	}
	pushdown(id);
	ll mid=l+r>>1;
	if(ml<=mid)update(ls(id),l,mid,ml);
	else update(rs(id),1+mid,r,ml);
	pushup(id);
}
void clear(ll id,ll l,ll r,ll ml,ll mr)
{
	if(ml>mr)return;
	if(ml<=l&&r<=mr)
	{
		add_tag(id);return;
	}
	pushdown(id);
	ll mid=l+r>>1;
	if(ml<=mid)clear(ls(id),l,mid,ml,mr);
	if(mr>mid)clear(rs(id),1+mid,r,ml,mr);
	pushup(id);
}
bool query(ll id,ll l,ll r,ll ml,ll mr)
{
	if(ml<=l&&r<=mr)return tr[id];
	ll mid=l+r>>1;
	bool res=0;
	pushdown(id);
	if(ml<=mid)res|=query(ls(id),l,mid,ml,mr);
	if(mr>mid)res|=query(rs(id),1+mid,r,ml,mr);
	pushup(id);
	return res;
}
ll af;
vector<ll>ans;
void insert(ll i)
{
	ll rt=from[i];
	af-=(query(1,1,n,dfn[rt],dfn[rt]+s[rt]-1)==0&&l[rt]<=cs[rt]&&cs[rt]<=r[rt]);
	++cs[rt];ans.emplace_back(i);wc[i]=ans.size();
	update(1,1,n,dfn[i]);
	clear(1,1,n,dfn[i]+1,dfn[i]+s[i]-1);
	af+=(query(1,1,n,dfn[rt],dfn[rt]+s[rt]-1)==0&&l[rt]<=cs[rt]&&cs[rt]<=r[rt]);
	if(i==rt)bk[rt]=1;
	if(af==ts)
	{
		cout<<ans.size()<<'\n';
		for(auto it:ans)cout<<it<<' ';
		exit(0);
	}
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	ll u;
	for(ll i=1;i<=n;++i)
	{
		cin>>u;
		if(u==0)cin>>l[i]>>r[i],rt.emplace_back(i),++ts;
		else e[u].emplace_back(i);
	}
	for(auto x:rt)dfs(x,x);
	for(ll i=1;i<=n;++i)
	{
		if(mc[i])
		insert(i);
		if(bk[from[i]])continue;
		if(from[i]==i)
		{
			if(cs[i]+1>=l[i])
			insert(i);
			else continue;
		}
		else
		{
			if(cs[from[i]]+1>=l[from[i]]&&from[i]<i)
			insert(from[i]);
			else if(cs[from[i]]+1<r[from[i]])
			insert(i);
			if(cs[from[i]]+1>=l[from[i]]&&from[i]<i)
			insert(from[i]);
			else if(cs[from[i]]+1==r[from[i]])
			{
				ls.clear();
				dfs2(from[i],0);
				ll minv=19260817;
				for(auto it:ls)
					if(sz[it]==sz[from[i]])
						minv=min(minv,it);
				if(minv==i)
					insert(i);
				else
					mc[minv]=1;
				bk[from[i]]=1;
			}
		}
	}
}
```
