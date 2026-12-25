和 [ABC458F](https://www.luogu.com.cn/problem/AT_abc458_f) 的编辑距离不到二十字节。

## 题意简述
给定 $q$ 个字符串 $s_1,s_2,\dots,s_q$，问有多少个长度为 $n$ 的字符串使得这 $q$ 个字符串都不是它的子串。

## 思路
看到多模匹配，先把 AC 自动机建出来。定义“不合法结点”为它本身和 fail 祖先没有插入的字符串。

一个字符串符合要求，当且仅当它在匹配的过程中没有遇到任何不合法结点。由于这个结点与如何走过来的无关，可以设 $dp_{i,u}$ 表示第 $i$ 位，正在结点 $u$ 的方案数。

这样直接做是 $O(n \sum |s_i|)$ 的。考虑矩阵快速幂优化。

设转移矩阵 $A$ 满足 $A_{u,v}$ 为从 $u$ 结点一步到达 $v$ 结点的方案数（$u$ 和 $v$ 均不是“不合法结点”），也就是 $u$ 有多少个儿子是 $v$。则 $A^n$ 就是走 $n$ 步的方案数。由于 AC 自动机的匹配从根节点开始，所以最终的答案是 $\sum A^n_{1,i}$。

由于 AC 自动机有 $O(\sum |s_i|)$ 个结点，时间复杂度为 $O((\sum |s_i|)^3 \log n)$。
## 代码
我的写法以 $1$ 为根节点。
```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;
using ll = long long;
constexpr ll MOD = 1000000007;
struct AC {
  int tree[107][26];
  int fail[107];
  bitset<107> cnt;
  int cur = 1;
  void insert(string &s) {
    int u = 1;
    for (char c : s) {
      if (!tree[u][c - 'a'])
        tree[u][c - 'a'] = ++cur;
      u = tree[u][c - 'a'];
    }
    cnt[u] = true;
  }
  queue<int> q;
  void getfail() {
    for (int i = 0; i < 26; i++)
      tree[0][i] = 1;
    fail[1] = 0;
    q.emplace(1);
    while (!q.empty()) {
      auto u = q.front();
      q.pop();
      cnt[u] = cnt[u] | cnt[fail[u]];
      for (int i = 0; i < 26; i++) {
        if (!tree[u][i])
          tree[u][i] = tree[fail[u]][i];
        else {
          fail[tree[u][i]] = tree[fail[u]][i];
          q.emplace(tree[u][i]);
        }
      }
    }
  }
} t;
struct Mat {
  int n, m;
  ll a[107][107];
  Mat(int _n = 0, int _m = 0) : n(_n), m(_m) { memset(a, 0, sizeof(a)); }
  inline Mat operator*(const Mat &oth) const {
    assert(m == oth.n);
    Mat ans(n, oth.m);
    for (int i = 1; i <= n; i++)
      for (int k = 1; k <= m; k++)
        for (int j = 1; j <= oth.m; j++)
          ans.a[i][j] = (ans.a[i][j] + a[i][k] * oth.a[k][j]) % MOD;
    return ans;
  }
  inline Mat pow(ll b) {
    assert(n == m);
    Mat tmp = *this;
    Mat ans(n, m);
    for (int i = 1; i <= n; i++)
      ans.a[i][i] = 1;
    while (b) {
      if (b & 1)
        ans = ans * tmp;
      tmp = tmp * tmp;
      b >>= 1;
    }
    return ans;
  }
} a;
ll n;
int q, l;
string s;
ll res = 0;
signed main() {
  cin.tie(nullptr);
  cout.tie(nullptr);
  ios::sync_with_stdio(false);
  cin >> n >> q;
  for (int i = 1; i <= q; i++) {
    cin >> l >> s;
    t.insert(s);
  }
  t.getfail();
  a.n = a.m = t.cur;
  for (int i = 1; i <= t.cur; i++)
    if (!t.cnt[i])
      for (int j = 0; j < 26; j++)
        if (!t.cnt[t.tree[i][j]])
          a.a[i][t.tree[i][j]]++;
  a = a.pow(n);
  for (int i = 1; i <= t.cur; i++)
    if (!t.cnt[i])
      res = (res + a.a[1][i]) % MOD;
  cout << res << '\n';
}

```
