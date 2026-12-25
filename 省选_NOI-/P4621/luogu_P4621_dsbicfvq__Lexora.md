省流：这道题的数据过水，我把自己的错误代码 Hack 了，该题解的代码保证正确性！

首先，显而易见的是你可以把一个点拆成四个点分别表示从四个方向进入。由于数据范较小且**每个细菌**的运动路径图**唯一**，所以不用显式建图，dfs 的时候直接判断即可。

接下来就是观察每个细菌的运动路径图的性质了：
* 每个点至多只有一条出边
* 要么是一条链，要么是一条链然后走到环

::::warning[Proof]
由于第一条，所以每个细菌的运动路径图这是个内向基环树，又因为这是唯一的，所以推出第二条。
::::

于是，每个会经过环的细菌一定是一直在上面绕，经过陷阱的时间与环长同余，故求出每个细菌从**不同方向**进入陷阱对应的最小时间和环长（注意这里每个点只会被经过一次，所以直接 pair 数组存储即可）。

最后枚举一下每个细菌进入陷阱的方向，然后 exCRT 合并对应的同余方程即可。

注意，对于链的情况，只可能有一种时间。  
注意，由于 exCRT 合并时的取模可能会丢失真实时间信息，所以要使最终的答案要 $\ge$ 所有细菌经过陷阱的**最大时间**。

::::success[包对的]
```cpp
#include <bits/stdc++.h>

using namespace std;
using i64 = long long;
using i128 = __int128_t;
using pii = pair<int, int>;

i128 exgcd(i128 a, i128 b, i128 &x, i128 &y) {
  if (b == 0) return x = 1, y = 0, a;
  i128 g = exgcd(b, a % b, y, x);
  y -= a / b * x;
  return g;
}

pair<i64, i64> exCRT(int n, i64 a[], i64 m[]) {
  i128 la = a[1], lm = m[1];
  for (int i = 2; i <= n; i++) {
    if (lm == 0) {
      if (m[i] == 0 && la != a[i]) return {-1, -1};
      else if (m[i] && (la - a[i]) % m[i]) return {-1, -1};
    } else {
      if (m[i] == 0) {
        if ((a[i] - la) % lm) return {-1, -1};
        la = a[i], lm = 0;
      } else {
        i128 p, q, g = exgcd(lm, m[i], p, q), c = m[i] / g;
        if ((a[i] - la) % g) return {-1, -1};
        p = (p * (a[i] - la) / g % c + c) % c;
        la += p * lm, lm = lm / g * m[i];
      }
    }
  }
  if (lm == 0) return {la, 0};
  return {(la % lm + lm) % lm, lm};
}

const int dx[] = {-1, 0, 1, 0}, dy[] = {0, 1, 0, -1};
int n, m, k, sx, sy, f[128], a[6][60][60], X[6], Y[6], D[6], dis[6][60][60], psz;
bool vis[4][60][60];
array<int, 2> C[6][6];
i64 M[6], A[6], ans;

array<int, 3> getnxt(int id, int d, int x, int y) {
  (d += a[id][x][y]) %= 4;
  int nx = x + dx[d], ny = y + dy[d];
  if (nx < 1 || nx > n || ny < 1 || ny > m) d ^= 2, nx = x + dx[d], ny = y + dy[d];
  return {d, nx, ny};
}

void dfs(int i, i64 mx) {
  if (i > k) {
    if (!psz) return;
    auto u = exCRT(psz, A, M);
    if (u.first == -1 || u.second == 0 && u.first < mx) return;
    if (u.second && u.first < mx) u.first += (mx - u.first + u.second - 1) / u.second * u.second;
    if (u.first < ans) ans = u.first;
    return;
  }
  for (int d = 0; d < 4; d++) {
    if (C[i][d][0] == -1) continue;
    psz++, A[psz] = C[i][d][0], M[psz] = C[i][d][1];
    dfs(i + 1, max(mx, A[psz])), psz--;
  }
}

int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin >> n >> m >> k >> sx >> sy, f['U'] = 0, f['R'] = 1, f['D'] = 2, f['L'] = 3;
  for (int i = 1; i <= k; i++) {
    C[i][0] = C[i][1] = C[i][2] = C[i][3] = {-1, -1};
    string S;
    cin >> X[i] >> Y[i] >> S, D[i] = f[S[0]];
    for (int s = 1; s <= n; s++) {
      cin >> S, S = '$' + S;
      for (int t = 1; t <= m; t++) a[i][s][t] = (S[t] - '0') % 4;
    }
  }
  for (int i = 1; i <= k; i++) {
    int d = D[i], x = X[i], y = Y[i], lds = 0;
    vector<array<int, 3>> v;
    while (true) {
      if (vis[d][x][y]) break;
      v.push_back({d, x, y});
      vis[d][x][y] = 1, dis[d][x][y] = ++lds;
      auto nxt = getnxt(i, d, x, y);
      d = nxt[0], x = nxt[1], y = nxt[2];
    }
    for (auto ed : v) vis[ed[0]][ed[1]][ed[2]] = 0;
    int tm = 0, ds = dis[d][x][y], c = lds + 1 - ds;
    d = D[i], x = X[i], y = Y[i], lds = 0;
    while (true) {
      if (vis[d][x][y]) break;
      if (x == sx && y == sy) {
        tm = lds + 1;
        if (tm < ds) C[i][d] = {tm, 0};
        else C[i][d] = {tm, c};
      }
      vis[d][x][y] = 1, lds++;
      auto nxt = getnxt(i, d, x, y);
      d = nxt[0], x = nxt[1], y = nxt[2];
    }
    for (auto ed : v) vis[ed[0]][ed[1]][ed[2]] = 0;
  }
  ans = 1e18, dfs(1, 0LL);
  cout << (ans == 1e18 ? -1 : ans) << "\n";
  return 0;
}
```
::::
