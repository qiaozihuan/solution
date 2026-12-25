题意：求若干个链 $(A_i,B_i)$ 满足两两无交，最大化 $\sum C_i$，求这个最大值。

这东西不是很能贪心，考虑 dp，记 $f_i$ 表示以 $i$ 为根的树的最大贡献。我们对于每一个可能的计划 $(x,y,w)$，都放到点 $\operatorname{lca}(x,y)$ 中一起去考虑。

显然地，对于任意一个点，只可能考虑最多 $1$ 个计划。

不选择经过 $u$ 的计划，那么就把儿子的 $f_v$ 全部加上。

选择的话不妨设是 $(x,y,w)$，此时 $x \to y$ 上的所有 $f$ 都是不可能贡献上去的。但是断开这些边剩下的都可以。辅助计算令 $g_u=\sum \limits_{fa_v=u} f_v$，拆一下就是 $f,g$ 的单点修链求和的形式，树链剖分即可 $O((n+m)\log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define LL long long
#define endl '\n'
#define lowbit(x) (x&(-x))

const int N = 1e5 + 10;

int n,m,vist;
int a[N],dep[N],wc[N],sz[N],top[N],dfn[N];
LL dp[N],G[N];
int ff[N][20];
struct node{ int x,y,w; };
vector <node> v[N];
vector <int> g[N];

struct BIT{
	LL s[N];
	BIT(){ memset(s,0,sizeof(s)); }
	void modify (int x,LL y){ for (int i = x ; i <= n ; i += lowbit(i)) s[i] += y; }
	LL ask (int x){ LL r = 0; for (int i = x ; i ; i -= lowbit(i)) r += s[i]; return r; }
	LL query (int l,int r){ return (l <= r ? ask(r) - ask(l - 1) : 0); }
};
struct cut_tree{
	BIT t;
	void upd (int x,LL z){ t.modify(dfn[x],z); }
	LL qry (int x,int y){
		LL s = 0;
		while (top[x] != top[y]){
			if (dep[top[x]] < dep[top[y]]) swap(x,y);
			s += t.query(dfn[top[x]],dfn[x]);
			x = ff[top[x]][0];
		}
        s += t.query(min(dfn[x],dfn[y]),max(dfn[x],dfn[y]));
		return s;
	}
};
cut_tree trdp,trg;

void dfs1 (int u,int f){
	dep[u] = dep[f] + 1;
	ff[u][0] = f; sz[u] = 1;
	for (auto v : g[u]){
		if (v == f) continue;
		dfs1(v,u);
		sz[u] += sz[v];
		if (sz[wc[u]] < sz[v]) wc[u] = v;
	}
}
void dfs2 (int u,int tp){
	dfn[u] = ++vist;
	top[u] = tp;
	if (wc[u]){
		dfs2(wc[u],tp);
		for (auto v : g[u]){
			if (v == ff[u][0] || v == wc[u]) continue;
			dfs2(v,v);
		}
	}
}
int lca (int x,int y){
	if (dep[x] < dep[y]) swap(x,y);
	for (int i = 17 ; i >= 0 ; i--)
		if (dep[ff[x][i]] >= dep[y]) x = ff[x][i];
	if (x == y) return x;
	for (int i = 17 ; i >= 0 ; i--)
		if (ff[x][i] != ff[y][i]) x = ff[x][i],y = ff[y][i];
	return ff[x][0];
}
void dfs (int u,int f){
	LL sum = 0;
	for (auto v : g[u]){
		if (v == f) continue;
		dfs(v,u);
		sum += dp[v];
	}
	G[u] = dp[u] = sum;
	for (auto i : v[u]){
		int son1 = i.x,son2 = i.y,c = i.w;
		int xx = son1,yy = son2;
		for (int j = 17 ; j >= 0 ; j--)
			if (dep[ff[son1][j]] > dep[u]) son1 = ff[son1][j];
		for (int j = 17 ; j >= 0 ; j--)
			if (dep[ff[son2][j]] > dep[u]) son2 = ff[son2][j];
		LL res = sum;
		if (son1 != u) res += trg.qry(son1,xx),res -= trdp.qry(son1,xx);
		if (son2 != u) res += trg.qry(son2,yy),res -= trdp.qry(son2,yy);
		res += c; dp[u] = max(dp[u],res);
 	}
	trg.upd(u,G[u]);
	trdp.upd(u,dp[u]);
}
void solve(){
	cin >> n;
	for (int i = 1 ; i < n ; i++){
		int u,v;
		cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	dfs1(1,0); dfs2(1,0);
	for (int j = 1 ; j <= 17 ; j++)
		for (int i = 1 ; i <= n ; i++)
			ff[i][j] = ff[ff[i][j - 1]][j - 1];
	cin >> m;
	for (int i = 1 ; i <= m ; i++){
		int x,y,w;
		cin >> x >> y >> w;
		v[lca(x,y)].push_back((node){x,y,w});
	}
	dfs(1,0); 
	cout << dp[1] << endl;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while (T--) solve();
	return 0;
}
```
