人生中第一篇树剖题解。

## Solution P12693

考虑如果不要求“重复的位置只算一次”，那它就是个树剖板子。

::::info[如果你不会树链剖分]
树链剖分的思想就是把树拍到 dfs 序组成的一个序列上。

首先我们需要 dfs 一遍找出来重儿子，然后再 dfs 一遍存储所有节点的 dfs 序，注意重儿子要在轻儿子之前遍历。

然后把一条链拆成若干条重链，就是线段树上的各种操作。
::::

但是如果要求了呢？

那你需要把重复的位置变为一个。

怎么实现这个东西呢？我们考虑离线去做。

每次把五条链剖成一堆重链，然后塞到一个存储询问区间的数组里，然后对这个数组进行合并就好了。

怎么合并呢？我们把区间按照左端点排序，然后每次判断新加进来的区间的左端点和上一个被合并出来区间的右端点哪个大，如果当前的大说明后面不会有和上一个被合并出来的区间有交集的了，就加一个区间。

::::success[AC Code]
```
#include<bits/stdc++.h>
#define ll long long
#define ls (now<<1)
#define rs ((now<<1)|1)
using namespace std;
const int N=200005;
struct node{
	int u,v,nxt;
}e[N<<1];
int head[N],cnt;
const ll mod=2147483648;
int son[N],siz[N],idx,l[N],r[N],top[N];
int dep[N],fat[N];
ll b[N];
int n,m,rt;
void add(int u,int v){
	e[++cnt].u=u;
	e[cnt].v=v;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}
void dfs1(int now,int fa){
	siz[now]=1;
	dep[now]=dep[fa]+1;
	fat[now]=fa;
	for(int i=head[now],v;i;i=e[i].nxt){
		v=e[i].v;
		if(v==fa)continue;
		dfs1(v,now);
		if(siz[v]>siz[son[now]])son[now]=v;
		siz[now]+=siz[v];
	}
}
void dfs2(int now,int fa){
	l[now]=++idx;
	if(!son[now]){
		r[now]=idx;
		return;
	}
	top[son[now]]=top[now];
	dfs2(son[now],now);
	for(int i=head[now],v;i;i=e[i].nxt){
		v=e[i].v;
		if(v==fa||v==son[now])continue;
		top[v]=v;
		dfs2(v,now);
	}
	r[now]=idx;
}
ll a[N];
struct segtree{
	ll tr[N<<2],tag[N<<2];
	void getmod(int now){
		tr[now]%=mod;tag[now]%=mod;
	}
	void pushup(int now){
		tr[now]=tr[ls]+tr[rs];
		getmod(now);
	}
	void build(int l,int r,int now){
		if(l==r){
			tr[now]=b[l];
			return;
		}
		int mid=(l+r)>>1;
		build(l,mid,ls);
		build(mid+1,r,rs);
		pushup(now);
	}
	void pushdown(int now,int l,int r){
		if(tag[now]){
			int mid=(l+r)>>1;
			tag[ls]+=tag[now];
			tag[rs]+=tag[now];
			tr[ls]+=(mid-l+1)*tag[now];
			tr[rs]+=(r-mid)*tag[now];
			getmod(ls);
			getmod(rs);
			tag[now]=0;
		}
		return;
	}
	void update(int l,int r,int al,int ar,int now,ll x){
		if(al<=l&&r<=ar){
			tr[now]+=(r-l+1)*x;
			tag[now]+=x;
			getmod(now);
			return;
		}
		pushdown(now,l,r);
		int mid=(l+r)>>1;
		if(al<=mid)update(l,mid,al,ar,ls,x);
		if(ar>mid)update(mid+1,r,al,ar,rs,x);
		pushup(now);
	}
	ll query(int l,int r,int al,int ar,int now){
		if(al<=l&&r<=ar){
			return tr[now];
		}
		pushdown(now,l,r);
		int mid=(l+r)>>1;
		ll res=0;
		if(al<=mid)res=(res+query(l,mid,al,ar,ls))%mod;
		if(ar>mid)res=(res+query(mid+1,r,al,ar,rs))%mod;
		return res;
	}
}tr;
void update_lian(int u,int v,ll x){
	x=x%mod;
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		tr.update(1,n,l[top[u]],l[u],1,x);
		u=top[u];
		u=fat[u];
	}
	if(dep[u]>dep[v])swap(u,v);
	tr.update(1,n,l[u],l[v],1,x);
}
void update_subtree(int now,ll x){
	x=x%mod;
	tr.update(1,n,l[now],r[now],1,x);
}
namespace query_lian{
	struct node{
		int l,r;
		friend bool operator <(node _,node __){
			return _.l!=__.l ? _.l<__.l : _.r<__.r;
		}
	}s1[N],s2[N];
	int cnt,idx;
	node make_node(int l,int r){
		node rrat;
		rrat.l=l;rrat.r=r;
		return rrat;
	}
	void init(){
		cnt=0;idx=0;
	}
	void query_lian(int u,int v){
		while(top[u]!=top[v]){
			if(dep[top[u]]<dep[top[v]])swap(u,v);
			s1[++cnt]=make_node(l[top[u]],l[u]);
			u=top[u];
			u=fat[u];
		}
		if(dep[u]>dep[v])swap(u,v);
		s1[++cnt]=make_node(l[u],l[v]);
	}	
	ll solve(){
		ll ans=0;
		sort(s1+1,s1+cnt+1);
		for(int i=1;i<=cnt;i++){
			if(s1[i].l>s2[idx].r){
				s2[++idx]=make_node(s1[i].l,s1[i].r);
			}
			else s2[idx].r=max(s2[idx].r,s1[i].r);
		} 
		for(int i=1;i<=idx;i++){
			ans=(ans+tr.query(1,n,s2[i].l,s2[i].r,1))%mod;
		}
		return ans;
	}
}
using namespace query_lian;
ll query_subtree(int now){
	return tr.query(1,n,l[now],r[now],1);
}
int main(){
	scanf("%d",&n);
	rt=1;
	for(int i=1;i<=n;i++){
		a[i]=0;
	}
	for(int i=1,u,v;i<n;i++){
		scanf("%d%d",&u,&v);
		add(u,v);add(v,u);
	}
	scanf("%d",&m);
	dfs1(rt,0);
	top[rt]=rt;
	dfs2(rt,0);
	for(int i=1;i<=n;i++)b[l[i]]=a[i];
	ll w=0;
	tr.build(1,n,1);
	ll x;
	for(int opt,u,v;m;m--){
		scanf("%d%d",&opt,&u);
		if(opt==0){
			scanf("%lld",&x);
			update_subtree(u,x);
		}
		else{
			query_lian::init();
			for(int i=1,x,y;i<=u;i++){
				scanf("%d%d",&x,&y);
				query_lian::query_lian(x,y);
			}
			printf("%lld\n",query_lian::solve());
		}
	}
}
```
::::
