# 题意

维护一个带边权、有点权（初始点权为 $p_u=123456789123456789$）的无根树，支持以下两种操作：

1. 选择一条链的起点和终点 $u,v$，对于所有 $x\in(u,v)$，记 $dis_x$ 为 $x$ 到 $u$ 的距离，将 $p_x\leftarrow\min\{p_x,a\cdot dis_x+b\}$。
2. 选择一条链的起点和终点 $u,v$，对于所有 $x\in(u,v)$ 计算 $p_x$ 的最小值。

# 做法

看到 $a\cdot dis_x+b$ 这个一次函数形式想到李超树维护。

但是这个形式的自变量 $dis_x$ 随着起点 $u$ 的变化而变化，不能当作维护的自变量，需要将自变量统一。

令 $1$ 为根，记 $\mathrm{lca}$ 为 $u,v$ 的最近公共祖先，将 $u-v$ 这条链拆做 $u-\mathrm{lca}$ 和 $\mathrm{lca}-v$ 两条链。

然后对这两条链分别推式子：

## 左半部分

显然 $dis_x=dep_{u}-dep_x$（$dep$ 是深度），这样把这个式子代入进去得：
$$a\cdot dis_x+b=a(dep_u-dep_x)+b=-a\cdot dep_x+(a\cdot dep_u+b)$$
这样就变成了一个以 $dep_x$ 为自变量的一次函数。

## 右半部分

同样，$dis_x=(dep_x+dep_u-2dep_{\mathrm{lca}})$，代入就可以发现
$$\begin{aligned}
a\cdot dis_x+b&=a(dep_x+dep_u-2dep_{\mathrm{lca}})+b\\
&=a\cdot dep_x+(a\cdot dep_u+2a\cdot dep_{\mathrm{lca}}+b)
\end{aligned}$$

这样就得到了两边关于 $dep_x$ 的一次函数形式的式子，可以树链剖分后使用李超线段树维护区间最小值，时间复杂度 $O(n\log^3n)$。

