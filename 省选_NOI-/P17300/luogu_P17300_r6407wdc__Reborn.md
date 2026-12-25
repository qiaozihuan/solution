::::info[修改情况]
已经过审，经评论提醒修改了原本有关复杂度的错误分析，并重新交审。
::::
分享一下自己的神秘做法。

考虑把 $k$ 的需求建成一棵树。定义 $f(k)$ 表示这棵树，那么 $f(k)$ 为这样构造的（定义 $p(k)$ 为 $k$ 的需求树的根节点）：

- 先建立 $k$ 棵树 $f(0),f(1),...,f_(k-1)$。
- 连接 $(k,p(0)),(k,p(1)),\ldots,(k,p(k-1))$。

$f(0)$ 为单个节点 $0$。容易归纳出 $f(k)$ 的节点个数为 $2^k$。树的节点数**大部分时候**也就是我们的操作次数。问题转化为最小化节点数。

考虑到有一些已知节点了怎么做。发现 $a_i$ 的效果等价于可以将树上值为 $a_i$ 的子树删掉。但是，特别地，这个 $a_i$ 要满足 $a_i<k$。原因大概是，其实 $a_i \ge k$ 的是累赘部分，你需要一次操作把他们删掉，尤其是 $a_i=k$ 的部分，考虑 $a_i>k$ 其实只要操作次数 $\ge 1$，你就可以顺便把他们扔到任何一次操作里不影响结果，特判操作次数 $=0$ 是简单的。

然后如果存在 $a_i=k$ 的话特判一下操作次数 $=1$ 即可。否则一定可以扔在某一次和并里，不影响结果。

现在考虑只有 $a_i<k$ 的情形。不难想到从大往小做，每次能删就删。怎么计算到底值为 $t$ 的子树删了多少个呢？简单观察发现 $p$ 子树内值为 $t(t<p)$ 的子树个数为 $2^{p-t-1}$ 个，减去即可。容易把这个式子写作 $(\sum 2^p) \times 2^{-t-1}$，这样可以快速计算。

然后问题是我们必须取模，那么可能会误判能不能删。实际上我们只需要判断等不等于 $0$。多几个随机模数即可。复杂度 $O(n \log n+n \log k)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
using i128 = __int128_t;
constexpr int N = 5e5;
ll mod[2], n, k, s[N + 5], b[N + 5];
ll qpow(ll x, ll y, int p) {
  ll ans = 1;
  while(y) {
    if(y & 1) ans = (i128)ans * x % mod[p];
    x = (i128)x * x % mod[p], y >>= 1;
  } return ans;
}
void solve() {
  cin >> n >> k;
  for(int i = 1; i <= n; ++i) cin >> s[i];
  sort(s + 1, s + n + 1);
  if(n == 1 && s[1] == k) {cout << 0 << '\n'; return; }
  if(k == 0) {
    if(s[1] > 0) {cout << 1 << '\n'; return; }
    cout << 2 << '\n'; return;
  }
  ll t[2], dt = 0;
  for(int p = 0; p < 2; ++p) t[p] = qpow(2, k, p);
  bool fl = 1;
  for(int i = n; i >= 1; --i) {
    if(s[i] >= k) {
      if(s[i] == k) fl = 0;
      continue;
    }
    ll pw[2], pd[2];
    for(int p = 0; p < 2; ++p) {
      pw[p] = qpow(2, s[i], p);
      pd[p] = (t[p] + mod[p] - (i128)dt * pw[p] % mod[p]) % mod[p];
    }
    if(pd[0] || pd[1]) {
      for(int p = 0; p < 2; ++p) (t[p] += mod[p] - pw[p]) %= mod[p];
      ++dt;
    }
    if(i == 1 || s[i] != s[i - 1]) {
      if(i != 1) dt = 0;
    }
  }
  if(s[n] < k || fl) {cout << t[0] << '\n'; return;}
  if(k <= n) {
    for(int i = 0; i <= n; ++i) b[i] = 0;
    for(int i = 1; i <= n; ++i) if(s[i] <= n) b[s[i]] = 1;
    bool sc = 1;
    for(int i = 0; i < k; ++i) if(b[i] == 0) sc = 0;
    if(sc == 1) {
      cout << 2 << '\n'; return;
    }
  }
  cout << t[0] << '\n';
}
int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  mod[0] = 998244353;
  mt19937_64 rnd(chrono::steady_clock::now().time_since_epoch().count());
  mod[1] = ((rnd() % (1ll << 60)) + (1ll << 60)) | 1;
  int t; cin >> t;
  while(t--) solve();
  return 0;
}
```
正解应该是考虑把这个过程倒着做，规避了不好判定 $0$ 的问题。
