设 $d_i=a_i-a_{i-1}$，特别地 $d_l=a_l,d_{r+1}=-a_r$，于是：

- 原操作等价于：选择两个下标 $l \le i < j \le r$，令 $d_i \gets d_i \pm 1$，$d_j \gets d_j \mp 1$。
- 目标状态为 $\forall l \le i \le r+1, d_i \equiv 0 \pmod m$。

注意到如果 $|d_i| \ge 2m$，直接调整不如先模 $m$ 再处理，因此最优时 $d_i$ 只会落在 $\{-m, 0, m\}$ 中，且 $-m$ 与 $m$ 必须成对出现。

如果忽略取模的限制，最小操作次数为 $\dfrac{1}{2} \sum \limits_{i=l}^{r+1} |d_i|$，即每个 $d_i$ 贡献 $|d_i|$。

现在考虑模 $m$ 的影响，相当于我们可以预先将某些 $d_i$ 加上或减去 $m$：

- 若 $d_i < 0$，可预先加上 $m$，此时对答案的额外贡献为 $m + 2d_i$。
- 若 $d_i > 0$，可预先减去 $m$，此时对答案的额外贡献为 $m - 2d_i$。

记这两种决策分别为 $X$ 和 $Y$。由于 $-m$ 和 $m$ 必须成对出现，因此 $X$ 和 $Y$ 的数量也必须相等。将所有 $X$ 决策的贡献值 $x_i$ 和 $Y$ 决策的贡献值 $y_i$ 分别升序排序，并取其前缀和，则总答案为：

$$
\dfrac{1}{2} \left(\sum _{i=l}^r |d_i|+\min_{k} \left(\sum_{i=0}^k x_i+\sum_{i=0}^k y_i\right)\right)
$$

因此我们得到一个 $O(nq \log n)$ 的做法：

```cpp
int solve(int l, int r, int m) {
	vector<int> x, y;
	int sum = 0;
	for (int i = l; i <= r + 1; i++) {
		int d = a[i] - a[i - 1];
		if (i == l) d = a[l];
		if (i == r + 1) d = -a[r];
		if (d < 0) x.emplace_back(m + 2 * d);
		else y.emplace_back(m - 2 * d);
		sum += abs(d);
	}
	sort(x.begin(), x.end()), sort(y.begin(), y.end());
	int xn = x.size(), yn = y.size();
	for (int i = 1; i < xn; i++) x[i] += x[i - 1];
	for (int i = 1; i < yn; i++) y[i] += y[i - 1];
	int res = sum;
	for (int i = 0; i < min(xn, yn); i++) res = min(res, sum + x[i] + y[i]);
	return res / 2;
}
```

对着这段代码优化。

记 $f(k)=\sum \limits_{i=0}^k x_i+\sum \limits_{i=0}^k y_i$，将 $f(k)$ 打表出来可以发现 $f(k)$ 是单谷的，下面证明这一发现。

> 将所有正差分 $d_i$ 记为 $p$，所有负差分 $d_i$ 记为 $q$。
> $$
> \begin{aligned}
> f(k)&=\sum \limits_{i=0}^k x_i+\sum \limits_{i=0}^k y_i\\
> &=\sum \limits_{i=0}^k \left(2m+2(p_i-q_i)\right)\\
> &=2mk+2\sum_{i=0}^k (p_i-q_i)\\
> \Delta f(k) &=2m+2(p_{k+1}-q_{k+1})
> \end{aligned}
> $$
> 由 $p_i$ 单调不降，$q_i$ 单调不升，$p_i-q_i$ 单调不降。则 $\Delta f(k)$ 单调不降，即 $f(k)$ 有凸性。

得到这个结论以后，我们可以直接三分出谷点。瓶颈仅在于求 $x,y$。

注意到 $x_i$ 和 $y_i$ 可由 $d_i$ 直接计算，且 $d_i$ 随下标连续变化，我们可以用两棵可持久化权值线段树来维护所有 $x_i,y_i$ 的值，并支持查询前 $k$ 小的 $x_i,y_i$ 之和。

具体实现时，$d_l$ 和 $d_{r+1}$ 需要单独处理，可以在线段树二分时带一个参数。为了方便编写，代码中的数字取了相反数。

复杂度 $O(q \log n \log V)$。实现细节上，应当注意特判 $l=r$ 和一些边界的处理。

```cpp
const int N = 2e5 + 5, M = 1 << 30;
int n, q, l, r, m, a[N], cx[N], cy[N], pre[N];

struct segtree {
#define ls lson[rt]
#define rs rson[rt]
	int tot, root[N], lson[N << 5], rson[N << 5], cnt[N << 5], sum[N << 5];
	void pushup(int rt) {cnt[rt] = cnt[ls] + cnt[rs], sum[rt] = sum[ls] + sum[rs];}
	int clone(int rt) {
		int u = ++tot;
		lson[u] = ls, rson[u] = rs, cnt[u] = cnt[rt], sum[u] = sum[rt];
		return u;
	}
	int insert(int x, int l, int r, int rt) {
		int p = clone(rt);
		if (l == r) return cnt[p]++, sum[p] += l, p;
		int mid = (l + r) >> 1;
		if (x <= mid) lson[p] = insert(x, l, mid, ls);
		else rson[p] = insert(x, mid + 1, r, rs);
		return pushup(p), p;
	}
	int ask(int k, int x, int l, int r, int u, int v) {
		if (k == 0) return 0;
		if (l == r) return k * l;
		int mid = (l + r) >> 1, num = cnt[rson[u]] - cnt[rson[v]] + (mid < x && x <= r);
		if (num >= k) return ask(k, x, mid + 1, r, rson[u], rson[v]);
		int val = sum[rson[u]] - sum[rson[v]] + (mid < x && x <= r ? x : 0);
		return ask(k - num, x, l, mid, lson[u], lson[v]) + val;
	}
	segtree() : tot(0) {root[0] = 0, lson[0] = rson[0] = cnt[0] = sum[0] = 0;}
	int ask(int l, int r, int k, int x) {return ask(k, x, 0, M, root[r], root[l - 1]);}
	void push(int x) {root[x] = root[x - 1];}
	void push(int x, int v) {root[x] = insert(v, 0, M, root[x - 1]);}
} X, Y;

void _main() {
	cin >> n >> q;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= n + 1; i++) {
		int d = a[i] - a[i - 1];
		pre[i] = pre[i - 1] + abs(d), cx[i] = cx[i - 1], cy[i] = cy[i - 1];
		if (d < 0) X.push(i, -d), Y.push(i), cx[i]++;
		else X.push(i), Y.push(i, d), cy[i]++;
	}
	while (q--) {
		cin >> l >> r >> m;
		if (l == r) {cout << min(a[l], m - a[l]) << '\n'; continue;}
		int sum = pre[r] - pre[l] + a[l] + a[r];
		auto f = [&](int k) -> int {return sum / 2 + m * k - X.ask(l + 1, r, k, a[r]) - Y.ask(l + 1, r, k, a[l]);};
		auto sol = [&](int l, int r) -> int {
			int p = 0;
			while (l <= r) {
				int m1 = l + (r - l) / 3, m2 = r - (r - l) / 3;
				if (f(m1) < f(m2)) r = m2 - 1, p = m1;
				else l = m1 + 1, p = m2;
			} return p;
		};
		int p = sol(0, min(cx[r] - cx[l], cy[r] - cy[l]) + 1);
		cout << min(sum / 2, f(p)) << '\n';
	}
}
```
