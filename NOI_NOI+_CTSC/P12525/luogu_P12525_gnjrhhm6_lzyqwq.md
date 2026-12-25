我怎么只会根号老哥 /ll。

> - 给出 $[a_1,\dots,a_n]$，$q$ 次询问 $l,r,L,R,p,x$，求：
>
>   $$\sum\limits_{i=l}^r[a_i\in [L,R]\land a_i\bmod p=x]$$
> - $n,q\le 10^5$，$a_i\le 2\times 10^5$。

设值域为 $V$。先讲一下口胡的根号老哥做法。

根号分治，设阈值 $T=\mathcal{O}\left(\sqrt {|V|}\right)$。对于 $p\ge T$ 的询问，只会有 $\mathcal{O}(T)$ 种符合条件的值。此处有 $\mathcal{O}(qT)$ 次查询区间内一个数的出现次数。显然要求单次 $\mathcal{O}(1)$。

我是唐龙所以胡了个可持久化分块。能做，但是我没写过这玩意，感觉常数巨大。问了出题人发现可以先对序列以 $S$ 为块长分块，散块暴力做掉。

现在问题只剩下整块的情况。容易 $\mathcal{O}\left(\dfrac{n^2}{S}\right)$ 维护出 $c_{i,j}$ 表示前 $i$ 个块中 $j$ 的出现次数，就可以 $\mathcal{O}(1)$ 查询某个数在一段整块中的出现次数。

对于 $p<T$ 的询问，对于每个块，考虑维护出所有 $p,x$ 的答案。记 $d_{\text{id},p,x}$ 表示第 $\text{id}$ 个块中模 $p$ 为 $x$ 的元素从小到大构成的序列。显然对于一个 $p$，由于 $a_i$ 模 $p$ 的值是确定的，每个 $a_i$ 只会出现在一个 $d_{\text{id},p,x}$ 中，因此 $d$ 的总大小为 $\mathcal{O}(nT)$。那么有 $\mathcal{O}\left(\dfrac{qn}{S}\right)$ 次查询 $d_{\text{id},p,x}$ 中一段区间内的元素的和。同样要求单次 $\mathcal{O}(1)$，那我只会前缀和。因此考虑对每个 $d_{\text{id},p,x}$ 建立前缀和，这一步是 $\mathcal{O}(nT)$，然后每次查询就拿两个前缀相减是 $\mathcal{O}(1)$。

正当我以为把这题秒了时，我意识到一个严峻的问题。由于 $d_{\text{id},p,x}$ 相当于经过离散化后的部分序列，还需要把查询的值域区间映射到这个离散的序列上。这一步我只会二分。于是原地变成 $\mathcal{O}(\log n)$。

平衡一下，取 $S=\mathcal{O}\left(\sqrt{n\log n}\right)$ 时，时间复杂度为 $\mathcal{O}\left(q\sqrt{n\log n}\right)$，空间复杂度为 $\mathcal{O}\left(n\sqrt{|V|}\right)$。寄！也许大力卡常能过。

我的数据结构水平这辈子就这样了，于是去看官方题解。接下来正片开始。显然正解是单根号，所以从下文起认为 $S=\mathcal{O}(\sqrt n)$。

考虑再以 $T$ 为块长值域分块，那么位于值域散块中的值也只有 $\mathcal{O}(T)$ 个，使用 $p\ge T$ 部分的做法即可。接下来我们要求出所在序列块编号位于一段区间内、所在值域块编号位于一段区间内且模 $p$ 为 $x$ 的元素个数。还是考虑继续开发 $d_{\text{id},p,x}$。但是不考虑对于每个块都开一个了，让 $d_{p,x}$ 表示序列中模 $p$ 为 $x$ 的元素构成的序列，内部元素按照所在块编号大小排序。我们按照 $p,x$ 分类，将所有 $d_{p,x}$ 拼接在一起得到一个长度为 $\mathcal{O}(nT)$ 的数组 $v$。其中对于每个 $p,x$，$d_{p,x}$ 在 $v$ 中都是一段区间内的元素。

我们再将 $v$ 这个序列以 $S$ 为块长分块。那么会有 $\mathcal{O}\left(\sqrt{n|V|}\right)$ 块。下文称之为“操作块”。再维护桶 $b_{\text{id},j}$ 表示前 $\text{id}$ 个操作块中位于第 $j$ 个值域块中的元素个数。这一步是 $\mathcal{O}(|V|\sqrt n)$。那么所在序列块编号的区间在 $v$ 上就是一个区间，且是 $d_{p,x}$ 所在区间的一个子区间。现在相当于查询这个区间内位于所在值域块编号位于一段区间 $[\text{qL},\text{qR}]$ 的元素个数。

对于每个序列块 $\text{id}$，考虑维护出 $P_{\text{id},p,x}$ 表示在 $d_{p,x}$ 所在区间中，最后一个所在值域块编号不超过 $\text{id}$ 的元素位置。这个可以对于每个 $p,x$ 双指针维护，时间 $\mathcal{O}\left(|V|\sqrt n+n\sqrt{|V|}\right)$。那么 $[\text{qL},\text{qR}]$ 在 $v$ 中对应的区间就是 $[P_{\text{qL}-1,p,x},P_{\text{qR},p,x}]$。

对于操作散块同样可以暴力做。对于操作整块，枚举值域块编号，然后拿 $b$ 桶的两个前缀信息差分即可每个值域块 $\mathcal{O}(1)$ 查询。一共是 $\mathcal{O}\left(q\sqrt n+q\sqrt{|V|}\right)$，两项分别对应散块和整块。

