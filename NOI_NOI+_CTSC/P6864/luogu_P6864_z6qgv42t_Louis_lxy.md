模拟赛 T4，算是有史以来最简单的 T4 了。

先考虑 40pts 怎么做，也就是 $\mathcal O(1)$ 处理 1 和 2 操作，$\mathcal O(n)$ 处理 3 操作。我们考虑操作 1 会造成什么影响，首先会增加左边有多少个可以和它连在一起的合法括号序列数量，然后还会增加它自己这个括号。操作 2 则是会增加它自己本身，并将能够贡献给操作 1 的合法括号序列数量变为 $1$。

注意到这是线性变化，于是用矩阵维护它即可。

注意我们要维护每次撤销具体是撤销那个，于是容易想到递推得到，但是赛时降智写了并查集。

现在是矩阵乘法中的最优解，另外，全部的最优解是我同学（至少是现在），oyoham 的代码是 $\mathcal O(n^2)$ 的。。。。

code:

```cpp
#include <bits/stdc++.h>
#define lson (x << 1)
#define rson ((x << 1) | 1)
#define mid ((l + r) >> 1)
#define int long long
using namespace std;

const int N = 2e5 + 10;
int n, op[N], x[N], vis[N], res, cnt, fa[N];

class fastio
{
	static const int MAX = 1 << 15; char ibuf[MAX], *p1 = ibuf, *p2 = ibuf, obuf[MAX], *p3 = obuf, sta[50]; bool file_end = false;
	inline char get() { return p1 == p2 && (p2 = (p1 = ibuf) + fread(ibuf, 1, MAX, stdin), p1 == p2) ? (file_end = true), char(EOF) : *p1++; }
	inline void put(const char x) { p3 - obuf < MAX ? *p3++ = x : (fwrite(obuf, p3 - obuf, 1, stdout), p3 = obuf, *p3++ = x); }
	inline explicit operator bool() { return !file_end; }
	size_t flush() { size_t f = fwrite(obuf, p3 - obuf, 1, stdout); p3 = obuf; *p3 = 0; return f; }
public :
	inline fastio &operator >> (char &t) { for (t = get(); !isgraph(t); t = get()); return *this; }
	inline fastio &operator >> (char *t) { char c; for (c = get(); !isgraph(c); c = get()); for (; isgraph(c); c = get()) * t = c, t++; *t = 0; return *this; }
	inline fastio &operator >> (string &t) { t.clear(); char c; for (c = get(); !isgraph(c); c = get()); for (; isgraph(c); c = get()) t += c; return *this; }
	inline fastio &operator << (const char t) { put(t); return *this; }
	inline fastio &operator << (const char *t) { for (; *t; ++t) put(*t); return *this; }
	inline fastio &operator << (const string &t) { for (const char it : t) put(it); return *this; }
	inline fastio &read(char *t) { char c; for (c = get(); !isgraph(c); c = get()); for (; isgraph(c); c = get()) * t = c, t++; *t = 0; return *this; }
	template <typename any1, typename any2> inline pair<any1, any2> tpval() { return pair<any1, any2>(tpval<any1>(), tpval<any2>()); }
	template <typename any> inline typename enable_if <is_same<any, char>::value, any>::type tpval() { char t; for (t = get(); !isgraph(t); t = get()); return t; }
	template <typename any> inline typename enable_if <is_same<any, string>::value, any>::type tpval() { string t; char c; for (c = get(); !isgraph(c); c = get()); for (; isgraph(c); c = get()) t += c; return t; }
	template <typename any> inline typename enable_if <(is_signed<any>::value && is_integral<any>::value && !is_same<any, char>::value) || is_same<any, __int128_t>::value, any >::type tpval() { any t = 0; bool y = 0; char c = get(); for (; !isdigit(c); c = get()) if (c == 45) y = true; for (; isdigit(c); c = get()) t = t * 10 + (c ^ 48); if (y == 1) t = -t; return t; }
	template <typename any> inline typename enable_if <(is_signed<any>::value && std::is_integral<any>::value && !is_same<any, char>::value) || is_same<any, __int128_t>::value, fastio >::type &operator >> (any &t) { t = 0; bool y = 0; char c = get(); for (; !isdigit(c); c = get()) if (c == 45) y = true; for (; isdigit(c); c = get()) t = t * 10 + (c ^ 48); if (y == 1) t = -t; return *this; }
	template <typename any> inline typename enable_if <(is_unsigned<any>::value && std::is_integral<any>::value && !is_same<any, char>::value) || is_same<any, __uint128_t>::value, any >::type tpval() { any t = 0; char c = get(); for (; !isdigit(c); c = get()); for (; isdigit(c); c = get()) t = t * 10 + (c ^ 48); return t; }
	template <typename any> inline typename enable_if <(is_unsigned<any>::value && is_integral<any>::value && !is_same<any, char>::value) || is_same<any, __uint128_t>::value, fastio >::type &operator >> (any &t) { t = 0; char c = get(); for (; !isdigit(c); c = get()); for (; isdigit(c); c = get()) t = t * 10 + (c ^ 48); return *this; }
	template <typename any1, typename any2> inline fastio &operator >> (pair<any1, any2> &t) { return *this >> t.first >> t.second; }
	template <typename any> inline typename enable_if <(is_signed<any>::value && is_integral<any>::value && !is_same<any, char>::value) || is_same<any, __int128_t>::value, fastio >::type &operator << (any t) { if (!t) { put(48); return *this; } int len = 0; if (t < 0) t = -t, put(45); while (t) sta[len++] = char((t % 10) ^ 48), t /= 10; while (len--) put(sta[len]); return *this; }
	template <typename any> inline typename enable_if <(is_unsigned<any>::value && is_integral<any>::value && !is_same<any, char>::value) || is_same<any, __uint128_t>::value, fastio >::type &operator << (any t) { if (!t) { put(48); return *this; } int len = 0; while (t) sta[len++] = char((t % 10) ^ 48), t /= 10; while (len--) put(sta[len]); return *this; }
	template <typename any1, typename any2> inline fastio &operator << (const pair<any1, any2> &t) { return *this << t.first << ' ' << t.second; } template <typename any> fastio &write(const any &t) { return *this << t; } template <typename any, typename...args> fastio &write(const any &t1, const args &...t2) { return (*this << t1).write(t2...); }
	template <typename any> inline fastio &read(any &t) { return *this >> t; }
	template <typename any, typename...args> inline fastio & read(any &t1, args &...t2) { return (*this >> t1).read(t2...); }
	~fastio() { fwrite(obuf, p3 - obuf, 1, stdout); }
} fio;

struct matrix {
	int a[3][3];
	inline int* operator [] (int x) { return a[x]; }
	inline matrix (bool flag = 0) {
		memset(a, 0, sizeof a);
		if (flag) a[0][0] = a[1][1] = a[2][2] = 1;
	}
	inline friend matrix operator * (matrix a, matrix b) {
		matrix c;
		c[0][0] = a[0][0] * b[0][0] + a[0][1] * b[1][0] + a[0][2] * b[2][0];
		c[0][1] = a[0][0] * b[0][1] + a[0][1] * b[1][1] + a[0][2] * b[2][1];
		c[0][2] = a[0][0] * b[0][2] + a[0][1] * b[1][2] + a[0][2] * b[2][2];
		c[1][0] = a[1][0] * b[0][0] + a[1][1] * b[1][0] + a[1][2] * b[2][0];
		c[1][1] = a[1][0] * b[0][1] + a[1][1] * b[1][1] + a[1][2] * b[2][1];
		c[1][2] = a[1][0] * b[0][2] + a[1][1] * b[1][2] + a[1][2] * b[2][2];
		c[2][0] = a[2][0] * b[0][0] + a[2][1] * b[1][0] + a[2][2] * b[2][0];
		c[2][1] = a[2][0] * b[0][1] + a[2][1] * b[1][1] + a[2][2] * b[2][1];
		c[2][2] = a[2][0] * b[0][2] + a[2][1] * b[1][2] + a[2][2] * b[2][2];
		return c;
	}
} tr[N << 2], I(1), A, B, C;

void build(int x, int l, int r) {
	tr[x] = I;
	if (l == r) return;
	build(lson, l, mid), build(rson, mid + 1, r);
}

void modify(int x, int l, int r, int d, matrix k) {
	if (l == r) { tr[x] = k; return; }
	if (d <= mid) modify(lson, l, mid, d, k);
	else modify(rson, mid + 1, r, d, k);
	tr[x] = tr[lson] * tr[rson];
}

signed main() {
	fio >> n;
	A[0][0] = 1, A[0][1] = 0, A[0][2] = 0;
	A[1][0] = 1, A[1][1] = 1, A[1][2] = 0;
	A[2][0] = 1, A[2][1] = 1, A[2][2] = 1;
	B[0][0] = 1, B[0][1] = 0, B[0][2] = 0;
	B[1][0] = 0, B[1][1] = 0, B[1][2] = 0;
	B[2][0] = 1, B[2][1] = 1, B[2][2] = 1;
	C[0][0] = 1, C[0][1] = 1, C[0][2] = 1;
	C[1][0] = 0, C[1][1] = 0, C[1][2] = 0;
	C[2][0] = 0, C[2][1] = 0, C[2][2] = 0;
	build(1, 1, n);
	for (int i = 1; i <= n; ++i) {
		fio >> op[i], fa[i] = i;
		if (op[i] == 1) modify(1, 1, n, i, A);
		else if (op[i] == 2) modify(1, 1, n, i, B);
		else {
			fio >> x[i];
			fa[i] = fa[x[i]];
			int p = fa[i];
			vis[p] ^= 1;
			if (!vis[p]) {
				if (op[p] == 1) modify(1, 1, n, p, A);
				else if (op[p] == 2) modify(1, 1, n, p, B);
			} else modify(1, 1, n, p, I);
		}
		matrix p = C * tr[1];
		fio << p[0][0] << '\n';
	}
	return 0;
}
```
