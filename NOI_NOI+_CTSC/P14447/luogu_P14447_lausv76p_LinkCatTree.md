模拟赛遇到了，写篇题解记录下。

接下来定义攻击力最大的怪兽为 $M$，存在多只可以任意取，可以证明不影响答案。

模拟赛中有一个比较有启发性的 subtask：存在一只怪兽满足 $a_i = \max { a_{ 1 \cdots n } }$ 且 $b_i = \max { b_{ 1 \cdots n} }$。于是我们考虑用 $M$ 去攻击其他怪兽，显然**不能**通过击败 $M$ 来达到更小的方案，只需维护一下 $b_{ 1 \cdots n }$ 即可。

我们把这个想法一般化：

依旧是先用 $M$ 去攻击所有的怪兽，此时无法被击败的怪兽显然**必定**最终存活，设数量为 $cnt$，那么答案一定是 $cnt, cnt + 1$ 中的一个，只需考虑能否通过合理的顺序击败 $M$。

一个比较平凡的情况是必定无法击败的怪兽中存在 $a_i > b_M$，最终击败 $M$，此时答案为 $cnt$。

对于其余情况，我们考虑把击败 $M$ 的方案用一个序列：$p_1, p_2, \cdots, p_k$ 表示，其中 $p_1$ 是必定存活的怪兽之一，$p_k = M$，且对于相邻两项满足 $a_{ p_i } > b_{ p_{ i + 1} }$。于是我们可以用 $M$ 将除了序列中的所有怪物攻击一遍后，倒序执行上述序列除去 $M$。

找这样一个序列还是比较难以维护，考虑继续发掘一些性质。我们发现：**如果合法序列存在**，一定存在一个不含有 $b_i > a_i$ 的怪兽的序列。考虑删去这个怪兽序列依然成立即可证明。于是我们将所有 $b_i \leq a_i$ 的怪兽取出来，我们发现序列中相邻两个怪兽相当于 $[ b_i, a_i ] \cap [ b_{ i + 1 }, a_{ i + 1 } ] \neq \emptyset$，存在合法序列即为 $[ max \{ a_{ i \in S } \}, a_M ]$ 包含于所有区间的**并**。

维护这样的并是否存在可以通过维护离散化后每个区间**被覆盖次数**完成。注意不可以直接将离散化后区间内的所有点覆盖次数增加 $1$ 再维护区间最小值，这样会存在反例；于此笔者解决方案为：令离散化后序列 $p_{ 1 \cdots n }$ 在权值线段树上对应的区间 $[l,r]$ 维护的是 $[ p_l, p_r )$ 的**被覆盖次数**，再单独维护区间右端点退化成的“点”区间。

查询答案时需要仔细实现。

以上，总时间复杂度 $\mathcal { O } ( ( n + q ) \log n )$。可以参考以下代码实现，常数不小（汗颜）：

