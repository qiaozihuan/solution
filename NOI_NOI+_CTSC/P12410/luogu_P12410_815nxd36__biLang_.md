卡常调试 1h，数据出锅虚空调试 1h，what can I say
# 分析
一眼根号分治，$$$ a \geq \sqrt n $$$ 时直接跳，时复 $$$ \mathcal{O}(m \cdot \sqrt n) $$$ \
$$$ a < \sqrt n $$$ 时考虑对每种 $$$ a $$$ 分开计算，从 $$$ 1 $$$ 到 $$$ n $$$插入 $$$ c_i $$$，对每个 $$$ a $$$ 的模需要对 $$$ k \in [1, {n \over a}] $$$ 实现 $$$ \Theta(1) $$$ 插入与 $$$ \mathcal{O}(\sqrt n) $$$ 区间 min，分块的时复。有个很好的性质：每次插入的数字是越来越大的，于是可以每块存一个双端队列，节点存 $$$ c $$$ 与节点插入时 $$$ c $$$ 的位置，插入于队尾，队头存储的位置与 $$$ c $$$ 实际位置不符实弹出，则队头存的位置即全块最小。初始时需插入所有数字，位置设 $$$ 0 $$$。\
被卡常了，优化一下：每个 $$$ a $$$ 设置不同的块长，块内数字个数为 $$$ \Theta({B \over a}) $$$ 个，共 $$$ \Theta({n \over B}) $$$，取 $$$ B = \sqrt{a \cdot n} $$$ 最优；若一种 $$$ a $$$ 的所有询问暴力处理只跳 $$$ \mathcal{O}(n) $$$ 个点，则这些询问暴力处理
# code
```cpp
#include <bits/stdc++.h>

namespace io
{
  char buf[1 << 20], *p1(buf), *p2(buf), c;
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1++)
  
  template <typename _Tp> inline void read(_Tp& x) { x = 0; while (!isdigit(c = gc())); while (x = (x << 1) + (x << 3) + (c ^ 48), isdigit(c = gc())); }
  
  template <typename _Tp, typename... Args> inline void read(_Tp& x, Args&... args) { read(x), read(args...); } 
}

using u32 = unsigned;

constexpr u32 N(5e5+1), SQ(710);

u32 n, m, sq, blk[N], L[SQ], R[SQ], c[N], lst[N]; struct { u32 l, r, x, y, u, v, a, b; } q[N]; std::vector<u32> qr[SQ], in[N]; std::bitset<N> ans;
struct data { u32 c, lst; inline data(const u32& x, const u32& i) : c(x), lst(i) { } inline ~data(void) = default; };
struct list
{
  struct node { node* nxt; data x; inline node(const u32& c, const u32& i) : nxt(nullptr), x(c, i) { } } *head, *tail;
  inline list(void) { head = tail = nullptr; } inline const data& back(void) const { return tail -> x; }
  inline void emplace(const u32& x, const u32& i)
  { node* nw = new node(x, i); if (head == nullptr) head = tail = nw; else head -> nxt = nw, head = nw; }
  inline void pop(void) { node* tmp(tail -> nxt); delete tail; tail = tmp; }
  inline void clear(void) { while (tail != nullptr) pop(); head = nullptr; }
} que[SQ][SQ];

signed main(void)
{
#ifndef ONLINE_JUDGE
  freopen("in.txt", "r", stdin), freopen("out.txt", "w", stdout);
#endif
  u32 i, j, l, r, x, y, a, b, u, v; io::read(n, m); for (i = 1; i <= n; i++) io::read(c[i]);
  
  for (i = j = 1, L[1] = 1; i < N; i++) blk[i] = j, R[j] = i, !(i % SQ) && (L[++j] = i + 1);
  
  for (i = 1; i <= m; i++)
  {
    io::read(l, r, x, y, a, b), b %= a, u = (x - b + a - 1) / a, v = (y - b) / a, q[i] = {l, r, u * a + b, v * a + b, u, v, a, b};
    (y < b || u > v) ? (void)ans.set(i) : qr[(a < SQ) ? a : 0].emplace_back(i);
  }
  
  for (a = 1; a < SQ; a++) if (!qr[a].empty())
  {
    x = 0; for (const auto& id : qr[a]) x += q[id].v - q[id].u + 1; if (x > (N << 3)) continue;
    for (const auto& id : qr[a]) qr[0].emplace_back(id); qr[a].clear(), qr[a].shrink_to_fit();
  }
  
  if (!qr[0].empty())
  {
    for (const auto& id : qr[0]) in[q[id].r].emplace_back(id);
    for (i = 1; i <= n; in[i].clear(), in[i].shrink_to_fit(), i++)
    {
      lst[c[i]] = i; for (const auto& id : in[i]) [&](void) -> bool
      { for (x = q[id].u; x <= q[id].v; x++) if (lst[x * q[id].a + q[id].b] < q[id].l) return false; return true; } () && (ans.set(id), 0);
    }
  }
  
  for (a = 1; a < SQ; a++) if (!qr[a].empty())
  {
    for (i = j = 1, sq = sqrt(a * n); i < N; i++) blk[i] = j, R[j] = i, !(i % sq) && (L[++j] = i + 1);
    for (const auto& id : qr[a]) in[q[id].r].emplace_back(id); for (i = 0; i < a; i++) for (j = 1; j <= blk[N-1]; j++) que[i][j].clear();
    memset(lst, 0, sizeof lst); for (x = 1; x < N; x++) que[x % a][blk[x]].emplace(x, 0);
	for (i = 1; i <= n; in[i].clear(), in[i].shrink_to_fit(), i++)
    {
      lst[c[i]] = i; auto& Q(que[c[i] % a][blk[c[i]]]); Q.emplace(c[i], i); while (Q.back().lst < lst[Q.back().c]) Q.pop();
      for (const auto& id : in[i]) [&](void) -> bool
      {
  for (x = blk[q[id].x] + 1; x < blk[q[id].y]; x++) if (que[q[id].b][x].back().lst < q[id].l) return false;
  for (x = q[id].v; x < N && L[blk[q[id].y]] <= x * a + q[id].b; x--) if (lst[x * a + q[id].b] < q[id].l) return false;
  for (x = q[id].u; x * a + q[id].b <= R[blk[q[id].x]]; x++) if (lst[x * a + q[id].b] < q[id].l) return false; return true;
      } () && (ans.set(id), 0);
    }
  }
  
  for (i = 1; i <= m; i++) puts(ans[i] ? "YES" : "NO");

  return 0;
}

```