那么就做完了，认为 $n,q$ 同阶且 $|V|$ 更大，时空复杂度均为 $\mathcal{O}\left(|V|\sqrt n\right)$。不知道为啥官方题解里面写的是 $\mathcal{O}\left(n\sqrt{|V|}\right)$，你空间都 $\mathcal{O}\left(|V|\sqrt n\right)$ 了时间怎么还更小的。可能是因为“可知最多有 $\mathcal{O}(n)$ 个块”这句话认为 $n,|V|$ 同阶了。

代码里块长定义与文中略有不同。写的比现有的 AC 代码都短。一开始 TLE 了几发以为被卡常，没想到是 `cin` 忘记关同步流了。

空间可能有点卡。要慎开 $\mathcal{O}(n\sqrt n)$ 级别的数组。


```cpp
#include <bits/stdc++.h>
const int S = 512, T = 256, N = 100005, M = 200005, K = 205, B = 405;
using namespace std; int n, o, q, a[N]; vector<int> d[T];
struct BLK1 {
	int c[K][M]; int be(int x) { return (x - 1 >> 9) + 1; }
	int bl(int x) { return (x - 1 << 9) + 1; }
	int br(int x) { return min(n, x << 9); }
	void I() {
		for (int i = 1; i <= be(n); ++i) {
			for (int j = 1; j < M; ++j) c[i][j] = c[i - 1][j];
			for (int j = bl(i); j <= br(i); ++j) ++c[i][a[j]];
		}
	}
	int Q(int l, int r, int x) { return c[r][x] - c[l - 1][x]; }
} b1;
struct BLK2 {
	int be(int x) { return (x - 1 >> 9) + 1; }
	int bl(int x) { return (x - 1 << 9) + 1; }
	int br(int x) { return min(M - 1, x << 9); }
} b2;
struct BLK3 {
	int m, v[N * T], b[B][N >> 1], P[K][T][T], l[T][T], r[T][T];
	int be(int x) { return (x - 1 >> 9) + 1; }
	int bl(int x) { return (x - 1 << 9) + 1; }
	int br(int x) { return min(m, x << 9); }
	void I() {
		for (int i = 1; i < T; ++i) {
			for (int j = 0; j < T; ++j) d[j].clear();
			for (int j = 1; j <= n; ++j) d[a[j] % i].emplace_back(j);
			for (int j = 0; j < T; ++j) {
				l[i][j] = m + 1; for (int u : d[j]) v[++m] = u; r[i][j] = m;
			}
		}
		for (int i = 1; i < T; ++i)
			for (int j = 0; j < i; ++j)
				for (int t = 1, u = l[i][j]; t <= b1.be(n); ++t) {
					while (u <= r[i][j] && b1.be(v[u]) <= t) ++u;
					P[t][i][j] = u - 1; 
				}
		for (int i = 1; i <= be(m); ++i) {
			for (int j = 1; j < B; ++j) b[j][i] = b[j][i - 1];
			for (int j = bl(i); j <= br(i); ++j) ++b[b2.be(a[v[j]])][i];
		}
	}
	int qry(int l, int r, int L, int R) {
		int e = 0;
		if (be(l) == be(r)) {
			for (int i = l; i <= r; ++i)
				e += (L <= b2.be(a[v[i]]) && b2.be(a[v[i]]) <= R);
			return e;
		}
		for (int i = L; i <= R; ++i) e += b[i][be(r) - 1] - b[i][be(l)];
		return e + qry(l, br(be(l)), L, R) + qry(bl(be(r)), r, L, R);
	}
	int Q(int l, int r, int L, int R, int p, int x) {
		return qry(P[l - 1][p][x] + 1, P[r][p][x], L, R);
	}
} b3;
int main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0);
	cin >> n >> o; for (int i = 1; i <= n; ++i) cin >> a[i];
	cin >> q; b1.I(); b3.I();
	for (int l, r, L, R, p, x, la = 0, ql, qr, qL, qR; q--;) {
		cin >> l >> r >> L >> R >> p >> x; la *= o;
		l ^= la; r ^= la; L ^= la; R ^= la; p ^= la; x ^= la; la = 0;
		if (b1.be(l) == b1.be(r)) {
			for (int i = l; i <= r; ++i)
				la += (L <= a[i] && a[i] <= R && a[i] % p == x);
			cout << la << '\n'; continue;
		}
		ql = b1.be(l) + 1; qr = b1.be(r) - 1;
		for (int i = l; i < b1.bl(ql); ++i)
			la += (L <= a[i] && a[i] <= R && a[i] % p == x);
		for (int i = r; i > b1.br(qr); --i)
			la += (L <= a[i] && a[i] <= R && a[i] % p == x);
		if (ql > qr) { cout << la << '\n'; continue; }
		if (p >= T) {
			for (int i = p * (L / p + (L % p > x)) + x; i <= R; i += p)
				la += b1.Q(ql, qr, i);
			cout << la << '\n'; continue;
		}
		if (b2.be(L) == b2.be(R)) {
			for (int i = L; i <= R; ++i) la += (i % p == x) * b1.Q(ql, qr, i);
			cout << la << '\n'; continue;
		}
		qL = b2.be(L) + 1; qR = b2.be(R) - 1;
		for (int i = L; i < b2.bl(qL); ++i)
			la += (i % p == x) * b1.Q(ql, qr, i);
		for (int i = R; i > b2.br(qR); --i)
			la += (i % p == x) * b1.Q(ql, qr, i);
		if (qL > qR) { cout << la << '\n'; continue; }
		la += b3.Q(ql, qr, qL, qR, p, x); cout << la << '\n';
	}
	return 0;
}
```
