update on 2026/10/25，改成了更易于阅读的提示性题解。

::::info[Q1]
如果我们直接记四元组 $(A, B, L, R)$ 表示两人位置在 $A, B$ 且 $f_i \in [L, R]$，这看起来太不可做了，有没有什么转化？
::::
::::success[A1]
如果两人选择的多个传送器可以写作两个数列 $a_{1 \ldots n}, b_{1 \ldots n}$，不难发现两个人走 $2n$ 步可以转化为一个人，假设这个人是 $A$，那么他选择的转送器分别是 $a_1, a_2 \ldots a_n, b_n, b_{n - 1} \ldots b_1$。

最后的贡献就是 $\max_i |f_{a_i} - f_{b_i}|$。
::::
::::info[Q2]
三元组 $(A, L, R)$ 还是有点不可做，我们还需要什么转化？
::::
::::success[A2]
我们发现两人走一步相当于一人走两步，于是我们考虑在 $x$ 位置上选择 $c_1, c_2$ 进行转送，到达的位置就是 $2c_2 - (2c_1 - x) = 2(c_2 - c_1) + x$。

于是，问题转化为有没有一组解，满足：

$$2 \sum _{i = 1} ^ {2n} (-1)^ic_i = B - A$$
::::
::::info[Q3]
这个 $(-1)^i$ 也太丑了，况且这题也不是容斥，我们需要进一步的式子。
::::
::::success[A3]
我们考虑 $2(c_2 - c_1) + x$，把它转为差分的形式 $d_i = c_{2i} - c_{2i - 1}$，原式变为：

$$2\sum _{i = 1}^n d_i = B - A$$
::::
::::info[Q3.5]
但是这样子就不能直接做 $|f_{a_i} - f_{b_i}|$ 了，如何转化？
::::

:::::success[A3.5]
我们考虑也把 $f$ 变成差分形式，也就是一次跨度大的操作变成一堆小操作组合。

具体到实现上，对 $c, f$ 按照 $f$ 排序。此时如果我们要用传送器 $p, q$，不难发现有一下两个东西：

$$c_q - c_p = \sum _{i = p} ^ {q - 1} (c_{i + 1} - c_i) \\ f_q - f_p = \sum _{i = p} ^ {q - 1} (f_{i + 1} - f_i)$$

那么如果 $f_q - f_p \le D$，必定有 $f_{i + 1} - f_i \le D$。

::::warning[必要性]{open}

**请注意：$f_{i + 1} - f_i \le D$ 不一定有 $f_q - f_p \le D$**。

我们之所以这么拆分的原因是题目不限制操作次数，所以我们可以把一次大跨度操作拆分成一些小跨度操作，并且拆分后的总位移完全一样。

::::

于是我们就可以直接用差分判断是否合法了。

:::::

::::info[Q4]
不能进一步转化了，再看题面，要求最大值最小，我们可以二分答案，但我们需要知道怎么判有解。

