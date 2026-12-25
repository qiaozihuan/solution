考前写傻逼题目题解环节。。。

我们洛谷乱评难度是这样的。

好的看到这个题你就知道每个 `b` 是独立的。

从后往前扫 $m$，对于每个 `b` 尝试维护一个使它合法的 $r$。

你发现每个 `b` 这个 $r$ 变化只有 $O(1)$ 次，具体是这样的：

1. 加入时你找到它后面第一个 `s` 的结点 $u$，找到以建的 `b` 点为根的树除开 $u$ 所在那一整个子树外最近的 `s` 的时间，减去 $1$ 就是最开始的 $r$。
2. 接着找前面离当前最近的除开 $u$ 所在那一整个子树外最近的 `s` 的时间，扫到那里 $r$ 修改为 $u$ 的时间 $-1$。
3. 最后找前面离当前最近的 `s` 的结点 $v$，仍然除开它所在那一整个子树，找前面最近的 `s`，扫到那里 $r$ 直接改为没有（一直合法）。

记得特判下找到点和 `b` 所在点相同情况即可。

正反各扫一边，把 `s` 的时间加 dfn 序上，线段树维护最大最小时间即可（除开一整个子树可以拆为至多两个 dfn 区间）。

能维护 $r$ 后即区间加减 $1$，查询最右的为 $0$ 的位置，再搞颗线段树即可。

鉴定为垃圾傻逼细节题 /tuu。

时间复杂度 $O(n\log n)$。

代码：

