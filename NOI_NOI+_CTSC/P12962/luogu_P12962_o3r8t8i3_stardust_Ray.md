首先我们要求的等价于 $\max\limits_{i = 1}^{P}\operatorname{LCP}(s_{[i, P]}, t_{[m - S + 1, m]})$，也就是 $\max\limits_{i = 1}^P \min(P - i + 1, \operatorname{LCP}(s_{[i, n]}, t_{[m - S + 1, m]}))$。

然后看到要求的是 $\operatorname{LCP}$，先求出 $s+\#+t$ 的 SA，并建出 height 数组的小根笛卡尔树，那么两个后缀的 $\operatorname{LCP}$ 就是两个点笛卡尔树上的 LCA 上的 height 值。然后我们考虑枚举 LCA 计算答案。那么就会变成 $\max\limits_{u 是 p 的祖先}\min(h_u, P + 1 - mn_u)$，其中 $h_u$ 表示 height，$mn_u$ 表示 $u$ 子树内编号最小的后缀。

然后我们发现随着 $u$ 往上跳，$h_u$ 不断减小，$P + 1 - mn_u$ 不断增加，所以最大值肯定在 $h_u \le P + 1 - mn_u$ 的最后一个位置或者它的父亲处取到。在树上二分出这个点即可，时间复杂度 $O((n + m + q)\log (n + m))$。

Code:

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
const int N = 4e5 + 5;
mt19937 rnd(chrono::system_clock::now().time_since_epoch().count());
inline int read() {
  char ch = getchar(); int x = 0, f = 1;
  while (ch < '0' || ch > '9') {if (ch == '-') f = -1; ch = getchar();}
  while (ch >= '0' && ch <= '9')
    x = (x << 3) + (x << 1) + (ch ^ 48), ch = getchar();
  return x * f;
}
char s[N], t[N]; int n, m, q;
int hgt[N], tmp[N];
int sa[N], rk[N], oldrk[N], cnt[N], id[N], key[N];
int ls[N], rs[N], Rt, stk[N], tp;
int fa[N], son[N], siz[N], top[N], dfn[N], idfn[N], cdfn, val[N];
vector<int> G[N];
void dfs1(int u, int fa) {
  siz[u] = 1; son[u] = 0; ::fa[u] = fa;
  if((u & 1) && sa[(u + 1) / 2] <= n) val[u] = sa[(u + 1) / 2]; else val[u] = n + 1;
    // val[u] 表示 u 子树内 <= n 的编号最小的后缀
  for(int v within G[u]) {
    dfs1(v, u), siz[u] += siz[v], val[u] = min(val[u], val[v]);
    if(siz[v] > siz[son[u]]) son[u] = v;
  }
}
void dfs2(int u, int tp) {
  top[u] = tp; idfn[dfn[u] = ++cdfn] = u;
  if(son[u]) dfs2(son[u], tp);
  for(int v within G[u]) if(v != son[u]) dfs2(v, v);
}
void buildSA(int n) { // 建 SA 和笛卡尔树
  int m = 127, p;
  For(i, 1, m) cnt[i] = 0;
  For(i, 1, n) cnt[rk[i] = s[i]]++;
  For(i, 1, m) cnt[i] += cnt[i - 1];
  ForDown(i, n, 1) sa[cnt[rk[i]]--] = i;
  for(int w = 1; w <= n; w <<= 1, m = p) {
    p = 0;
    ForDown(i, n, n - w + 1) id[++p] = i;
    For(i, 1, n) if(sa[i] > w) id[++p] = sa[i] - w;
    memset(cnt, 0, sizeof(cnt));
    For(i, 1, n) cnt[key[i] = rk[id[i]]]++;
    For(i, 1, m) cnt[i] += cnt[i - 1];
    ForDown(i, n, 1) sa[cnt[key[i]]--] = id[i];
    For(i, 1, n) oldrk[i] = rk[i]; p = 0;
    auto cmp = [&](int x, int y) {return oldrk[x] == oldrk[y] && oldrk[x + w] == oldrk[y + w];};
    For(i, 1, n) rk[sa[i]] = cmp(sa[i], sa[i - 1]) ? p : ++p;
    if(p == n) {For(i, 1, n) sa[rk[i]] = i; break;}
  }
  For(i, 1, n) rk[sa[i]] = i;
  int k = 0;
  For(i, 1, n) {
    k = max(0, k - 1);
    if(rk[i] > 1) {
      int j = sa[rk[i] - 1];
      while(i + k <= n && j + k <= n && s[i + k] == s[j + k]) k++;
    } hgt[rk[i] - 1] = k;
  }
  For(i, 1, n) tmp[2 * i - 1] = n + 1; For(i, 1, n - 1) tmp[2 * i] = hgt[i];
  For(i, 1, 2 * n - 1) ls[i] = rs[i] = 0, G[i].clear(); tp = 0;
  For(i, 1, 2 * n - 1) {
    while(tmp[stk[tp]] > tmp[i]) ls[i] = stk[tp], tp--;
    rs[stk[tp]] = i; stk[++tp] = i;
  } Rt = rs[0];
  For(i, 1, 2 * n - 1) {
    if(ls[i]) G[i].emplace_back(ls[i]);
    if(rs[i]) G[i].emplace_back(rs[i]);
  } dfs1(Rt, 0); cdfn = 0; dfs2(Rt, Rt);
}
void ljy(int tc) {
  printf("Case #%d: ", tc);
  scanf("%s", s + 1); scanf("%s", t + 1); n = strlen(s + 1); m = strlen(t + 1); q = read();
  s[n + 1] = '$'; For(i, 1, m) s[n + 1 + i] = t[i]; s[n + m + 2] = 0; buildSA(n + m + 1);
  while(q--) {
    int x = read(), y = m + 1 - read() + n + 1;
    y = rk[y] * 2 - 1;
    auto check = [&](int u) {return u && x - val[u] + 1 <= tmp[u];};
    auto solve = [&](int u) {return u ? min(x - val[u] + 1, tmp[u]) : 0;};
    while(y) { // 树剖做链上二分
      if(check(fa[top[y]])) {y = fa[top[y]]; continue;}
      int l = dfn[top[y]], r = dfn[y], res = r;
      while(l <= r) {
        int mid = (l + r) >> 1;
        if(check(idfn[mid])) r = (res = mid) - 1; else l = mid + 1;
      } y = idfn[res]; break;
    } printf("%d ", max(solve(y), solve(fa[y])));
  } puts("");
}
signed LJY() { int T = read(); For(i, 1, T) ljy(i);}
```
