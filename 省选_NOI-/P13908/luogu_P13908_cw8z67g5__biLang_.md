难度：删边策略 $ >> $ 数据结构。

# 分析

先将边排序。发现逆过程很好维护，考虑可撤销并查集，逆序全部合并后再撤销，这样即可得到删边后的连通块大小。加点权操作在并查集的根上打标记即可。思路非常简单，实现也非常简单。时复 $ \mathcal{O}(n \log n) $。

# Code

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>

namespace io
{
  char buf[1 << 20], *p1(buf), *p2(buf), c;
#define gc() ((p1 == p2) && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1++)
  
  template <typename _Tp> inline void read(_Tp &x)
  { x = 0; while (!isdigit(c = gc())) { } while (x = (x << 1) + (x << 3) + (c ^ 48), isdigit(c = gc())) { } }
  template <typename _Tp, typename... Args> inline void read(_Tp &x, Args&... args) { read(x), read(args...); }
  
  char pbuf[1 << 20], *pp(pbuf), sta[30], *p(sta);
#define flush() (fwrite(pbuf, 1, pp - pbuf, stdout), pp = pbuf)
#define pc(c) ((pp - pbuf == 1 << 20) && flush(), *pp++ = (c))
  
  template <typename _Tp> inline void write(_Tp x)
  { while (*p++ = x % 10 ^ 48, x /= 10); while (pc(*--p), p != sta); pc('\n'); }
  
  struct flusher { inline ~flusher(void) { flush(); } } ioflush;
} // namespace io

using u32 = unsigned; using u64 = unsigned long long;

constexpr u32 N{100001};

u32 n; struct edge { u32 u, v, c, i; } e[N]; u32 fa[N], sz[N], sta[N], *tp{sta}; u64 sum, v[N], tg[N], ans;

inline u32 find(u32 x) { while (fa[x] != x) { x = fa[fa[x]]; } return x; }

signed main(void)
{
#ifndef ONLINE_JUDGE
  freopen("in.txt", "r", stdin); freopen("out.txt", "w", stdout);
#endif
  io::read(n); for (u32 i{1}; i < n; i++) { io::read(e[i].u, e[i].v, e[i].c); e[i].i = i; }
  std::sort(e + 1, e + n, [&](const edge &a, const edge &b) { return (a.c == b.c) ? (a.i < b.i) : (a.c > b.c); });
  for (u32 i{1}; i <= n; i++) { fa[i] = i; sz[i] = 1; }
  for (u32 i{n - 1}; i; i--)
  {
    u32 x{find(e[i].u)}, y{find(e[i].v)}; if (sz[x] < sz[y]) { std::swap(x, y); }
    fa[y] = x; sz[x] += sz[y]; *tp++ = y;
  }
  for (u32 i{1}; i < n; i++)
  {
    const u32 &y{*--tp}, x{fa[y]}; fa[y] = y; sz[x] -= sz[y]; u64 u, w; io::read(u, w); u ^= sum; w ^= sum;
    tg[y] = tg[x] + 1ull * sz[x] * e[i].c; tg[x] += 1ull * sz[y] * e[i].c; const u64 &Tg{tg[find(u)]};
    sum = sum + 2ull * sz[x] * sz[y] * e[i].c - v[u] - Tg + w; v[u] = w - Tg; ans ^= sum;
  }
  io::write(ans);
  return 0;
}

```

按秩合并常数非常小。目前 rk1。