这个看起来这是一个**不定方程**，两个东西结合起来，我们能联想到什么？
::::
::::success[A4]
裴蜀定理！如果不会，参考 [this](https://oi.wiki/math/number-theory/bezouts/#%E5%A4%9A%E4%B8%AA%E5%8F%98%E9%87%8F%E7%9A%84%E6%83%85%E5%BD%A2)。

于是，我们可以判断问题有解当且仅当 $2 \times \gcd (d_1, d_2, \cdots, d_k) \mid b - a$。然后我们就可以对于每个询问二分了，复杂度 $O(qn \log n)$。

更进一步的，多测 + 可二分性，我们自然而然想到了**整体二分**，用线段树维护区间 $\gcd$，于是这道题就做完了。
::::
::::info[旧完整版（不建议看）]
首先我们可以发现 A 与 B 同时走一步相当于 A 走两步。假设这两步他选的是 $c_1$ 与 $c_2$，原来的位置为 $x$，那么他会到达 $2c_2 - (2c_1 - x) = 2(c_2 - c_1) + x$。

那么问题转化为是否存在一组解，使得有这样一个式子成立。

$$2\sum _{i = 1} ^ k (-1)^ic_i = b - a$$

我们把它化成差分形式，把差分数组单独记为 $d_i$。

$$2\sum _ {i = 1} ^ k (c_{2i} - c_{2i - 1}) = 2\sum _{i=1}^k d_i = b - a$$

不难发现，这个问题可以用裴蜀定理。具体地，可参考 [this](https://oi-wiki.org/math/number-theory/bezouts/#%E5%A4%9A%E4%B8%AA%E5%8F%98%E9%87%8F%E7%9A%84%E6%83%85%E5%BD%A2)，可以得到有解当且仅当 $2 \times \gcd (d_1, d_2, \cdots, d_k) \mid b - a$。

那么这个问题就可以用二分解决了。具体的，我们可以将 $a_i$ 差分后按 $f$ 排序，然后我们对每个询问，二分 $mid$ 表示选 $f$ 在 $l$ 到 $mid$ 这段区间里的节点是否有解即可。

再加上多组询问互相独立，可以用整体二分，再用线段树维护区间 $\gcd$ 即可。
::::
::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

bool st;

const int N = 5e4 + 5;

int n, m;

struct Seg {
	int tree[N << 2];
	
	void pushup (int node) { tree[node] = __gcd (tree[node << 1], tree[(node << 1) + 1]); }
	
	void modify (int node, int l, int r, int s, int c) {
		if (l == r) {
			tree[node] = c;
			return ;
		}
		
		int mid = l + ((r - l) >> 1);
		if (s <= mid) modify (node << 1, l, mid, s, c);
		else modify ((node << 1) + 1, mid + 1, r, s, c);
		pushup (node);
	}
	
	int query (int node, int l, int r, int s, int t) {
		if (s <= l && r <= t) return tree[node];
		
		int mid = l + ((r - l) >> 1), ret = 0;
		if (s <= mid) ret = __gcd (ret, query (node << 1, l, mid, s, t));
		if (t > mid) ret = __gcd (ret, query ((node << 1) + 1, mid + 1, r, s, t));
		return ret;
	}
} T; 

struct node {
	int id, c, f;
	bool operator < (const node &T) const { return f < T.f; }
} a[N], b[N];

struct Query {
	int id, l, r, a, b;
} q[N], q1[N], q2[N];
int ans[N];

void solve (int l, int r, int L, int R) {
	if (L == R) {
		T.modify (1, 1, n, b[L].id, b[L].c);
		for (int i = l; i <= r; ++i) {
			long long tmp = 2 * T.query (1, 1, n, q[i].l, q[i].r);
			// 判无解记得判 gcd != 0 
			if (!tmp || (q[i].b - q[i].a) % tmp) ans[q[i].id] = -1;
			else ans[q[i].id] = b[L].f;
		}
		T.modify (1, 1, n, b[L].id, 0);
		return ;
	}
	
	int mid = L + ((R - L) >> 1), cnt1 = 0, cnt2 = 0;
	for (int i = L; i <= mid; ++i) T.modify (1, 1, n, b[i].id, b[i].c);
	for (int i = l; i <= r; ++i) {
		long long tmp = 2 * T.query (1, 1, n, q[i].l, q[i].r);
		if (!tmp || (q[i].b - q[i].a) % tmp) q2[++cnt2] = q[i];
		else q1[++cnt1] = q[i];
	} 
	
	for (int i = 1; i <= cnt1; ++i) q[l + i - 1] = q1[i];
	for (int i = 1; i <= cnt2; ++i) q[l + cnt1 + i - 1] = q2[i];
	solve (l + cnt1, r, mid + 1, R);
	for (int i = L; i <= mid; ++i) T.modify (1, 1, n, b[i].id, 0);
	solve (l, l + cnt1 - 1, L, mid);
}

bool ed;

int main () {

	ios::sync_with_stdio (false);
	cin.tie (0); cout.tie (0);
	
	cerr << "[Memory] " << (&st - &ed) / 1024 / 1024 << " MB\n";
	
	cin >> n >> m;
	for (int i = 1; i <= n; ++i) cin >> a[i].c;
	for (int i = 1; i <= n; ++i) cin >> a[i].f;
	sort (a + 1, a + n + 1);
	for (int i = 1; i < n; ++i) b[i] = {i + 1, a[i + 1].c - a[i].c, a[i + 1].f - a[i].f};
	sort (b + 1, b + n);
	
	for (int i = 1; i <= m; ++i) {
		cin >> q[i].a >> q[i].b >> q[i].l >> q[i].r;
		q[i].id = i;
		q[i].l = lower_bound (a + 1, a + n + 1, (node){0, 0, q[i].l}) - a + 1;
		q[i].r = upper_bound (a + 1, a + n + 1, (node){0, 0, q[i].r}) - a - 1;
		if (q[i].l > q[i].r) ans[i] = -1;
	}
	
	solve (1, m, 1, n - 1);
	for (int i = 1; i <= m; ++i) cout << ans[i] << ' '; 
	return 0;
}
```
::::