```cpp
%:include <bits/stdc++.h>
using namespace std;

constexpr int N = 4e5 + 5;
constexpr int V = N << 2;
int n, q, a [N], b [N];
int pos [N], na [N], nb [N];
int m, buc [V];

/* 维护攻击值最大的怪兽 */
using Pii = pair <int, int>;
multiset <Pii, greater <Pii>> mobs;

/* 线段树维护区间并 */
namespace sgt1 {
	# define mn first
	# define tag second
	# define lc (p << 1)
	# define rc (p << 1 | 1)
	using Node = pair <int, int>;
	constexpr int Z = V << 2;
	Node tr [Z];

	il void push_tag (int p, int v) { tr [p].tag += v, tr [p].mn += v; }
	il void shift (int p) {
		if (!tr [p].tag) return ;
		push_tag (lc, tr [p].tag), push_tag (rc, tr [p].tag), tr [p].tag = 0;
	}
	void ins (int p, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) { push_tag (p, 1); return ; }
		int mid = l + r >> 1; shift (p);
		if (ql <= mid) ins (lc, l, mid, ql, qr);
		if (qr > mid) ins (rc, mid + 1, r, ql, qr);
		tr [p].mn = min (tr [lc].mn, tr [rc].mn);
	}
	void pop (int p, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) { push_tag (p, -1); return ; }
		int mid = l + r >> 1; shift (p);
		if (ql <= mid) pop (lc, l, mid, ql, qr);
		if (qr > mid) pop (rc, mid + 1, r, ql, qr);
		tr [p].mn = min (tr [lc].mn, tr [rc].mn);
	}
	int cal (int p, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) return tr [p].mn;
		int mid = l + r >> 1; shift (p);
		if (qr <= mid) return cal (lc, l, mid, ql, qr);
		if (ql > mid) return cal (rc, mid + 1, r, ql, qr);
		return min (cal (lc, l, mid, ql, qr), cal (rc, mid + 1, r, ql, qr));
	}

	# undef mn
	# undef tag
	# undef lc
	# undef rc
}

/* 线段树维护永远无法击败的怪兽中攻击力的最大值 */
namespace sgt2 {
	# define mx first
	# define cnt second
	# define lc (p << 1)
	# define rc (p << 1 | 1)
	using Node = pair <int, int>;
	constexpr int Z = V << 2;
	Node tr [Z]; multiset <int, greater <int>> ms [V];

	void ins (int p, int l, int r, int pos, int x) {
		if (l == r) {
			++tr [p].cnt, ms [l].emplace (x);
			if (x > tr [p].mx) tr [p].mx = x;
			return ;
		}
		int mid = l + r >> 1;
		if (pos <= mid) ins (lc, l, mid, pos, x);
		else ins (rc, mid + 1, r, pos, x);
		tr [p].mx = max (tr [lc].mx, tr [rc].mx);
		tr [p].cnt = tr [lc].cnt + tr [rc].cnt;
	}
	void pop (int p, int l, int r, int pos, int x) {
		if (l == r) {
			--tr [p].cnt, ms [l].erase (ms [l].find (x));
			if (x == tr [p].mx) tr [p].mx = ms [l].size () ? *ms [l].begin () : 0;
			return ;
		}
		int mid = l + r >> 1;
		if (pos <= mid) pop (lc, l, mid, pos, x);
		else pop (rc, mid + 1, r, pos, x);
		tr [p].mx = max (tr [lc].mx, tr [rc].mx);
		tr [p].cnt = tr [lc].cnt + tr [rc].cnt;
	}
	il Node operator + (const Node& x, const Node& y) {
		return { max (x.mx, y.mx), x.cnt + y.cnt };
	}
	Node qry (int p, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) return tr [p];
		int mid = l + r >> 1;
		if (qr <= mid) return qry (lc, l, mid, ql, qr);
		if (ql > mid) return qry (rc, mid + 1, r, ql, qr);
		return qry (lc, l, mid, ql, qr) + qry (rc, mid + 1, r, ql, qr);
	}

	# undef mx
	# undef cnt
	# undef lc
	# undef rc
}

/* 维护区间退化成点的情况 */
int res [V];

void solve () {
	auto [att, loc] = *mobs.begin ();
	if (att == m) { cout << "1\n"; return ; }
	auto [k, cnt] = sgt2 :: qry (1, 1, m, att + 1, m);
	/* 最高攻击力的怪兽 A 不可能被击败 */
	if (att < b [loc]) { cout << cnt << '\n'; return ; }
	/* 不可被击败的怪兽中存在击败 A 的方案 */
	if (k >= b [loc]) { cout << cnt << '\n'; return ; }
	/* 最高攻击力的怪兽可击败其他所有怪兽 */
	if (!cnt) { cout << "1\n"; return ; }
	/* 此时查询的区间退化成点 */
	if (k == att) {
		int tmp = max (res [k], sgt1 :: cal (1, 1, m, k, k));
		cout << (cnt + (tmp == 0)) << '\n'; return ;
	}
	int tmp = sgt1 :: cal (1, 1, m, k, att - 1);
	cout << (cnt + (tmp == 0)) << '\n';
}

int main ( /* QAQ */ ) {
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		cin >> a [i] >> b [i];
		buc [++m] = a [i], buc [++m] = b [i];
	}
	for (int i = 1; i <= q; i++) {
		cin >> pos [i] >> na [i] >> nb [i];
		buc [++m] = na [i], buc [++m] = nb [i];
	}

	/* 离散化 */
	sort (buc + 1, buc + 1 + m);
	m = unique (buc + 1, buc + 1 + m) - (buc + 1);
	for (int i = 1; i <= n; i++) {
		a [i] = lower_bound (buc + 1, buc + 1 + m, a [i]) - buc;
		b [i] = lower_bound (buc + 1, buc + 1 + m, b [i]) - buc;
	}
	for (int i = 1; i <= q; i++) {
		na [i] = lower_bound (buc + 1, buc + 1 + m, na [i]) - buc;
		nb [i] = lower_bound (buc + 1, buc + 1 + m, nb [i]) - buc;
	}

	for (int i = 1; i <= n; i++) mobs.emplace (a [i], i);
	for (int i = 1; i <= n; i++) if (b [i] < a [i]) sgt1 :: ins (1, 1, m, b [i], a [i] - 1);
	for (int i = 1; i <= n; i++) if (b [i] <= a [i]) ++res [a [i]];
	for (int i = 1; i <= n; i++) sgt2 :: ins (1, 1, m, b [i], a [i]);

	solve ();
	for (int i = 1; i <= q; i++) {
		int p = pos [i], x = na [i], y = nb [i];
		mobs.erase (mobs.find ({ a [p], p }));
		if (b [p] < a [p]) sgt1 :: pop (1, 1, m, b [p], a [p] - 1);
		if (b [p] <= a [p]) --res [a [p]];
		sgt2 :: pop (1, 1, m, b [p], a [p]);
		a [p] = x, b [p] = y, mobs.emplace (a [p], p);
		if (b [p] < a [p]) sgt1 :: ins (1, 1, m, b [p], a [p] - 1);
		if (b [p] <= a [p]) ++res [a [p]];
		sgt2 :: ins (1, 1, m, b [p], a [p]);
		solve ();
	}

	fprintf (stderr, "%.3lf second (s)\n", 1. * clock () / CLOCKS_PER_SEC);
	return 0;
}
```
