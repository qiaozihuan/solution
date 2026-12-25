### [P17300 [ICPC 2026 Xi'an I] Transform](https://www.luogu.com.cn/problem/P17300)

首先考虑一个特殊情况：如果集合初始为空，该如何得到 $k$？最后一次操作之前需要有 $0\sim k - 1$。设 $f_k$ 表示得到 $k$ 的最少操作次数，则 $f_k = f_0 + \cdots + f_{k - 1} + 1$，其中 $f_0 = 1$。这是非常经典的 $f_k = 2 ^ k$。

首先认为答案是 $2 ^ k$。接下来我们看集合里面哪些数可以在构建 $k$ 的过程中被用上。如果 $x$ 被用上，那么可以少操作 $2 ^ x$ 次。

$k$ 需要 $0\sim k - 1$ 各一个。如果有 $k - 1$，则至多一个 $k - 1$ 可以被用上；否则因为 $k - 1$ 额外需要 $0\sim k - 1$ 各一个，所以算下来要 $0\sim k - 2$ 各两个，以此类推。

从 $k - 1$ 到 $0$ 枚举每个 $x$。设 $c$ 表示当前需要 $0\sim x$ 各 $c$ 个，则至多 $d = \min(c, c_x)$ 个 $x$ 可以被用上，其中 $c_x$ 表示集合内 $x$ 的个数。此时令答案减去 $d\times 2 ^ x$。因为还要 $c - d$ 个 $x$，也就是还要 $c - d$ 个 $0\sim x - 1$，所以让 $c$ 加上 $c - d$。

问题在于 $k$ 可以很大。此时我们应该想一想为什么要枚举 $x$：尽管没有出现的 $x$ 不会产生任何贡献，但它会影响到 $c$，继而影响到 $x - 1$ 的 $d$。不过，很容易注意到每个 $c_x = 0$ 都会让 $c$ 翻倍，且一旦 $c\geq n$，则接下来的 $d$ 只会取到 $c_x$，而和 $c$ 无关。进入这种情况就可以认为 $d = c_x$，跳过那些没有出现的 $x$。

注意集合可以有 $\geq k$ 的元素。此时需要特判：如果 $n = 1$ 且只有 $k$ 则答案为 $0$。如果 $0\sim k - 1$ 都有，那么当没有 $k$ 时答案为 $1$，否则答案为 $2$（操作所有 $k$ 得到的结果一定不是 $k$，然后再操作所有数）。其它情况 $\geq k$ 的部分可以随着某次操作被消灭掉，这样就归约到了上述问题。

时间复杂度 $\mathcal{O}(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int mod = 998244353;
constexpr int N = 5e5 + 5;
int ksm(int a, int b) {
  int s = 1;
  while(b) {
    if(b & 1) s = 1ll * s * a % mod;
    a = 1ll * a * a % mod, b >>= 1;
  }
  return s;
}
void solve() {
  int n, k, a, ok = 1;
  cin >> n >> k;
  map<int, int> mp;
  for(int i = 1; i <= n; i++) cin >> a, mp[a]++;
  if(n == 1 && mp[k] == 1) return cout << "0\n", void();
  for(int i = 0; i < k && ok; i++) ok &= mp[i] > 0;
  if(ok) return cout << 1 + (mp[k] > 0) << "\n", void();
  int ans = ksm(2, k), c = 1, las = k - 1;
  for(auto it = mp.rbegin(); it != mp.rend(); it++) {
    if(it->first >= k) continue;
    int x = it->first;
    while(las > x && c < n) las--, c <<= 1;
    int d = min(c, it->second);
    ans = (ans + mod - 1ll * d * ksm(2, x) % mod) % mod;
    c = min(n, c + c - d), las = x - 1;
  }
  cout << ans << "\n";
  
}
int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int T;
  cin >> T;
  while(T--) solve();
  return 0;
}
```
