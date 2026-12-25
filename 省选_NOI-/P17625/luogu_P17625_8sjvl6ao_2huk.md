设 $f(k)$ 表示有多少区间中 $0 \sim k-1$ 都出现过。那么 $\operatorname{mex}=k$ 的区间数量就是 $f(k)-f(k+1)$。将所有出现奇数次的 $\operatorname{mex}$ 异或起来就是答案。现在考虑求 $f$。

从小到大加入所有数。假设目前已经加入了 $0 \sim i-1$。维护 $g_r$ 表示最大 $l$ 使得 $[l,r]$ 中出现了 $0 \sim i-1$ 中的所有数。那么 $f(i) = \sum_r g_r$，即只要左端点 $\le g_r$ 就合法。

$i \to i+1$ 时，需要所有 $=i$ 的数，考虑它会对 $g$ 作怎样的修改。找出 $=i$ 的所有位置，对于两个相邻的位置 $x,y$，对区间 $g_{x} \dots g_{y-1}$ 做 checkmin x。注意到 $g$ 是单调不降的，可以线段树二分出对应区间，然后做区间推平。线段树维护即可，全局和顺便就能维护了。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

#define int long long

const int N = 1e6 + 10;

int n, q, a[N], f[N];
vector<int> pos[N];

struct Tree {
	struct Node {
		int l, r, sum, R, tag;
	}tr[N << 2];
	
	void pushup(int u) {
		tr[u].sum = tr[u << 1].sum + tr[u << 1 | 1].sum;
		tr[u].R = tr[u << 1 | 1].R;
	}
	
	void build(int u, int l, int r) {
		tr[u].l = l, tr[u].r = r, tr[u].tag = -1;
		if (l == r) {
			tr[u].sum = tr[u].R = l;
		} else {
			int mid = l + r >> 1;
			build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
			pushup(u);
		}
	}
	
	void calc(int u, int d) {
		tr[u].tag = d, tr[u].sum = d * (tr[u].r - tr[u].l + 1), tr[u].R = d;
	}
	
	void pushdown(int u) {
		if (~tr[u].tag) calc(u << 1, tr[u].tag), calc(u << 1 | 1, tr[u].tag);
		tr[u].tag = -1;
	}
	
	void modify(int u, int l, int r, int d) {
		// cout << u << '\n';
		if (tr[u].l >= l && tr[u].r <= r) calc(u, d);
		else {
			int mid = tr[u].l + tr[u].r >> 1;
			pushdown(u);
			if (l <= mid) modify(u << 1, l, r, d);
			if (r > mid) modify(u << 1 | 1, l, r, d);
			pushup(u);
		}
	}
	
	int query(int u, int x) {
		if (tr[u].R <= x) return 0;
		if (tr[u].l == tr[u].r) return tr[u].l;
		int t = query(u << 1, x);
		if (t) return t;
		return query(u << 1 | 1, x);
	}
	
	void modify(int l, int r, int x) {
		// [l, r] chkmin x
		int p = query(1, x);
		if (p && p <= r) modify(1, max(p, l), r, x);
	}
}T;

signed main() {
	cin >> n;
	for (int i = 1; i <= n; ++ i ) {
		cin >> a[i];
		pos[a[i]].push_back(i);
	}
	T.build(1, 1, n);
	for (int i = 1; i <= n; ++ i ) {
		pos[i - 1].push_back(n + 1);
		if (pos[i - 1][0] > 1) T.modify(1, pos[i - 1][0] - 1, -1e9);
		for (int j = 1; j < pos[i - 1].size(); ++ j ) {
			int l = pos[i - 1][j - 1], r = pos[i - 1][j];
			T.modify(l, r - 1, l);
		}
		f[i] = T.tr[1].sum;
	}
	int res = 0;
	for (int i = 1; i <= n; ++ i ) {
		if ((f[i] - f[i + 1]) % 2) {
			res ^= i;
		}
	}
	cout << res;
	
	return 0;
}
```
