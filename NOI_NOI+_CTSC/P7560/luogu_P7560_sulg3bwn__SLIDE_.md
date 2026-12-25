可爱题！一遍过！

先考虑性质 C：$T\ne 2$ 时怎么做。

1. 答案为 $0$ 时，这是简单的。即需判断食品店 $A$ 当前人数是否小于 $B$，可以用一个数据结构 T1 维护**曾进入过**每个食品店的人数，**在性质 C 下也是当前人数**，支持区间加、单点查，差分树状数组即可。

2. 答案非 $0$ 时，不妨将询问离线到每一个食品店。从 $1$ 到 $n$ 扫描线，开一颗线段树 T3 维护每个时刻**进入过该店的人数**（下标为时间）。因为人数随时间增加只增不减，可以在线段树上二分第一个人数达到 $B$ 的时刻，也就容易求出家庭编号。

再考虑去除性质 C 怎么做。

1. 答案为 $0$ 时。开一颗线段树 T2 维护每个食品店**当前人数**，相当于基于 T1 在 $T=2$ 时 $x\larr\max(x-K,0)$，因为只需单点查，可以维护标记 $a,b$ 表示 $x\larr\max(x+a,b)$，标记合并也是方便的。
2. 答案非 $0$ 时。几乎和上面一样，但不是二分第一个人数达到 $B$ 的时刻，而是 $B$ 加上离开的人数（曾进入人数减去店内人数）。

所以就是写三个数据结构：T1 维护**曾进入过**每个食品店的人数，T2 维护每个食品店**当前人数**，T3 维护每个时刻**进入过该店的人数**。

AC 代码。
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mid ((l+r)>>1)
#define bmid ((l+r+1)>>1)
#define pb push_back
#define eb emplace_back
#define int ll
using namespace std;
using ll= long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
const int N=250005,H=N<<2,inf=1000000000000000000ll,mod=1000000007;
int n,m,q;
struct T1 {
	int c[N];
	void upd(int i,int x) {
		for(;i<N;i+=i&-i)
			c[i]+=x;
	}
	void add(int l,int r,int x) {
		upd(l,+x);
		upd(r+1,-x);
	}
	inline int query(int i) {
		int ret=0;
		for(;i;i-=i&-i)
			ret+=c[i];
		return ret;
	}
} t1;
struct T2 {
	int val[H],tx[H],ty[H];
	void build(int u,int l,int r) {
		ty[u]=-inf;
		if(l==r) return;
		build(u<<1,l,mid);
		build(u<<1|1,mid+1,r);
	}
	inline void app(int u,int x,int y) {
		val[u]=max(val[u]+x,y);
		tx[u]+=x,ty[u]=max(ty[u]+x,y);
	}
	inline void pushdown(int u) {
		app(u<<1,tx[u],ty[u]);
		app(u<<1|1,tx[u],ty[u]);
		tx[u]=0,ty[u]=-inf;
	}
	void upd(int u,int l,int r,int s,int t,int x=0,int y=0) {
		if(s<=l&&r<=t) return app(u,x,y);
		pushdown(u);
		if(s<=mid) upd(u<<1,l,mid,s,t,x,y);
		if(t>mid) upd(u<<1|1,mid+1,r,s,t,x,y);
	}
	int query(int u,int l,int r,int s) {
		if(l==r) return val[u];
		pushdown(u);
		if(s<=mid) return query(u<<1,l,mid,s);
		else return query(u<<1|1,mid+1,r,s);
	}
} t2;
struct T3 {
	int val[H],tag[H];
	void app(int u,int x) {
		val[u]+=x,tag[u]+=x;
	}
	void pushdown(int u) {
		if(tag[u]) {
			app(u<<1,tag[u]);
			app(u<<1|1,tag[u]);
			tag[u]=0;
		}
	}
	void pushup(int u) {
		val[u]=max(val[u<<1],val[u<<1|1]);
	}
	void upd(int u,int l,int r,int s,int t,int x) {
		if(s<=l&&r<=t) return app(u,x);
		pushdown(u);
		if(s<=mid) upd(u<<1,l,mid,s,t,x);
		if(t>mid) upd(u<<1|1,mid+1,r,s,t,x);
		pushup(u);
	}
	int ef(int u,int l,int r,int x) {
		if(val[u]<x) return 0;
		if(l==r) return l;
		pushdown(u);
		const int t=ef(u<<1,l,mid,x);
		if(t) return t;
		return ef(u<<1|1,mid+1,r,x);
	}
} t3;
vector<pair<int,int> > vec[N],cf[N];
int qwq,ans[N],hht[N];
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>m>>q;
	t2.build(1,1,n);
	for(int op,l,r,a,b,i=1;i<=q;i++) {
		cin>>op;
		if(op==1) {
			cin>>l>>r>>a>>b,hht[i]=a;
			t1.add(l,r,b);
			t2.upd(1,1,n,l,r,b);
			cf[l].eb(i,+b);
			cf[r+1].eb(i,-b);
		} else if(op==2) {
			cin>>l>>r>>a;
			t2.upd(1,1,n,l,r,-a);
		} else {
			cin>>a>>b;
			const int t=t1.query(a)-t2.query(1,1,n,a)+b;
			qwq++;
			if(t1.query(a)>=t)
				vec[a].eb(t,qwq);
		}
	}
	int l=0;
	for(int i=1;i<=n;i++) {
		for(auto& j: cf[i])
			t3.upd(1,1,q,j.fi,q,j.se);
		for(auto& j: vec[i])
			ans[j.se]=hht[t3.ef(1,1,q,j.fi)];
	}
	for(int i=1;i<=qwq;i++)
		cout<<ans[i]<<'\n';
	return 0;
}
```
