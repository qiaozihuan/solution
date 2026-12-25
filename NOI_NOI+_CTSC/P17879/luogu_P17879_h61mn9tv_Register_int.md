比较可以以下标为第二关键字，这样所有数就互不相同了，

先转化一下好的条件。首先可以发现有一种数是不太平凡的：如果存在 $a_i$，满足前面的数都小于它、且后面的数都大于它，那么所有的极长上升子序列都必定包含 $i$。也就是说，不可能选出来两个不交的序列。同时，如果不存在这样的 $a_i$，可以这样构造合法的方案：从左往右每次找大于上一个的最小的，再从右往左找小于上一个的最大的。于是存在一个充要条件：

- 一个序列 $a$ 是好的，当且仅当不存在 $1\le i\le n$ 满足 $\max_{j<i}a_j<a_i<\min_{j>i}a_j$。

接下来来求最大值。先只保留 $w_i\ge0$ 的位置，如果一个数前面有大于它的或后面有小于它的，那把他选上必定不劣。那么剩下暂时选不了的数显然单调递增。此时我们还有一些 $w_i<0$ 的位置，这些位置的影响是，你如果去选它，那么之前暂时选不了的会有一段区间变成可选的。于是转化为这个问题：

- 长度为 $n$ 的序列，每个位置有一个权值 $a_i$。还有 $m$ 个区间 $[l_i,r_i]$，选择第 $i$ 个区间要付出 $c_i$ 的代价，最后你可以获得所有区间的并内的 $a_i$，求你能获得的最大总代价。

设 $dp_i$ 表示：考虑了前 $i$ 个位置，且 $i$ 位置已选时，答案的最大值。按区间左端点顺序枚举，假设当前区间是 $[l,r]$，代价是 $c$，$a$ 的前缀和为 $s$，那么转移分为两种：

- 上个区间端点在 $l$ 左侧，$dp_r\gets dp_i+s_r-s_{l-1}-c$。
- 上个区间端点在 $l$ 及其右侧，由于区间被包含必定不优，不妨直接假设 $l\sim i$ 的都已经被选了，$dp_r\gets dp_i+s_r-s_i-c$。

直接用线段树维护 $dp_i,dp_i-s_i$ 的区间最大值即可，转移是两次区间查询和一次单点修改，总时间复杂度 $\mathcal{O}(\sum n\log n)$。

:::info[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

char buf[1 << 20], *p1 = buf, *p2 = buf;
#define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1++)

inline 
int read() {
	int x = 0; bool fl = 0; char c = getchar();
	for (; isspace(c); c = getchar()); if (c == '-') c = getchar(), fl = 1;
	for (; isdigit(c); x = x * 10 + c - '0', c = getchar()); return fl ? -x : x;
}

const int MAXN = 1e6 + 10;
const ll inf = 1e18;

int N; ll t0[MAXN << 2], t1[MAXN << 2];

inline 
void build(int n) {
	for (N = 1; N <= n; N <<= 1);
	for (int i = 1; i < N << 1; i++) t0[i] = t1[i] = -inf;
}

inline 
void modify(int p, ll x, ll y) {
	p += N, t0[p] = max(t0[p], x), t1[p] = max(t1[p], y);
	for (p >>= 1; p; p >>= 1) {
		t0[p] = max(t0[p << 1], t0[p << 1 | 1]);
		t1[p] = max(t1[p << 1], t1[p << 1 | 1]);
	}
}

inline 
ll ask(ll *t, int l, int r) {
	ll res = -inf; if (l > r) return res;
	for (l += N, r += N; l <= r; l >>= 1, r >>= 1) {
		if (l & 1) res = max(res, t[l++]);
		if (~r & 1) res = max(res, t[r--]);
	}
	return res;
}

struct node {
	int l, r; ll x;
	node(int l = 0, int r = 0, ll x = 0) : l(l), r(r), x(x) {}
	bool operator < (const node &rhs) const { return l < rhs.l; }
} p[MAXN]; int tot;

int T, n, a[MAXN]; ll b[MAXN], dp[MAXN];

int w[MAXN], t[MAXN], val[MAXN], tp; ll s[MAXN];

int main() {
	for (read(), T = read(); T--; ) {
		n = read();
		for (int i = 1; i <= n; i++) a[i] = read();
		for (int i = 1; i <= n; i++) w[i] = read();
		for (int i = 1; i <= n; i++) b[i] = (ll)a[i] * n + i - 1;
		sort(b + 1, b + n + 1);
		for (int i = 1; i <= n; i++) {
			a[i] = lower_bound(b + 1, b + n + 1, (ll)a[i] * n + i - 1) - b;
		}
		for (int i = n, x = n + 1; i; i--) {
			if (w[i] >= 0) t[i] = x, x = min(x, a[i]);
		}
		ll sum = 0;
		for (int i = 1, x = 0; i <= n; t[i++] = tp) {
			if (w[i] < 0) continue;
			if (x < a[i] && t[i] > a[i]) {
				val[++tp] = a[i], s[tp] = s[tp - 1] + w[i];
			} else sum += w[i]; x = max(x, a[i]); 
		}
		for (int i = 1; i <= n; i++) {
			if (w[i] >= 0) continue; int l = t[i - 1];
			int r = lower_bound(val + 1, val + tp + 1, a[i]) - val - 1;
			if (l > r) swap(l, r); if (l != r) p[++tot] = node(l + 1, r, w[i]);
		}
		sort(p + 1, p + tot + 1), build(tp + 1), modify(0, 0, 0);
		for (int i = 1; i <= tot; i++) {
			int l = p[i].l, r = p[i].r; ll x = p[i].x;
			ll _ = max(ask(t0, 0, l - 1) + s[r] - s[l - 1] + x,
						 ask(t1, l - 1, r - 1) + s[r] + x);
			if (_ > dp[r]) dp[r] = _, modify(r, _, _ - s[r]);
		}
		ll res = 0;
		for (int i = 1; i <= tp; i++) res = max(res, dp[i]);
		printf("%lld\n", sum + res);
		for (int i = 1; i <= tp; i++) dp[i] = 0; tp = tot = 0;
	}
}
```
:::
