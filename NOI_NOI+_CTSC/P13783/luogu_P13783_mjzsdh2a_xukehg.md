先考虑 $m = n - 1$ 的时候怎么做：此时相当于问是否存在一个排列 $p$ 满足 $\forall i,l_i \leq p_i \leq r_i$。

考虑贪心匹配，从左往右扫一遍，每次把所有 $l_j = i$ 的 $(r_j,j)$ 加入到优先队列中，然后让 $i$ 与当前队列中 $r_j$ 最小的匹配，如果 $r_j < i$ 或者队列为空就是无解。容易用调整法证明是正确的。

接下来考虑让前 $n - 1$ 条边成为最小生成树的限制：考虑如果一条边在 kruskal 过程中不是前 $n - 1$ 条边之一，那么它必然无法加入，也就是说，已经存在的边加入这条边后构成了环。

哪些边会与一条非树边 $(u,v,l,r,j)$ 构成环？显然，最终的树的结构是固定的，因此只有 $u,v$ 在这棵树上的路径上的边会有影响。因此，这些边出现的时间必须早于边 $j$。形式化的说，对于边 $i \in path(u,v)$，必须满足 $r_i < r_j$ 且 $l_i > l_j$，我们可以使用线段树和 st 表分别维护对树边的 $r$ 和非树边的 $l$ 的修改。

现在我们处理完了最小生成树的影响，那么跑 $m = n - 1$ 的算法就是正解了。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define pii pair<int,int>
using namespace std;
const int N = 5e5 + 5,LG = 20,INF = 0x3f3f3f3f;