```
#include<bits/stdc++.h>
#define ll int
#define INF 19260817
using namespace std;
//把 s 拉出来建虚树和把 s 与 b 拉出来建虚树信息不变
ll n,m;
struct xp
{
	char b;
	ll a;
}o[100005];
ll head[100005],cnt;
struct ed
{
	ll v,next;
}edge[200005];
void add(ll u,ll v)
{
	edge[++cnt].v=v;edge[cnt].next=head[u];head[u]=cnt;
	edge[++cnt].v=u;edge[cnt].next=head[v];head[v]=cnt;
}
struct px
{
	ll t,uid;
	px(ll val=0,ll id=0)
	{
		t=val;uid=id;
	}
	bool operator<(const px&b)const
	{
		return t<b.t;
	}
	bool operator>(const px&b)const
	{
		return t>b.t;
	}
	bool operator==(const px&b)const
	{
		return (b.t==t&&uid==b.uid);
	}
};
#define ls(id) id*2
#define rs(id) id*2+1
struct tree
{
	px minn,maxn;
	tree()
	{
		minn=px(INF,0);maxn=px(-INF,0);
	}
	tree operator+(const tree&b)const
	{
		tree res;
		res.minn=min(minn,b.minn);
		res.maxn=max(maxn,b.maxn);
		return res;
	}
}a[100005];
struct minmax
{
	tree tr[400005];
	void build(ll id,ll l,ll r)
	{
		tr[id]=tree();
		if(l==r)return;
		ll mid=l+r>>1;
		build(ls(id),l,mid);
		build(rs(id),1+mid,r);
	}
	void update(ll id,ll l,ll r,ll ml,ll val)
	{
		if(l==r)
		{
			tr[id].maxn=tr[id].minn=px(val,l);
			return;
		}
		ll mid=l+r>>1;
		if(ml<=mid)update(ls(id),l,mid,ml,val);
		else update(rs(id),mid+1,r,ml,val);
		tr[id]=tr[ls(id)]+tr[rs(id)];
	}
	tree query(ll id,ll l,ll r,ll ml,ll mr)
	{
		if(ml>mr)return tree();
		if(ml<=l&&r<=mr)return tr[id];
		ll mid=l+r>>1;
		if(mr<=mid)return query(ls(id),l,mid,ml,mr);
		if(ml>mid)return query(rs(id),mid+1,r,ml,mr);
		return query(ls(id),l,mid,ml,mr)+query(rs(id),mid+1,r,ml,mr);
	}
}s;
ll dfn[100005],to[100005],tot,sz[100005];
vector<pair<ll,ll>>son[100005];
void dfs(ll id,ll fa)
{
	to[dfn[id]=++tot]=id;sz[id]=1;
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v;
		if(v==fa)continue;
		dfs(v,id);
		sz[id]+=sz[v];
		son[id].emplace_back(make_pair(dfn[v]+sz[v]-1,v));
	}
} 
ll ask_minn(ll u,ll v)
{
	if(u==v)return -INF;
	if(dfn[v]<dfn[u]||dfn[v]>dfn[u]+sz[u]-1)return s.query(1,1,n,dfn[u],dfn[u]+sz[u]-1).minn.t;
	else
	{
		auto from=lower_bound(son[u].begin(),son[u].end(),make_pair(dfn[v],0));
		return (s.query(1,1,n,1,dfn[from->second]-1)+s.query(1,1,n,dfn[from->second]+sz[from->second],n)).minn.t;
	}
}
ll ask_maxn(ll u,ll v)
{
	if(u==v)return INF;
	if(dfn[v]<dfn[u]||dfn[v]>dfn[u]+sz[u]-1)return s.query(1,1,n,dfn[u],dfn[u]+sz[u]-1).maxn.t;
	else
	{
		auto from=lower_bound(son[u].begin(),son[u].end(),make_pair(dfn[v],0));
		return (s.query(1,1,n,1,dfn[from->second]-1)+s.query(1,1,n,dfn[from->second]+sz[from->second],n)).maxn.t;
	}
}
vector<ll>del[100005],cg[100005];
ll cr[100005];
struct SGT
{
	struct px
	{
		ll val,uid;
		bool operator<(const px&b)const
		{
			return (val^b.val)?val<b.val:uid>b.uid;
		}
	};
	struct tree
	{
		px minn;
		ll tag;
	}tr[400005];
	void build(ll id,ll l,ll r)
	{
		if(l==r)
		{
			tr[id].minn.uid=l;return;
		}
		ll mid=l+r>>1;
		build(ls(id),l,mid);
		build(rs(id),1+mid,r);
		tr[id].minn=min(tr[ls(id)].minn,tr[rs(id)].minn);
	}
	void upd(ll id,ll l,ll r,ll ml,ll mr,ll val)
	{
		if(ml<=l&&r<=mr)
		{
			tr[id].minn.val+=val;tr[id].tag+=val;
			return;
		}
		ll mid=l+r>>1;
		if(ml<=mid)upd(ls(id),l,mid,ml,mr,val);
		if(mr>mid)upd(rs(id),1+mid,r,ml,mr,val);
		tr[id].minn=min(tr[ls(id)].minn,tr[rs(id)].minn);
		tr[id].minn.val+=tr[id].tag;
	}
}d;
ll res[100005];
int main()
{
	//freopen("excite.in","r",stdin);
	//freopen("excite.out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	ll u,v;
	for(ll i=1;i<n;++i)cin>>u>>v,add(u,v);
	dfs(1,0);
	cin>>m;
	for(ll i=1;i<=m;++i)cin>>o[i].b>>o[i].a;
	s.build(1,1,n);
	for(ll i=m;i;--i)
	{
		if(o[i].b=='s')s.update(1,1,n,dfn[o[i].a],i);
		else
		{
			ll r=m;
			a[i].minn=s.tr[1].minn;
			if(s.tr[1].minn.t!=INF)
			{
				ll nt=ask_minn(o[i].a,to[a[i].minn.uid]);
				if(nt!=INF)r=max(nt-1,a[i].minn.t-1);
			}
			cr[i]=r;
		}
	}
	s.build(1,1,n);
	for(ll i=1;i<=m;++i)
	{
		if(o[i].b=='s')s.update(1,1,n,dfn[o[i].a],i);
		else
		{
			a[i].maxn=s.tr[1].maxn;
			if(s.tr[1].maxn.t!=-INF)
			{
				ll nt=ask_maxn(o[i].a,to[a[i].maxn.uid]);
				if(nt!=-INF)del[min(nt,a[i].maxn.t)].emplace_back(i);
				if(a[i].minn.t!=-INF)
				{
					ll ct=ask_maxn(o[i].a,to[a[i].minn.uid]);
					if(ct!=-INF&&cr[i]!=a[i].minn.t-1&&ct>min(nt,a[i].maxn.t))
					cg[ct].emplace_back(i);
				}
			}
		}
	}
	d.build(1,1,m);
	for(ll i=m;i;--i)
	{
		if(o[i].b=='b')d.upd(1,1,m,i,cr[i],1);
		for(auto it:cg[i])d.upd(1,1,m,it,cr[it],-1),d.upd(1,1,m,it,cr[it]=a[it].minn.t-1,1);
		for(auto it:del[i])d.upd(1,1,m,it,cr[it],-1);
		res[i]=(d.tr[1].minn.val==0?d.tr[1].minn.uid-i+1:0);
	}
	for(ll i=1;i<=m;++i)cout<<res[i]<<'\n';
} 
//对于每个 b 维护 minr 使得 [i,r] 中的 s 虚树能够覆盖这个 b 
//妈的你对一个 b 来看只有 eps 个 s 是有用的 
//妈妈生的/tuu 
//我已急哭
```
