看见这种填水的题，就直接思考兔队线段树了。

直接看查询，我们知道其实它就是在求一个子区间，随便选一个最大值，从它这里劈开。查询 $5$ 是求最大值前面的部分前缀最大值的和加上最大值后面的部分后缀最大值的和，查询 $4$ 在求前一段中某个数等于前缀最大值的个数加上后一段某个数等于后缀最大值的个数。

如果没有修改，这两个都是可以直接套上单侧递归线段树直接求解的。

然后这里有区间加，区间覆盖，单点改。

我们发现区间加不会影响区间内的贡献，区间覆盖可以直接算答案，单点改被区间加包含了。所以直接再套上懒标记即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e5 + 5;

int sum[N];
struct sgt_pre_max {
	int pre[N];
	struct node {
		int l, r;
		int ans, cnt, maxn, sum;
		int tag1, tag2, pos;
	} tree[N << 2];
	#define lc (k * 2)
	#define rc (k * 2 + 1)
	#define mid (tree[k].l + tree[k].r >> 1)
	void add_tag(int k, int v) { 
		tree[k].tag1 += v; 
		tree[k].sum += v * (tree[k].r - tree[k].l + 1); 
		tree[k].maxn += v; tree[k].ans += (tree[k].r - tree[k].l + 1) * v; 
	}
	void cov_tag(int k, int v) {
		tree[k].tag1 = 0; tree[k].sum = tree[k].ans = v * (tree[k].r - tree[k].l + 1);
		tree[k].tag2 = v; tree[k].maxn = v; tree[k].cnt = (tree[k].r - tree[k].l + 1); tree[k].pos = tree[k].l;
	}
	void pushdown(int k) {
		if(~tree[k].tag2) cov_tag(lc, tree[k].tag2), cov_tag(rc, tree[k].tag2), tree[k].tag2 = -1;
		add_tag(lc, tree[k].tag1), add_tag(rc, tree[k].tag1); tree[k].tag1 = 0; 
	}
	int pushup1(int k, int cmp) {
		if(tree[k].l == tree[k].r) return max(tree[k].maxn, cmp);
		pushdown(k);
		if(cmp > tree[lc].maxn) return (mid - tree[k].l + 1) * cmp + pushup1(rc, cmp);
		else return tree[k].ans - tree[lc].ans + pushup1(lc, cmp);
	}
	int pushup2(int k, int cmp) {
		if(tree[k].l == tree[k].r) return tree[k].maxn >= cmp;
		pushdown(k);
		if(tree[lc].maxn >= cmp) return pushup2(lc, cmp) + tree[k].cnt - tree[lc].cnt;
		else return pushup2(rc, cmp);
	}
	void pushup(int k) {
		tree[k].maxn = max(tree[lc].maxn, tree[rc].maxn);
		tree[k].sum = tree[lc].sum + tree[rc].sum;
		tree[k].ans = tree[lc].ans + pushup1(rc, tree[lc].maxn);
		tree[k].cnt = tree[lc].cnt + pushup2(rc, tree[lc].maxn);
		if(tree[k].maxn == tree[lc].maxn) tree[k].pos = tree[lc].pos;
		else tree[k].pos = tree[rc].pos;
	}
	void build(int k, int l, int r) {
		tree[k].l = l, tree[k].r = r; tree[k].tag1 = 0, tree[k].tag2 = -1;
		if(l == r) { tree[k].maxn = tree[k].sum = tree[k].ans = pre[l]; tree[k].cnt = 1; tree[k].pos = l; return; }
		build(lc, l, mid), build(rc, mid + 1, r);
		pushup(k);
	}
	void modify(int k, int x, int v) {
		if(tree[k].l == tree[k].r) {
			tree[k].maxn = tree[k].ans = tree[k].sum = v;
			tree[k].cnt = 1; tree[k].pos = x; tree[k].tag1 = 0, tree[k].tag2 = -1;
			return;
		}
		pushdown(k);
		if(x <= mid) modify(lc, x, v);
		else modify(rc, x, v);
		pushup(k);
	}
	void mod_add(int k, int l, int r, int v) {
		if(tree[k].l >= l && tree[k].r <= r) { add_tag(k, v); return; }
		pushdown(k);
		if(r <= mid) mod_add(lc, l, r, v);
		else if(l > mid) mod_add(rc, l, r, v);
		else mod_add(lc, l, mid, v), mod_add(rc, mid + 1, r, v);
		pushup(k);
	}
	void mod_cov(int k, int l, int r, int v) {
		if(tree[k].l >= l && tree[k].r <= r) { cov_tag(k, v); return; }
		pushdown(k);
		if(r <= mid) mod_cov(lc, l, r, v);
		else if(l > mid) mod_cov(rc, l, r, v);
		else mod_cov(lc, l, mid, v), mod_cov(rc, mid + 1, r, v);
		pushup(k);
	}
	int query1(int k, int l, int r, int &cmp) {
		if(l > r) return 0;
		if(tree[k].l >= l && tree[k].r <= r) {
			int res = pushup1(k, cmp); cmp = max(cmp, tree[k].maxn);
			return res;
		} pushdown(k);
		if(r <= mid) return query1(lc, l, r, cmp);
		else if(l > mid) return query1(rc, l, r, cmp);
		else return query1(lc, l, mid, cmp) + query1(rc, mid + 1, r, cmp);
	}
	int query2(int k, int l, int r, int &cmp) {
		if(l > r) return 0;
		if(tree[k].l >= l && tree[k].r <= r) {
			int res = pushup2(k, cmp); cmp = max(cmp, tree[k].maxn);
			return res;
		} pushdown(k);
		if(r <= mid) return query2(lc, l, r, cmp);
		else if(l > mid) return query2(rc, l, r, cmp);
		else return query2(lc, l, mid, cmp) + query2(rc, mid + 1, r, cmp);
	}
	pair<int, int> query_pos(int k, int l, int r) {
		if(tree[k].l >= l && tree[k].r <= r) return {tree[k].maxn, tree[k].pos};
		pushdown(k);
		if(r <= mid) return query_pos(lc, l, r);
		else if(l > mid) return query_pos(rc, l, r);
		else return max(query_pos(lc, l, mid), query_pos(rc, mid + 1, r));
	}
	int query_sum(int k, int l, int r) {
		if(tree[k].l >= l && tree[k].r <= r) return tree[k].sum;
		pushdown(k);
		if(r <= mid) return query_sum(lc, l, r);
		else if(l > mid) return query_sum(rc, l, r);
		else return query_sum(lc, l, mid) + query_sum(rc, mid + 1, r);
	}
	#undef lc
	#undef rc
	#undef mid
} t1, t2;

