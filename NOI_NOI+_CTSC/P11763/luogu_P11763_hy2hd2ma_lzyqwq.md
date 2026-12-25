思路一眼秒了，然后写挂调了一万年，最后少了标题的特判没能赛时战胜此题。玉玉了。

问题不弱于区间逆序对，考虑根号做法。

容易二分把那个 $\sum c_i=d$ 的条件转化成 $r$ 在一个区间内，那么问题变成：

> 给出 $l,L,R$，求区间 $[l,L],\dots,[l,R]$ 的逆序对个数和。

考虑答案等于 $[l,L-1]$ 内部的贡献乘以 $R-L+1$ 和 $[L,R]$ 内每个 $i$ 与 $[l,i-1]$ 的贡献之和。前者是莫队二次离线板子。

后者，考虑以 $B=\mathcal{O}(\sqrt n)$ 为块长分块。考虑整块和散块内的 $i$ 的贡献。

离线逐块处理。记当前块的端点为 $bl,br$。记 $p_i$ 表示 $i$ 作为逆序对右边那个数的贡献，则一个块对一个询问的贡献中，$p_i$ 的系数构成公差为 $-1$ 的等差数列。把系数平移一下使得右端点贡献系数为 $1$。这样还要再加上整个块的贡献乘上一个常数。

对于 $p_i$，容易将其差分成 $[1,i-1]$ 和 $[1,l-1]$ 两部分贡献之差。对于 $[1,i-1]$ 的部分，又可以表示成 $[1,bl-1]$ 和 $[bl,i-1]$ 两部分贡献的和。

于是记 $P_i$ 表示当前块和前 $i$ 个数的贡献，扫描 $i$，每次考虑这个 $i$ 可以和块中的哪些元素贡献，则需要支持单点修改区间查询。使用 $\mathcal{O}(\sqrt n)-\mathcal{O}(1)$ 的分块即可。

对于剩下的贡献，形如块中每个位置到块左端点的这一段前缀。由于块中每一个元素对应的前缀都被整块包含，因此只需要知道所有前缀贡献的和而不需要知道每一个位置的贡献。考虑每个位置会贡献给哪些前缀，于是可以从块左端点扫描，每次先把自己删除，再查询。

其实这里只有 $\mathcal{O}(n)$ 次查询和修改，可以提前 BIT 预处理。

至于散块，一共只有 $\mathcal{O}(m\sqrt n)$ 次查询单点的贡献。考虑暴力累加。将单点的贡献差分为 $[1,i-1]$ 和 $[1,l-1]$，将整个散块挂在 $l-1$ 上，然后扫描线。这样对于一个位置 $k$ 上的所有询问，其散块贡献的 $[1,l-1]$ 这部分就可以在扫到 $k$ 时依次查询累加。至于 $[1,i-1]$ 的贡献，已经在莫二离的时候预处理好了，顺带加上即可。

认为 $n,m$ 同阶，时间复杂度 $\mathcal{O}(n\sqrt n)$，空间复杂度 $\mathcal{O}(n)$。

代码不算很好写。


