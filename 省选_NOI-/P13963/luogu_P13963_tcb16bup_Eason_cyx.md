为什么题解区几乎全是清一色 ODT 啊，太困难。

来一篇纯线段树做法。

----

和其他题解一样，拆式子：

$$\displaystyle\sum_{i=1}^{n}\min(f_i,g_i)-a_i=\sum_{i=1}^{n}f_i+\sum_{i=1}^{n}g_i-\sum_{i=1}^{n}\max(f_i,g_i)-\sum_{i=1}^{n}a_i$$

$\max(f_i,g_i)$ 就是全局最大值，因此后面两个求和很容易 $O(1)$ 维护，重点是前面两个。

不难发现 $f_i$，$g_i$ 都是单调的，以 $f_i$ 为例，假设我们当前的操作是 $a_x \gets a_x + v$，那么我们找到最大的下标 $i$ 使得 $a_x + v \ge f_i$ 成立，那么可以发现 $[x,i]$ 这一段的 $f_i$ 都应该变成 $a_x + v$；$g_i$ 同理。

观察以上过程，我们只需要维护一棵支持区间求和，区间最值，区间推平的线段树即可。找下标的过程可以用线段树二分，时间复杂度 $O((n+q)\log n)$，可以通过。

码风应该比较能看。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 1e5 + 5;
int a[N], f[N], g[N];
struct seg {
	int tree[4 * N], mx[4 * N], mn[4 * N], tag[4 * N];
	void init(int n) {
		for(int i = 1;i <= 4 * n + 1;i++)
			mx[i] = 0, mn[i] = 0, tree[i] = 0, tag[i] = 0;
	} void pushup(int x) { 
		tree[x] = tree[x*2] + tree[x*2+1]; 
		mx[x] = max(mx[x*2], mx[x*2+1]);
		mn[x] = min(mn[x*2], mn[x*2+1]);
	} void pushdown(int x, int l, int r) {
		int mid = (l + r) >> 1;
		if(tag[x]) {
			mx[x*2] = tag[x]; mx[x*2+1] = tag[x];
			mn[x*2] = tag[x]; mn[x*2+1] = tag[x];
			tree[x*2] = (mid-l+1) * tag[x];
			tree[x*2+1] = (r-mid) * tag[x];
			tag[x*2] = tag[x]; tag[x*2+1] = tag[x]; tag[x] = 0;
		}
	} void update(int x, int l, int r, int L, int R, int y) {
		if(l > R || r < L) return ;
		if(L <= l && r <= R)
			return tree[x] = (r-l+1) * y, tag[x] = y, 
				   mx[x] = y, mn[x] = y, void();
		int mid = (l + r) >> 1; pushdown(x, l, r);
		update(x*2, l, mid, L, R, y);
		update(x*2+1, mid+1, r, L, R, y);
		pushup(x);
	} int query2(int x, int l, int r, int k) {
		if(l == r) return l;
		int mid = (l + r) >> 1; pushdown(x, l, r);
		if(mx[x*2] > k) return query2(x*2, l, mid, k);
		else if(mn[x*2+1] <= k) return query2(x*2+1, mid+1, r, k);
		else return query2(x*2, l, mid, k);
	} int query3(int x, int l, int r, int k) {
		if(l == r) return l;
		int mid = (l + r) >> 1; pushdown(x, l, r);
		if(mx[x*2+1] > k) return query3(x*2+1, mid+1, r, k);
		else if(mn[x*2] <= k) return query3(x*2, l, mid, k);
		else return query3(x*2+1, mid+1, r, k);
	} 
} tr, tr2, tr3; 
signed main() {
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	int T; cin >> T; for(int tt = 1;tt <= T;tt++) {
		int n, q, sum = 0, mx_ = 0; cin >> n;
		tr.init(n); tr2.init(n); tr3.init(n); g[n+1] = f[0] = 0;
		for(int i = 1;i <= n;i++) cin >> a[i], mx_ = max(mx_, a[i]), sum += a[i];
		for(int i = 1;i <= n;i++) f[i] = max(f[i-1], a[i]);
		for(int i = n;i >= 1;i--) g[i] = max(g[i+1], a[i]);
		for(int i = 1;i <= n;i++)
			tr2.update(1, 1, n, i, i, f[i]),
			tr3.update(1, 1, n, i, i, g[i]);
		cin >> q;
		while(q--) { int x, v, pos; cin >> x >> v;
			a[x] += v; mx_ = max(mx_, a[x]); sum += v;
			pos = tr2.query2(1, 1, n, a[x]);
			if(x <= pos) tr2.update(1, 1, n, x, pos, a[x]); 
			pos = tr3.query3(1, 1, n, a[x]);
			if(pos <= x) tr3.update(1, 1, n, pos, x, a[x]);
			cout << tr2.tree[1] + tr3.tree[1] - n * mx_ - sum << "\n";
		} 
	}

	return 0;
}
```
