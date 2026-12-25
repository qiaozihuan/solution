蒟蒻成功的通过这道题复习了 STL 的 set 和 multiset，写篇题解讲一下思考过程。

## 取模最大值怎么处理

首先看题目，比较难处理的是其实是找到 $w_x \bmod w_y$ 的最大值，所以我们不妨设 $w_x < w_y$，那么就会得到 $w_x \bmod w_y = w_x,w_y \bmod w_x < w_x$，所以 $w_y \bmod w_x < w_x \bmod w_y$，也就是说我们肯定是让小的值模大的值，答案为小的值。

综上所述，$w_y$ 一定是最大值，$w_x$ 一定是**严格**次大值，所以第一问的答案就是 $u$ 到 $v$ 链上的**严格**次大值。

## 如何维护链上的严格次大值

首先因为在链上的操作，所以先树链剖分，问题变成了如何维护区间严格次大值。

考虑线段树，存的值就一定是区间的最大值和严格次大值，单点修改直接改就行，难点在于合并。

如果你不想要大力分讨，就可以选择使用 set。我们将两个儿子的最大值和严格最大值扔进 set 里，然后取出前两个。因为 set 会自动排掉相同的值，所以得出的就是**严格**次大值。

同理，树链剖分的合并可以用同样的方法，这样子时间复杂度是 $O(n \log^2n)$ 的。

## 第二问怎么办呢

首先取模最大值和第一问一样，但是我们要把第一问的最大值和严格次大值拿掉，所以可以用 multiset，因为 multiset 可以重复存元素。

我们把所有元素丢进 multiset 里，然后每次询问先将最大值和严格次大值删掉，就可以用 multiset 查询最大值和严格次大值了。

## 修改如何操作

我们现在用了线段树和 multiset，只要分别修改即可。

## 细节

- 你猜我为什么前面要加粗**严格**？
- 查询时删掉的最大值和严格次大值要加回来。
- multiset 的 erase 操作的参数是地址，不要像我一样写成值然后调半天。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 100005
il ll rd(){
	ll s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}multiset <ll> st;
ll n = rd(), u, v, a[N], op, id[N], en, tp[N], fa[N], dep[N], sz[N], son[N];
vector <ll> e[N];
struct P{
	ll mx1, mx2;
}tr[N << 2];
P operator + (const P &x, const P &y){
	P ans, a = x, b = y;
	set <ll, greater<ll> > s;
	s.insert(a.mx1), s.insert(a.mx2), s.insert(b.mx1), s.insert(b.mx2);
	ans.mx1 = *s.begin(), s.erase(ans.mx1);
	if (s.size()) ans.mx2 = *s.begin();
	else ans.mx2 = -1;
	return ans;
}
void dfs1(ll u){
	dep[u] = dep[fa[u]] + 1, sz[u] = 1;
	for (int v : e[u]){
		if (v == fa[u]) continue;
		fa[v] = u, dfs1(v);
		sz[u] += sz[v];
		if (sz[son[u]] < sz[v]) son[u] = v;
	}
}void dfs2(ll u, ll top){
	tp[u] = top, id[u] = ++en;
	if (son[u]) dfs2(son[u], top);
	for (int v : e[u]) if (v != fa[u] && v != son[u]) dfs2(v, v);
}void add(ll p, ll l, ll r, ll x, ll k){
	if (l == r) return tr[p].mx1 += k, void(0);
	ll mid = (l + r) >> 1;
	if (x <= mid) add(p << 1, l, mid, x, k);
	else add(p << 1 | 1, mid + 1, r, x, k);
	tr[p] = tr[p << 1] + tr[p << 1 | 1];
}P ask(ll p, ll l, ll r, ll nl, ll nr){
	if (nl <= l && r <= nr) return tr[p];
	ll mid = (l + r) >> 1;
	if (nl <= mid && nr > mid) return ask(p << 1, l, mid, nl, nr) + ask(p << 1 | 1, mid + 1, r, nl, nr);
	if (nl <= mid) return ask(p << 1, l, mid, nl, nr);
	if (nr > mid) return ask(p << 1 | 1, mid + 1, r, nl, nr);
}P aske(ll u, ll v){
	set <ll, greater<ll> > s;
	while (tp[u] != tp[v]){
		if (dep[tp[u]] < dep[tp[v]]) swap(u, v);
		P nt = ask(1, 1, n, id[tp[u]], id[u]);
		s.insert(nt.mx1);
		if (nt.mx2 != -1) s.insert(nt.mx2);
		u = fa[tp[u]];
	}if (dep[u] > dep[v]) swap(u, v);
	P nt = ask(1, 1, n, id[u], id[v]);
	s.insert(nt.mx1);
	if (nt.mx2 != -1) s.insert(nt.mx2);
	P ans;
	ans.mx1 = *s.begin(), s.erase(ans.mx1);
	if (s.size()) ans.mx2 = *s.begin();
	else ans.mx2 = -1;
	return ans;
}
int main(){
	for (int i = 1; i < n; i++){
		u = rd(), v = rd();
		e[u].push_back(v), e[v].push_back(u);
	}for (int i = 1; i <= n; i++) a[i] = rd(), st.insert(a[i]);
	dfs1(1), dfs2(1, 1);
	for (int i = 1; i <= 4 * n; i++) tr[i].mx2 = -1;
	for (int i = 1; i <= n; i++) add(1, 1, n, id[i], a[i]);
	for (int T = rd(); T--;){
		op = rd(), u = rd(), v = rd();
		if (op == 1){
			P nt = aske(u, v);
			ll mx1 = nt.mx1, mx2 = nt.mx2, mp1 = 0, mp2 = 0;
			if (mx2 == -1){
				puts("-1");
				continue;
			}
			st.erase(st.find(mx1)), st.erase(st.find(mx2));
			mp1 = *--st.end();
			mp2 = *(--st.lower_bound(mp1));
			st.insert(mx1), st.insert(mx2);
			printf ("%lld %lld\n", mx2, mp2);
		}else{
			st.erase(st.find(a[u])), a[u] += v, st.insert(a[u]);
			add(1, 1, n, id[u], v);
		}
	}
	return 0;
}

```
