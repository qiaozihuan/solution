题意相当于找一个 $s$ 最长的子串 $s[l,l+2k-1]$，满足 $\forall i \in [0,k-1]$ 均满足 $s_i=s_{i+k}$，这里的等于是把 `?` 替换后意义下的相等。

考虑贪心的倒序枚举 $k$，对于当前的 $k$ 检查是否合法。记 $C_{k,i}$ 表示长度为 $2k$ 时 $s_i$ 是否不等于 $s_{i+k}$，那么一段 $[l,l+k-1]$ 合法等价于 $\forall i \in [l,l+k-1]$ 均有 $C_{k,i}=0$，此时问题转化为找 $C_k$ 中长度 $\ge k$ 的连续 $0$。

考虑如何维护连续 $0$，不妨构造两个 `std::bitset` 分别维护 $s_i$ 是否为 $0$ 或 $1$，那么 $C_k$ 可以通过这两个 `std::bitset` 位运算得到。

如果对于每个 $k$ 都暴力 $\mathcal O(n)$ 扫一遍的话是 $\mathcal O(n^2)$ 的，不妨 $w=64$ 位一块检查最高位和最低位的 $1$ 的位置，中间的 $1$ 用 `__builtin_ctzll` 枚举判断即可，这样是 $\mathcal O(\frac{n^2}w)$ 的。

由于 `__builtin_ctzll` 和 `__builtin_clzll` 的问题，我们需要手写 `std::bitset`。

```cpp
#include <bits/stdc++.h>
using u64 = uint64_t;
constexpr int maxn = 1e5 + 5;
constexpr int w = 64;

int n;
std::string s;

constexpr int bit_siz(int u){ return (u + w - 1) / w; }

constexpr int bit_idx(int u){ return u / w; }

constexpr int bit_pos(int u){ return u % w; }

struct Bitset{
  u64 bit[bit_siz(maxn)];

  Bitset(){ std::memset(bit, 0, sizeof bit); }

  void set1(int u){ bit[bit_idx(u)] |= (1ull << bit_pos(u)); }

  void set0(int u){ bit[bit_idx(u)] &= ~(1ull << bit_pos(u)); }

  bool val(int u) const { return (bit[bit_idx(u)] >> bit_pos(u)) & 1ull; }

  Bitset operator & (const Bitset &other) const {
    Bitset res;
    for (int i = 0; i < bit_siz(n); i++) res.bit[i] = bit[i] & other.bit[i];
    return res;
  }

  Bitset operator | (const Bitset &other) const {
    Bitset res;
    for (int i = 0; i < bit_siz(n); i++) res.bit[i] = bit[i] | other.bit[i];
    return res;
  }

  Bitset operator ^ (const Bitset &other) const {
    Bitset res;
    for (int i = 0; i < bit_siz(n); i++) res.bit[i] = bit[i] ^ other.bit[i];
    return res;
  }

  Bitset operator << (const int &u) const {
    Bitset res;

    if (u >= n || u < 0) return res;

    u64 lst = 0;
    for (int i = 0; i + bit_idx(u) < bit_siz(n); i++){
      res.bit[i + bit_idx(u)] = lst | (bit[i] << bit_pos(u));
      if (bit_pos(u)) lst = bit[i] >> (w - bit_pos(u));
    }

    if (bit_pos(n)) res.bit[bit_siz(n) - 1] &= (1ull << bit_pos(n)) - 1;
    return res;
  }

  Bitset operator >> (const int &u) const {
    Bitset res;

    if (u >= n || u < 0) return res;

    u64 lst = 0;
    for (int i = bit_siz(n) - 1; i >= bit_idx(u); i--){
      res.bit[i - bit_idx(u)] = lst | (bit[i] >> bit_pos(u));
      if (bit_pos(u)) lst = bit[i] << (w - bit_pos(u));
    }

    return res;
  }
};

void Main(){
  Bitset pos0, pos1;

  std::cin >> n >> s;
  for (int i = 0; i < n; i++)
    if (s[i] == '0') pos0.set1(i);
    else if (s[i] == '1') pos1.set1(i);

  int ans = 0;
  for (int k = (n >> 1); k; k--){
    Bitset C = (pos0 & (pos1 >> k)) | (pos1 & (pos0 >> k));

    int lim = n - k - 1;
    bool flag = false; int cur = 0;

    if (lim < 0) continue;

    for (int b = 0; b <= bit_idx(lim) && !flag; b++){
      u64 x = C.bit[b];
      int Max = (b == bit_idx(lim)) ? bit_pos(lim) : (w - 1);
      if (Max < 63) x &= (1ull << (Max + 1)) - 1;

      if (!x){
        cur += Max + 1;
        if (cur >= k){ flag = true; break; }
        continue; 
      }

      int fst1 = __bultin_ctzll(x);
      if (cur + fst1 >= k){ flag = true; break; }
      cur = 0;

      int lst1 = std::min(Max, w - 1 - __builtin_clzll(x));
      if (k <= w){
        u64 tmp = x & (x - 1);
        int pre = fst1;
        while (tmp){
          int p = __builtin_ctzll(tmp);
          if (p - pre - 1 >= k){ flag = true; break; }
          pre = p; tmp &= tmp - 1;
        }

        if (flag) break;
      }

      cur = Max - lst1;
      if (cur >= k){ flag = true; break; }
    }

    if (flag){ ans = k; break; }
  }
  
  std::cout << ans << std::endl;
}

int main() {

  std::ios::sync_with_stdio(false); std::cin.tie(nullptr); std::cout.tie(nullptr);
  int t; std::cin >> t;

  while (t--) Main();

  return 0;
}
```
