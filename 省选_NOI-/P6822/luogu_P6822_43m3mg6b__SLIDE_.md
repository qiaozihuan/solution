点权不好处理，不妨将点化为边，边化为点，建新图。新图中，点的最短路是走完它对应原图的边后的最短路。

建图：
- 对于原图的边 $u-v$，它包含两条有向边 $u\rarr v,v\rarr u$，将它们对应的点互相连，边权为 $u-v$ 的长度，连出的两条有向边也就对应点 $u,v$。这意味着路径 $u-v-u$ 中点 $v$ 的权值，以及路径 $v-u-v$ 中点 $u$ 的权值，都为 $u-v$ 长。
- 当最短路的选择从 $u-v-u$ 变成 $u-v-t$ 时：若 $w_{v-t}>w_{u-v}$，最短路要增加 $w_{v-t}-w_{u-v}$，所以将边 $u-v$ 连向 $v-t$，边长为 $w_{v-t}-w_{u-v}$。若 $w_{v-t}\le w_{u-v}$，最短路不增加，所以将边 $u-v$ 连向 $v-t$，边长为 $0$。如果暴力连，边数是 $O(m^2)$ 过不了，可以按边权排序后只连相邻的，因为 $(w_a-w_b)=(w_a-w_c)+(w_c-w_b)$。
- 再建立超级源点 $s$ 代表点 $1$ 的虚拟入边，$s$ 向所有 $1$ 的出边连接，长度为这些边的长。建立超级汇点 $t$ 代表点 $n$ 的虚拟出边，$t$ 被所有 $n$ 的入边连接，长度为这些边的长。

$s$ 到 $t$ 的最短路即为答案。
:::success[AC 代码]{open}
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mid ((l+r)>>1)
#define bmid ((l+r+1)>>1)
#define pb push_back
#define eb emplace_back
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
#define int ll
const int N=400005,H=N<<2,inf=1000000000000000000,mod=1000000007;
vector<pair<int,pair<int,int> > > g[N];
vector<pair<int,int> > h[N];
inline void adde(int u,int v,int w) {
	h[u].eb(v,w);
}
int n,m,dis[N];
void dij(const int st) {
	priority_queue<pair<int,int> > pq;
	pq.emplace(0,st);
	fill(dis,dis+m+1,inf);
	dis[st]=0;
	while(pq.size()) {
		const int u=pq.top().se,d=-pq.top().fi; pq.pop();
		if(d!=dis[u]) continue;
		for(auto& i: h[u]) {
			const int v=i.fi,w=i.se;
			if(dis[v]<=d+w) continue;
			dis[v]=d+w;
			pq.emplace(-d-w,v);
		}
	}
}
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>m;
	for(int u,v,w,i=1;i<=m;i++) {
		cin>>u>>v>>w;
		g[u].eb(v,make_pair(w,(i<<1)-1));
		g[v].eb(u,make_pair(w,i<<1));
		adde(i<<1,(i<<1)-1,w);
		adde((i<<1)-1,i<<1,w);
	}
	m<<=1;
	for(int i=1;i<=n;i++) {
		sort(g[i].begin(),g[i].end(),[](const auto& x,const auto& y) {
			return x.se.fi<y.se.fi;
		});
		for(int j=1;j<g[i].size();j++) {
			adde(g[i][j-1].se.se,g[i][j].se.se,g[i][j].se.fi-g[i][j-1].se.fi);
			adde(g[i][j].se.se,g[i][j-1].se.se,0);
		}
		for(auto& j: g[i]) if(j.fi==n) {
			adde(j.se.se,m+2,j.se.fi);
		}
	}
	for(auto& i: g[1])
		adde(m+1,i.se.se,i.se.fi);
	m+=2;
	dij(m-1);
	cout<<dis[m];
	return 0;
}
```
:::
