我们有一个非常显然的 dp：设 $f_{i,j}$ 表示 $t_i=j$ 的最大收益，则 $f_{i,j}=\max\limits_{k\leq j}f_{i-1,k}+a_i+j b_i$。这里题目里 $p_i$ 的要求可以化为对每个 $i$，它所能填的 $j$ 只能是一个区间 $[l_i,r_i]$。

那么我们考虑优化这个 dp。可以发现 $\forall i, f_{i,j}$ 关于 $j$ 是凸的，所以考虑 slope trick。我们维护其差分数组。每次要支持的操作等价于区间 $+b_i$，然后全局对 $0$ 取 $\max$，最后把 $r_i$ 后面的截断。直接用单调队列维护非零连续段即可，每次对 $0$ 取 $\max$ 相当于把末尾的一些 $\leq 0$ 的段删了。时间复杂度 $\mathcal O(n)$。

一开始做的时候脑抽了，写了个线段树（虽然也能过），~~懒得删了。~~
:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 5, M = 5005; typedef long long ll; const ll inf = 2e18; int n, lim, l[N], r[N], q[N]; ll a[N], b[N];
namespace io {
	const int BUF = 1 << 22; char ibuf[BUF]; int ipos, ilen;
	inline int gc() { if(ipos == ilen) { ilen = fread(ibuf, 1, BUF, stdin), ipos = 0; if(!ilen) return -1; } return ibuf[ipos++]; }
	inline ll readInt() {
		int c = gc(); while(c != '-' && (c < '0' || c > '9')) c = gc();
		int s = 1; if(c == '-') s = -1, c = gc();
		ll x = 0; while(c >= '0' && c <= '9') x = x * 10 + (c - '0'), c = gc();
		return x * s;
	}
}
namespace sub1 {
	ll f[2][M];
	void work() {
		for(int i = 0; i <= n; i++) f[0][0] = 0; ll ans = -inf;
		int L = 0; if(lim == 0) ans = 0;
		for(int i = 1; i <= n; i++) {
			memset(f[i&1], -0x3f, sizeof(f[i&1]));
			L = max(L, l[i]);
			for(int j = L; j <= r[i]; j++) f[i&1][j] = f[(i-1)&1][j] + a[i] + j * b[i];
			for(int j = L + 1; j <= n; j++) f[i&1][j] = max(f[i&1][j], f[i&1][j-1]);
			// printf("i:%d l:%d r:%d f:", i, l[i], r[i]); for(int j = l[i]; j <= r[i]; j++) printf("%lld ", f[i&1][j]); printf("\n");
			if(i >= lim) ans = max(ans, f[i&1][n]);
		}
		printf("%lld\n", ans);
	}
}
namespace sub2 {
	#define lc (p<<1)
	#define rc (p<<1|1)
	#define mid (tr[p].l+tr[p].r)/2
	struct Node { int l, r; ll mn, mx, sum, tag; bool cls; } tr[N<<2];
	void Merge(int p) { tr[p].sum = tr[lc].sum + tr[rc].sum, tr[p].mn = min(tr[lc].mn, tr[rc].mn), tr[p].mx = max(tr[lc].mx, tr[rc].mx); }
	inline int len(int p) { return tr[p].r - tr[p].l + 1; }
	inline void clz(int p) { tr[p].mn = 0, tr[p].mx = 0, tr[p].sum = 0, tr[p].tag = 0, tr[p].cls = 1; }
	inline void Effect(int p, ll x) { tr[p].sum += x * len(p), tr[p].mn += x, tr[p].mx += x, tr[p].tag += x; }
	inline void PushDown(int p) { bool cls = tr[p].cls; ll tag = tr[p].tag; if(cls) clz(lc), clz(rc); if(tag) Effect(lc, tag), Effect(rc, tag); tr[p].tag = 0, tr[p].cls = 0; }
	void Build(int p, int bL, int bR) {
		tr[p].l = bL, tr[p].r = bR; if(bL == bR) return ;
		Build(lc, bL, mid); Build(rc, mid + 1, bR); 
	}
	void chkmx(int p) {
		if(tr[p].mn >= 0) return ;
		if(tr[p].mx <= 0) return clz(p), void();
		if(tr[p].l == tr[p].r) return ;
		PushDown(p); chkmx(lc); chkmx(rc); Merge(p);
	}
	void Add(int p, int qL, int qR, ll x) {
		if(qL <= tr[p].l && tr[p].r <= qR) return Effect(p, x), chkmx(p), void();
		PushDown(p); if(qL <= mid) Add(lc, qL, qR, x); if(qR > mid) Add(rc, qL, qR, x); Merge(p);
	}
	ll Q(int p, int qL, int qR) {
		if(qL <= tr[p].l && tr[p].r <= qR) return tr[p].sum;
		PushDown(p);
		ll ret = 0; if(qL <= mid) ret += Q(lc, qL, qR); if(qR > mid) ret += Q(rc, qL, qR); return ret;
	}
	void Wipe(int p, int qL, int qR) {
		if(qL <= tr[p].l && tr[p].r <= qR) return clz(p), void();
		PushDown(p); if(qL <= mid) Wipe(lc, qL, qR); if(qR > mid) Wipe(rc, qL, qR); Merge(p);
	}
	void work() {
		ll f0 = 0, ans = -inf, pre = 0; Build(1, 1, n); int L = 0; if(lim == 0) ans = 0;
		for(int i = 1; i <= n; i++) {
			if(L > r[i]) break;
			if(L < l[i]) { ll q = Q(1, L + 1, l[i]); f0 += q + a[i] + l[i] * b[i], pre += q, L = l[i]; }
			else f0 += a[i] + L * b[i];
			if(L < r[i]) Add(1, L + 1, r[i], b[i]); if(r[i] < n && (i == 1 || r[i] < r[i-1])) Wipe(1, r[i] + 1, n);
			if(i >= lim) ans = max(ans, L == n ? f0 : f0 + tr[1].sum - pre);
			// printf("i:%d L:%d f0:%lld\n", i, L, f0);
			// for(int j = 1; j <= n; j++) printf("%lld ", Q(1, i, i)); printf("\n");
		}
		printf("%lld\n", ans);
	}
}
namespace sub3 {
	pair<int,ll> bl[N]; int h = 1, t = 0, tot_len = 0; ll tag = 0, s = 0;
	void work() {
		ll f0 = 0, ans = -inf; int L = 0, R = n; if(lim == 0) ans = 0;
		for(int i = 1; i <= n; i++) {
			if(L > r[i]) break;
			if(L < l[i]) {
				int delta = l[i] - L; ll sum = 0;
				while(delta && h <= t) {
					int len = bl[h].first; ll v = bl[h].second + tag;
					if(len <= delta) delta -= len, sum += len * v, s -= len * v, tot_len -= len, h++;
					else sum += delta * v, s -= delta * v, bl[h].first -= delta, tot_len -= delta, delta = 0;
				}
				L = l[i]; if(L > R) h = 1, t = 0, tot_len = 0, s = 0;
				f0 += sum + a[i] + l[i] * b[i];
			}
			else f0 += a[i] + L * b[i];
			if(r[i] < R) {
				int delta = R - r[i], zero = R - L - tot_len;
				if(delta > zero) {
					delta -= zero;
					while(delta && h <= t) {
						int len = bl[t].first; ll v = bl[t].second + tag;
						if(len <= delta) delta -= len, s -= len * v, tot_len -= len, t--;
						else s -= delta * v, bl[t].first -= delta, tot_len -= delta, delta = 0;
					}
				}
			}
			R = r[i], tag += b[i], s += b[i] * tot_len;
			int delta = R - L - tot_len; // begins from L + 1
			if(b[i] > 0 && delta > 0) bl[++t] = {delta, b[i] - tag}, tot_len += delta, s += delta * b[i];
			while(h <= t && bl[t].second + tag <= 0) s -= bl[t].first * (bl[t].second + tag), tot_len -= bl[t].first, t--;
			if(i >= lim) ans = max(ans, f0 + s);
		}
		printf("%lld\n", ans);
	}
}
int main() {
	freopen("carefree.in", "r", stdin); freopen("carefree.out", "w", stdout);
	scanf("%d", &n); for(int i = 1; i <= n; i++) a[i] = io::readInt(), b[i] = io::readInt();
	for(int i = 1; i <= n; i++) l[i] = 0, r[i] = i - 1;
	for(int i = 1; i <= n; i++) {
		q[i] = io::readInt(); if(q[i] == -1) continue ;
		r[q[i]] = min(r[q[i]], i - 1), lim = max(lim, q[i]); if(q[i] < n) l[q[i]+1] = max(l[q[i]+1], i);
	}
	// printf("lim=%d\n", lim);
	// for(int i = 1; i <= n; i++) printf("i:%d l:%d r:%d\n", i, l[i], r[i]);
	sub3::work();
	return 0;
}
```
