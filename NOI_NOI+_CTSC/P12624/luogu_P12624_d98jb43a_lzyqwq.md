人类一败涂地。

> - 给出 $[h_1,\dots,h_n],[a_1,\dots,a_n]$ 和 $k$，求满足以下条件的子区间 $[l,r]$ 个数：
>     - $\sum\limits_{j=l}^r[h_j\ge a_j](h_j-a_j)\ge k\sum\limits_{j=l}^r[h_j<a_j](a_j-h_j)$。
>     - 对于任意 $i\in [l,r]$，设交换 $h_i,a_i$ 后得到的数组是 $[h'_l,\dots,h'_r],[a'_l,\dots,a'_r]$，均满足 $\sum\limits_{j=l}^r[h'_j\ge a'_j](h'_j-a'_j)\ge k\sum\limits_{j=l}^r[h'_j<a'_j](a'_j-h'_j)$。
> - $n\le 2\times 10^5$。

令 $h_i\leftarrow h_i-a_i$，交换操作就是一个位置变成相反数，和式的变化量可以看成是一个位置对原来所在和式的贡献消失，变成对另一个和式的贡献。那么两个条件变为：

- $\sum\limits_{j=l}^r[h_i\ge 0]h_j+k \sum\limits_{j=l}^r[h_j<0]h_j\ge 0$。
- 对于任意 $i\in [l,r]$，满足 $\sum\limits_{j=l}^r[h_j\ge 0]h_j+k\sum\limits_{j=l}^r[h_j<0]h_j-(k+1)h_i\ge 0$。

观察到若一个区间内所有 $h_i$ 为负则一定不合法，因此要求 $\max\limits_{i=l}^rh_i\ge 0$。此时对于第二个恒成立的式子，只需要当 $h_i$ 取最大值时满足条件即可，这时其不弱于第一个条件。因此将条件改写成：

- $\max\limits_{j=l}^rh_j\ge 0$。
- $\sum\limits_{j=l}^r[h_j\ge 0]h_j+k\sum\limits_{j=l}^r[h_j<0]h_j-(k+1)\max\limits_{j=l}^rh_j\ge 0$。

进一步令 $c_i=\sum\limits_{j=1}^i[h_j\ge 0]h_j,d_i=\sum\limits_{j=1}^i[h_j<0]h_j$，那么第二个条件变成：

- $c_r-c_{l-1}+k(d_r-d_{l-1})-(k+1)\max\limits_{j=l}^rh_j\ge 0$。

子区间计数不难想到分治。设当前分治区间为 $[L,R]$，中点为 $M$。考虑计算跨过中点的贡献。从右往左扫描左端点 $i$，考虑怎样的右端点 $j$ 会满足条件。

接下来就是套路大作战了。令 $\text{mx}=\max\limits_{u=i}^Mh_u,f_j=\max\limits_{u=M+1}^{j}h_u$。那么 $\max\limits_{u=i}^jh_u=\max\{\text{mx},f_j\}$。考虑一定存在分界点 $p$ 使得当 $j\in(M,p)$ 时 $\text{mx}>f_j$；当 $j\in[p,R]$ 时 $\text{mx}\le f_j$。

对于前者两个条件是：

- $\text{mx}\ge 0$。
- $c_j+kd_j\ge (k+1)\text{mx}+c_{i-1}+kd_{i-1}$。
- $j\in(M,p)$。

对于 $\text{mx}\ge 0$ 的部分二维数点即可。

对于后者两个条件化为：

- $f_j\ge 0$。
- $j\in[p,R]$。
- $c_j+kd_j-(k+1)f_j\ge c_{i-1}+kd_{i-1}$。

别看成三维数点了，注意到第一个限制对于所有 $j$ 都是相同的，所以可以把满足第一个条件的 $j$ 拉出来当作一个点集，并在这个点集里面做关于剩下两维限制的二维数点。

时间复杂度 $\mathcal{O}\left(n\log^2n\right)$，空间复杂度 $\mathcal{O}(n)$。


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std; const int N = 200005, I = -1e9;
int n, h[N], a[N], f[N], c[N], d[N], k;
struct BIT {
	int a[N]; void U(int x, int v) { for (; x <= n; x += x & -x) a[x] += v; }
	int Q(int x) { int r = 0; for (; x; x -= x & -x) r += a[x]; return r; }
	int Q(int l, int r) { return l > r ? 0 : Q(r) - Q(l - 1); }
} t;
struct QR {
	int x, l, r; bool operator<(const QR &o) const { return x > o.x; }
} q1[N], q2[N], u1[N], u2[N];
int F(int l, int r) {
	if (l == r) return !h[l];
	int p = 0, q = 0, z = 0, w = 0, o = 0, m = l + r >> 1; f[m] = I;
	for (int i = m + 1; i <= r; ++i) {
		f[i] = max(f[i - 1], h[i]); u1[++z] = {c[i] + k * d[i], i, 0};
		if (f[i] >= 0) u2[++w] = {c[i] + k * d[i] - (k + 1) * f[i], i, 0};
	}
	for (int i = m, mx = I, j = m + 1; i >= l; --i) {
		mx = max(mx, h[i]); while (j <= r && mx > f[j]) ++j;
		if (mx >= 0)
			q1[++p] = {c[i - 1] + k * d[i - 1] + (k + 1) * mx, m + 1, j - 1};
		if (j <= r) q2[++q] = {c[i - 1] + k * d[i - 1], j, r};
	}
	stable_sort(u1 + 1, u1 + z + 1); stable_sort(u2 + 1, u2 + w + 1);
	stable_sort(q1 + 1, q1 + p + 1); stable_sort(q2 + 1, q2 + q + 1);
	for (int i = 1, j = 1; i <= p; ++i) {
		for (; j <= z && u1[j].x >= q1[i].x; ++j) t.U(u1[j].l, 1);
		o += t.Q(q1[i].l, q1[i].r);
		if (i == p) for (--j; j; --j) t.U(u1[j].l, -1);
	}
	for (int i = 1, j = 1; i <= q; ++i) {
		for (; j <= w && u2[j].x >= q2[i].x; ++j) t.U(u2[j].l, 1);
		o += t.Q(q2[i].l, q2[i].r);
		if (i == q) for (--j; j; --j) t.U(u2[j].l, -1);
	}
	return o + F(l, m) + F(m + 1, r);
}
signed main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0);
	cin >> n >> k; for (int i = 1; i <= n; ++i) cin >> h[i];
	for (int i = 1; i <= n; ++i) {
		cin >> a[i]; h[i] -= a[i];
		if (h[i] > 0) c[i] = c[i - 1] + h[i], d[i] = d[i - 1];
		else c[i] = c[i - 1], d[i] = d[i - 1] + h[i];
	}
	return cout << F(1, n), 0;
}
```
