5.7 KB 长代码警告！

## Solution P14411

树剖简单应用。

下文称 $1$ 计划为执行了的计划，$2$ 计划为未执行的计划。

首先考虑 $-1$ 怎么判：直接拿一个并查集判就可以了。

然后看看非 $-1$。

根据题目中的性质，任意两点之间不可能会有 $2$ 条边。原因是：如果两点不连通 $1$ 计划已经在两点之间加上边了，两点连通的 $1$ 计划只会为这些边铺设路面，而不会再加一条。

所以我们考虑先把两点之间不连通的 $1$ 计划单拎出来然后建好图。

然后你就会得到一个森林。

接下来看看题目问什么。问的是：两点间有多少没有铺设路面的边（这些边会被铺设路面）。

考虑把铺设了路面的边边权设为 $0$，未被铺设的边权设为 $1$，则一次查询就是查询两点之间的边权和。

一次两点间联通的 $1$ 计划就是区间赋值为 $0$（相当于区间乘 $0$）。

然后套上树剖板子就做完了。时间复杂度 $\operatorname{O}(n\log^2 n)$。

::::success[5693 Byta 的代码]
```
#include<bits/stdc++.h>
#define fastio ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define ll long long
#define ls (now<<1)
#define rs ((now<<1)|1)
using namespace std;
const int N=300005;
namespace Weslie {
	struct node {
		int u,v,nxt;
	} e[N<<1];
	int head[N],cnt;
	int mod;
	int son[N],siz[N],idx,l[N],r[N],top[N];
	int dep[N],fat[N];
	struct edge {
		int u,v,opt,typ;
	} ef[N],eg[N],eh[N];
	edge make_edge1(int u,int v,int typ) {
		edge rrat;
		rrat.u=u;
		rrat.v=v;
		rrat.typ=typ;
		return rrat;
	}
	edge make_edge2(int u,int v) {
		edge rrat;
		rrat.u=u;
		rrat.v=v;
		return rrat;
	}
	edge make_edge(int opt,int u,int v) {
		edge rrat;
		rrat.opt=opt;
		rrat.u=u;
		rrat.v=v;
		return rrat;
	}
	ll b[N];
	ll a[N];
	int n,m;
	void add(int u,int v) {
		e[++cnt].u=u;
		e[cnt].v=v;
		e[cnt].nxt=head[u];
		head[u]=cnt;
	}
	void dfs1(int now,int fa) {
		siz[now]=1;
		dep[now]=dep[fa]+1;
		fat[now]=fa;
		for(int i=head[now],v; i; i=e[i].nxt) {
			v=e[i].v;
			if(v==fa)continue;
			dfs1(v,now);
			if(siz[v]>siz[son[now]])son[now]=v;
			siz[now]+=siz[v];
		}
	}
	void dfs2(int now,int fa) {
		l[now]=++idx;
		if(!son[now]) {
			r[now]=idx;
			return;
		}
		top[son[now]]=top[now];
		dfs2(son[now],now);
		for(int i=head[now],v; i; i=e[i].nxt) {
			v=e[i].v;
			if(v==fa||v==son[now])continue;
			top[v]=v;
			dfs2(v,now);
		}
		r[now]=idx;
	}
	struct DSU {
		int fa[N];
		void init() {
			for(int i=1; i<=n; i++) {
				fa[i]=i;
			}
		}
		int findd(int x) {
			if(fa[x]==x)return x;
			return fa[x]=findd(fa[x]);
		}
		void vnion(int u,int v) {
			u=findd(u);
			v=findd(v);
			if(u==v)return;
			fa[u]=v;
		}
		bool check(int u,int v) {
			if(findd(u)!=findd(v))return false;
			else return true;
		}
	} dsu;
	struct segtree {
		long long mul[N*4],add[N*4],tr[N*4];
		void pushup(int now) {
			tr[now]=tr[now*2]+tr[now*2+1];
		}
		void build0(int l,int r,int now) {
			mul[now]=1;
			if(l==r) {
				tr[now]=0;
				return;
			}
			int mid=(l+r)/2;
			build0(l,mid,now*2);
			build0(mid+1,r,now*2+1);
			pushup(now);
		}
		void build1(int l,int r,int now) {
			mul[now]=1;
			if(l==r) {
				tr[now]=1;
				return;
			}
			int mid=(l+r)/2;
			build1(l,mid,now*2);
			build1(mid+1,r,now*2+1);
			pushup(now);
		}
		void pushdown(int now,int l,int r) {
			int mid=(l+r)/2;
			if(mul[now]!=1) {
				mul[now*2]=mul[now*2]*mul[now];
				mul[now*2+1]=mul[now*2+1]*mul[now];
				add[now*2]=add[now*2]*mul[now];
				add[now*2+1]=add[now*2+1]*mul[now];
				tr[now*2]=tr[now*2]*mul[now];
				tr[now*2+1]=tr[now*2+1]*mul[now];
				mul[now]=1;
			}
			if(add[now]) {
				add[now*2]=(add[now*2]+add[now]);
				add[now*2+1]=(add[now*2+1]+add[now]);
				tr[now*2]=(tr[now*2]+add[now]*(mid-l+1));
				tr[now*2+1]=(tr[now*2+1]+add[now]*(r-mid));
				add[now]=0;
			}
			return;
		}
		void addd(int opt,int l,int r,int al,int ar,int x,int now) {
			if(opt==1) {
				if(al<=l&&r<=ar) {
					add[now]+=x;
					add[now]%=m;
					tr[now]=(tr[now]+x*(r-l+1));
					return;
				}
				pushdown(now,l,r);
				int mid=(l+r)>>1;
				if(al<=mid)addd(opt,l,mid,al,ar,x,now*2);
				if(ar>mid)addd(opt,mid+1,r,al,ar,x,now*2+1);
				pushup(now);
			} else {
				if(al<=l&&r<=ar) {
					mul[now]=mul[now]*x;
					add[now]=add[now]*x;
					tr[now]=tr[now]*x;
					return;
				}
				pushdown(now,l,r);
				int mid=(l+r)>>1;
				if(al<=mid)addd(opt,l,mid,al,ar,x,now*2);
				if(ar>mid)addd(opt,mid+1,r,al,ar,x,now*2+1);
				pushup(now);
			}
		}
		long long query(int l,int r,int al,int ar,int now) {
			pushdown(now,l,r);
			if(al<=l&&r<=ar) {
				return tr[now];
			}
			int mid=(l+r)>>1;
			long long res=0;
			if(al<=mid)res=(res+query(l,mid,al,ar,now*2));
			if(ar>mid)res=(res+query(mid+1,r,al,ar,now*2+1));
			return res;
		}
		void update_cover(int l,int r,int x) {
			addd(2,1,n,l,r,0,1);
		}
	} tr1;
	void update_lian_cover(int u,int v,ll x) {
		while(top[u]!=top[v]) {
			if(dep[top[u]]<dep[top[v]])swap(u,v);
			tr1.update_cover(l[top[u]],l[u],x);
			u=top[u];
			u=fat[u];
		}
		if(dep[u]>dep[v])swap(u,v);
		if(l[u]<l[v])tr1.update_cover(l[u]+1,l[v],x);
	}
	ll query_lian1(int u,int v) {
		ll ans=0;
		while(top[u]!=top[v]) {
			if(dep[top[u]]<dep[top[v]])swap(u,v);
			ans=ans+tr1.query(1,n,l[top[u]],l[u],1);
			u=top[u];
			u=fat[u];
		}
		if(dep[u]>dep[v])swap(u,v);
		if(l[u]<l[v])ans=ans+tr1.query(1,n,l[u]+1,l[v],1);
		return ans;
	}
	int cnt1=0,cnt2=0;
	int ans[N];
	int dy[N];
	vector<int>rt;
	void main() {
		cin>>n>>m;
		dsu.init();
		for(int i=1,opt,u,v; i<=m; i++) {
			cin>>opt>>u>>v;
			if(opt==1) {
				if(!dsu.check(u,v)) {
					add(u,v);
					add(v,u);
					dsu.vnion(u,v);
					ef[++cnt1]=make_edge1(u,v,1);
				} else ef[++cnt1]=make_edge1(u,v,2);
				dy[i]=cnt1;
			} else {
				cnt2++;
				if(!dsu.check(u,v)) {
					ans[cnt2]=-1;
					continue;
				}
				eg[cnt2]=make_edge2(u,v);
				dy[i]=cnt2;
			}
			eh[i]=make_edge(opt,u,v);
		}
		for(int i=1; i<=n; i++) {
			if(!siz[i]) {
				dfs1(i,0);
				top[i]=i;
				rt.push_back(i);
			}
		}
		for(auto x:rt) {
			dfs2(x,0);
		}
		tr1.build1(1,n,1);
		for(int i=1,opt,u,v,typ; i<=m; i++) {
			opt=eh[i].opt;
			u=eh[i].u;
			v=eh[i].v;
			if(opt==1) {
				typ=ef[dy[i]].typ;
				if(typ==1)continue;
				update_lian_cover(u,v,0);
			} else {
				int to=dy[i];
				if(ans[to]==-1)continue;
				ans[to]=query_lian1(u,v);
			}
		}
		for(int i=1; i<=cnt2; i++) {
			cout<<ans[i]<<'\n';
		}
	}
}
using namespace Weslie;
int main() {
	fastio;
	Weslie::main();
	return 0;
}
```
::::
