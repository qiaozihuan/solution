模拟赛 T4。
补题找原，交第一发直接蹦到最优解第二了，优化了一下就是最优解。

[Record](https://www.luogu.com.cn/record/302023775)

不换根（虽然老师讲的换根）不点分治，单纯扫描线。

## sol

枚举 $B$ 的链 $u\to v$ 是容易的，我们看怎么判断这个链在 $A$ 的导出子图是连通块（就是一棵树）。

考虑点边容斥，这个点集在 $A$ 连通，说明 $|V|-|{E_A}_{u,v}|=1$。

我们做变形：

$$
\begin{aligned}
|V|-|E_A|&=1\\
dep_u+dep_v-2dep_{lca_{u,v}}+1-|{E_A}_{u,v}|&=1\\
dep_v-2dep_{lca_{u,v}}-|{E_A}_{u,v}|&=-dep_u
\end{aligned}
$$

我们考虑将 $dfn_u$ 作为横坐标，$dfn_v$ 作为纵坐标，建立二维平面（钦定 $dfn_u\le dfn_v$，统计落在上半区）,$(u,v)$ 上维护点边容斥值。

这样每一个点都代表了 $B$ 中一条 $u\to v$ 的路径，考虑 $(u,v)$ 上维护 $t_{u,v}=dep_v-2dep_{lca_{u,v}}-|{E_A}_{u,v}|$。

注意这个 $dep,lca,dfn$ 都是针对 $B$ 的。
令 $lst_u$ 为 $B$ 中 $u$ 子树 $dfn$ 区间的右边界。

1. $dep_v$ 是容易的，我们初始给每个点赋值即可；

2. $dep_{lca_{u,v}}$ 本质上指 $u,v$ 公共祖先个数，我们考虑 $B$ 上每个点 $w$ 对于平面点对的贡献；显然 $u,v$ 落在 $w$ 子树内就是合法的，所以 $w$ 的贡献成一个矩形：$[dfn_w,lst_w]\times[dfn_w,lst_w]$，权值 $-2$。

3. $|{E_A}_{u,v}|$ 依旧考虑 $A$ 中每条边 $(x,y)$ 对点对 $(u,v)$ 的贡献，把 $x,y$ 两点放到 $B$ 去看，包含了这两个点的 $u\to v$ 路径才会让 $A$ 中的连通块有 $(x,y)$，即 $(x,y)$ 会对包含了这两点的 $(u,v)$ 产生贡献。

   观摩 $x,y$ 在 $B$ 中的关系：

   - $x,y$ 是祖孙关系，不妨 $x$ 是 $y$ 祖先，此时 $u$ 可以选 $y$ 子树的所有节点，区间 $[dfn_y,lst_y]$，$v$ 可以选除了 $x$ 这个直系儿子子树的所有结点，（设那个直系儿子为 $z$）区间 $[1,dfn_z-1]\cup[lst_z+1,n]$。

     所以贡献有两个矩形：$[1,dfn_z-1]\times[dfn_y,lst_y]$（这个为啥下面会讲）和 $[dfn_y,lst_y]\times[lst_z+1,n]$，权值都是 $-1$。

   - $x,y$ 不是祖孙关系，不妨 $dfn_x<dfn_y$，这个简单，$u$ 可选 $x$ 子树的所有点，区间 $[dfn_x,lst_x]$，$v$ 可选 $y$ 子树的所有点，区间 $[dfn_y,lst_y]$，贡献的矩形是 $[dfn_x,lst_x]\times [dfn_y,lst_y]$，权值 $-1$。

一共 $O(n)$ 个矩形。

注意：我们为了不重复只统计了 $dfn_u\le dfn_v$ 的 $(u,v)$，所以所有矩形也都是要在上半区间的（所以上面那个要转一下，因为 $[1,dfn_z-1]$ 比 $[dfn_y,lst_y]$ 区间更小）。

我们做扫描线，枚举 $u$（横坐标），线段树维护 $v$（纵坐标）。
对于所有 $[x_1,x_2]\times[y_1,y_2]$，值 $k$ 的矩形，在 $x_1$ 处做 $[y_1,y_2]$ 加 $k$，$x_2+1$ 处做 $[y_1,y_2]$ 减 $k$。

初始给线段树每个位置赋 $dep_v$，所以线段树里所有节点都是维护的 $dep_v-2dep_{lca_{u,v}}-|{E_A}_{u,v}|$。

而点边容斥的结论告诉我们 $dep_v-2dep_{lca_{u,v}}-|{E_A}_{u,v}| \ge -dep_u$ 恒成立，故我们对线段树查询最小值个数即可（要判断最小值是不是 $-dep_u$）。

注意每次查询的范围是 $[u,n]$ 不是 $[1,n]$。

## code

```cpp
const int N = 1e5 + 5,M = 7e5 + 10,INF = INT_MAX ;
int t,n ;
int h1[N],to1[N << 1],nxt1[N << 1],cnt1 ;
inline void add_edge (fi u,fi v) {
	to1[++cnt1] = v,nxt1[cnt1] = h1[u],h1[u] = cnt1 ;
	to1[++cnt1] = u,nxt1[cnt1] = h1[v],h1[v] = cnt1 ;
}
struct Edge {int u,v ;}t2[N] ;
int hq[N],ql[M],qr[M],qk[M],nxtq[M],qcnt ;
inline void add_q (fi x,fi l,fi r,fi k) {
	ql[++qcnt] = l,qr[qcnt] = r,qk[qcnt] = k,nxtq[qcnt] = hq[x],hq[x] = qcnt ;
}
int f[N][17],dep[N],dfn[N],lst[N],rnk[N],tot ;
ll ans ;
class ST {
	private :
	#define ls(x) ((x) << 1)
	#define rs(x) ((x) << 1 | 1)
	#define mid ((l + r) >> 1)
	struct st {int minn,cnt,tag ;}t[N << 2] ;
	inline void maketag (fi u,fi x) {t[u].minn += x,t[u].tag += x ;}
	inline void pushdown (fi u) {
		if (!t[u].tag) return ;
		maketag(ls(u),t[u].tag),maketag(rs(u),t[u].tag) ;
		t[u].tag = 0 ;
	}
	inline void pushup (fi u) {
		t[u].minn = min(t[ls(u)].minn,t[rs(u)].minn),t[u].cnt = 0 ;
		if (t[u].minn == t[ls(u)].minn) t[u].cnt += t[ls(u)].cnt ;
		if (t[u].minn == t[rs(u)].minn) t[u].cnt += t[rs(u)].cnt ;
	}
	public :
	inline void build (fi u,fi l,fi r) {
		t[u].tag = 0 ;
		if (l == r) {
			t[u].minn = dep[rnk[l]],t[u].cnt = 1 ;
			return ;
		}
		build(ls(u),l,mid),build(rs(u),mid + 1,r) ;
		pushup(u) ;
	}
	inline void update (fi u,fi l,fi r,fi L,fi R,fi k) {
		if (L <= l && r <= R) return maketag(u,k) ;
		pushdown(u) ;
		if (L <= mid) update(ls(u),l,mid,L,R,k) ;
		if (R > mid) update(rs(u),mid + 1,r,L,R,k) ;
		pushup(u) ;
	}
	inline pair<int,int> query (fi u,fi l,fi r,fi L,fi R) {
		if (L <= l && r <= R) return {t[u].minn,t[u].cnt} ;
		pushdown(u) ;
		if (R <= mid) return query(ls(u),l,mid,L,R) ;
		if (L > mid) return query(rs(u),mid + 1,r,L,R) ;
		re pair<int,int> lres = query(ls(u),l,mid,L,R),rres = query(rs(u),mid + 1,r,L,R) ;
		if (lres.first < rres.first) return lres ;
		if (rres.first < lres.first) return rres ;
		return {lres.first,lres.second + rres.second} ;
	}
};
ST T ;
inline void dfs (fi u,fi fa) {
	dep[u] = dep[fa] + 1,f[u][0] = fa,dfn[u] = ++tot,rnk[tot] = u ;
	for (re int i = 1 ; i < 17 ; ++i) f[u][i] = f[f[u][i - 1]][i - 1] ;
	for (re int e = h1[u] ; e ; e = nxt1[e]) {
		re int v = to1[e] ;
		if (v != f[u][0]) dfs(v,u) ;
	}
	lst[u] = tot ;
}
inline bool is_gf (fi x,fi y) {return dfn[x] <= dfn[y] && lst[y] <= lst[x] ;}
inline int getson (fi x,int y) {
	for (re int i = 16 ; ~i ; --i) if (dep[f[y][i]] > dep[x]) y = f[y][i] ;
	return y ;
}
inline void addrec (fi x1,fi x2,fi y1,fi y2,fi k) {
	if (x1 > x2 || y1 > y2) return ; 
	add_q(x1,y1,y2,k) ;
	if (x2 + 1 <= n) add_q(x2 + 1,y1,y2,-k) ;
}
inline void solve () {
	read(n) ;
	for (re int i = 1 ; i < n ; ++i) read(t2[i].u,t2[i].v) ;
	for (re int i = 1,u,v ; i < n ; ++i) read(u,v),add_edge(u,v) ;
	dfs(1,0),T.build(1,1,n) ;
	for (re int i = 1 ; i <= n ; ++i) addrec(dfn[i],lst[i],dfn[i],lst[i],-2) ;
	for (re int i = 1,x,y,z ; i < n ; ++i) {
		x = t2[i].u,y = t2[i].v ;
		if (is_gf(y,x)) swap(x,y) ;
		if (is_gf(x,y)) {
			z = getson(x,y) ;
			addrec(1,dfn[z] - 1,dfn[y],lst[y],-1) ;
			addrec(dfn[y],lst[y],lst[z] + 1,n,-1) ;
		}
		else {
			if (dfn[x] > dfn[y]) swap(x,y) ;
			addrec(dfn[x],lst[x],dfn[y],lst[y],-1) ;
		}
	}
	for (re int u = 1 ; u <= n ; ++u) {
		for (re int e = hq[u] ; e ; e = nxtq[e]) T.update(1,1,n,ql[e],qr[e],qk[e]) ;
		re pair<int,int> res = T.query(1,1,n,u,n) ;
		if (res.first == -dep[rnk[u]]) ans += res.second ;
	}
	write(ans,endl) ;
	ans = tot = cnt1 = qcnt = 0 ;
	for (re int i = 1 ; i <= n ; ++i) h1[i] = hq[i] = 0 ;
}
int main () {
	read(t) ;
	while (t--) solve() ;
	return 0 ;
}
```
