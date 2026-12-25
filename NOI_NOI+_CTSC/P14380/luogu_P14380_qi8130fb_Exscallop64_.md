类似于支配对，考虑 $f(l,r)$ 若能被支配则无贡献。设 $g(l,r)=[f(l,r) \neq f(l,r-1)] \land [f(l,r) \neq f(l+1,r)]$（$l=r$ 时 $g(l,r)=1$）。则查询 $[l,r]$ 即求 $\sum\limits_{l \le x \le y \le r} g(x,y)$。

对于固定的 $l$，显然它有最大的 $r$ 使得 $f(l,r) \neq f(l+1,r)$，记这个最大的 $r$ 为 $R_l$。同理，对于固定的 $r$，它有最小的 $l$ 使得 $f(l,r) \neq f(l,r-1)$，记为 $L_r$。那么，查询就是查满足以下要求的 $[x,y]$ 的个数：

+ $l \le x \le y \le r$
+ $R_x \ge y$
+ $L_y \le x$

这个可以离线下来扫描线。问题在于对于所有的 $i$ 求 $L_i,R_i$。

对于 $L_i$，考虑虚树上什么时候可以不用 $i$ 了。显然是以 $i$ 为根，当加入的点中存在两点 $u,v$ 使得 $u,v$ 在 $i$ 不同儿子的子树的时候 $i$ 就不用了。故设 $s$ 为删除 $i$ 后剩余所有连通块中最大值的次大值，则 $L_i=s+1$。用 dfs 序拍到序列上线段树计算即可。$R_i$ 同理。

:::info[code]
```cpp
#include<bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;
using pii = pair<int, int>;

const int MAXN = 5e5 + 5, INF = 1e9;

int n, q, L[MAXN], R[MAXN];
vector<int> G[MAXN];

namespace Init{

struct SegTree{
  int mn[MAXN << 2];

  void Build(int i, int l, int r, int x){
    mn[i] = x;
    if(l == r) return;
    int mid = (l + r) >> 1;
    Build(i << 1, l, mid, x); Build(i << 1 | 1, mid + 1, r, x);
  }

  void Modify(int i, int l, int r, int x, int k){
    if(l == r) return mn[i] = k, void();
    int mid = (l + r) >> 1;
    x <= mid ? Modify(i << 1, l, mid, x, k) : Modify(i << 1 | 1, mid + 1, r, x, k);
    mn[i] = min(mn[i << 1], mn[i << 1 | 1]);
  }

  int Query(int i, int l, int r, int ql, int qr){
    if(qr < ql || r < ql || qr < l) return INF;
    if(ql <= l && r <= qr) return mn[i];
    int mid = (l + r) >> 1;
    return min(Query(i << 1, l, mid, ql, qr), Query(i << 1 | 1, mid + 1, r, ql, qr));
  }
}T;

int dfn[MAXN], sz[MAXN], fa[MAXN], dfn_cnt;

void DFS(int u){
  sz[u] = 1, dfn[u] = ++dfn_cnt;
  for(int v : G[u]){
    if(v != fa[u]) fa[v] = u, DFS(v), sz[u] += sz[v];
  }
}

void Update(pii &x, int v){
  if(v <= x.first){
    x.second = x.first, x.first = v; 
  }else{
    x.second = min(x.second, v);
  }
}

void Main(){
  fa[1] = 0;
  DFS(1);
  T.Build(1, 1, n, n + 1);
  for(int i = n; i >= 1; i--){
    pii res = {n + 1, n + 1};
    for(int u : G[i]){
      if(u ^ fa[i]){
        Update(res, T.Query(1, 1, n, dfn[u], dfn[u] + sz[u] - 1));
      }else{
        Update(res, min(T.Query(1, 1, n, 1, dfn[i] - 1), T.Query(1, 1, n, dfn[i] + sz[i], n)));
      }
    }
    R[i] = res.second - 1;
    T.Modify(1, 1, n, dfn[i], i);
  }
  T.Build(1, 1, n, 0);
  for(int i = 1; i <= n; i++){
    pii res = {0, 0};
    for(int u : G[i]){
      if(u ^ fa[i]){
        Update(res, T.Query(1, 1, n, dfn[u], dfn[u] + sz[u] - 1));
      }else{
        Update(res, min(T.Query(1, 1, n, 1, dfn[i] - 1), T.Query(1, 1, n, dfn[i] + sz[i], n)));
      }
    }
    L[i] = -res.second + 1;
    T.Modify(1, 1, n, dfn[i], -i);
  }
}

}

namespace Solve{

vector<pii> qry[MAXN];
ll ans[MAXN];
vector<int> vec[MAXN];

struct SegTree{
  int cnt[MAXN << 2], tag[MAXN << 2];
  ll sum[MAXN << 2];

  void Pushup(int i){
    cnt[i] = cnt[i << 1] + cnt[i << 1 | 1];
    sum[i] = sum[i << 1] + sum[i << 1 | 1];
  }

  void Pushdown(int i){
    if(!tag[i]) return;
    sum[i << 1] += 1ll * tag[i] * cnt[i << 1];
    tag[i << 1] += tag[i];
    sum[i << 1 | 1] += 1ll * tag[i] * cnt[i << 1 | 1];
    tag[i << 1 | 1] += tag[i];
    tag[i] = 0; 
  }

  void Build(int i, int l, int r){
    tag[i] = 0;
    if(l == r) return cnt[i] = 1, sum[i] = 0, void();
    int mid = (l + r) >> 1;
    Build(i << 1, l, mid); Build(i << 1 | 1, mid + 1, r);
    Pushup(i);
  }

  void Modify(int i, int l, int r, int x){
    if(l == r) return cnt[i] = 0, void();
    int mid = (l + r) >> 1; Pushdown(i);
    x <= mid ? Modify(i << 1, l, mid, x) : Modify(i << 1 | 1, mid + 1, r, x);
    Pushup(i);
  }

  void Modify(int i, int l, int r, int ql, int qr, int x){
    if(qr < ql || r < ql || qr < l) return;
    if(ql <= l && r <= qr) return sum[i] += 1ll * cnt[i] * x, tag[i] += x, void();
    int mid = (l + r) >> 1; Pushdown(i);
    Modify(i << 1, l, mid, ql, qr, x);
    Modify(i << 1 | 1, mid + 1, r, ql, qr, x);
    Pushup(i);
  }

  ll Query(int i, int l, int r, int ql, int qr){
    if(qr < ql || r < ql || qr < l) return 0;
    if(ql <= l && r <= qr) return sum[i];
    int mid = (l + r) >> 1; Pushdown(i);
    return Query(i << 1, l, mid, ql, qr) + Query(i << 1 | 1, mid + 1, r, ql, qr); 
  }
}T;

void Main(){
  for(int i = 1, l, r; i <= q; i++){
    cin >> l >> r;
    qry[r].push_back({l, i});
  }
  T.Build(1, 1, n);
  for(int i = 1; i <= n; i++) vec[R[i] + 1].push_back(i);
  for(int i = 1; i <= n; i++){
    for(int x : vec[i]) T.Modify(1, 1, n, x);
    T.Modify(1, 1, n, L[i], i, 1);
    for(const auto &[x, id] : qry[i]) ans[id] = T.Query(1, 1, n, x, i);
  }
  for(int i = 1; i <= q; i++) cout << ans[i] << '\n';
}

}

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> q;
  for(int i = 1, u, v; i < n; i++){
    cin >> u >> v;
    G[u].push_back(v), G[v].push_back(u);
  }
  Init::Main();
  Solve::Main();
  return 0;
}

```````
:::
