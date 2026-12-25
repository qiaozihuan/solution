蒟蒻的第一篇整体二分题解。

先考虑没有删除怎么做。发现没有删除的时候就变成了每次询问队列 $a$ 第一次人数大于等于 $b$ 的时刻 $p$，如果 $p$ 小于等于询问的时刻，那么答案就是时刻 $p$ 的加入的那个家庭，否则就是 $0$。这是可以整体二分的，对加入操作的时刻整体二分即可。

有了删除操作怎么办？这个删除有点烦，我们直接把它转化掉，设 $a$ 这个队列已经删除了 $k$ 个数，那么当前询问的 $b$ 就在没有删除的队列中的 $b + k$ 的位置，然后照常整体二分即可。

如何维护删除的数呢？我们发现删除的数等于总人数减去剩下的人数，总人数可以用树状数组维护，剩余人数可以用线段树维护（可以看成减去删除的数，然后和 $0$ 取 $\max$）。

注意特判一下没有加入操作的情况即可（即全都是 $0$）。

时间复杂度 $O(n \log^2 n)$。实际上跑得飞快，目前是最优解第一页。

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, s, t) for (int i = s; i <= (int)t; i++)
#define pre(i, s, t) for (int i = s; i >= (int)t; i--)
#define ls u << 1
#define rs u << 1 | 1
#define mid (((l) + (r)) >> 1)
namespace OI {
#ifdef _WIN32
	#define getchar _getchar_nolock
	#define putchar _putchar_nolock
#else 
	#define getchar getchar_unlocked
	#define putchar putchar_unlocked
#endif
	inline int rd() {
		int x = 0, f = 1; char c = getchar();
		while (!isdigit(c)) { if (c == '-') f = -1; c = getchar(); }
		while (isdigit(c)) x = x * 10 + c - '0', c = getchar();
		return x * f;
	}
	inline void wt(int x) {
		if (x < 0) putchar('-'), x = -x;
		if (x > 9) wt(x / 10);
		putchar(x % 10 + '0');
	}
	inline void wt(string s) { rep(i, 0, s.size() - 1) putchar(s[i]); }
}
using namespace OI;
const int N = 2.5e5 + 2;
int n, m, Q, ln, tot, ans[N];
struct Opt { int l, r, c, k; } op[N];
struct Qry { int a, b, c, p; } q[N], tmp[N];
struct BIT {
	int n, t[N];
	inline void init(int x) { n = x, fill(t, t + n + 1, 0); }
	inline void add(int p, int d) { for (; p <= n; p += p & -p) t[p] += d; }
	inline int sum(int p) { int res = 0; for (; p; p -= p & -p) res += t[p]; return res; }
} bit;
struct SGT {
	int n, t[N << 2], mx[N << 2], ad[N << 2];
	inline void init(int x) { n = x, fill(mx, mx + n * 4 + 1, -2e16); }
	inline void tagad(int u, int v) { t[u] += v, ad[u] += v, (mx[u] != -2e16) && (mx[u] += v); }
	inline void tagmx(int u, int v) { t[u] = max(t[u], v), mx[u] = max(mx[u], v); }
	inline void pushdw(int u) {
		if (ad[u]) tagad(ls, ad[u]), tagad(rs, ad[u]);
		if (mx[u] > -2e16) tagmx(ls, mx[u]), tagmx(rs, mx[u]);
		ad[u] = 0, mx[u] = -2e16;
	} 
	void updad(int u, int l, int r, int ql, int qr, int v) {
		if (ql <= l && r <= qr) return tagad(u, v);
		pushdw(u);
		if (ql <= mid) updad(ls, l, mid, ql, qr, v);
		if (qr > mid) updad(rs, mid + 1, r, ql, qr, v);
	}
	void updmx(int u, int l, int r, int ql, int qr, int v) {
		if (ql <= l && r <= qr) return tagmx(u, v);
		pushdw(u);
		if (ql <= mid) updmx(ls, l, mid, ql, qr, v);
		if (qr > mid) updmx(rs, mid + 1, r, ql, qr, v);
	}
	int qry(int u, int l, int r, int p) {
		if (l == r) return t[u];
		pushdw(u);
		if (p <= mid) return qry(ls, l, mid, p);
		return qry(rs, mid + 1, r, p);
	}
} sgt;
void sol(int l, int r, int ql, int qr) {
	if (l == r) {
		bit.add(op[l].l, op[l].k), bit.add(op[l].r + 1, -op[l].k);
		rep(i, ql, qr)
			if (q[i].c >= l && bit.sum(q[i].a) >= q[i].b) ans[q[i].p] = op[l].c;
			else ans[q[i].p] = 0;
		bit.add(op[l].l, -op[l].k), bit.add(op[l].r + 1, op[l].k);
		return;
	}
	int pl = ql - 1, pr = qr + 1;
	rep(i, l, mid) bit.add(op[i].l, op[i].k), bit.add(op[i].r + 1, -op[i].k);
	rep(i, ql, qr) {
		int v = bit.sum(q[i].a);
		if (v >= q[i].b) tmp[++pl] = q[i];
		else q[i].b -= v, tmp[--pr] = q[i];
	}
	rep(i, ql, pl) q[i] = tmp[i];
	rep(i, pr, qr) q[i] = tmp[qr + pr - i];
	rep(i, l, mid) bit.add(op[i].l, -op[i].k), bit.add(op[i].r + 1, op[i].k);
	if (ql <= pl) sol(l, mid, ql, pl);
	if (pr <= qr) sol(mid + 1, r, pr, qr);
}
signed main() {
	n = rd(), m = rd(), Q = rd();
	bit.init(n), sgt.init(n);
	rep(i, 1, Q) {
		int T = rd();
		if (T == 1) {
			int l = rd(), r = rd(), c = rd(), k = rd();
			op[++ln] = {l, r, c, k}, bit.add(l, k), bit.add(r + 1, -k);
			sgt.updad(1, 1, n, l, r, k);
		} else if (T == 2) {
			int l = rd(), r = rd(), k = rd();
			sgt.updad(1, 1, n, l, r, -k), sgt.updmx(1, 1, n, l, r, 0);
		} else q[++tot] = {rd(), rd(), ln, tot}, q[tot].b += bit.sum(q[tot].a) - sgt.qry(1, 1, n, q[tot].a);
	}
	if (ln == 0) {
		rep(i, 1, tot) wt("0\n");
		return 0;
	}
	bit.init(n), sol(1, ln, 1, tot);
	rep(i, 1, tot) wt(ans[i]), wt("\n");
	return 0;
}
```

~~你整体二分叔叔就没有一道题不是码农的~~。