```cpp
#include <bits/stdc++.h>
//#define int long long
#define ll long long
using namespace std; const int N = 100005;
int n, a[N], c[N], b[N], q, tot, cq, B;
ll pre[N], pre2[N], p1[N], p2[N], d[N], ans[N], val[N];
int ql[N], qr[N], lft[N];
struct BLK {
	int B, bl[N], br[N], be[N]; ll a[N], t[N];
	void I(int n) {
		B = sqrt(n); for (int i = 1; i <= n; ++i) be[i] = (i - 1) / B + 1;
		for (int i = 1; i <= be[n]; ++i)
			bl[i] = br[i - 1] + 1, br[i] = min(n, i * B);
	}
	void C() { memset(a, 0, sizeof a); memset(t, 0, sizeof t); }
	void S(int l, int r, int v) { for (int i = l; i <= r; ++i) a[i] += v; }
	void U(int l, int r, int v) {
		if (be[l] == be[r]) return S(l, r, v); S(l, br[be[l]], v);
		S(bl[be[r]], r, v); for (int i = be[l] + 1; i < be[r]; ++i) t[i] += v;
	}
	int Q(int x) { return a[x] + t[be[x]]; }
	int Q(int l, int r) { return l > r ? 0 : Q(r) - Q(l - 1); }
} ds, ds2;
struct queries { int l, r, v, id; } Qr[N]; vector<queries> g[N], h[N], G[N];
signed main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0); cin >> n;
	for (int i = 1; i <= n; ++i)
		cin >> a[i] >> c[i], c[i] += c[i - 1], b[i] = a[i];
	stable_sort(b + 1, b + n + 1); tot = unique(b + 1, b + n + 1) - b - 1;
	ds.I(tot); ds2.I(tot);
	for (int i = 1; i <= n; ++i)
		a[i] = lower_bound(b + 1, b + tot + 1, a[i]) - b,
		p1[i] = ds.Q(a[i] + 1, tot), ds.U(a[i], tot, 1), p2[i] = ds.Q(a[i] - 1);
	cin >> q; B = sqrt(n);// B = 1;
	//B = 1;
	//B = 400;
	for (int i = 1, l, d; i <= q; ++i) {
		cin >> l >> d; lft[i] = l;
		int fl = l, fr = n, f = 0, g = 0;
		while (fl <= fr) {
			int m = fl + fr >> 1;
			if (c[m] - c[l - 1] >= d) f = m, fr = m - 1;
			else fl = m + 1;
		}
		if (!f || c[f] - c[l - 1] > d) continue;
		fl = f, fr = n;
		while (fl <= fr) {
			int m = fl + fr >> 1;
			if (c[m] - c[l - 1] <= d) g = m, fl = m + 1;
			else fr = m - 1;
		}
		if (f > l) {
			Qr[++cq] = {l, f - 1, l / B, i};
			val[i] = g - f + 1;
		}
		ql[i] = f; qr[i] = g;
		//cout << f << ' ' << g << '\n';
	}
	stable_sort(Qr + 1, Qr + cq + 1, [&](queries x, queries y) {
		return x.v != y.v ? x.v < y.v : x.v & 1 ? x.r < y.r : x.r > y.r;
	});
	for (int i = 1, l = 1, r = 0; i <= cq; ++i) {
		if (l > Qr[i].l) {
			g[r].emplace_back(queries{Qr[i].l, l - 1, 1, i});
			for (; l > Qr[i].l; --l) d[i] -= p2[l - 1];
		}
		if (r < Qr[i].r) {
			h[l - 1].emplace_back(queries{r + 1, Qr[i].r, -1, i});
			for (; r < Qr[i].r; ++r) d[i] += p1[r + 1];
		}
		if (l < Qr[i].l) {
			g[r].emplace_back(queries{l, Qr[i].l - 1, -1, i});
			for (; l < Qr[i].l; ++l) d[i] += p2[l];
		}
		if (r > Qr[i].r) {
			h[l - 1].emplace_back(queries{Qr[i].r + 1, r, 1, i});
			for (; r > Qr[i].r; --r) d[i] -= p1[r];
		}
	}
	ds.C();
	for (int i = 1; i <= n; ++i) {
		ds.U(a[i], tot, 1);
		for (auto [l, r, v, id] : g[i])
			for (int j = l; j <= r; ++j) d[id] += 1ll * v * ds.Q(a[j] - 1);
		for (auto [l, r, v, id] : h[i])
			for (int j = l; j <= r; ++j) d[id] += 1ll * v * ds.Q(a[j] + 1, tot);
	}
	for (int i = 1; i <= cq; ++i) ans[Qr[i].id] = ans[Qr[i - 1].id] + d[i];
	for (int i = 1; i <= cq; ++i) ans[Qr[i].id] *= val[Qr[i].id];
	ds.C();
	int ccnt = 0;
	for (int i = 1; i <= (n - 1) / B + 1; ++i) {
		int l = (i - 1) * B + 1, r = min(i * B, n);
		for (int j = l; j <= r; ++j) {
			ds.U(a[j], tot, r - j + 1);
			ds2.U(a[j], tot, 1);
		}
		for (int j = 1; j < l; ++j) {
			pre[j] = pre[j - 1] + ds.Q(1, a[j] - 1);
			pre2[j] = pre2[j - 1] + ds2.Q(1, a[j] - 1);
		}
		ll tmp = 0, tmp2 = 0;
		for (int j = l; j <= r; ++j) {
			ds.U(a[j], tot, j - r - 1);
			ds2.U(a[j], tot, -1);
			tmp += ds.Q(1, a[j] - 1);
			tmp2 += ds2.Q(1, a[j] - 1);
		}
		//cout << tmp << '\n';
		for (int j = 1; j <= q; ++j) {
			if (qr[j] < l || ql[j] > r) continue;
			if (!ql[j]) continue;
			if (ql[j] <= l && r <= qr[j]) {
				ans[j] += pre[l - 1] - pre[lft[j] - 1] + tmp;
				ans[j] += 1ll * (pre2[l - 1] - pre2[lft[j] - 1] + tmp2) * (qr[j] - r);
			} else {
				++ccnt;
				int lo = max(l, ql[j]), rr = min(r, qr[j]);
				if (lft[j] == 1) {
					for (int k = lo; k <= rr; ++k) ans[j] += 1ll * p1[k] * (qr[j] - k + 1);
				} else G[lft[j] - 1].emplace_back(queries{lo, rr, -1, j});
			}
		}
	}
	ds.C();
	assert(ccnt <= 10 * N);
	for (int i = 1; i <= n; ++i) {
		ds.U(a[i], tot, 1);
		for (auto [l, r, v, id] : G[i]) {
			for (int j = l; j <= r; ++j) {
				ans[id] += 1ll * (qr[id] - j + 1) * (p1[j] - ds.Q(a[j] + 1, tot));
			}
		}
	}
	for (int i = 1; i <= q; ++i) cout << ans[i] << '\n';
	return 0;
}
/*
6
5 0
1 0
4 0
1 0
1 0
4 0
1
1 1
*/
```
