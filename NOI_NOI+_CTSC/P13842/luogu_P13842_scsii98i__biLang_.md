# 分析

记 $ a < b $ 为正区间，$ b < a $ 为逆区间。乱胡一下即可发现所有被取的正区间 $ [a_i, b_i]_{i \in S} $ 满足 $ \exist \ x \ \mathrm{s.t.} \forall \ i \in S \ ; \ a_i \le x \land x \le b_i $，逆区间最多取 1 个且该逆区间 $ [b, a] \sub \bigcap_{i \in S} [a_i, b_i] $。

考虑不取逆区间时，只需找出 $ \max_x |\{i : a_i \le x \land x \le b_i\}| $，开线段树 T1 维护区间加、全局最大值即可。

对逆区间 $ [b, a] $，若 $ \exist $ 正区间 $ [a', b']  \ \mathrm{s.t.} \ [b, a] \cap [a', b'] \neq \emptyset \land [b, a] \not\sub [a', b'] $，则不选 $ [b, a] $ 选取 $ [a', b'] $ 是不劣的；若 $ \exist $ 另一逆区间 $ [b', a'] \ \mathrm{s.t.} \ [b', a'] \sub [b, a] $，则选取 $ [b', a'] $ 是不劣的。

用 ```set``` S1 维护已加入的所有正区间的端点，用 ```set<pair>``` S2 维护加入的所有逆区间，若新加入的逆区间 $ [b, a] $ 内有一正区间的端点或包含一个逆区间，则忽略该逆区间；维护一段序列 $ \{(\text{pos}, \text{val})\} $，加入逆区间 $ [b', a'] $ 时在序列 $ b' $ 处插入值 $ (a', v + 1) $，其中 $ v = |\{i : a_i \le a' \land a' \le b_i \}| $，$ v + 1 $ 代表选择该逆区间时的最大答案，由前文的忽略策略保证了正确性；加入正区间 $ [a, b] $ 时对 $ \forall \ a < i \land \text{pos}_i < b $ 执行 $ \text{val}_i \leftarrow \text{val}_i + 1 $；用线段树 T2 维护该序列。为保证加入正区间时的复杂度正确，在加入新的逆区间 $ [b, a] $ 时，在 S2 中找出所有 $ [b', a'] \supset [b, a] $ 并在 S2 与 T2 中删除，这样使得 $ \{(\text{pos}, \text{val})\} $ 中的 $ \text{pos} $ 是递增的，从而保证了加入正区间时需要修改的位置是连续的，在线段树 T2 中一次加入仅需修改 $ \mathcal{O}(\log n) $ 个节点，从而保证复杂度正确。

时复 $ \mathcal{O}(n \log n) $。

看代码更好理解。

# Code

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>

namespace io { /* 省略 */ } // namespace io

using u32 = unsigned;

constexpr u32 N{1000001};

u32 c, n; std::set<u32> S1; std::set<std::pair<u32, u32>> S2;

#define min(a, b) ((a < b) ? a : b)
#define max(a, b) ((a > b) ? a : b)
#define ls (i << 1)
#define rs (ls | 1)

class frame
{
protected :
  static u32 L[N << 3], R[N << 3];
  static void build(u32 i, u32 l, u32 r)
  { if ((L[i] = l) < (R[i] = r)) { build(ls, l, (l + r) >> 1), build(rs, ((l + r) >> 1) + 1, r); } }
public : static inline void build(void) { build(1, 1, n << 1); }
};

u32 frame::L[], frame::R[];

