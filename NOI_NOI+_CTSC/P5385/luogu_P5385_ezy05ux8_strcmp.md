在 CNOI 已经套路化了。

简单来说就是 $q$ 次询问一个区间的边连起来后的联通块数量，强制在线。

想想离线怎么做：我们只关心连通性，因此你想一下，如果我们扫描到 $r$ 这条边，考虑 $[?,\,r]$ 这些边形成的联通块。

我们肯定更希望联通块是一棵树（至少是森林），这样我们使用 LCT 就能简单的维护所有东西了。

那考虑这些联通块形成的生成树森林，我们只关心删除时间最靠后的边。比如现在是一个森林，加入了 $r$ 这条边，考虑 $r$ 连接的 $u,\,v$。如果它们不在同一棵树内直接连就完了，不然我们就将 $u,\,v$ 路径上删除时间最靠前的边拉出来，连接 $u,\,v$ 并删掉那条边显然对我们没有任何影响（显然 $r$ 往后它不会改变联通块数量，加了个 $u,\,v$ 已经保证好连通性了，其它边都比它晚删能有什么影响呢）。这样我们保证了任意时刻我们维护的联通块都是森林。

如果题目可以离线，那我们扫描 $r$，用 $n$ 减去我们没有删的连边数量即可。

如果这题是可离线的那我们已经做完了，可惜它强制在线，我们不得不将扫描线变成主席树。强行二合一，太不牛了。

LCT 和主席树，时空复杂度都是 $\Theta(m \log n)$ 级别的。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = (a); i <= (b); i++) 
#define per(i, a, b) for (int i = (a); i >= (b); i--)
#define mp make_pair
#define pb push_back
using namespace std;
typedef long long int ll;
using pii = pair<int, int>;
constexpr int maxn = 2e5 + 10, mod = 998244353;
int cnt = 0, rt[maxn], n, m, q, T; pii e[maxn];
#define val(x) (t[x].v)
#define mid (l + r >> 1)
namespace sgt {
#define ls(x) (t[x].l)
#define rs(x) (t[x].r)
	struct Node { int l, r, v; } t[maxn * 35];
	void mdf(int l, int r, int k, int v, int p, int& x) {
		t[x = ++cnt] = t[p]; val(x) += v; if (l == r) return;
		k <= mid ? mdf(l, mid, k, v, ls(p), ls(x)) : mdf(mid + 1, r, k, v, rs(p), rs(x));
	}
	int qry(int l, int r, int ql, int qr, int x) {
		if (ql <= l && r <= qr) return val(x); int sum = 0;
		if (ql <= mid) sum += qry(l, mid, ql, qr, ls(x));
		if (qr > mid) sum += qry(mid + 1, r, ql, qr, rs(x)); return sum;
	}
#undef ls
#undef rs
};
struct lct { int v, mi, rv, fa, c[2]; lct() { mi = v = 1e9; } } t[maxn << 1];
#define ch(x, k) (t[x].c[k])
#define ls(x) (ch(x, 0))
#define rs(x) (ch(x, 1))
#define fa(x) (t[x].fa)
#define mi(x) (t[x].mi)
#define rv(x) (t[x].rv)
inline int rl(int x) { return x == rs(fa(x)); }
inline int ntrt(int x) { return x == ls(fa(x)) || x == rs(fa(x)); }
inline void up(int x) { mi(x) = min({ mi(ls(x)), mi(rs(x)), val(x) }); }
inline void rvs(int x) { swap(ls(x), rs(x)), rv(x) ^= 1; }
inline void down(int x) { if (rv(x)) (ls(x) && (rvs(ls(x)), 1)), (rs(x) && (rvs(rs(x)), 1)), rv(x) = 0; }
void rtt(int x) {
	int f = fa(x), ff = fa(f), d = rl(x), & w = ch(x, d ^ 1);
	if (ntrt(f)) ch(ff, rl(f)) = x; if (w) fa(w) = f;
	fa(x) = ff, fa(f) = x, ch(f, d) = w, w = f; up(f), up(x);
}
void all(int x) { if (ntrt(x)) all(fa(x)); down(x); }
inline void spy(int x) { for (all(x); ntrt(x); rtt(x)) if (ntrt(fa(x))) rl(x) == rl(fa(x)) ? rtt(fa(x)) : rtt(x); }
inline void acs(int x) { for (int y = 0; x; x = fa(y = x)) spy(x), rs(x) = y, up(x); }
inline void mkrt(int x) { acs(x); spy(x); rvs(x); }
inline int fd(int x) { acs(x); spy(x); while (ls(x)) down(x), x = ls(x); spy(x); return x; }
inline void lk(int x, int y) { mkrt(x); fa(x) = y; }
inline int qry(int x, int y) { mkrt(x); acs(y); spy(y); return mi(y); }
inline void cut(int x, int y) { qry(x, y); fa(x) = 0, ls(y) = 0; up(y); }
int main() {
	scanf("%d%d%d%d", &n, &m, &q, &T);
	rep(i, 1, m) scanf("%d%d", &e[i].X, &e[i].Y), val(i + n) = mi(i + n) = i;
	rep(o, 1, m) {
		int u = e[o].X, v = e[o].Y;
		if (u == v) { rt[o] = rt[o - 1]; continue; }
		sgt::mdf(1, m, o, 1, rt[o - 1], rt[o]);
		if (fd(u) == fd(v)) {
			int w = qry(u, v);
			cut(u, w + n), cut(v, w + n);
			sgt::mdf(1, m, w, -1, rt[o], rt[o]);
		}
		lk(u, o + n), lk(v, o + n);
	}
	int ans = 0, l, r;
	while (q--) {
		scanf("%d%d", &l, &r);
		if (T) l = (l + ans) % m + 1, r = (r + ans) % m + 1;
		if (l > r) swap(l, r);
		printf("%d\n", ans = n - sgt::qry(1, m, l, r, rt[r]));
	}
	return 0;
}
```
