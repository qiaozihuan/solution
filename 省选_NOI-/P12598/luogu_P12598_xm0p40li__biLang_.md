# 思路
一眼莫队。$$$ \text{cnt}_x $$$ 记录 $$$ a_{l \dots r} $$$ 中 $$$ x $$$ 的出现次数，$$$ \text{freq}_x $$$ 记录 $$$ \text{cnt} $$$ 中 $$$ x $$$ 的出现次数，再实现一个桶记录所有使得 $$$ \text{freq}_x \neq 0 $$$ 的 $$$ x $$$。易证这种 $$$ x $$$ 的数量是 $$$ \mathcal{O}(\sqrt n) $$$ 的。莫队进出 $$$ \Theta(1) $$$，计算答案时直接遍历一遍桶 $$$ \mathcal{O}(\sqrt n) $$$，$$$ n $$$ 和 $$$ q $$$ 同阶，总时复 $$$ \mathcal{O}(n \sqrt n) $$$。\
强推一下一个值域较小时可用的常数极小的桶。``` bkt[], tot, pos[] ``` 中 ```tot``` 为桶中存了几个数，``` bkt[1...tot]``` 记录桶中所有的值，```x``` 在桶内时 ```pos[x]``` 满足 ``` bkt[pos[x]] = x ```，否则 ``` pos[x] = 0 ```，插入时直接 ``` bkt[++tot] = x, pos[x] = tot ```，删除时将 ```bkt[tot]``` 换至 ```pos[x]```。
# code
```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>

namespace io
{
  char buf[1 << 20], *p1(buf), *p2(buf), c;
#define gc() ((p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2)) ? EOF : *p1++)
  
  template <typename _Tp> inline void read(_Tp& x) { while (!isdigit(c = gc())); while (x = (x << 1) + (x << 3) + (c ^ 48), isdigit(c = gc())); }
  template <typename _Tp, typename... Args> inline void read(_Tp& x, Args&... args) { read(x), read(args...); }
  
  char pbuf[1 << 20], *pp(pbuf), sta[100], *p(sta);
#define flush() (fwrite(pbuf, 1, pp - pbuf, stdout), pp = pbuf)
#define pc(c) ((pp - pbuf == 1 << 20) && flush(), *pp++ = (c))
  
  template <typename _Tp> inline void write(_Tp x) { while (*p++ = x % 10 ^ 48, x /= 10); while (pc(*--p), p != sta); pc('\n'); }
  
  struct flusher { inline ~flusher(void) { flush(); } } ioflusher;
} // namespace io

using u32 = unsigned;

constexpr u32 N(2e5+1);

u32 n, q, sz, a[N], blk[N], ans[N], cnt[N], freq[N], bkt[N], tot, pos[N]; struct query { u32 L, R, id; } qr[N];

inline bool operator < (const query& a, const query& b) { return (blk[a.L] == blk[b.L]) ? ((a.R > b.R) ^ (blk[a.L] & 1)) : (a.L < b.L); }

#define push(x) (bkt[pos[x] = tot++] = x)
#define pop(x) (bkt[pos[x]] = bkt[--tot], pos[bkt[tot]] = pos[x], pos[x] = 0)
inline void add(const u32& a) { !(--freq[cnt[a]]) && pop(cnt[a]), !(freq[++cnt[a]]++) && push(cnt[a]); }
inline void del(const u32& a) { !(--freq[cnt[a]]) && pop(cnt[a]), !(freq[--cnt[a]]++) && push(cnt[a]); }

signed main(void)
{
  u32 i, j, L, R; io::read(n, q), sz = sqrt(n); for (i = j = 1; i <= n; i++) io::read(a[i]), blk[i] = j, !(i & sz) && (j++);
  for (i = 0; i < q; i++) io::read(qr[i].L, qr[i].R), qr[i].id = i; std::sort(qr, qr + q);
  for (i = 0, L = 1, R = 0, freq[0] = n, bkt[pos[0] = tot++] = 0; i < q; i++)
  {
    while (L > qr[i].L) add(a[--L]); while (R < qr[i].R) add(a[++R]); while (L < qr[i].L) del(a[L++]); while (R > qr[i].R) del(a[R--]);
    for (j = 0; j < tot; j++) (ans[qr[i].id] < bkt[j] * freq[bkt[j]]) && (ans[qr[i].id] = bkt[j] * freq[bkt[j]]);
  }
  for (i = 0; i < q; i++) io::write(ans[i]); return 0;
}

```
