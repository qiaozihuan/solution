我们考虑一种简单地构造图的方式：我们先加入 $n$ 条环边 $(1, 2), (2, 3)\cdots (n - 1, n), (n, 1)$，然后按照 $(1, 3), (1, 4), (2, 4), (1, 5), (2, 5) \cdots$ 的顺序加入非环上的边，直到有 $m$ 条边为止。

假设 $(i, K)$ 的边全部都连上了而 $(i, K + 1)$ 的边连上了一部分，那么这样形成的图就是 $[1, K]$ 中的点形成了一个团，$K + 1$ 和一段前缀有连边，然后还有一条 $K + 1$ 到 $1$ 的链。

打乱后，我们先考虑找出这一条链，然后通过 $1$ 和 $K + 1$ 的度数关系（$K + 1$ 的度数一定小于 $1$ 的）找到 $K + 1$ 这个点，然后因为剩下的是一个团，任意连边即可。

对于 $K + 1 = n$ 的情况，原图上的 $n$ 号点就是整张图上度数最小的点。

Code：

```cpp
#include <bits/stdc++.h>
#define For(i, j, k) for (int i = (j); i <= (k); ++i)
#define ForDown(i, j, k) for (int i = (j); i >= (k); --i)
#define Debug(fmt, args...) fprintf(stderr, "(func %s, line #%d): " fmt, __func__, __LINE__, ##args), fflush(stderr)
#define debug(fmt, args...) fprintf(stderr, fmt, ##args), fflush(stderr)
#define within :
#define LJY main
using namespace std;
typedef long long ll;
const int N = 10005;
mt19937 rnd(chrono::system_clock::now().time_since_epoch().count());
inline int read() {
  char ch = getchar(); int x = 0, f = 1;
  while (ch < '0' || ch > '9') {if (ch == '-') f = -1; ch = getchar();}
  while (ch >= '0' && ch <= '9')
    x = (x << 3) + (x << 1) + (ch ^ 48), ch = getchar();
  return x * f;
}
int n, m, ans[N]; bool vis[N];
vector<int> G[N];
void ljy() {
  n = read(); m = read(); int ce = m - n;
  vector<pair<int, int> > vec;
  For(i, 1, n - 1) vec.emplace_back(i, i + 1);
  vec.emplace_back(1, n);
  For(i, 1, n) if(ce > 0) ForDown(j, i - 2, 1) {
    if(ce > 0) vec.emplace_back(j, i), ce--; else break;}
  sort(vec.begin(), vec.end());
  for(auto [x, y] within vec) printf("%d %d\n", x, y); fflush(stdout);
  For(i, 1, n) G[i].clear(), vis[i] = 0;
  For(i, 1, m) {
    int u = read(), v = read();
    G[u].emplace_back(v), G[v].emplace_back(u);
  } int pos = 1;
  For(i, 1, n) if(G[i].size() < G[pos].size()) pos = i;
  ans[1] = pos; ans[2] = G[pos][0], ans[n] = G[pos][1];
  vis[pos] = vis[G[pos][0]] = vis[G[pos][1]] = 1;
  int L = 2, R = n;
  while(L + 1 < R && G[ans[L]].size() == 2)
    vis[ans[L + 1] = G[ans[L]][vis[G[ans[L]][0]]]] = 1, L++;
  while(L + 1 < R && G[ans[R]].size() == 2)
    vis[ans[R - 1] = G[ans[R]][vis[G[ans[R]][0]]]] = 1, R--;
  if(L + 1 < R) {
    if((G[ans[L]].size() < G[ans[R]].size()))
      while(L + 1 < R) {
        int now = ans[L], nxt = 0;
        for(int x within G[ans[L]]) if(!vis[x]) {nxt = x; break;}
        ans[++L] = nxt; vis[nxt] = 1;
      }
    else
      while(L + 1 < R) {
        int now = ans[R], nxt = 0;
        for(int x within G[ans[R]]) if(!vis[x]) {nxt = x; break;}
        ans[--R] = nxt; vis[nxt] = 1;
      }
  } For(i, 1, n) printf("%d ", ans[i]); puts(""); fflush(stdout);
}
signed LJY() { int T = read(); while(T--) ljy();}
```