bool bst;
int n,m;
vector<pii> e[N];
pii edg[N];
pii lim[N];
namespace DSU{
	int fa[N];
	void init(){for (int i = 1;i <= n;i++) fa[i] = i;}
	int find(int x){return fa[x] == x ? fa[x] : fa[x] = find(fa[x]);}
	void merge(int x,int y){x = find(x);y = find(y);if (x != y) fa[y] = x;}
}using namespace DSU;
int ys[N];
int mn[LG][N];
namespace SHUPOU{
	int idx,dfn[N],top[N];
	int fat[N],son[N],siz[N],dep[N],idd[N];
	void dfs1(int u,int fa){
		fat[u] = fa;siz[u] = 1;dep[u] = dep[fa] + 1;
		for (pii nxt : e[u]){
			int v = nxt.fi,id = nxt.se;
			if (v == fa) continue;
//			cerr << u << " " << v << "\n";
			dfs1(v,u);
			siz[u] += siz[v];
			if (siz[v] > siz[son[u]]) son[u] = v,idd[u] = id;
		}
	}
	void dfs2(int u,int tp){
//		cerr << u << " " << tp << " " << fat[u] << " " << son[u] << "\n";
		dfn[u] = ++idx;
		top[u] = tp;
		if (son[u]) dfs2(son[u],tp),ys[dfn[son[u]]] = idd[u],mn[0][dfn[son[u]]] = lim[idd[u]].fi + 1;
		for (pii nxt : e[u]){
			int v = nxt.fi,id = nxt.se;
			if (v == fat[u] || v == son[u]) continue;
//			cerr << u << " " << v << "\n";
			dfs2(v,v);
			ys[dfn[v]] = id;
			mn[0][dfn[v]] = lim[id].fi + 1;
//			cerr << v << " " << dfn[v] << " " << id << "\n";
		}
	}
	int get_lca(int u,int v){
		if (u == v) return u;
		while (top[u] != top[v]){
			if (dep[top[u]] < dep[top[v]]) swap(u,v);
			u = fat[top[u]];
		}return (dep[u] < dep[v] ? u : v);
	}
}using namespace SHUPOU;
int query(int l,int r){
	if (l > r) return -INF;
	int d = __lg(r - l + 1);
	return max(mn[d][l],mn[d][r - (1 << d) + 1]);
}
namespace SGT{
	#define ls(u) (u << 1)
	#define rs(u) (u << 1 | 1)
	#define mid ((l + r) >> 1)
	int tr[N << 2],tag[N << 2];
	void add_tag(int u,int val){tr[u] = val;tag[u] = val;}
	void push_down(int u){if (tag[u] != -1) add_tag(ls(u),tag[u]),add_tag(rs(u),tag[u]),tag[u] = -1;}
	void build(int u,int l,int r){
		tr[u] = INF;tag[u] = -1;
		if (l == r) return;
		build(ls(u),l,mid);build(rs(u),mid + 1,r);
	}
	void modify(int u,int l,int r,int ql,int qr,int val){
		if (l > r || ql > qr || qr < l || r < ql) return;
//		if (val == 15) cerr << u << " " << l << " " << r << " " << ql << " " << qr << "---\n";
		if (ql <= l && r <= qr) return add_tag(u,val);push_down(u);
		modify(ls(u),l,mid,ql,qr,val);modify(rs(u),mid + 1,r,ql,qr,val);
	}
	void dfs(int u,int l,int r){
		if (l == r){
			lim[ys[l]].se = min(lim[ys[l]].se,tr[u]);
//			if (ys[l] == 14) cerr << tr[u] << "---------------------------------------\n";
			return;
		}push_down(u);
		dfs(ls(u),l,mid);dfs(rs(u),mid + 1,r);
	}
}
int modify(int u,int v,int x){
	int lca = get_lca(u,v),res = -INF;
//	cerr << u << " " << v << " " << lca << "\n";
	if (x == 15) cerr << u << " " << v << " " << lca << "\n";
	while (top[u] != top[lca]){
		int l = dfn[top[u]],r = dfn[u];
		SGT::modify(1,1,n,l,r,x);
		res = max(res,query(l,r));
		u = fat[top[u]]; 
	}SGT::modify(1,1,n,dfn[lca] + 1,dfn[u],x);
	res = max(res,query(dfn[lca] + 1,dfn[u]));
	while (top[v] != top[lca]){
		int l = dfn[top[v]],r = dfn[v];
		SGT::modify(1,1,n,l,r,x);
		res = max(res,query(l,r));
		v = fat[top[v]]; 
	}SGT::modify(1,1,n,dfn[lca] + 1,dfn[v],x);
	res = max(res,query(dfn[lca] + 1,dfn[v]));
	return res;
//	cerr << dfn[lca] + 1 << " " << dfn[v] << " " << ys[dfn[v]] << "\n";
}
int b[N],bnum;
bool cmp(int x,int y){return lim[x].se > lim[y].se;}
vector<pii> vec[N];
int ans[N];
void solve(){
	cin >> n >> m;
	for (int i = 1;i <= m;i++)
		cin >> edg[i].fi >> edg[i].se >> lim[i].fi >> lim[i].se;
	init();
	for (int i = 1;i <= n;i++) e[i].clear();
	for (int i = 1;i < n;i++){
		if (find(edg[i].fi) == find(edg[i].se)){cout << "NO\n";return;}
//		cerr << edg[i].fi << " " << edg[i].se << "-----------------------------\n";
		e[edg[i].fi].push_back({edg[i].se,i});e[edg[i].se].push_back({edg[i].fi,i});
		merge(edg[i].fi,edg[i].se);
	}idx = 0;
	for (int i = 1;i <= n;i++) fat[i] = siz[i] = dep[i] = top[i] = son[i] = dfn[i] = 0;
	dfs1(1,0);dfs2(1,1);
	for (int j = 1;j < LG;j++)
		for (int i = 1;i + (1 << j) - 1 <= n;i++)
			mn[j][i] = max(mn[j - 1][i],mn[j - 1][i + (1 << j - 1)]);
	bnum = 0;
	for (int i = n;i <= m;i++) b[++bnum] = i;
	sort(b + 1,b + 1 + bnum,cmp);
	SGT::build(1,1,n);
	for (int i = 1;i <= bnum;i++){
		int id = b[i];
		int u = edg[id].fi,v = edg[id].se,sum = lim[id].se - 1;
		lim[id].fi = max(modify(u,v,sum),lim[id].fi);
	}SGT::dfs(1,1,n);
	for (int i = 1;i <= m;i++) vec[i].clear();
	for (int i = 1;i <= m;i++){
//		cerr << lim[i].fi << " " << lim[i].se << "--------\n";
		if (lim[i].fi > lim[i].se){cout << "NO\n";return;}
		vec[lim[i].fi].push_back({lim[i].se,i});
	}
	priority_queue<pii> pq;
	for (int i = 1;i <= m;i++){
		for (pii nxt : vec[i]) pq.push({-nxt.fi,nxt.se});
		if (pq.empty()){cout << "NO\n";return;}
		if (-pq.top().fi < i){cout << "NO\n";return;}
		ans[pq.top().se] = i;pq.pop();
	}cout << "YES\n";
	for (int i = 1;i <= m;i++) cout << ans[i] << " ";cout << "\n";
}
bool bed;
signed main(){
//	freopen(".in","r",stdin);
//	freopen("tst.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T;cin >> T;while (T--) solve();
	return 0;
}
/**/
```
