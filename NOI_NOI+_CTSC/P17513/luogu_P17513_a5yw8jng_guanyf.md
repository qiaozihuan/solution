七发罚时还有人类吗。

经典在 AC 自动机上 DP，把不合法的位置删掉，因为 $\sum |s_i|$ 比较小因此使用矩阵乘法。

接下来可以胡出一个做法：对于每一个限制 $i$，强制让位置 $p_i$ 走 $c_i$，在 $(p_i, p_{i + 1})$ 中使用矩阵乘法加速。分析一下时间复杂度发现假完了，设 $m$ 表示 $\sum |s_i|$，实际上是 $\operatorname{O}(Km^3\log L)$ 的。

观察到每个限制实际上是一个行向量，而 $K = 500 > \log L = 60$，记 $A$ 表示填恰好一个位置的转移矩阵，经典 trick 考虑先预处理出 $A^2, A^4, \dots ,A^{60}$，然后对于每一个限制，就可以倍增利用转移矩阵暴力地 $m^2$ 去转移，因此总时间复杂度是 $\operatorname{O}(Km^2\log L)$ 的。

需要注意 $K = 0$ 和 $p_i$ 并不是单增的情况。

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; i++)
#define per(i, x, y) for (int i = x; i >= y; i--)
#define chkmax(x, y) (x = max(x, y))
#define chkmin(x, y) (x = min(x, y))
#define pb push_back
#define SZ(x) ((int)(x).size())
#define int long long
using namespace std;
using ll = long long;

const int mod = 998244353, MAXN = 105, MAXK = 505;

ll l;
int k, n, tot;
void inc(int &x, int v) { x += v, (x >= mod) && (x -= mod); }
struct M {
  int a[MAXN][MAXN];
  M() { memset(a, 0, sizeof a); }
  M operator*(const M &x) const {
    M ret; int r;
    rep(i, 0, tot) rep(k, 0, tot) {
      r = a[i][k];
      rep(j, 0, tot) inc(ret.a[i][j], 1ll * x.a[k][j] * r % mod);
    }
    return ret;
  }
} A, S, X;

M P(M a, ll b) {
  assert(b >= 0);
  M r;
  rep(i, 0, tot) r.a[i][i] = 1;
  for (; b; b >>= 1, a = a * a) {
    if (b & 1) r = r * a;
  }
  return r;
}

struct node {
  ll p; char c;
  bool operator==(const node &x) const {
    return p == x.p && c == x.c;
  }
} a[MAXK];

int to[MAXN][26], fail[MAXN]; bool is[MAXN];
vector<int> e[MAXN];
void build() {
  queue<int> q;
  rep(i, 0, 25) if (to[0][i]) q.push(to[0][i]);
  for (; q.size(); q.pop()) {
    int u = q.front();
    rep(i, 0, 25) {
      int &v = to[u][i], w = to[fail[u]][i];
      if (v) fail[v] = w, q.push(v); else v = w;
    }
    e[fail[u]].push_back(u);
  }
}
int f[MAXN], g[MAXN];

void dfs(int u, bool f) {
  is[u] |= f;
  for (int v : e[u]) {
    dfs(v, f | is[v]);
  }
}

M mat[65];

signed main() {
#ifndef ONLINE_JUDGE
  // freopen(".in", "r", stdin);
#endif
  cin.tie(0)->ios::sync_with_stdio(0);
  cin >> l >> k >> n;
  rep(i, 1, k) cin >> a[i].p >> a[i].c;
  rep(i, 1, n) {
    string s;
    cin >> s;
    int p = 0;
    for (auto c : s) {
      if (!to[p][c - 'a']) to[p][c - 'a'] = ++tot;
      p = to[p][c - 'a'];
    }
    is[p] = 1;
  }
  rep(i, 0, tot) {
    rep(c, 0, 25) {
      if (to[i][c]) is[to[i][c]] |= is[i];
    }
  }
  build();
  dfs(0, is[0]);
  rep(i, 0, tot) {
    rep(c, 0, 25) {
      if (!is[i] && !is[to[i][c]]) {
        A.a[i][to[i][c]]++;
      }
    }
  }
  sort(a + 1, a + k + 1, [](node i, node j) {
    return i.p < j.p; 
  });
  k = unique(a + 1, a + k + 1) - a - 1;
  for (int i = 1; i < k; i++) {
    if (a[i].p == a[i + 1].p) {
      cout << 0;
      return 0;
    }
  }
  f[0] = 1, a[k + 1].p = l + 1;

  mat[0] = A;
  rep(i, 1, 60) mat[i] = mat[i - 1] * mat[i - 1];
  
  auto work = [&](int x) {
    per(T, 60, 0) {
      if ((ll)x >> T & 1) {
        rep(i, 0, tot) g[i] = 0;
        rep(i, 0, tot) rep(j, 0, tot) inc(g[i], 1ll * f[j] * mat[T].a[j][i] % mod);
        rep(i, 0, tot) f[i] = g[i];
      } 
    }
  };

  if (k == 0) {
    work(l);
  } else {
    work(a[1].p - 1);
    rep(i, 1, k) {
      rep(j, 0, tot) g[j] = 0;
      rep(j, 0, tot) if (!is[j] && !is[to[j][a[i].c - 'a']]) inc(g[to[j][a[i].c - 'a']], f[j]);
      rep(j, 0, tot) f[j] = g[j];
      work(a[i + 1].p - a[i].p - 1);
    }
  }
  int ans = 0;
  rep(i, 0, tot) inc(ans, f[i]);
  cout << ans;
  return 0;
}
```
