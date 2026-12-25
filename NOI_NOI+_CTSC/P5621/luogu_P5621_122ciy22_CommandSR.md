## 题面

[link](https://www.luogu.com.cn/problem/P5621)

## 题解

四维偏序板子，考虑 CDQ 套 CDQ。

先将每一个四元组的答案设为其 collapse 值，将第四维 $d$ 离散化，按 $a$ 排序，去重，进行第一次 CDQ。

第一次 CDQ，先分治左边，将 $[l, mid]$ 标记为 $1$，$[mid + 1, r]$ 标记为 $0$，然后记录原来按 $a$ 排序的位置，对整个区间按 $b$ 排序，进行第二次 CDQ，回到原来的位置，分治右边。

第二次 CDQ，先分治左边，然后记录原来按 $b$ 排序的位置，对两个区间分别按 $c$ 排序，然后类似三维偏序板子的在树状数组上加入值或更新答案（取决于前面第一次 CDQ 打的标记），回到原来的位置，分治右边。

与三维偏序不同的是这里要求一个最大的总 collapse 值，因此要一个支持加入值，求前缀最大值的树状数组。且因为存在负数，本题的最大值一开始要设为极小值。

本题排序的时候需要把 collapse 作为最后一个关键字从大到小排序，保证答案最优性。

时间复杂度 $O(n \log^3 n)$。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long // 调红温了
#define ll long long
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') {if (ch == '-') f = 0; ch = getchar();}
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 5e4 + 5;
int n, ec, posa[N], posb[N];
struct V {
	int a, b, c, d, w, id, ans;
	bool tag;
} e[N], tmp[N];
int disc[N], W;
bool cmpa(V u, V v) {
	if (u.a != v.a) return u.a < v.a;
	if (u.b != v.b) return u.b < v.b;
	if (u.c != v.c) return u.c < v.c;
	if (u.d != v.d) return u.d < v.d;
	return u.w > v.w;
}
bool cmpb(V u, V v) {
	if (u.b != v.b) return u.b < v.b;
	if (u.c != v.c) return u.c < v.c;
	if (u.d != v.d) return u.d < v.d;
	return u.a < v.a;
}
bool cmpc(V u, V v) {
	if (u.c != v.c) return u.c < v.c;
	if (u.d != v.d) return u.d < v.d;
	if (u.a != v.a) return u.a < v.a;
	return u.b < v.b;
}
const int inf = 1e18;
namespace BIT {
	int c[N];
	void Upd(int p, int x) {
		for (int i = p; i <= W; i += (i & -i)) c[i] = max(c[i], x);
	}
	int Qry(int p) {
		int res = 0;
		for (int i = p; i; i -= (i & -i)) res = max(res, c[i]);
		return res;
	}
	void Clr(int p) {
		for (int i = p; i <= W; i += (i & -i)) c[i] = 0;
	}
}
using namespace BIT;
void CDQ2(int l, int r) {
	if (l == r) return;
	int mid = (l + r) >> 1;
	CDQ2(l, mid);
	sort(e + l, e + mid + 1, cmpc);
	sort(e + mid + 1, e + r + 1, cmpc);
	int i = l, j = mid + 1;
	for (; j <= r; ++j) {
		for (; i <= mid && e[i].c <= e[j].c; ++i) if (e[i].tag) Upd(e[i].d, e[i].ans);
		if (!e[j].tag) e[j].ans = max(e[j].ans, Qry(e[j].d) + e[j].w);
	}
	F(i, l, r) if (e[i].tag) Clr(e[i].d); 
	F(i, l, r) tmp[posb[e[i].id]] = e[i];
	F(i, l, r) e[i] = tmp[i];
	CDQ2(mid + 1, r);
}
void CDQ1(int l, int r) {
	if (l == r) return;
	int mid = (l + r) >> 1;
	CDQ1(l, mid);
	F(i, l, mid) e[i].tag = 1;
	F(i, mid + 1, r) e[i].tag = 0;
	sort(e + l, e + r + 1, cmpb);
	F(i, l, r) posb[e[i].id] = i;
	CDQ2(l, r);
	F(i, l, r) tmp[posa[e[i].id]] = e[i];
	F(i, l, r) e[i] = tmp[i];
	CDQ1(mid + 1, r);
}
signed main() {
	n = rd();
	int ans = -inf;
	F(i, 1, n) e[i].a = rd(), e[i].b = rd(), e[i].c = rd(), e[i].d = rd(), e[i].w = rd(), disc[i] = e[i].d, ans = max(ans, e[i].w);
	sort(disc + 1, disc + 1 + n), W = unique(disc + 1, disc + 1 + n) - disc - 1;
	F(i, 1, n) e[i].d = lower_bound(disc + 1, disc + 1 + W, e[i].d) - disc;
	sort(e + 1, e + 1 + n, cmpa);
	ec = 1;
	F(i, 2, n) {
		if (e[i].a != e[i-1].a || e[i].b != e[i-1].b || e[i].c != e[i-1].c || e[i].d != e[i-1].d) e[++ec] = e[i];
		else e[ec].w += max(0ll, e[i].w);
	}
	F(i, 1, ec) e[i].id = i, e[i].ans = e[i].w, posa[e[i].id] = i, ans = max(ans, e[i].w);
	CDQ1(1, ec);
	F(i, 1, n) ans = max(ans, e[i].ans);
	cout << ans << '\n';
	return 0;
}
```
