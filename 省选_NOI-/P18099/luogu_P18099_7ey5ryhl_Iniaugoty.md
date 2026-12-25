vp 的时候想起来 dapingguo8 说这场通信是他的，所以写了一个符合对于出题人刻板印象的魔怔做法，毫无悬念拿下 QOJ 最劣解。

取一个常数 $k$ 分块，考虑爆搜出前 $2^k$ 个长度为 $\lfloor \frac {3k} 2 \rfloor$ 的合法串，将所有长度为 $k$ 的普通串映射到他们。块间也有限制，具体来说钦定一下合法串的要求是：

- 不存在连续三个相邻字符

- 最后两个字符不同

- 开头两个字符不同时为 $0$

从前往后编码的时候如果上一个块的最后一个字符是 $1$ 就把当前块取反，这样肯定满足限制。

还有一个问题是 $k$ 取奇数下取整会小一点，或者最后一个块不完整长度比较短，导致可能合法串个数不够用，那直接把多出来的部分放进第一个块里。还有一个问题是 $n$ 可能很小。所以其实要对 $[1, 2k-1]$ 都爆搜一遍，$k \neq 12$ 时不需要限制开头字符因为不可能不是第一个块，$k < 12$ 时不需要限制末尾字符因为只有一个块。

爆搜写好之后会发现 $k$ 至少取 $12$，不然合法个数不够，刚好这时候时间也可以接受，复杂度大概是 $O(4^k \text{poly}(k))$，但我都爆搜了这重要吗能跑就行了。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define dF(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
using i64 = long long;
const int V = 5e5, N = 1e6 + 5;

int f[N], g[N], op;
vector<i64> p[24];

void mian() {
  if (op == 1) {
    int n, m; string s; cin >> n >> s;
    m = f[n], cout << m << "\n";
    vector<int> a(n / 12, 12);
    if (n <= 11) a = {n};
    else a[0] += n % 12;
    int r = -1, fl = 0;
    for (int k : a) {
      i64 x = 0, y;
      F(i, r + 1, r + k) x = (x << 1) + s[i] - '0';
      y = p[k][x];
      dF(i, f[k] - 1, 0) cout << ((y >> i & 1) ^ fl);
      r += k, fl ^= y & 1;
    }
    cout << endl;
  }
  else {
    int n, m; string t; cin >> m >> t;
    n = g[m], cout << n << "\n";
    vector<int> a(n / 12, 12);
    if (n <= 11) a = {n};
    else a[0] += n % 12;
    int r = -1, fl = 0;
    for (int k : a) {
      i64 x, y = 0;
      F(i, r + 1, r + f[k]) y = (y << 1) + ((t[i] - '0') ^ fl);
      x = lower_bound(p[k].begin(), p[k].end(), y) - p[k].begin();
      dF(i, k - 1, 0) cout << (x >> i & 1);
      r += f[k], fl ^= y & 1;
    }
    cout << endl;
  }
}

void dfs(int x, int n, int m, i64 s, int &cur) {
  if (n == 12 && x < m - 2 && (s >> m - 1 & 1) == 0 && (s >> m - 2 & 1) == 0) return ;
  if (n >= 12 && x < 0 && (s >> 1 & 1) == (s & 1)) return ;
  if (x < 0) return p[n][cur++] = s, void();
  if (x < m - 2 && (s >> x + 1 & 1) == (s >> x + 2 & 1))
    dfs(x - 1, n, m, s + (((i64) !(s >> x + 1 & 1)) << x), cur);
  else {
    dfs(x - 1, n, m, s, cur);
    if (cur == (1 << n)) return ;
    dfs(x - 1, n, m, s + (1ll << x), cur);
  }
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  F(i, 1, V) f[i] = i + (i >> 1), g[f[i]] = i;
  F(n, 1, 23) {
    int m = f[n], cur = 0;
    p[n].resize(1 << n);
    dfs(m - 1, n, m, 0, cur);
    assert(cur == (1 << n));
  }
  int _; cin >> _ >> op; while (_--) mian();
  return 0;
}
```
:::
