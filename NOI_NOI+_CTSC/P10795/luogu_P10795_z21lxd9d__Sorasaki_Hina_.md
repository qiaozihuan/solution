这题可以转化为肥美的二维数点问题。

### sol

我们考虑对原树 $T$ 变换形态，建关于 $t_i$ 的点权重构树 $T'$，满足 $T'$ 的点对 $(i,j)$ 她们的 LCA $f$ 的 $t_f$ 恰好是 $i\to j$ 的路径中 $t$ 最小的。

容易发现 $T'$ 满足小根堆性质，我们对所有点按照 $t$ 
从大到小排序建重构树即可。

然后我们会有一个 $O(n^2\log n)$ 的暴力就是枚举点对然后算贡献。

于是考虑每一个点 $u$ 成为 LCA 的时候这个点带来的贡献，容易得出 $(i,j)$ 的限制：

1. $i,j$ 都在 $u$ 子树内，且不在同一个儿子的子树里；
2. $v_i\in[1,v_u],v_j\in[v_u,10^9]$。

对于限制 1 我们可以做容斥，就是总情况减掉 $i,j$ 在同一个儿子子树的情况。

于是我们考虑这样一个子问题，解决这个就解决此题目了：

算 $(i,j)$ 的个数，满足以下限制：

1. $dfn_i,dfn_j\in[dfn_u,lst_u]$；
2. $v_i\in[1,v_u],v_j\in[v_u,10^9]$。

这个就是一个明显的二维偏序了，这个题目不带修所以主席树就可以完成这个事情。

然后就是此时 $i,j$ 独立，直接把 $i$ 的个数乘上 $j$ 的个数就行了。

### code

```cpp
const int N = 1e5 + 2,INF = 1e9 ;
int n ;
vector<int> g[N],t[N] ;
struct node {int id,t,v ;}nd[N] ;
int v[N] ;
int fa[N],vis[N] ;
int dfn[N],rnk[N],lst[N],tot ;
int rt[N] ;
ll ans ;
namespace ST {
	int idx ;
	#define mid ((l + r) >> 1)
	#define ls(x) t[(x)].l
	#define rs(x) t[(x)].r
	struct st {int l,r,num ;}t[(int)2e7] ;
	inline void update (fi lst,int &u,fi l,fi r,fi x,fi k) {
		u = ++idx,t[u] = t[lst] ;
		t[u].num += k ;
		if (l == r) return ;
		x <= mid ? update(ls(lst),ls(u),l,mid,x,k) : update(rs(lst),rs(u),mid + 1,r,x,k) ;
	}
	inline int query (fi lst,fi u,fi l,fi r,fi L,fi R) {
		if (!u || L > r || l > R || L > R) return 0 ;
		if (L <= l && r <= R) return t[u].num - t[lst].num ;
		re int res = 0 ;
		if (L <= mid) res += query(ls(lst),ls(u),l,mid,L,R) ;
		if (R > mid) res += query(rs(lst),rs(u),mid + 1,r,L,R) ;
		return res ;
	}
}
inline int find (fi x) {return fa[x] = fa[x] == x ? x : find(fa[x]) ;}
inline void kruskal () {
	for (re int i = 1 ; i <= n ; ++i) fa[i] = i ;
	sort(nd + 1,nd + 1 + n,[&](node x,node y) {return x.t > y.t ;}) ;
	for (re int u = 1 ; u <= n ; ++u) {
		vis[nd[u].id] = 1 ;
		for (re int v : g[nd[u].id]) {
			if (vis[v]) v = find(v),t[nd[u].id].push_back(v),fa[v] = nd[u].id ;
		}
	}
}
inline void dfs (fi u) {
	dfn[u] = ++tot,rnk[tot] = u ;
	for (re int v : t[u]) dfs(v) ;
	lst[u] = tot ;
}
inline void calc (fi u) {
	re ll res = 1ll * ST::query(rt[dfn[u] - 1],rt[lst[u]],1,INF,1,v[u]) * ST::query(rt[dfn[u] - 1],rt[lst[u]],1,INF,v[u],INF) ;
	for (re int vv : t[u]) {
		res -= 1ll * ST::query(rt[dfn[vv] - 1],rt[lst[vv]],1,INF,1,v[u]) * ST::query(rt[dfn[vv] - 1],rt[lst[vv]],1,INF,v[u],INF) ;
		calc(vv) ;
	}
	ans += res * u ;
}
inline void solve () {
	read(n) ;
	for (re int i = 1 ; i <= n ; ++i) nd[i].id = i,read(nd[i].t) ;
	for (re int i = 1 ; i <= n ; ++i) read(nd[i].v),v[i] = nd[i].v ;
	for (re int i = 1 ; i < n ; ++i) {
		re int u,v ;
		read(u,v) ;
		g[u].push_back(v),g[v].push_back(u) ;
	}
	kruskal() ;
	for (re int i = 1 ; i <= n ; ++i) if (fa[i] == i) dfs(i) ;
	for (re int i = 1 ; i <= n ; ++i) ST::update(rt[i - 1],rt[i],1,INF,v[rnk[i]],1) ;
	for (re int i = 1 ; i <= n ; ++i) if (fa[i] == i) calc(i) ;
	write(ans) ;
}
int main () {
	solve() ;
	return 0 ;
}
```
