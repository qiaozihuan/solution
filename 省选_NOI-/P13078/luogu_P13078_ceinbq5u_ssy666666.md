很有意思的一个题。

我们定义 $R$ 中的边是红色的，而其他的边为蓝色的。

我们考虑从前往后对于边权进行赋值。对于当前枚举到的一条边，如果是红色，就让它取当前能取的最小值。考虑枚举到蓝色怎么做。

设这条蓝色的边为 $(u,v)$，由于这条蓝色的边不可能在最小生成树上，因此它的取值最小为最小生成树上，$u$ 到 $v$ 路径上的最大值加一。而我们要让这条边权值最小。

首先，先前已经进行过赋值的边，权值一定小于当前的这条边。因此，只用考虑先前没有赋值的边。我们只需要贪心，按输入顺序从小到大对这些边进行赋值即可。

现在问题转化为如何快速找没有赋值的边，考虑并查集，如果一条边已经赋值过了，我们就从这条边深度较大的点连向深度较小的点。找的时候直接并查集跳就好了。

这个并查集不能按秩合并，总的时间复杂度 $O(n \log n)$。

## AC Code
```cpp
#include<bits/stdc++.h>
#define pii pair<int , int>
using namespace std ;
const int MAXN = 5e5 + 7 ;
const int MAXL = 20 ;
struct Edge {
	int u , v ;
	int num ;
};

vector<Edge> g , h ;
vector<pii> dir[MAXN] ;

struct DSU {
	int fa[MAXN] ;
	
	void init(int n) {
		for (int i = 0 ; i <= n + 2 ; i ++) {
			fa[i] = i ;
		}
	}
	
	int get_fa(int u) {
		if (fa[u] == u)	return u ;
		return fa[u] = get_fa(fa[u]) ;
	}
	
	bool merge(int u , int v) {
		int Fau = get_fa(u) , Fav = get_fa(v) ;
		if (Fau == Fav)	return 0 ;
		
		fa[Fav] = Fau ;
		
		return 1 ;
	}
	
	bool check(int u , int v) {
		return get_fa(u) == get_fa(v) ;
	}
}e;

int fa[MAXN] , num[MAXN] , dep[MAXN] ;
int st[MAXN][MAXL] ;
void dfs(int u , int f , int d) {
	fa[u] = f ;
	st[u][0] = f ;
	dep[u] = d ;
	for (int i = 1 ; i < MAXL ; i ++) {
		st[u][i] = st[st[u][i - 1]][i - 1] ;
	}
	for (auto e : dir[u]) {
		int v = e.first , w = e.second ;		
		if (v == f)	continue ;
		num[v] = w ;
		dfs(v , u , d + 1) ;
	}
	return ;
}

int LCA(int u , int v) {
	if (dep[u] < dep[v])	swap(u , v) ;
	
	for (int i = MAXL - 1 ; i >= 0 ; i --) {
		if (dep[st[u][i]] >= dep[v]) {
			u = st[u][i] ;
		}
	}
	
	if (u == v)	return u ;
	
	for (int i = MAXL - 1 ; i >= 0 ; i --) {
		if (st[u][i] != st[v][i]) {
			u = st[u][i] ;
			v = st[v][i] ;
		}
	}
	
	return st[u][0] ;
}
int last ;
int ans[MAXN] ; 
void GetAns(int u , int v , int l) {
	vector<pii> b ;
	while (1) {
		u = e.get_fa(u) ;
		if (dep[u] <= dep[l])	break ;
		
		b.push_back({num[u] , u}) ;
		u = fa[u] ;
	}
	
	while (1) {
		v = e.get_fa(v) ;
		if (dep[v] <= dep[l])	break ;
		
		b.push_back({num[v] , v}) ;
		v = fa[v] ;
	}
	
	sort (b.begin() , b.end()) ;
	
	for (auto w : b) {
		ans[w.first] = ++last ;
		e.merge(fa[w.second] , w.second) ;
	}
}

bool vis[MAXN] ;
signed main() {
//	freopen("series.in" , "r" , stdin) ;
//	freopen("series.out" , "w" , stdout) ;
	
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	int n , m ;
	cin >> n >> m ;
	vector<Edge> d ;
	for (int i = 1 ; i <= m ; i ++) {
		int u , v ;
		cin >> u >> v ;
		d.push_back({u , v , i}) ;
	}
	
	for (int i = 1 ; i < n ; i ++) {
		int c ;
		cin >> c ;
		vis[c - 1] = 1 ;
	}
	for (int i = 0 ; i < m ; i ++) {
		if (!vis[i]) {
			g.push_back(d[i]) ;
		}
		else {
			h.push_back(d[i]) ;
			dir[d[i].u].push_back({d[i].v , i + 1}) ;
			dir[d[i].v].push_back({d[i].u , i + 1}) ;
		}
	}
	
	e.init(n) ;
	
	dfs(1 , 0 , 1) ;
	
	int now = 0 ;
	int sz = h.size() ;
	
	for (auto z : g) {
		while (now < sz and z.num > h[now].num) {
			if (dep[h[now].u] > dep[h[now].v]) {
				swap(h[now].u , h[now].v) ;
			}
			if (!e.check(h[now].u , h[now].v)) {
				ans[h[now].num] = ++last ;
				e.merge(h[now].u , h[now].v) ;
			}
			now ++ ;
		}
		
		int l = LCA(z.u , z.v) ;
		GetAns(z.u , z.v , l) ;
		ans[z.num] = ++last ;
	}
	
	while (now < sz) {
		if (dep[h[now].u] > dep[h[now].v]) {
			swap(h[now].u , h[now].v) ;
		}
		if (!e.check(h[now].u , h[now].v)) {
			ans[h[now].num] = ++last ;
			e.merge(h[now].u , h[now].v) ;
		}
		now ++ ;
	}
	
	for (int i = 1 ; i <= m ; i ++) {
		cout << ans[i] ;
		if (i < m)	cout << " " ;
	}
	
	return 0 ;
}

```