void solve() {
	int n, q; cin >> n >> q;
	vector<int> a(n + 1);
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i <= n; i++)
		t1.pre[i] = a[i], t2.pre[i] = a[n - i + 1];
	t1.build(1, 1, n), t2.build(1, 1, n);
	for(int i = 1; i <= q; i++) {
		int op; cin >> op;
		if(op == 1) {
			int x, y; cin >> x >> y;
			t1.modify(1, x, y), t2.modify(1, n - x + 1, y);
		} else if(op == 2) {
			int l, r, x; cin >> l >> r >> x;
			t1.mod_cov(1, l, r, x); t2.mod_cov(1, n - r + 1, n - l + 1, x);
		} else if(op == 3) {
			int l, r, x; cin >> l >> r >> x;
			t1.mod_add(1, l, r, x); t2.mod_add(1, n - r + 1, n - l + 1, x);
		} else if(op == 4) {
			int l, r; cin >> l >> r;
			int pos = t1.query_pos(1, l, r).second;
			int cmp1 = 0, cmp2 = 0;
			cout << t1.query2(1, l, pos, cmp1) + t2.query2(1, n - r + 1, n - pos + 1, cmp2) - 1 << '\n';
		} else {
			int l, r; cin >> l >> r;
			auto [maxn, pos] = t1.query_pos(1, l, r);
			int cmp1 = 0, cmp2 = 0;
			cout << t1.query1(1, l, pos, cmp1) + t2.query1(1, n - r + 1, n - pos + 1, cmp2) - maxn - t1.query_sum(1, l, r) << '\n';
		}
	}
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen("water.in", "r", stdin);
	//   freopen("water.out", "w", stdout);
	// #endif
	int t = 1;
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