class tree1 : private frame
{
private :
  struct node { u32 x, lz; } tr[N << 3]; u32 l, r;
  inline void push_down(const u32 &i)
  { tr[ls].x += tr[i].lz; tr[ls].lz += tr[i].lz; tr[rs].x += tr[i].lz; tr[rs].lz += tr[i].lz; tr[i].lz = 0; }
  void modify(u32 i)
  {
    if (l <= L[i] && R[i] <= r) { tr[i].x++; tr[i].lz++; return; } if (tr[i].lz) { push_down(i); }
    if (l <= R[ls]) { modify(ls); } if (L[rs] <= r) { modify(rs); } tr[i].x = max(tr[ls].x, tr[rs].x);
  }
  void ask(u32 i) { if (L[i] == l && l == R[i]) { r = tr[i].x; return; } if (tr[i].lz) { push_down(i); } ask((l <= R[ls]) ? ls : rs); }
public :
  inline void modify(const u32 &L, const u32 &R) { l = L; r = R; modify(1); }
  inline const u32 & query(void) { return tr[1].x; } inline const u32 & query(const u32 &i) { l = i; ask(1); return r; }
} T1;

class tree2 : private frame
{
private :
  struct node { u32 mn, mx, x, lz; } tr[N << 3]; u32 l, r;
  void build(u32 i) { tr[i].mn = ~0u; if (L[i] != R[i]) { build(ls); build(rs); } }
  inline void push_down(const u32 &i)
  { tr[ls].x += tr[i].lz; tr[ls].lz += tr[i].lz; tr[rs].x += tr[i].lz; tr[rs].lz += tr[i].lz; tr[i].lz = 0; }
  void modify(u32 i)
  {
    if (R[i] < l || r < tr[i].mn) { return; } if (l <= L[i] && tr[i].mx <= r) { tr[i].x++; tr[i].lz++; return; }
    if (tr[i].lz) { push_down(i); } if (L[i] < R[i]) { modify(ls); modify(rs); tr[i].x = max(tr[ls].x, tr[rs].x); }
  }
  void insert(u32 i)
  {
    if (L[i] == l && l == R[i]) { tr[i].mn = tr[i].mx = r; tr[i].x = T1.query(l) + 1; return; } if (tr[i].lz) { push_down(i); }
    insert((l <= R[ls]) ? ls : rs); tr[i].x = max(tr[ls].x, tr[rs].x); tr[i].mn = min(tr[ls].mn, tr[rs].mn); tr[i].mx = max(tr[ls].mx, tr[rs].mx);
  }
  void del(u32 i)
  {
    if (L[i] == l && l == R[i]) { tr[i].mn = ~0u; tr[i].mx = 0; return; } if (tr[i].lz) { push_down(i); }
    del((l <= R[ls]) ? ls : rs); tr[i].x = max(tr[ls].x, tr[rs].x); tr[i].mn = min(tr[ls].mn, tr[rs].mn); tr[i].mx = max(tr[ls].mx, tr[rs].mx);
  }
public :
  inline void build(void) { build(1); } inline const u32 & query(void) { return tr[1].x; }
  inline void modify(const u32 &L, const u32 &R) { l = L; r = R; modify(1); }
  inline void insert(const u32 &L, const u32 &R) { l = L; r = R; insert(1); } inline void erase(const u32 &L) { l = L; del(1); }
} T2;

inline bool check(const u32 &a, const u32 &b)
{
  auto p0{S1.upper_bound(b)}; if (p0 != S1.end() && *p0 < a) { return false; }
  auto p1{S2.upper_bound({b, 0})}; if (p1 != S2.end() && p1 -> second < a) { return false; } return true;
}

signed main(void)
{
#ifndef ONLINE_JUDGE
  freopen("loong.in", "r", stdin); freopen("out.txt", "w", stdout);
#endif
  io::read(c, n); frame::build(); T2.build();
  for (u32 i{1}, a, b; i <= n; i++)
  {
    io::read(a, b);
    if (a < b) { T1.modify(a, b); T2.modify(a, b); S1.emplace(a); S1.emplace(b); }
    else if (check(a, b))
    {
      auto it{S2.upper_bound({b, 0})};
      if (it != S2.begin())
      { it--; while (it -> second > a) { T2.erase(it -> first); if (it == S2.begin()) { S2.erase(it); break; } it--; S2.erase(next(it)); } }
      S2.emplace(b, a); T2.insert(b, a);
    }
    io::write(max(T1.query(), T2.query()));
  }
  return 0;
}

```

该代码由于加入正区间部分常数过大会在特殊性质 B & C TLE。
