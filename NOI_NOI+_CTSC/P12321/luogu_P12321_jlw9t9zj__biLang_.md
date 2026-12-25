# 分析
以 $1$ 为根，点 $k$ 的父亲即唯一一个编号小于自己的与其相邻的点。
记
$$f_k = |\{fa_k : 1 \leq fa_k \leq k - 1,\sqrt{k \cdot fa_k} \in \N \}|$$
考虑点 $k$ 与 $fa_k$ 连边产生的贡献的生成函数。$k$ 贡献为 $1$ 时 $fa_k$ 有 $f_k$ 种取法，贡献为 $0$ 时 $fa_k$ 有 $k - 1 - f_k$ 种取法。因此点 $k$ 的生成函数即为
$$F_k = f_k \cdot x + (k - 1 - f_k)$$
答案的生成函数即为
$$F = \prod_{k = 2}^n F_k$$
分治地合并 $F_k$，使用 Master Theorem 知
$$T(n) = 2 \cdot T \Big({n \over 2}\Big) + \Theta(n \log n) = \Theta(n \log^2 n)$$
至于 $f_k$，记 $k$ 的标准分解 $k = p_1^{\alpha_1} \cdot p_2^{\alpha_2} \cdots p_t^{\alpha_t}$，记
$$fact_k = \prod_{2 \nmid \alpha_i} p_i$$
则
$$\sqrt{k \cdot m} \in \N \iff \exist \ a \ \mathrm{s.t.} \ m = fact_k \cdot a^2$$
$a$ 可从 $1$ 遍历至 $\sqrt{k \over {fact_k}} - 1$，即
$$f_k = \sqrt{k \over {fact_k}} - 1$$
$fact$ 通过线性筛求，转移为
$$fact_{k \cdot p} =
\begin{cases}
fact_k \over p & p \mid fact_k, \\
fact_k \cdot p & p \nmid fact_k.
\end{cases}$$
# AC code
```cpp
#include <bits/stdc++.h>

namespace io
{
  char buf[1 << 20], *p1(buf), *p2(buf), c, f;
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1++)
  
  template <typename _Tp> inline void read(_Tp& x)
  { x = 0; while (f = (c == '-'), !isdigit(c = gc())); while (x = (x << 1) + (x << 3) + (c ^ 48), isdigit(c = gc())); f && (x = -x); }
  
  template <typename _Tp, typename... Args> inline void read(_Tp& x, Args&... args) { read(x), read(args...); }
  
  char pbuf[1 << 20], *pp(pbuf), sta[30], *top(sta);
#define flush() (fwrite(pbuf, 1, pp - pbuf, stdout), pp = pbuf)
#define pc(c) (pp - pbuf == 1 << 20 ? flush() : 0, *pp++ = (c))
  
  template <typename _Tp> inline void write(_Tp x)
  { while (*top++ = x % 10 ^ 48, x /= 10); while (pc(*--top), top != sta); pc('\n');}
  
  struct flusher { inline ~flusher(void) { flush(); } } ioflush;
} // namespace io

using io::read;
using io::write;

using u32 = unsigned;
using u128 = unsigned __int128;

constexpr u32 N(3e5+1), p(998244353), g(3), ig(332748118); constexpr u128 e(1), L((e << 84) / p);

inline u32 mod(const u128& x) { return x - (x * L >> 84) * p; }

u32 n, pri[N], pcnt, fact[N], rev[N << 1]; std::bitset<N> np;

struct mint { u32 x; inline mint(const u32& _ = 0) : x(_) { } };
inline mint operator + (const mint& a, const mint& b) { return (a.x + b.x < p) ? (a.x + b.x) : (a.x + b.x - p); }
inline mint operator - (const mint& a, const mint& b) { return (a.x < b.x) ? (a.x + p - b.x) : (a.x - b.x); }
inline mint operator * (const mint& a, const mint& b) { return mod(e * a.x * b.x); }
inline mint fpow(mint x, u32 y)
{ mint res(1); while (y) { if (y & 1) res = res * x; x = x * x, y >>= 1; } return res; }

using poly = std::vector<mint>;

inline u32 rev_init(const u32& n)
{
  u32 len(1), lg(0); while (len <= n) len <<= 1, lg++;
  for (u32 i(0); i < len; i++) rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << lg - 1); return len;
}

inline void NTT (poly& A, const u32& len, const u32& op)
{
  A.resize(len); for (u32 i(0); i < len; i++) if (i < rev[i]) std::swap(A[i], A[rev[i]]);
  for (u32 m(1), i, k; m < len; m <<= 1)
  {
    static mint g0, gn, x, y; g0 = fpow(op ? g : ig, (p - 1) / (m << 1));
    for (i = 0, gn = 1; i < len; i += (m << 1), gn = 1) for (k = 0; k < m; k++, gn = gn * g0)
    { x = A[i + k], y = gn * A[i + m + k], A[i + k] = x + y, A[i + m + k] = x - y; }
  }
  if (!op) { mint inv(fpow(len, p - 2)); for (mint& a : A) a = a * inv; }
}

inline poly operator * (poly A, poly B)
{
  u32 n(A.size() + B.size() - 1), len(rev_init(n)); poly res; res.resize(len);
  NTT(A, len, 1), NTT(B, len, 1); for (u32 i(0); i < len; i++) res[i] = A[i] * B[i];
  NTT(res, len, 0), res.resize(n); return res; 
}

poly f[N], ans; u32 tot;

inline poly calc(const u32& L, const u32& R)
{ if (L == R) return f[L]; return calc(L, L + R >> 1) * calc((L + R >> 1) + 1, R); }

signed main(void)
{
#ifndef ONLINE_JUDGE
  freopen("in.txt", "r", stdin), freopen("out.txt", "w", stdout);
#endif
  
  u32 k, i, sqrt, c0, c1; mint coef(1);
  
  read(n);
  
  for (k = 2; k <= n; k++)
  {
    if (!np[k]) pri[++pcnt] = k, fact[k] = k;
    for (i = 1; i <= pcnt && k * pri[i] <= n; i++)
    {
      np.set(k * pri[i]);
      fact[k * pri[i]] = (fact[k] % pri[i]) ? (fact[k] * pri[i]) : (fact[k] / pri[i]);
      if (!(k % pri[i])) break;
	}
  }
  
  for (k = 2; k <= n; k++)
  {
    c1 = std::sqrt(k / fact[k]) - 1, c0 = k - 1 - c1;
	c1 ? (f[++tot] = {c0, c1}, 0) : (coef = coef * c0, 0);
  }
  
  if (!tot) { write(coef.x); for (i = 1; i < n; i++) write(0); return 0; }
  
  ans = calc(1, tot); for (i = 0; i < ans.size(); i++) write((coef * ans[i]).x); for (i = ans.size(); i < n; i++) write(0);
  
  return 0;
}

```
