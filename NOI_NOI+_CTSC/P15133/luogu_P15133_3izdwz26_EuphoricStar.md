[P7922 [Kubic] Pyramid](https://www.luogu.com.cn/problem/P7922) $m = 1$ 的子问题。

首先注意到询问可差分，于是只用算 $\sum\limits_{i = 1}^r \min\limits_{j = i}^{i + k - 1} a_{j}$。

考虑经典转 $01$，枚举一个 $t$，将 $a_i \ge t$ 的位置设为 $1$，$< t$ 的位置设为 $0$。

那么一个极长 $1$ 段 $[L, R]$ 对一个询问 $(r, k)$ 的贡献是：

$$
\sum\limits_{i = 1}^r [[i, i + k - 1] \subseteq [L, R]] \\ = [R - L + 1 \ge k] \bigg ([r \ge L] (r - L + 1) - [r + k - 2 \ge R](r + k - 1 - R) \bigg)
$$

将所有 $t \ge 1$ 的答案累加起来就是单个询问的答案。

发现所有可能的本质不同的极长 $1$ 段只有 $n$ 个。具体地，求出每个 $a_i$ 作为最小值的区间 $[L_i, R_i]$，那么 $[L_i, R_i]$ 有 $a_i - \max(a_{L_i - 1}, a_{R_i + 1})$ 个时刻是极长 $1$ 段。

那么我们单调栈求出所有 $[L_i, R_i]$ 后，上面贡献的式子是二维数点的形式。做两遍二维数点即可。

时间复杂度 $O((n + q) \log n)$。

:::info[代码]
```cpp
const int maxn = 100100;

int n, m, a[maxn], stk[maxn], top, b[maxn], L[maxn], R[maxn];
ll ans[maxn];
vector<int> vc[maxn];
vector<pii> vq[maxn];

struct BIT {
	ll c[maxn];
	
	inline void init() {
		mems(c, 0);
	}
	
	inline void update(int x, ll d) {
		for (int i = x; i <= n; i += (i & (-i))) {
			c[i] += d;
		}
	}
	
	inline ll query(int x) {
		ll res = 0;
		for (int i = x; i; i -= (i & (-i))) {
			res += c[i];
		}
		return res;
	}
} T1, T2;

void solve() {
	n = read();
	m = read();
	for (int i = 1; i <= n; ++i) {
		a[i] = read();
	}
	for (int i = 1; i <= n; ++i) {
		while (top && a[stk[top]] >= a[i]) {
			--top;
		}
		L[i] = (top ? stk[top] + 1 : 1);
		stk[++top] = i;
	}
	top = 0;
	for (int i = n; i; --i) {
		while (top && a[stk[top]] > a[i]) {
			--top;
		}
		R[i] = (top ? stk[top] - 1 : n);
		stk[++top] = i;
	}
	for (int i = 1; i <= n; ++i) {
		b[i] = a[i] - max(a[L[i] - 1], a[R[i] + 1]);
		vc[R[i] - L[i] + 1].pb(i);
	}
	for (int i = 1; i <= m; ++i) {
		int l = read();
		int r = read();
		int k = read();
		vq[k].pb(r - k + 1, i);
		if (l > 1) {
			vq[k].pb(l - 1, -i);
		}
	}
	for (int i = n; i; --i) {
		for (int j : vc[i]) {
			T1.update(L[j], b[j]);
			T2.update(L[j], 1LL * b[j] * L[j]);
		}
		for (pii p : vq[i]) {
			ans[abs(p.scd)] += (p.scd > 0 ? 1 : -1) * (T1.query(p.fst) * (p.fst + 1) - T2.query(p.fst));
		}
	}
	T1.init();
	T2.init();
	for (int i = n; i; --i) {
		for (int j : vc[i]) {
			T1.update(R[j], b[j]);
			T2.update(R[j], 1LL * b[j] * R[j]);
		}
		for (pii p : vq[i]) {
			ans[abs(p.scd)] -= (p.scd > 0 ? 1 : -1) * (T1.query(p.fst + i - 2) * (p.fst + i - 1) - T2.query(p.fst + i - 2));
		}
	}
	for (int i = 1; i <= m; ++i) {
		writeln(ans[i]);
	}
}
```
:::
