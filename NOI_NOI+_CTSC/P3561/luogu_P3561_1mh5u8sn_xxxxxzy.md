竞赛图哈密顿路构造板子，写篇题解。

## 哈密顿路径构造

Redei 定理：任意 $n$ 阶竞赛图都存在哈密顿路径。

从一个顶点开始，依次加入竞赛图中的每个顶点，加入顶点 $x$ 时，假设已经构造出路径 $p_1\to p_2 \to... \to p_k$：

+ 如果 $(x,p_1) \in E$，将 $x$ 添加到路径首，将路径变为 $x \to p_1\to p_2 \to... \to p_k$。
+ 如果 $(p_k,x) \in E$，将 $x$ 添加到路径尾，将路径变为 $p_1\to p_2 \to... \to p_k \to x$。
+ 否则一定存在路径上的一对相邻点 $p_i \to p_{i+1}$，满足 $(p_i,x),(x,p_{i+1})\in E$，暴力找到 $i$ 并将 $x$ 插入即可，将路径变为 $p_1\to p_2 \to... \to p_i \to x \to p_{i+1} \to ... \to p_k$。

## 哈密顿回路构造

Camion - Moon 定理：强连通竞赛图一定存在哈密顿回路。

首先找出竞赛图的一条哈密顿路径，设为 $p_1\to p_2 \to... \to p_n$。

其次，暴力找到最小的 $x$ 满足 $(p_x,p_1) \in E$，这样 $p_1\to p_2 \to ... \to p_x \to p_1$ 就形成了一个环。

同时维护环 $p_{1\sim k}$ 和一条链 $q_{1\sim m}$，初始 $k=x,m=0$，且满足环上的每个点 $a$ 对链上的每个点 $b$ 有 $(a,b)\in E$，考虑按顺序加入 $p_{x+1}$ 到 $p_n$ 的所有点。假设现在加入点 $y$：

+ 如果 $\forall z\in[1,k],(p_z,i) \in E$，那么把 $z$ 加入链的尾部。
+ 否则一定会存在 $(p_z,q_1),(q_m,p_{z+1})\in E$，那么把整条链加入环并清空链。

由图的强连通性可知，这样的构造一定合法。

## P3561

回到本题，首先考虑给原图跑强连通分量缩点，由竞赛图的性质可以知道，竞赛图缩点后是一条链加上若干条链前方往后方连的边。

所以说最优方案肯定是从链上的点出发，把后面的所有点全部遍历完，为了达到这个目标，我们对每个强连通分量跑哈密顿回路，然后就可以构造出来了。

给一个自己写的丑陋实现：

