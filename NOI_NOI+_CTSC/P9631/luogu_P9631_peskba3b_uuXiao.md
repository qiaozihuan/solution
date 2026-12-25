对于操作 $1$ 直接套上[吉司机线段树](https://oi-wiki.org/ds/seg-beats/)即可。

对于操作 $2$，考虑 nim 游戏的解决方案。

考虑异或运算，因为获得二进制下每位的奇偶情况有利于我们判断。

若异或和 $s=a_l \oplus a_{l+1} \oplus \dots \oplus a_r=0$，则先手必输。

反之后手必输。此时我们考虑取完后使 $s'=0$，设取走 $k$ 个石子，必然有 $s \oplus k \leq k$，因为这一操作的意义就是在 $k$ 上取走二进制位数上的 $1$，使本来对于所有堆来说每一位上的奇数个 $1$ 去掉 $1$ 个，变为偶数个。这样是为了使最终局面每一位上都是 $0$ 个 $1$，即率先全部取完。因此要求的就是满足 $a_i \oplus s \leq s$ 的个数，这时可以对第 $i$ 堆进行取走操作。

挂上赛时队友 [Zzzcr](https://www.luogu.com.cn/user/761491) 的代码。orz。

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace IO {
#define _r return *this
	constexpr int S = (1 << 21), dgt = 2, ir = 1; char b[S], *p1 = b, *p2 = b, pb[S], *p = pb;
  void Fl() { fwrite(pb, 1, p - pb, stdout), p = pb; }
#define _R Fr &operator>>
  struct Fr { bool _b(char c) { return c == ' ' || c == '\n' || c == '\r' || c == '\t'; }
  char gc() { if (p1 == p2) p2 = (p1 = b) + fread(b, 1, S, stdin); return p1 == p2 ? ' ' : *p1++; }
  template <class T> _R(T &x) { char c = gc(); T f = 1;
		for (x = 0; !isdigit(c);) { if(c == '-') f = -1; c = gc(); }
    while (isdigit(c)) x = (x * 10) + (c ^ 48), c = gc(); x *= f; _r; }
  _R(char *s) { int l = 0; char c; operator>>(c); for (; !_b(c); s[l++] = c, c = gc()) ; s[l] = '\0'; _r; }
  _R(string &s) { s = ""; char c = gc(); while(_b(c)) c = gc(); while(!_b(c)) s += c, c = gc(); _r; }
	_R(double &x) { double t = 1, s = 0; char c = gc(); for (x = 0; !isdigit(c); c = gc()) s = (c == '-');
		for (; isdigit(c); c = gc()) x = x * 10 + (c - 48);
		if (c == '.') for (c = gc(); isdigit(c); c = gc()) x += (t /= 10.0) * (c - 48), s && (x = -x); _r; }
  _R(char &c) { do c = gc(); while (_b(c)); _r; } } in;
#define _W Fw &operator<<
  struct Fw { void pt(char c) { *p++ = c; if (p - pb == S) Fl(); }
  template <class T> _W(T x) { if (!x) { pt(48); _r; } x < 0 && (pt('-'), x = -x); int s[64], t = 0;
		while (x) s[++t] = x % 10, x /= 10; while (t) pt(s[t--] + 48); _r; }
  _W(char c) { pt(c); _r; }
	_W(const char *s) { operator<<((char *)s); _r; }
	_W(char *s) { int c = 0; while (s[c]) pt(s[c++]); _r; }
	_W(double x) { int k = 0; x < 0 && (pt('-'), x = -x), ir && (x += 5 * pow(10, -dgt - 1)),
  	operator<<(int(x)), pt('.'), x -= int(x);
		while (k++ < dgt) pt(int(x *= 10) + 48), x -= int(x); _r; }
	_W(string s) { for(int i = 0; s[i] != '\0'; ++i) pt(s[i]); _r; }
	~Fw() { Fl(); } } out;
} using IO::in; using IO::out; // by zzzcr
namespace zzzcr {
#define _f(i, a, b) for (int i = a; i <= b; ++i)
#define _d(i, a, b) for (int i = a; i >= b; --i)
#define l(w) t[w].l
#define r(w) t[w].r
#define m(w) t[w].m
#define mn(w) t[w].mn
#define c(w) t[w].c
#define s(w) t[w].s
#define tag(w) t[w].tag
#define sc(A) scanf("%d",&A)
#define put(A) printf("%d\n",A)
inline int ls(int p) { return p << 1; }
inline int rs(int p) { return p << 1 | 1; }
using namespace std;
constexpr int N = 2e5 + 10, inf = 1.1e9;
int n, q, a[N];
struct wy {
	int l, r, m, c, mn, s, tag, b[32];
} t[N << 2];
inline void pushup(int p)
{
	if (m(ls(p)) == m(rs(p))) {
		m(p) = m(ls(p)), c(p) = c(ls(p)) + c(rs(p));
		mn(p) = min(mn(ls(p)), mn(rs(p)));
	} else {
		if (m(ls(p)) < m(rs(p))) {
			m(p) = m(ls(p)), c(p) = c(ls(p));
			mn(p) = min(mn(ls(p)), m(rs(p)));
		} else {
			m(p) = m(rs(p)), c(p) = c(rs(p));
			mn(p) = min(mn(rs(p)), m(ls(p)));
		}
	}
	s(p) = s(ls(p)) ^ s(rs(p));
	_f(i, 0, 29) t[p].b[i] = (t[ls(p)].b[i] + t[rs(p)].b[i]);
}
inline void build(int p, int l, int r)
{
	l(p) = l, r(p) = r, tag(p) = -1;
	if (l == r) {
		m(p) = a[l], mn(p) = inf;
		c(p) = 1, s(p) = a[l];
		_f(i, 0, 29) t[p].b[i] = (a[l] >> i) & 1;
		return;
	}
	int mid = (l + r) >> 1;
	build(ls(p), l, mid), build(rs(p), mid + 1, r);
	pushup(p);
}
inline void pushdown(int p)
{
	int x = tag(p); tag(p) = -1;
	if (m(ls(p)) < x) {
		_f(i, 0, 29) t[ls(p)].b[i] += (((x >> i) & 1) - ((m(ls(p)) >> i) & 1)) * c(ls(p));
		if (c(ls(p)) & 1)
			s(ls(p)) = s(ls(p)) ^ m(ls(p)) ^ x;
		m(ls(p)) = x, tag(ls(p)) = x;
	} if (m(rs(p)) < x) {
		_f(i, 0, 29) t[rs(p)].b[i] += (((x >> i) & 1) - ((m(rs(p)) >> i) & 1)) * c(rs(p));
		if (c(rs(p)) & 1) s(rs(p)) = s(rs(p)) ^ m(rs(p)) ^ x;
		m(rs(p)) = x, tag(rs(p)) = x;
	}
}
inline void modify(int p, int l, int r, int x)
{
	if (l <= l(p) && r >= r(p)) {
		if (m(p) >= x) return;
		if (mn(p) >= x) {
			_f(i, 0, 29) t[p].b[i] += (((x >> i) & 1) - ((m(p) >> i) & 1)) * c(p);
			if (c(p) & 1) s(p) = s(p) ^ m(p) ^ x;
			m(p) = x, tag(p) = x;
			return;
		}
	}
	int mid = (l(p) + r(p)) >> 1;
	if (tag(p) != -1) pushdown(p);
	if (l <= mid) modify(ls(p), l, r, x);
	if (r > mid) modify(rs(p), l, r, x);
	pushup(p);
}
inline int query(int p, int l, int r)
{
	if (l <= l(p) && r >= r(p)) return s(p);
	int mid = (l(p) + r(p)) >> 1;
	if (tag(p) != -1) pushdown(p);
	if (r <= mid) return query(ls(p), l, r);
	if (l > mid) return query(rs(p), l, r);
	return query(ls(p), l, r) ^ query(rs(p), l, r);
}
inline int query(int p, int l, int r, int x)
{
	if (l <= l(p) && r >= r(p)) return t[p].b[x];
	int mid = (l(p) + r(p)) >> 1;
	if (tag(p) != -1) pushdown(p);
	if (r <= mid) return query(ls(p), l, r, x);
	if (l > mid) return query(rs(p), l, r, x);
	return query(ls(p), l, r, x) + query(rs(p), l, r, x);
}
int main()
{
	in >> n >> q;
	_f(i, 1, n) in >> a[i];
	build(1, 1, n);
	_f(i, 1, q)
	{
		int op, l, r, x;
		in >> op >> l >> r >> x;
		if (op & 1) modify(1, l, r, x);
		else {
			int ret = query(1, l, r) ^ x, res;
			if (!ret) {
				out << 0 << '\n';
				continue;
			}
			_f(j, 0, 29) if ((ret >> j) & 1) res = j;
			out << query(1, l, r, res) + ((x >> res) & 1) << '\n';
		}
	}
	return 0;
}} // namespace zzzcr
signed main() { zzzcr::main(); return 0; }
```
