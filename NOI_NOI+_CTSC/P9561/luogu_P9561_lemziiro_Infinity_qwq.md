为什么我不会做？为什么我不会做？

首先这个 dp 是显然的，因为 $n \le 10^5$，所以 dp 状态应该是一维，我们设 $dp_i$ 表示当前选择第 $i$ 个线段的方案数。考虑到每个线段的计算取决于异色线段的最大的右端点，所以我们还需要去记录掉两个颜色的子集数量。那为了计算方便也需要按右端点排序掉对吧。

对于排好序的两条线段 $A$ 和 $B$，它们不重叠的条件是 $r_A < l_B$。我们按顺序考虑第 $k$ 条线段时，同色的不用管，异色的只要去查找最后合法的异色线段，设为 $p$，使用二分，这一步时间复杂度 $O(n \log n)$。对于所有满足条件的异色线段 $j$，当 $k$ 接在了同色后，无论如何都是合法的，对于异色，只要满足就可以随意选。

具体来说，不妨设当前第 $k$ 条线段为红色：

首先是计算 $dp_k$。由于红线段之间相交完全无限制，只要历史方案中最后一条蓝线段 $j$ 落在合法区间 $[0, p]$ 内，线段 $k$ 就可以无脑接在后面，因此以 $k$ 结尾的总方案数 $dp_k$ 就是区间 $[0, p]$ 内所有历史方案数的总和（即区间求和）。

其次是更新历史状态。对于区间 $[0, p]$ 内的任意合法状态 $j$，它面对当前的红线段 $k$ 都有“选”或“不选”两种决策。关键在于：即便把红线段 $k$ 选进来，该方案中“最后一条蓝线段是 $j$”这一事实也丝毫不会改变！选与不选互不干扰且都合法，所以区间 $[0, p]$ 内的方案数是整体乘 $2$ 的。

最后，把刚算出来的 $dp_k$ 作为“最后一条红线段是 $k$”的新状态单点插入红色集合，供未来的蓝线段查询即可。

直接做是 $O(n^2)$ 的，单点查询和区间乘用线段树解决，复杂度为 $O(n \log n)$。

::::success[AC code]
```cpp line-numbers
#define int ll
const int N = 1e5 + 5, mod = 998244353;
int T, n;
struct L{
	int l, r, c;
}a[N];
struct node{
	int l, r, sum, lazy;
}tr[2][N << 2];

void pushup(int c, int u){
	tr[c][u].sum = (tr[c][u << 1].sum + tr[c][u << 1 | 1].sum) % mod;
}
void pushdown(int c, int u){
	if(tr[c][u].lazy != 1){
		int lz = tr[c][u].lazy;
		tr[c][u << 1].sum = (tr[c][u << 1].sum * lz) % mod;
		tr[c][u << 1 | 1].sum = (tr[c][u << 1 | 1].sum * lz) % mod;
		tr[c][u << 1].lazy = (tr[c][u << 1].lazy * lz) % mod;
		tr[c][u << 1 | 1].lazy = (tr[c][u << 1 | 1].lazy * lz) % mod;
		tr[c][u].lazy = 1;
	}
}
void build(int c, int u, int l, int r){
	tr[c][u].l = l, tr[c][u].r = r;
	tr[c][u].sum = 0, tr[c][u].lazy = 1;
	if(l == r) return;
	int mid = (l + r) >> 1;
	build(c, u << 1, l, mid);
	build(c, u << 1 | 1, mid + 1, r);
}
void insert(int c, int u, int p, int val){
	if(tr[c][u].l == tr[c][u].r){
		tr[c][u].sum = val % mod;
		tr[c][u].lazy = 1;
		return;
	}
	pushdown(c, u);
	int mid = (tr[c][u].l + tr[c][u].r) >> 1;
	if(p <= mid) insert(c, u << 1, p, val);
	else insert(c, u << 1 | 1, p, val);
	pushup(c, u);
}
void modify(int c, int u, int l, int r){
	if(tr[c][u].l >= l && tr[c][u].r <= r){
		tr[c][u].sum = (tr[c][u].sum << 1) % mod;
		tr[c][u].lazy = (tr[c][u].lazy << 1) % mod;
		return;
	}
	pushdown(c, u);
	int mid = (tr[c][u].l + tr[c][u].r) >> 1;
	if(l <= mid) modify(c, u << 1, l, r);
	if(r > mid) modify(c, u << 1 | 1, l, r);
	pushup(c, u);
}
int ask(int c, int u, int l, int r){
	if(tr[c][u].l >= l && tr[c][u].r <= r)
		return tr[c][u].sum;
	pushdown(c, u);
	int mid = (tr[c][u].l + tr[c][u].r) >> 1, sum = 0;
	if(l <= mid) sum = (sum + ask(c, u << 1, l, r)) % mod;
	if(r > mid) sum = (sum + ask(c, u << 1 | 1, l, r)) % mod;
	return sum;
}

void solve(){
	n = read();
	for(int i = 1; i <= n; i++)
		a[i].l = read(), a[i].r = read(), a[i].c = read();
	sort(a + 1, a + n + 1, [](L x, L y){return x.r < y.r;});
	a[0].r = 0;
	build(1, 1, 0, n);
	build(0, 1, 0, n);
	insert(0, 1, 0, 1);
	insert(1, 1, 0, 1);
	int ans = 1;
	for(int k = 1; k <= n; k++){
		int c = a[k].c, op = c ^ 1;
		int l = 0, r = k - 1, p = 0;
		while(l <= r){
			int mid = (l + r) >> 1;
			if(a[mid].r < a[k].l)
				p = mid, l = mid + 1;
			else r = mid - 1;
		}
		int w = ask(op, 1, 0, p);
		modify(op, 1, 0, p);
		insert(c, 1, k, w);
		ans = (ans + w) % mod;
	}
	cout << ans << endl;
}

signed main(){
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
//	code by Infinity_qwq
	T = read();
	while(T--)
		solve();
	return 0;
}

```
::::
