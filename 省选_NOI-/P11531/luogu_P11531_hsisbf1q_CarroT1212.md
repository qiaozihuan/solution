咋看都是个网络流题吧，建模搞个最小割出来。

相当于我们每次可以花费 $1$ 的代价割掉一个点的某些入边和某些出边。如何处理？

先考虑某种建法：建 $n$ 个点表示原图上的点，源点 $1$ 汇点 $n$。然后对于每个分部建入点 $x_i$ 出点 $y_i$。这个分部在它所在的点上管辖的有一些入边和一些出边，设分部管辖的入边连接了原图上的 $a_j$ 这些点，出边连了 $b_j$ 这些点。建模时把 $a_j$ 全部连向 $x_i$，$y_i$ 连向全部 $b_j$，容量均为无限。 $x_i\to y_i$ 自己连一条容量为 $1$ 的边。跑最小割。

这明显只能处理同时经过了受同一分部管辖的入边和出边的情况。如果是只经过了入边，然后在中转点换了一个分部走，或者是中间插进来，只经过了出边，这该如何办呢。

场上想到这卡住了，换上队友来做结果起手秒了，绷。

一个十分天才的想法是：我们在**原图中**每一个分部对应的点上加一个属这个分部的自环！

于是不走入边或者不走出边的情况被转化为走了一次这个点上的自环，这样再建模就可以了。复杂度是网络流的。

```cpp
namespace D {
	const ll N=2e5+7,M=6e5+7;
	ll n,m,s,t,mxf;
	ll f[M<<1];
	ll cur[N],dis[N];
	vector<pll> e[N];
	void ini(ll _n) {
		n=_n,m=1,mxf=0;
		for (ll i=0;i<=n;i++) vector<pll>().swap(e[i]);
	}
	void add(ll x,ll y,ll z) { f[++m]=z,e[x].pb({y,m}),f[++m]=0,e[y].pb({x,m}); }
	bool bfs() {
		for (ll i=0;i<=n;i++) dis[i]=J,cur[i]=0;
		queue<ll> q;
		q.push(s),dis[s]=0;
		while (!q.empty()) {
			ll p=q.front();
			q.pop();
			if (p==t) return 1;
			for (pll i:e[p]) if (f[i.se]&&dis[i.fi]>dis[p]+1)
				dis[i.fi]=dis[p]+1,q.push(i.fi);
		}
		return 0;
	}
	ll dfs(ll p,ll fl) {
		if (p==t) return fl;
		ll nf=0;
		for (ll ii=cur[p];ii<e[p].size();ii++) { pll i=e[p][ii];
			cur[p]=ii;
			if (f[i.se]&&dis[i.fi]==dis[p]+1) {
				ll cf=dfs(i.fi,min(fl-nf,f[i.se]));
				nf+=cf,f[i.se]-=cf,f[i.se^1]+=cf;
				if (fl==nf) return fl;
			}
		}
		return nf;
	}
	void din(ll _s=0,ll _t=n) { s=_s,t=_t; while (bfs()) mxf+=dfs(s,J); }
	void clr() { for (ll i=2;i<=m;i+=2) f[i]+=f[i^1],f[i^1]=0; mxf=0; }
}
ll n,m,c,a[N];
vector<ll> e[N],e1[N];
void mian() {
	scanf("%lld%lld%lld",&n,&m,&c);
	for (ll i=1;i<=c;i++) scanf("%lld",&a[i]);
	for (ll i=1,x,y,z;i<=m;i++) {
		scanf("%lld%lld%lld",&x,&y,&z);
		if (a[z]==x) e[z].pb(y);
		if (a[z]==y) e1[z].pb(x);
	}
	D::ini(n+c*2);
	for (ll i=1;i<=c;i++) {
		e[i].pb(a[i]),e1[i].pb(a[i]);
		D::add(n+i,n+c+i,1);
		for (ll j:e[i]) D::add(n+c+i,j,J);
		for (ll j:e1[i]) D::add(j,n+i,J);
	}
	D::din(1,n);
	cout<<D::mxf;
}
```
