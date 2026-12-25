**考察：点分治、建图优化、缩点。**

提供更为易懂的代码。

若让每个 $u$，都向其可以到达的点 $v$ 连边，构成图 $G$。那么直接在 $G$ 上跑 tarjan，那么缩完点后入度为 $0$ 的点就是需要人工操作的点。统计它们的个数就是答案。

考虑优化建图，这个按照距离的限制让我们想到了点分治。对于某个分治中心 $\tau$，以及其分治子树 $T$。将 $T$ 中的点 $u$ 按照 $\text{dis}(\tau, u)$ 排序。对于 $u$，建立虚点 $u'$，并按照 $\text{dis}$ 的顺序把虚点前后连接。在对于 $x \isin T$ 连边时，若能连到 $y$。设以 $\tau$ 为根的深度为 $\text{dep}$。满足：

$$
\begin{aligned}
\text{dep}_x + \text{dep}_y &\le d_x\\
\text{dep}_y &\le d_x - \text{dep}_x
\end{aligned}
$$

对于那些与 $x$ 在同一子树中的点，他们的答案不会算多，且在更深层的分治中心可以被再次计算，故不影响答案。

然后我们只关注实点，以及从实点可以到达的虚点，直接跑 tarjan 缩点即可。

时间复杂度 $\Theta(n\log^2n)$，空间复杂度 $\Theta(n\log^2n)$，需要略微卡常。

::::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;
using ui = unsigned;

const int N = 3e5 + 5, M = 6e6 + 5;

bool ST;
bool vis[M];
ui n, rt, dc, all, cp, tot, cnt, top;
ui d[N], mx[N], now[N], siz[N], dfn[N], st[N][19], dfn1[M], low[M], stk[M], in[M], sc[M];
unsigned long dis1[N];
vector<pair<ui, int>> g[N];
vector<ui> G[M];
vector<pair<ll, int>> vc;
bool ED;
void init(ui u, ui fa) {
	dfn[u] = ++ dc;
	st[dc][0] = fa;
	for(auto i : g[u]) {
		ui v = i.first;
		if(v != fa) {
			init(v, u);
		}
	}
	return;
}
ui L(ui u, ui v) {
	if(u == v) return u;
	if(dfn[u] > dfn[v]) swap(u, v);
	ui l = dfn[u] + 1, r = dfn[v];
	ui lg = __lg(r - l + 1);
	return (dfn[st[l][lg]] < dfn[st[r - (1 << lg) + 1][lg]] ? st[l][lg] : st[r - (1 << lg) + 1][lg]);
}
void S(ui u, ui fa_) {
	siz[u] = 1;
	for(auto i : g[u]) {
		ui v = i.first;
		if(v != fa_ && !vis[v]) {
			S(v, u);
			siz[u] += siz[v];
		}
	}
	return;
}
void RT(ui u, ui fa_) {
	mx[u] = 0;
	for(auto i : g[u]) {
		ui v = i.first;
		if(v != fa_ && !vis[v]) {
			RT(v, u);
			mx[u] = max(mx[u], siz[v]);
		}
	}
	mx[u] = max(mx[u], all - siz[u]);
	if(!rt || mx[rt] > mx[u]) rt = u;
	return;
}
void CL(ui u, ui fa_) { 
	vc.emplace_back(dis1[u], u);
	for(auto i : g[u]) {
		ui v = i.first;
		ll w = i.second;
		if(v != fa_ && !vis[v]) {
			dis1[v] = dis1[u] + w;
			CL(v, u);
		}
	}
	now[u] = ++ cp;
	G[now[u]].push_back(u);
	return;
}
void LK(ui u, ui fa_) {
	ll les = (ll)d[u] - dis1[u];
	if(les >= 0) {
		ui L = 0, R = (ui)vc.size() - 1, ans = 0;
		while(L <= R) {
			ui mid = (L + R) >> 1;
			if(vc[mid].first <= les) ans = max(ans, mid), L = mid + 1;
			else R = mid - 1;
		}
		if(1 <= vc[ans].second && vc[ans].second <= n) G[u].push_back(now[vc[ans].second]);
	} 
	for(auto i : g[u]) {
		ui v = i.first;
		if(!vis[v] && v != fa_) LK(v, u);
	}
	return;
}
void prt(ui u) {
	S(u, 0);
	all = siz[u], rt = 0;
	RT(u, 0);
	u = rt;
	dis1[u] = 0;
	vc.clear();
	vc.emplace_back(-1e15, -1);
	vc.emplace_back(1e15, -1);
	CL(u, 0);
	sort(begin(vc), end(vc), less<pair<ll, ui>>());
	LK(u, 0);
	ui lst = -1;
	for(ui i = 2 ; i + 1 < (ui)vc.size() ; i ++) {
		G[now[vc[i].second]].push_back(now[vc[i - 1].second]);
	}
	vis[u] = true;
	for(auto i : g[u]) {
		ui v = i.first;
		if(!vis[v]) {
			prt(v);
		}
	}
	return;
}
void taj(ui u) {
	low[u] = dfn1[u] = ++ tot, vis[u] = true, stk[++ top] = u;
	for(auto v : G[u]) {
		if(!dfn1[v]) {
			taj(v);
			low[u] = min(low[u], low[v]);
		} else if(vis[v]) {
			low[u] = min(low[u], dfn1[v]);
		}
	}
	if(low[u] == dfn1[u]) {
		cnt ++;
		do {
			sc[stk[top]] = cnt;
			vis[stk[top]] = false;
		} while(stk[top --] != u);
	}
	return;
}
void TEST() {
	cin>>n;
	cp = n;
	for(ui i = 1 ; i <= n ; i ++) cin>>d[i];
	for(ui i = 1 ; i < n ; i ++) {
		ui u, v, w;
		cin>>u>>v>>w;
		g[u].emplace_back(v, w);
		g[v].emplace_back(u, w);
	}
	init(1, 0);
	for(ui j = 1 ; j <= 19 ; j ++) {
		for(ui i = 1 ; i + (1 << j) - 1 <= n ; i ++) {
			if(dfn[st[i][j - 1]] < dfn[st[i + (1 << (j - 1))][j - 1]]) st[i][j] = st[i][j - 1];
			else st[i][j] = st[i + (1 << (j - 1))][j - 1];
		}
	}
	prt(1);
	for(ui i = 1 ; i <= n ; i ++) {
		if(!dfn1[i]) taj(i);
	}
	for(ui i = 1 ; i <= cp ; i ++) {
		if(!dfn1[i]) continue;
		for(auto v : G[i]) {
			if(sc[i] != sc[v]) in[sc[v]] ++;
		}
	}
	ui ans = 0;
	for(ui i = 1 ; i <= n ; i ++) {
		if(!in[sc[i]]) in[sc[i]] = 1, ans ++;
	}
	cout<<ans;
	return;
}
signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	ui TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
``` 
::::

::::warning[卡常提示]

- 使用 `unsigned`。
- 储存二元组 $(\text{dis},u)$ 的 `vector` 可以每次清空。
- 使用 dfs 序求 LCA。
::::
