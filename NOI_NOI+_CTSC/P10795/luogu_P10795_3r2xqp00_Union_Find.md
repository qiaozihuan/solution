这题要同时满足两个条件，且两个条件都与 $x$ 有关，答案也和 $x$ 有关，所以考虑枚举 $x$ 去求贡献。

我们知道，在确定 $x$ 时，满足 $t_y < t_x$ 的 $y$ 是要断开的。所以我们可以先将所有点按照 $t$ 排序，然后依次加入点，考虑贡献就比较简单了。

注意到 $x$ 的贡献只有 $v_i \le v_x \le v_j$ 这一个贡献了。所以我们可以把所有与 $x$ 相连的连通块取出来。假设我们考虑到一个连通块，前面所有连通块中 $v_y \le v_x$ 的 $y$ 的数量是 $sx1$，$v_y \ge v_x$ 的 $y$ 的数量是 $sx2$。这个连通块 $v_y \le v_x$ 的 $y$ 的数量是 $p1$，$v_y \ge v_x$ 的 $y$ 的数量是 $p2$。那么贡献会加上 $(p1\times sx2 + p2 \times sx1) \times x$。所以我们的问题就是快速求出 $p1$ 和 $p2$ 了。

注意到 $p1$ 和 $p2$ 与 $v$ 的权值有关系，加上是大小关系的限制，考虑权值线段树。每次加上一个点之后，就把两个连通块的线段树合并。当然，为了表示连通块，我们使用并查集，这样就可以用一个点代表一个连通块了。

最后注意，枚举邻居的时候，如果邻居还未考虑过，就不能参与计算贡献。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 100005
#define ls(x) (lower_bound(nls + 1, nls + cnt + 1, x) - nls)
il ll rd(){
	ll s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
ll n, u, v, nls[N], cnt, fa[N], ans, vis[N];
ll tr[N << 5], ls[N << 5], rs[N << 5], ep, rt[N];
il ll find(ll x){return fa[x] == x ? x : fa[x] = find(fa[x]);}
struct P{
	ll t, v, id;
}p[N];
il bool cmp(P a, P b){return a.t > b.t;}
vector <ll> e[N];
void add(ll &p, ll l, ll r, ll x, ll k){
	if (!p) p = ++ep;
	if (l == r) return tr[p] += k, void(0);
	ll mid = (l + r) >> 1;
	if (x <= mid) add(ls[p], l, mid, x, k);
	else add(rs[p], mid + 1, r, x, k);
	tr[p] = tr[ls[p]] + tr[rs[p]];
}ll ask(ll p, ll l, ll r, ll nl, ll nr){
	if (!p) return 0;
	if (nl <= l && r <= nr) return tr[p];
	ll mid = (l + r) >> 1, ans = 0;
	if (nl <= mid) ans += ask(ls[p], l, mid, nl, nr);
	if (nr > mid) ans += ask(rs[p], mid + 1, r, nl, nr);
	return ans;
}ll merge(ll u, ll v, ll l, ll r){
	if (!u || !v) return u | v;
	if (l == r) return tr[u] += tr[v], u;
	ll mid = (l + r) >> 1;
	ls[u] = merge(ls[u], ls[v], l, mid), rs[u] = merge(rs[u], rs[v], mid + 1, r);
	tr[u] = tr[ls[u]] + tr[rs[u]];
	return u;
}
int main(){
	n = rd();
	for (int i = 1; i <= n; i++) p[i].t = rd(), p[i].id = i;
	for (int i = 1; i <= n; i++) p[i].v = rd(), nls[i] = p[i].v;
	sort (p + 1, p + n + 1, cmp);
	sort (nls + 1, nls + n + 1);
	cnt = unique(nls + 1, nls + n + 1) - nls - 1;
	for (int i = 1; i <= n; i++)
		p[i].v = ls(p[i].v), add(rt[p[i].id], 1, cnt, p[i].v, 1), fa[i] = i;
	for (int i = 1; i < n; i++) u = rd(), v = rd(), e[u].push_back(v), e[v].push_back(u);
	for (int i = 1; i <= n; i++){
		ll u = p[i].id, sx1 = 1, sx2 = 1;
		ans += u;
		for (int v : e[u]){
			if (!vis[v]) continue;
			ll fv = find(v);
			ll p1 = ask(rt[fv], 1, cnt, p[i].v, cnt), p2 = ask(rt[fv], 1, cnt, 1, p[i].v);
			ans += (p1 * sx2 + p2 * sx1) * u, sx1 += p1, sx2 += p2;
		}for (int v : e[u]){
			if (!vis[v]) continue;
			ll fv = find(v);
			fa[fv] = u, rt[u] = merge(rt[u], rt[fv], 1, cnt);
		}vis[u] = 1;
	}printf ("%lld\n", ans);
	return 0;
}

```
