省流：缝合怪。

### sol

注意到操作二是简单的，我们建最小生成树重构树，然后对于询问 $(x,y)$ 直接找 $\operatorname{LCA}(x,y)$ 的权值就行啦。

于是我们思考以重构树为框架如何去做操作三然后操作一就是带个修。

操作三也是重构树的一个很好用的性质：$x$ 只走 $\le y$ 的边能到的点的集合，等价于重构树上 $x$ 一直往上找父亲，直到某一个祖先依旧满足点权 $\le y$ 但是不能再往上跳了，这个祖先 $Fa$ 的子树中所有叶子构成的集合。

容易将子树的限制转化成区间 $[dfn_{Fa},lst_{Fa}]$，实际上就是一个区间数颜色，加上操作 $1$ 就是一个带修区间数颜色的板子，这里使用树套树去做这件事情。

注意建树和修改的时候到底是重构树的编号还是 dfn 序即可，然后你就 A 掉这个缝合怪啦。

### code

```cpp
int T = 1 ;
const int N = 100005 ;
int n,m,q ;
int col[N],b[N * 3],len ;
int lcol[N],mp[N * 3] ;
struct node {int u,v,w ;} ;
struct Qry {int op,x,y ;}qry[N << 1] ;
vector<node> a ;
vector<int> t[N << 1] ;
int fa[N << 1],val[N << 1],idx ;
int dfn[N << 1],rnk[N << 1],lst[N << 1],f[N << 1][21],dep[N << 1],tot ;
namespace ST {
	int idx,hd ;
	struct st {int l,r,num ;}t[(int)1e7] ;
	#define mid ((l + r) >> 1)
	#define ls(x) t[(x)].l
	#define rs(x) t[(x)].r
	inline int newnode () {
		re int u = hd ? hd : ++idx ;
		if (hd) hd = t[u].l ;
		t[u].l = t[u].r = t[u].num = 0 ;
		return u ;
	}
	inline void delnode (fi u) {t[u].l = hd,hd = u ;}
	struct ST {
		int rt ;
		inline void update (int &u,int l,int r,int x,int k) {
			if (!u) u = newnode() ;
			t[u].num += k ;
			if (l == r) {
				if (!t[u].num) delnode(u),u = 0 ;
				return ;
			}
			x <= mid ? update(ls(u),l,mid,x,k) : update(rs(u),mid + 1,r,x,k) ;
			if (!t[u].num) {
				delnode(u),u = 0 ;
				return ;
			}
		}
		inline int query (int u,int l,int r,int L,int R) {
			if (!u || l > R || L > r || L > R) return 0 ;
			if (L <= l && r <= R) return t[u].num ;
			re int res = 0 ;
			if (L <= mid) res += query(ls(u),l,mid,L,R) ;
			if (R > mid) res += query(rs(u),mid + 1,r,L,R) ;
			return res ;
		}
	}bit[N] ;
	#define lb(x) ((x) & -(x))
	inline void insert (int u,fi x,fi k) {
		if (!u) return ;
		while (u <= n) bit[u].update(bit[u].rt,0,n,x,k),u += lb(u) ;
	}
	inline int query (int l,int r,fi L,fi R) {
		re int res = 0 ;--l ;
		while (l) res -= bit[l].query(bit[l].rt,0,n,L,R),l -= lb(l) ;
		while (r) res += bit[r].query(bit[r].rt,0,n,L,R),r -= lb(r) ;
		return res ;
	}
}
namespace SET {
	set<int> s[N * 3] ;
	inline void del (fi x,fi y) {s[x].erase(s[x].find(y)) ;}
	inline void upd (fi x,fi y) {s[x].insert(y) ;}
	inline pair<int,int> find (fi x,fi y) {
		auto it = s[x].find(y) ;
		re pair<int,int> res = {0,0} ;
		if (it != s[x].begin()) res.first = *(prev(it)) ;
		if (next(it) != s[x].end()) res.second = *(next(it)) ;
		return res ;
	}
}
inline int find (fi x) {return fa[x] = fa[x] == x ? x : find(fa[x]) ;}
inline void kruskal () {
	for (re int i = 1 ; i <= n << 1 ; ++i) fa[i] = i ;
	sort(next(a.begin()),a.end(),[&](node x,node y) {return x.w < y.w ;}) ;
	idx = n ;
	for (re int i = 1,u,v,w ; i <= m ; ++i) {
		u = find(a[i].u),v = find(a[i].v),w = a[i].w ;
		if (u == v) continue ;
		val[++idx] = w,t[idx].push_back(u),t[idx].push_back(v) ;
		fa[u] = fa[v] = idx ;
	}
}
inline void dfs (fi u,fi fa) {
	dfn[u] = tot + 1 ;
	if (u <= n) ++tot,rnk[tot] = u ;
	f[u][0] = fa,dep[u] = dep[fa] + 1 ;
	for (re int i = 1 ; i <= 20 ; ++i) f[u][i] = f[f[u][i - 1]][i - 1] ;
	for (re int v : t[u]) dfs(v,u) ;
	lst[u] = tot ;
}
inline int LCA (int u,int v) {
	if (dep[u] < dep[v]) swap(u,v) ;
	for (re int i = 20 ; i >= 0 ; --i) if (dep[f[u][i]] >= dep[v]) u = f[u][i] ;
	if (u == v) return v ;
	for (re int i = 20 ; i >= 0 ; --i) if (f[u][i] != f[v][i]) u = f[u][i],v = f[v][i] ;
	return f[v][0] ;
}
inline int findfa (int u,fi x) {
	for (re int i = 20 ; i >= 0 ; --i) if (f[u][i] && val[f[u][i]] <= x) u = f[u][i] ;
	return u ;
}
inline void solve () {
	read(n,m,q) ;
	a.push_back({0,0,0}) ;
	for (re int i = 1 ; i <= n ; ++i) read(col[i]),b[++len] = col[i] ;
	for (re int i = 1,u,v,w ; i <= m ; ++i) {
		read(u,v,w) ;
		a.push_back({u,v,w}) ;
	}
	for (re int i = 1,op,x,y ; i <= q ; ++i) {
		read(op,x,y) ;
		qry[i] = {op,x,y} ;
		if (op == 1) b[++len] = y ; 
	}
	kruskal() ;
	for (re int i = 1 ; i <= idx ; ++i) if (fa[i] == i) dfs(i,0) ;
	sort(b + 1,b + 1 + len),len = unique(b + 1,b + 1 + len) - b - 1 ;
	for (re int i = 1 ; i <= n ; ++i) col[i] = lower_bound(b + 1,b + 1 + len,col[i]) - b ;
	for (re int i = 1 ; i <= n ; ++i) {
		lcol[i] = mp[col[rnk[i]]],mp[col[rnk[i]]] = i ;
		ST::insert(i,lcol[i],1),SET::upd(col[rnk[i]],i) ;
	}
	for (re int i = 1,op,x,y ; i <= q ; ++i) {
		op = qry[i].op,x = qry[i].x,y = qry[i].y ;
		if (op == 1) {
			y = lower_bound(b + 1,b + 1 + len,y) - b ;
			re auto tmp = SET::find(col[x],dfn[x]) ;
			ST::insert(dfn[x],tmp.first,-1),ST::insert(tmp.second,dfn[x],-1),ST::insert(tmp.second,tmp.first,1) ;
			SET::del(col[x],dfn[x]),col[x] = y,SET::upd(col[x],dfn[x]) ;
			tmp = SET::find(col[x],dfn[x]) ;
			ST::insert(tmp.second,tmp.first,-1),ST::insert(dfn[x],tmp.first,1),ST::insert(tmp.second,dfn[x],1) ;
		}
		if (op == 2) write(val[LCA(x,y)],endl) ;
		if (op == 3) {
			re int Fa = findfa(x,y) ;
			write(ST::query(dfn[Fa],lst[Fa],0,dfn[Fa] - 1),endl) ;
		}
	}
}
int main () {
	while (T--) solve() ;
	return 0 ;
}
```