# 代码

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<vector>
#include<algorithm>
using namespace std;
#define ll long long
#define il inline
#define N 100005
#define lc(x) (x<<1)
#define rc(x) (x<<1)|1
il ll read() {
	ll x=0,f=1;char c=getchar();
	while(c<'0'||c>'9') {if(c=='-') {f=-1;} c=getchar();}
	while(c>='0'&&c<='9') {x=(x<<3)+(x<<1)+(c^48);c=getchar();}
	return x*f;
}
const ll INF=1e18;
struct Edge {
	ll next,u,v,w;
};
struct sgt {
	ll l,r,maxid,minn;
};
sgt tr[N<<2];
ll n,m;
Edge edge[N<<1];
ll head[N],num_edge;
il void add_edge(ll u,ll v,ll w) {
	edge[++num_edge].next=head[u];
	edge[num_edge].u=u,edge[num_edge].v=v,edge[num_edge].w=w;
	head[u]=num_edge;
}
ll fa[N],dep[N],son[N],siz[N];
ll seg[N],rev[N],top[N],tot;
il void dfs1(ll u,ll f,ll ww) {
	fa[u]=f,dep[u]=dep[f]+ww,siz[u]=1;
	for(int i=head[u];i;i=edge[i].next) {
		ll v=edge[i].v,w=edge[i].w;
		if(v==f) continue;
		dfs1(v,u,w);
		siz[u]+=siz[v];
		if(siz[v]>siz[son[u]]) son[u]=v;
	}
}
il void dfs2(ll u,ll f) {
	if(son[u]!=0) {
		seg[son[u]]=++tot;
		rev[tot]=son[u];
		top[son[u]]=top[u];
		dfs2(son[u],u);
	} 
	for(int i=head[u];i;i=edge[i].next) {
		int v=edge[i].v;
		if(seg[v]) continue;
		seg[v]=++tot;
		rev[tot]=v;
		top[v]=v;
		dfs2(v,u);
	}
}
struct Line {
	ll k,b,id;
	Line() {}
	Line(ll a,ll bb,ll i) {
		k=a,b=bb,id=i;
	}
	ll val(ll x) {
		return k*dep[rev[x]]+b;
	}
};
Line a[N<<1];
il void push_up(ll now) {
	tr[now].minn=min(tr[lc(now)].minn,tr[rc(now)].minn);
	tr[now].minn=min(tr[now].minn,min(a[tr[now].maxid].val(tr[now].l),a[tr[now].maxid].val(tr[now].r)));
}
il void build(ll now,ll l,ll r) {
	tr[now].l=l,tr[now].r=r;
	if(l==r) {
		tr[now].maxid=0,tr[now].minn=123456789123456789ll;
		return;
	}
	ll mid=(l+r)>>1;
	build(lc(now),l,mid);
	build(rc(now),mid+1,r);
	push_up(now);
}
il void cover(ll l,ll r,ll now,ll id) {
    ll mid=(l+r)>>1;
    if(a[id].val(mid)<a[tr[now].maxid].val(mid)) swap(id,tr[now].maxid);
    if(l==r) {
    	tr[now].minn=min(tr[now].minn,min(a[tr[now].maxid].val(l),a[tr[now].maxid].val(r)));
    	return;
	}
    if(a[id].val(l)<a[tr[now].maxid].val(l)) cover(l,mid,lc(now),id);
    if(a[id].val(r)<a[tr[now].maxid].val(r)) cover(mid+1,r,rc(now),id);
    push_up(now);
    return;
}
il void modify(ll nl,ll nr,ll l,ll r,ll now,ll id) {
    if(r<nl||nr<l) return;
    if(nl<=l&&r<=nr) {
        cover(l,r,now,id);
        return;
    }
    ll mid=(l+r)>>1;
    modify(nl,nr,l,mid,lc(now),id);
	modify(nl,nr,mid+1,r,rc(now),id);
	push_up(now);
    return;	
}
il ll query(ll qx,ll qy,ll l,ll r,ll now) {
	if(qx<=l&&r<=qy) return tr[now].minn;
	if(qy<l||r<qx) return INF;
	ll ans=min(a[tr[now].maxid].val(max(qx,l)),a[tr[now].maxid].val(min(qy,r))),mid=(l+r)>>1;
	return min(ans,min(query(qx,qy,l,mid,lc(now)),query(qx,qy,mid+1,r,rc(now))));
}
il ll LCA(ll x,ll y) {
	while(top[x]!=top[y]) {
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	return x;
}
il void add(ll x,ll y,ll id) {
	ll fx=top[x],fy=top[y];
	while(fx!=fy) {
		if(dep[fx]<dep[fy]) swap(x,y),swap(fx,fy);
		modify(seg[fx],seg[x],1,n,1,id);
		x=fa[fx];
		fx=top[x];
	}
	if(dep[x]>dep[y]) swap(x,y);
	modify(seg[x],seg[y],1,n,1,id);
}
il ll ask(ll x,ll y) {
	ll ans=INF,fx=top[x],fy=top[y];
	while(fx!=fy) {
		if(dep[fx]<dep[fy]) swap(x,y),swap(fx,fy);
		ans=min(ans,query(seg[fx],seg[x],1,n,1));
		x=fa[fx],fx=top[x];
	}
	if(dep[x]>dep[y]) swap(x,y);
	ans=min(ans,query(seg[x],seg[y],1,n,1));
	return ans;
}
int main() {
	a[0].b=123456789123456789ll,a[0].k=0;
	n=read(),m=read();
	for(int i=1;i<n;i++) {
		ll u=read(),v=read(),w=read();
		add_edge(u,v,w);
		add_edge(v,u,w);
	}
	tot=1;
	seg[1]=1;
	rev[1]=1;
	top[1]=1;
	dfs1(1,0,0);
	dfs2(1,0);
	build(1,1,n);
	tot=0;
	for(int i=1;i<=m;i++) {
		ll opt=read(),s=read(),t=read();
		if(opt==1) {
			ll AAA=read(),BBB=read();
			ll lca=LCA(s,t);
			a[++tot]=Line(-AAA,AAA*dep[s]+BBB,tot);
			add(s,lca,tot);
			a[++tot]=Line(AAA,dep[s]*AAA-2*dep[lca]*AAA+BBB,tot);
			add(lca,t,tot);
		}
		else {
			printf("%lld\n",ask(s,t));
		}
		//for(int i=1;i<=n;i++) printf("%lld ",query(seg[i],seg[i],1,n,1));
		//putchar('\n');
	}
	return 0;
}

```
