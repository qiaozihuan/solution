没调试一发过了，爽。

> 你有一个初始变量 $X_0$，以及 $L,R$。给出 $n$ 个操作，第 $i$ 个操作为：
> - `+ a`，执行 $X_i\leftarrow \min\{X_{i-1}+a,R\}$。
> - `- a`，执行 $X_i\leftarrow \max\{X_{i-1}-a,L\}$。
> - `* a`，执行 $X_i\leftarrow \min\{aX_{i-1},R\}$。
> - `@ a`，执行 $X_i\leftarrow \min\{X_{i-1}+aX_0,R\}$。
>
> $q$ 次询问当 $X_0=x_i$ 时，$X_n$ 的值。
>
> $n,q\le 10^5$，输入均为正整数。

先将询问的 $x_i$ 从小到大排序，维护 $X_{i,j}$ 表示第 $i$ 个操作后 $x_j$ 会变成多少。不难发现对于任意 $i$ 和 $j<q$，$X_{i,j}\le X_{i,j+1}$。

按操作顺序扫，记 $A_j$ 表示当前的 $X_{i,j}$。每次操作时，会将序列划分成两部分，超过上下界的部分进行的操作是区间赋值，没超过的部分就是进行原来的操作，那么我们要支持以下的区间操作，即对于 $j\in [l,r]$：

- $A_j\leftarrow A_j+v$。
- $A_j\leftarrow A_jv$。
- $A_j\leftarrow v$。
- $A_j\leftarrow A_j+x_jv$。

为了找到分界点，需要支持线段树上二分出第一个 / 最后一个满足某个条件的位置。由于单调性，每个结点只需要维护区间左右端点对应的值。

线段树维护即可。此处涉及到三个标记，要想清楚下传的顺序。但如果你不想想清楚，也可以像我一样硬上矩阵乘法，具体地，对于每个位置维护矩阵 $B_j=\begin{bmatrix}l&r&xl&xr&1\end{bmatrix}$，分别表示当前区间左、右端点的值，初始区间左、右端点的值。

那么对于每一个操作，分别是：

- $B_j\leftarrow B_j\times \begin{bmatrix}1&0&0&0&0\\0&1&0&0&0\\0&0&1&0&0\\0&0&0&1&0\\v&v&0&0&1\end{bmatrix}$。
- $B_j\leftarrow B_j\times \begin{bmatrix}v&0&0&0&0\\0&v&0&0&0\\0&0&1&0&0\\0&0&0&1&0\\0&0&0&0&1\end{bmatrix}$。
- $B_j\leftarrow B_j\times \begin{bmatrix}0&0&0&0&0\\0&0&0&0&0\\0&0&1&0&0\\0&0&0&1&0\\v&v&0&0&1\end{bmatrix}$。
- $B_j\leftarrow B_j\times \begin{bmatrix}1&0&0&0&0\\0&1&0&0&0\\v&0&1&0&0\\0&v&0&1&0\\0&0&0&0&1\end{bmatrix}$。

硬维护是 $5^3=125$ 倍常数，但是你注意到初始给出的矩阵只有六个位置不确定，手模一下发现两个这样的矩阵乘起来后还是只有这六个位置不确定，所以记录这六个位置的值即可。

认为 $n,q$ 同阶，时间复杂度 $\mathcal{O}(n\log n)$，空间复杂度 $\mathcal{O}(n)$。

