感觉这题有点魔怔。

首先考虑如果告诉 $A$ 怎么做。发现这个东西长得很像二分图最大权匹配。考虑归纳证明，即证一个二分图最大的匹配至少存在一条边，是其左端点相连的最大边权的边。然后我们将其删去即可归纳进入子问题。

那么如何证明至少存在一个呢？如果不存在，则我们考虑强制从一个点连最大边并开始增广，只要找到环就调整即可。

但是我们这道题不仔细一想就感觉找 $A$ 不太现实，然后我彻底想歪了，开始随机排列，找最大值，次大值......但是要注意到的是，我们随一个排列求得的解就已经较为优秀了，那么我们直接随 $750$ 次然后增加信息带来的边，直接对着这个跑费用流或者 KM 正确率极高，多交几发就行了。

代码：


```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define rep(i, l, r) for (int i (l); i <= r; ++ i)
#define rrp(i, l, r) for (int i (r); i >= l; -- i)
#define eb emplace_back
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
#define pii pair <int, int>
#define inf 1000000000
#define ls (p << 1)
#define rs (ls | 1)
constexpr int N = 150 + 5, M = 5e5 + 5, P = 998244353, B = 400;
typedef long long ll;
typedef unsigned long long ull;
inline __int128_t rd () {
  __int128_t x = 0, f = 1;
  char ch = getchar ();
  while (! isdigit (ch)) {
    if (ch == '-') f = -1;
    ch = getchar ();
  }
  while (isdigit (ch)) {
    x = (x << 1) + (x << 3) + (ch ^ 48);
    ch = getchar ();
  }
  return x * f;
}
vector <pii> query (const vector <int>& order);
mt19937 rnd (time (0));
bool vis[N];
int a[N][N];
bool b[N][N];
int pre[N], incf[N];
int dis[N];
int s, t;
bool bfs () {
  rep (i, 0, t) incf[i] = 0, dis[i] = -1e9;
  queue <int> q; q.push (s); dis[s] = 0; incf[s] = 1;
  while (! q.empty ()) {
    int u (q.front ()); q.pop ();
    rep (i, 0, t) {
      if (! b[u][i] || dis[i] >= dis[u] + a[u][i]) continue;
      pre[i] = u; dis[i] = dis[u] + a[u][i]; incf[i] = incf[u]; q.push (i);
    }
  }
  return incf[t];
}
void MCMF () {
  while (bfs ()) {
    int u (t);
    while (u != s) {
      int v = pre[u];
      b[u][v] ^= 1;
      b[v][u] ^= 1;
      u = v;
    }
  }
}
int mat[N];
vector <int> find_order (int n) {
  vector <int> p (n);
  rep (i, 0, n - 1) p[i] = i;
  rep (T, 1, 750) {
    shuffle (p.begin (), p.end (), rnd);
    vector <pii> ret = query (p);
    rep (i, 0, n - 1) {
      b[i][ret[i].first + n] = 1;
      a[i][ret[i].first + n] = ret[i].second;
      a[ret[i].first + n][i] = - ret[i].second;
    }
  }
  rep (i, 0, n - 1) b[n << 1][i] = b[i + n][n << 1 | 1] = 1;
  s = n << 1; t = n << 1 | 1;
  MCMF ();
  vector <int> ans;
  rep (i, 0, n - 1) {
    rep (j, 0, n - 1) {
      if (b[j + n][i]) mat[i] = j;
    }
  }
  rep (i, 0, n - 1) {
    int x = -1;
    rep (j, 0, n - 1) {
      int mx (-1e9);
      if (vis[mat[j]]) continue;
      rep (k, 0, n - 1) {
        if (vis[k] || ! b[j][k + n] && ! b[k + n][j]) continue;
        mx = max (mx, a[j][k + n]);
      }
      if (mx == a[j][mat[j] + n]) {
        x = j; break;
      }
    }
    ans.eb (x); vis[mat[x]] = 1;
  } return ans;
}
```
