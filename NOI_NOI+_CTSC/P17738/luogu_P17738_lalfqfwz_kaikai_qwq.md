### 思路

就是带修 P4587。

考虑不带修怎么做。

假设我们已经可以表示出来 $[1, x]$ 的数，接下来加入了一个数 $a_i$：

- 若 $a_i\le x + 1$，则增加后可以表示 $[1, x + a_i]$ 的数。
- 否则，此时 $x + 1$ 就表示不出来。

这是 $O(nm)$ 的，考虑怎么优化。

我们发现对于当前表示出来的 $[1, x]$，我们加入所有 $\le x$ 都是合法的，那么这时候表示出来的数，就变成了 $x + \sum_{i = l}^r [a_i\le x]a_i$。

否则显然不合法。

然后考虑这个的复杂度，发现这个值域的扩展，类似于斐波那契数列，所以复杂度是 $\log V$ 的。

对于区间 $\le x$ 的数的和，使用主席树维护即可。

然后这道题加上带修，树套树维护即可。

复杂度 $O(n\log^2n\log V)$。

如果你不会树套树，欢迎观看这个废物写的[学习笔记](https://www.luogu.com.cn/article/fq9s2lsb)。

### 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN = 2e5 + 10;
const int N = 2e5;
int n, m;
int a[MAXN], tot;
vector <int> S1, S2;
struct SegmentTree {
	struct node {
		int ls, rs;
		int val;
	} w[MAXN * 150];
	int idx, root[MAXN];
	void pushup(int u) {
		w[u].val = w[w[u].ls].val + w[w[u].rs].val;
	}
	void update(int &u, int l, int r, int p, int x) {
		if (!u) u = ++idx;
		if (l == r) {
			w[u].val += x;
			return;
		}
		int mid = (l + r) >> 1;
		if (p <= mid) update(w[u].ls, l, mid, p, x);
		else update(w[u].rs, mid + 1, r, p, x);
		pushup(u);
	}
	int query(int l, int r, int L, int R) {
		int mid = (l + r) >> 1;
		int v = 0;
		if (l >= L && r <= R) {
			for (auto x : S1) v += w[x].val;
			for (auto x : S2) v -= w[x].val;
			return v;
		}
		vector <int> t1 = S1, t2 = S2;
		if (L <= mid) {
			for (auto &x : t1) x = w[x].ls;
			for (auto &x : t2) x = w[x].ls;
			swap(S1, t1), swap(S2, t2);
			v += query(l, mid, L, R);
			swap(S1, t1), swap(S2, t2);
		}
		if (R > mid) {
			for (auto &x : S1) x = w[x].rs;
			for (auto &x : S2) x = w[x].rs;
			v += query(mid + 1, r, L, R);
		}
		return v;
	}
} tr;
struct FenwickTree {
    int lowbit(int x) { return x & -x;}
    void add(int x, int y, int v) {
        for (int i = x; i <= n; i += lowbit(i)) tr.update(tr.root[i], 1, N, y, v);
    }
    void insert(vector <int> &S, int x) {
        for (int i = x; i; i -= lowbit(i)) S.push_back(tr.root[i]);
    }
} BIT;
struct query {
	char op;
	int x, y, k;
} Q[MAXN];
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= n; i++) BIT.add(i, a[i], a[i]);
	for (int i = 1; i <= m; i++) {
		int op;
		int x, y;
		cin >> op >> x >> y;
		if (op == 1) {
			BIT.add(x, a[x], -a[x]);
			a[x] = y;
			BIT.add(x, a[x], a[x]);
		} else {
			int ans = 1;
			while ("banana") {
				S1.clear(), S2.clear();
				BIT.insert(S1, y);
				BIT.insert(S2, x - 1);
				int res = tr.query(1, N, 1, ans);
				if (res >= ans) ans = res + 1;
				else break;
			}
			cout << ans << '\n';
		}
	}
	return 0;
} 
```