```cpp
#include <bits/stdc++.h> 
#define Debug(fmt, args...) fprintf(stderr, "(func %s, line #%d): " fmt, __func__, __LINE__, ##args), fflush(stderr)
#define debug(fmt, args...) fprintf(stderr, fmt, ##args), fflush(stderr)
#define ll long long
#define IOS ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
#define pii pair<ll, ll>
#define mp make_pair
#define pb push_back
#define eb emplace_back
#define ld lower_bound
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define drep(i, a, b) for (int i = (a); i >= (b); i--)
#define U(i, a, b) for (int i = (a); i < (b); i++)
#define ud upper_bound
#define mem(s, k) memset(s, k, sizeof(s))
#define fi first
#define se second
#define ull unsigned long long
#define vi vector <ll>
#define fv inline void
#define fn inline static
#define sz(x) (i32)(x.size())
#define bp(x) __builtin_popcount(x)
using u16 = unsigned short; using u32 = unsigned; using u64 = unsigned ll; using u128 = __uint128_t;
using i8 = char; using i16 = short; using i32 = int; using i64 = ll; using i128 = __int128_t; using db = long double;
using namespace std;
const i32 N = 2e3 + 5;
i32 dfn[N], low[N], in[N], stk[N], ins[N], c[N], siz[N], idt[N], tid[N], ans[N], e[N][N], scc, cnt, n, x, tot, tp;
vi G[N], E[N], S[N];
fv Tarjan(i32 u) {
  dfn[u] = low[u] = ++tot, stk[++tp] = u, ins[u] = 1;
  for (i32 v : G[u]) {
    if (!dfn[v]) Tarjan(v), low[u] = min(low[u], low[v]);
    else if (ins[v]) low[u] = min(low[u], dfn[v]);
  }
  if (dfn[u] == low[u]) {
    scc++; i32 x;
    do x = stk[tp--], c[x] = scc, ins[x] = 0, siz[scc]++, S[scc].pb(x);
    while (x != u);
  }
}
fv tpsort() {
  queue <i32> q;
  rep (i, 1, scc) if (!in[i]) ans[i] = siz[i], q.push(i);
  while (q.size()) {
    i32 u = q.front(); q.pop();
    idt[u] = ++cnt, tid[cnt] = u;
    for (i32 v : E[u]) {
      ans[v] = ans[u] + siz[v];
      if (--in[v] == 0) q.push(v);
    }
  }
}
struct List {
  i32 nxt[N], pre[N], head, tail;
  List() { head = N - 1, tail = N - 2, nxt[head] = tail, pre[tail] = head; }
  fv clr() { head = N - 1, tail = N - 2, nxt[head] = tail, pre[tail] = head; }
  i32 back() { return pre[tail]; }
  i32 front() { return nxt[head]; }
  bool empty() { return nxt[head] == tail; }
  fv ins(i32 x, i32 y, i32 z) { nxt[x] = y, nxt[y] = z, pre[z] = y, pre[y] = x; }
  fv ins(i32 x, vi& y, i32 z) {
    rep (i, 0, (i32)y.size() - 2) nxt[y[i]] = y[i + 1], pre[y[i + 1]] = y[i];
    nxt[x] = y.front(), pre[y.front()] = x, nxt[y.back()] = z, pre[z] = y.back();
  }
} R[N];
List P, U;
fn List findpath(i32 k) {
  P.clr();
  for (i32 u : S[k]) {
    if (P.empty()) P.ins(P.head, u, P.tail);
    else if (e[P.back()][u]) P.ins(P.back(), u, P.tail);
    else if (e[u][P.front()]) P.ins(P.head, u, P.front());
    else {
      for (i32 x = P.nxt[P.front()]; x != P.tail; x = P.nxt[x]) {
        if (e[P.pre[x]][u] && e[u][x]) {
          P.ins(P.pre[x], u, x); break;
        }
      }
    }
  }
  return P;
}
fn List findring(i32 k) {
  if (siz[k] == 1) {
    List P; P.nxt[S[k][0]] = P.pre[S[k][0]] = S[k][0];
    return P;
  }
  P = findpath(k), U.clr();
  i32 x;
  for (x = P.front(); x != P.tail; x = P.nxt[x]) {
    U.ins(U.back(), x, U.tail);
    if (e[x][P.front()]) break;
  }
  x = P.nxt[x];
  
  i32 b = U.back(), f = U.front();
  U.nxt[b] = f, U.pre[f] = b; vi T;
//  cerr << k << "\n";
//  i32 y = P.front(), z = y;
//  do {
//    cerr << z << " "; z = U.nxt[z];
//  } while (z != y);
  for (; x != P.tail; x = P.nxt[x]) {
    T.pb(x); i32 y = P.front();
    bool flg = 0;
    do {
      i32 ny = U.nxt[y];
      if (e[T.back()][ny] && e[y][T.front()]) {
        U.ins(y, T, ny), T.clear(), flg = 1; break;
      }
      y = ny;
    } while (y != P.front());
  }
  
  return U;
}
int main() {
//  IOS;
  cin >> n;
  rep (i, 2, n) rep (j, 1, i - 1) {
    cin >> x;
    if (x) G[j].pb(i), e[j][i] = 1;
    else G[i].pb(j), e[i][j] = 1;
  } 
  rep (i, 1, n) if (!dfn[i]) Tarjan(i);
  rep (u, 1, n) {
    for (i32 v : G[u]) {
      if (c[u] != c[v]) E[c[v]].pb(c[u]), in[c[u]]++;
    }
  }
  tpsort();
  rep (i, 1, scc) R[i] = findring(i);
  rep (i, 1, n) {
    i32 k = c[i]; cout << ans[k] << " "; i32 x = i;
    do cout << x << " ", x = R[k].nxt[x];
    while (x != i);
    drep (j, idt[k] - 1, 1) {
      i32 k = tid[j], y = S[k][0], x = y;
      do cout << x << " ", x = R[k].nxt[x];
      while (x != y);
    }
    cout << "\n";
  }
}
```
