朋友推荐的一道题，其实老早就挂做题计划了，但是一不小心拖了好久，赶紧先写掉，不然真忘了。

题面似乎已经很清晰了，就不过多赘述了。

出题人很贴心的把“**奇数**”“**偶数**”等词加重，很难不让人想到令 $a_i=2k_i+1$。

代回询问 $2$ 的式子：
$$
\prod\limits_{i=l}^{r} a_i=\prod\limits_{i=l}^{r}(2k_i+1)=\sum\limits_{i=0}^{r-l+1}(2^i \cdot \sum\limits_{S,|S|=i}\prod\limits_{j \in S}k_j)
\\
\equiv\sum\limits_{i=0}^{\max\{r-l+1,19\}}(2^i \cdot \sum\limits_{S,|S|=i}\prod\limits_{j \in S}k_j) \pmod{2^{20}}
$$

式子可能会有点繁琐，您大可以自己在草稿纸上推一下就一目了然了，由于答案对 $2^{20}$ 取模，我们只需计算 $i \le 19$ 的情况即可。

不妨设 $f_i=\sum\limits_{S,|S|=i}\prod\limits_{j \in S}k_j$。

由于操作时区间改和区间查，同时题目标题是“线段树”，那么很自然地想到本题正解是线段树。

查询与合并（暴力做即可）实现并不难，下面考虑修改（也可理解为 `pushdown`），也就是求 $f_i'=\sum\limits_{S,|S|=i}\prod\limits_{j \in S}(k_j+d)$。

这个东西看起来可能会比较难搞，实际上解决的方式也是非常暴力，直接把式子乘开来，你就会发现大部分东西都能用先前的 $f$ 表示。

具体地：
$$
f_i'=\sum\limits_{S,|S|=i}\prod\limits_{j \in S}(k_j+d)=\sum_{j=0}^i(\binom{r-l+1-j}{i-j} x^{i-j}  \cdot f_j)
$$

然后就好了。

复杂度为 $O(n\log n)$，带个 $400$ 倍的常数。
### Code
看别的题解说好像会有点卡常，但其实如果你位运算写的好的话其实跑得蛮快的。

可能算是一个 trick 吧，取模是一个挺慢的运算，而对于 $\bmod 2^k$，可以直接对 $2^{k+1}-1$ 做与运算。

我的线段树部分可能写的比较臃肿，看看就行。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ui unsigned int
const int maxn = 2e5 + 10, B = 20;
const ui mod = (1u << 20) - 1;
int n, q;
ui a[maxn], C[maxn][21];
namespace SegTree {
	struct Node {
		ui f[20], tag, len;
	} tr[maxn * 4];
	struct Tree {
		inline void merge(Node &res, const Node &L, const Node &R) {
			memset(res.f, 0, sizeof res.f);
			for (int i = 0; i < B; i++) {
				if (L.f[i] == 0) continue;
				for (int j = 0; i + j < B; j++) res.f[i + j] += L.f[i] * R.f[j];
			}
		}
		inline void apply_tag(Node &u, ui d) {
			if (d == 0) return;
			ui new_f[20] = {};
			ui P[20];
			P[0] = 1;
			for (int i = 1; i < B; i++) P[i] = P[i - 1] * d;
			for (int i = 0; i < B; i++) {
				if (u.f[i] == 0) continue;
				ui fi = u.f[i];
				for (int j = i; j < B; j++) {
					ui tmp = fi * P[j - i];
					tmp *= C[u.len - i][j - i];
					new_f[j] += tmp;
				}
			}
			memcpy(u.f, new_f, sizeof u.f);
			u.tag += d;
		}
		inline void pushup(int p) {
			merge(tr[p], tr[p << 1], tr[p << 1 | 1]);
		}
		inline void pushdown(int p) {
			if (!tr[p].tag) return;
			apply_tag(tr[p << 1], tr[p].tag);
			apply_tag(tr[p << 1 | 1], tr[p].tag);
			tr[p].tag = 0;
		}
		inline void build(int p, int l, int r) {
			tr[p].len = r - l + 1;
			tr[p].tag = 0;
			if (l == r) {
				memset(tr[p].f, 0, sizeof tr[p].f);
				tr[p].f[0] = 1;
				tr[p].f[1] = (a[l] - 1) / 2;
				return;
			}
			int mid = (l + r) >> 1;
			build(p << 1, l, mid);
			build(p << 1 | 1, mid + 1, r);
			pushup(p);
		}
		inline void modify(int p, int l, int r, int ql, int qr, ui d) {
			if (ql <= l && r <= qr) {
				apply_tag(tr[p], d);
				return;
			}
			pushdown(p);
			int mid = (l + r) >> 1;
			if (ql <= mid) modify(p << 1, l, mid, ql, qr, d);
			if (qr > mid) modify(p << 1 | 1, mid + 1, r, ql, qr, d);
			pushup(p);
		}
		inline Node query(int p, int l, int r, int ql, int qr) {
			if (ql <= l && r <= qr) return tr[p];
			pushdown(p);
			int mid = (l + r) >> 1;
			if (qr <= mid) return query(p << 1, l, mid, ql, qr);
			else if (ql > mid) return query(p << 1 | 1, mid + 1, r, ql, qr);
			else {
				Node L = query(p << 1, l, mid, ql, qr), R = query(p << 1 | 1, mid + 1, r, ql, qr);
				Node res;
				merge(res, L, R);
				return res;
			}
		}
	};
}
using namespace SegTree;
Tree T;
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	for (int i = 0; i < maxn; i++) {
		C[i][0] = 1;
		if (i == 0) continue;
		for (int k = 1; k <= 20; k++) C[i][k] = C[i - 1][k] + C[i - 1][k - 1];
	}
	cin >> n >> q;
	for (int i = 1; i <= n; i++) cin >> a[i];
	T.build(1, 1, n);
	while (q--) {
		int op, l, r;
		ui x;
		cin >> op >> l >> r;
		if (op == 1) {
			cin >> x;
			ui d = x / 2;
			T.modify(1, 1, n, l, r, d);
		} else {
			Node res = T.query(1, 1, n, l, r);
			ui ans = 0;
			for (int i = 0; i < B; i++) ans = (ans + (res.f[i] << i)) & mod;
			cout << ans << "\n";
		}
	}
	return 0;
}
```
