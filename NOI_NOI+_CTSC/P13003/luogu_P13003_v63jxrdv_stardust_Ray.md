我们先判掉不连通的情况，接下来讨论的都是连通图。

考虑如何判断是否有解，我们存在结论：假如我们对于图中的每条边 $u\to v$，在二分图上建边 $u\to v'$，那么一定存在一个包含 $(u, v')$ 的完美匹配。

先证明充分性，如果存在，我们取出完美匹配中的所有边，在新图上连上这些边，那么最终得到的这张图上每个点的入度都等于出度，存在欧拉回路，同时每条边都出现了至少一次。

然后证明必要性，假如有解，那么我们对于答案路径 $ans$，我们在二分图上连边 $ans_i\to ans_{i + 1}'$，那么这是一张 $k$ 正则二分图，所以一定可以划分成 $k$ 个完美匹配，因为每条边都在路径中出现了一次，所以对于每条边都存在包含它的完美匹配。

构造同证明，每次用匈牙利算法退流即可。由于只会有 $nm$ 条边，所以路径长度也是 $nm \le 10^6$ 的。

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
const int N = 205, M = 1e6 + 5;
mt19937 rnd(chrono::system_clock::now().time_since_epoch().count());
inline int read() {
  char ch = getchar(); int x = 0, f = 1;
  while (ch < '0' || ch > '9') {if (ch == '-') f = -1; ch = getchar();}
  while (ch >= '0' && ch <= '9')
    x = (x << 3) + (x << 1) + (ch ^ 48), ch = getchar();
  return x * f;
}
int n, m, fa[N], u[M], v[M]; int find(int x) {return fa[x] == x ? x : fa[x] = find(fa[x]);}
vector<int> G[N], F[N]; int ans[M], tot, mat[N], Mat[N]; bool vis[N];
bool dfs(int u) {
  vis[u] = 1; 
  for(int v within G[u]) if(!mat[v]) {mat[v] = u; Mat[u] = v; return 1;}
  for(int v within G[u]) if(!vis[mat[v]] && dfs(mat[v])) {mat[v] = u; Mat[u] = v; return 1;}
  return 0;
}
void euler(int u) {
  while(!F[u].empty()) { int v = F[u].back(); F[u].pop_back(); euler(v);}
  ans[++tot] = u;
}
void ljy(int tc) {
  printf("Case #%d: ", tc);
  n = read(); m = read(); For(i, 1, n) fa[i] = i, G[i].clear(), F[i].clear();
  For(i, 1, m) {
    u[i] = read(), v[i] = read(); G[u[i]].emplace_back(v[i]);
    fa[find(u[i])] = find(v[i]);
  } For(i, 2, n) if(find(i) != find(1)) {puts("IMPOSSIBLE"); return;}
  memset(mat, 0, sizeof(mat)); memset(Mat, 0, sizeof(Mat));
  For(i, 1, n) {memset(vis, 0, sizeof(vis)); if(!dfs(i)) {puts("IMPOSSIBLE"); return;}}
  For(i, 1, m) {
    if(mat[v[i]] != u[i]) {
      int p = mat[v[i]]; mat[v[i]] = u[i]; mat[Mat[u[i]]] = 0; Mat[u[i]] = v[i];
      memset(vis, 0, sizeof(vis)); vis[u[i]] = 1;
      if(!dfs(p)) {puts("IMPOSSIBLE"); return;}
    } For(j, 1, n) F[mat[j]].emplace_back(j);
  } tot = 0; euler(1); reverse(ans + 1, ans + 1 + tot);
  printf("%d\n", tot);
  For(i, 1, tot) printf("%d ", ans[i]); puts("");
}
signed LJY() { int T = read(); For(i, 1, T) ljy(i);}
```