::::success[一份没有什么实现难度的代码]
```cpp
#include <bits/stdc++.h>
using namespace std; const int N = 100005; int n, q, ans[N], L, R;
struct OP { char c; int a; } m[N]; struct QR { int x, i; } a[N];
struct tag {
	int a, b, c, d, e, f;
	tag(int g = 1, int h = 0, int i = 0, int j = 1, int k = 0, int l = 0) {
		a = g; b = h; c = i; d = j; e = k; f = l;
	}
	tag operator*(const tag &_) const {
		tag r; r.a = a * _.a; r.b = b * _.a + _.b; r.c = c * _.a + _.c;
		r.d = d * _.d; r.e = e * _.d + _.e; r.f = f * _.d + _.f; return r;
	}	
};
struct info {
	int l, r, xl, xr;
	info operator+(const info &_) const {
		info o; o.l = l; o.r = _.r; o.xl = xl; o.xr = _.xr; return o;
	}
	info operator*(const tag &_) const {
		info o; o.l = l * _.a + xl * _.b + _.c;
		o.r = r * _.d + xr * _.e + _.f; o.xl = xl; o.xr = xr; return o;
	}
};
struct SEG {
	info s[N << 2]; tag t[N << 2];
	int ls(int x) { return x << 1; } int rs(int x) { return x << 1 | 1; }
	void B(int x, int l, int r) {
		if (l == r) return void(s[x].l = s[x].r = s[x].xl = s[x].xr = a[l].x);
		int m = l + r >> 1; B(ls(x), l, m); B(rs(x), m + 1, r);
		s[x] = s[ls(x)] + s[rs(x)];
	}
	void C(int x, tag v) { s[x] = s[x] * v; t[x] = t[x] * v; }
	void D(int x) { C(ls(x), t[x]); C(rs(x), t[x]); t[x] = tag(); }
	void U(int x, int l, int r, int ql, int qr, tag v) {
		if (ql > qr) return; if (ql <= l && r <= qr) return C(x, v);
		int m = l + r >> 1; D(x); if (ql <= m) U(ls(x), l, m, ql, qr, v);
		if (qr > m) U(rs(x), m + 1, r, ql, qr, v); s[x] = s[ls(x)] + s[rs(x)];
	}
	int fl(int x, int l, int r, int v) {
		if (s[x].r < v) return r + 1; if (l == r) return l;
		int m = l + r >> 1; D(x);
		return s[ls(x)].r >= v ? fl(ls(x), l, m, v) : fl(rs(x), m + 1, r, v);
	}
	int fr(int x, int l, int r, int v) {
		if (s[x].l > v) return l - 1; if (l == r) return l;
		int m = l + r >> 1; D(x);
		return s[rs(x)].l <= v ? fr(rs(x), m + 1, r, v) : fr(ls(x), l, m, v);
	}
	int qr(int x, int l, int r, int a, int v) {
		if (s[x].l + 1ll * a * s[x].xl > v) return l - 1; if (l == r) return l;
		int m = l + r >> 1; D(x);
		return s[rs(x)].l + 1ll * a * s[rs(x)].xl <= v ?
			   qr(rs(x), m + 1, r, a, v) : qr(ls(x), l, m, a, v);
	}
	void Q(int x, int l, int r) {
		if (l == r) return void(ans[a[l].i] = s[x].l);
		int m = l + r >> 1; D(x); Q(ls(x), l, m); Q(rs(x), m + 1, r);
	}
} t;
int main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0); cin >> n >> L >> R;
	for (int i = 1; i <= n; ++i) cin >> m[i].c >> m[i].a; cin >> q;
	for (int i = 1; i <= q; ++i) cin >> a[i].x, a[i].i = i;
	stable_sort(a + 1, a + q + 1, [&](QR u, QR v) { return u.x < v.x; });
	t.B(1, 1, q);
	for (int i = 1, p; i <= n; ++i)
		if (m[i].c == '+')
			p = t.fr(1, 1, q, R - m[i].a),
			t.U(1, 1, q, 1, p, tag(1, 0, m[i].a, 1, 0, m[i].a)),
			t.U(1, 1, q, p + 1, q, tag(0, 0, R, 0, 0, R));
		else if (m[i].c == '-')
			p = t.fl(1, 1, q, L + m[i].a),
			t.U(1, 1, q, p, q, tag(1, 0, -m[i].a, 1, 0, -m[i].a)),
			t.U(1, 1, q, 1, p - 1, tag(0, 0, L, 0, 0, L));
		else if (m[i].c == '*')
			p = t.fr(1, 1, q, R / m[i].a),
			t.U(1, 1, q, 1, p, tag(m[i].a, 0, 0, m[i].a, 0, 0)),
			t.U(1, 1, q, p + 1, q, tag(0, 0, R, 0, 0, R));
		else
			p = t.qr(1, 1, q, m[i].a, R),
			t.U(1, 1, q, 1, p, tag(1, m[i].a, 0, 1, m[i].a, 0)),
			t.U(1, 1, q, p + 1, q, tag(0, 0, R, 0, 0, R));
	t.Q(1, 1, q);
	for (int i = 1; i <= q; ++i) cout << ans[i] << '\n'; return 0;
}
```
::::
