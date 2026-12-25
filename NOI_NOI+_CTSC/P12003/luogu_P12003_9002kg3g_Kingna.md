注意到 $V=10^8$，我们把小于 $B$ 的质因数和大于 $B$ 的质因数分开算。

我们把 $B$ 取 $300$。先算小于 $B$ 的，此时小于 $B$ 有 $B_{cnt}=62$ 个质数，我们记录 $cnt_{u,i}$ 表示从根节点到 $u$ 的点，编号为 $i$ 的质数出现了多少次。利用差分即可算出 $u,v$ 两点之间的小于 $300$ 的质数的出现次数。复杂度 $O(B_{cnt}(n+q))$。

再算大于 $B$ 的，注意到大于 $B$ 的最多 $3$ 个质因子。暴力跑树上莫队数颜色即可做到 $O(q\sqrt n)$，但是带一个 $3$ 的常数。

复杂度大致为 $O(B_{cnt}(n+q)+q\sqrt n)$。随便卡卡块长就过了。代码还算优美：

```cpp
#include <bits/stdc++.h>
using namespace std;

//#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 3e5 + 5, M = 1e8 + 5;

int n, q, a[N], id[N], cntp, cnt[N][65], cntb[N][6], szb[N], jump[N][21], dep[N];
int prime[M / 5], Pricnt, minn[M], Euler[2 * N], idx, din[2 * N], dout[2 * N];
bool st[M]; 

vector<int> G[N];

void init(int n) {
  _for(i, 2, n) {
    if (!st[i]) prime[++Pricnt] = i, minn[i] = i;
    for (int j = 1; j <= Pricnt && i * prime[j] <= n; j++) {
      st[i * prime[j]] = 1;
      minn[i * prime[j]] = prime[j];
      if (i % prime[j] == 0) break;
    }
  }
}

void dfs(int u, int fa, int depth) {
  Euler[++idx] = u; din[u] = idx; dep[u] = depth;
  for (auto v : G[u]) {
    if (v == fa) continue;
    jump[v][0] = u;
    _for(i, 1, 19) jump[v][i] = jump[jump[v][i - 1]][i - 1]; 
    _for(i, 1, 62) cnt[v][i] += cnt[u][i];
    dfs(v, u, depth + 1);
  }
  Euler[++idx] = u; dout[u] = idx;
}

int get_lca(int u, int v) {
  if (dep[u] < dep[v]) swap(u, v);
  _pfor(i, 19, 0) {
    if (dep[jump[u][i]] < dep[v]) continue;
    u = jump[u][i];
  }
  if (u == v) return u;
  _pfor(i, 19, 0) {
    if (jump[u][i] != jump[v][i]) {
      u = jump[u][i];
      v = jump[v][i];
    }
  }
  return jump[u][0];
}

int res[N], sq;

struct edge {
  int l, r, op, id;
}ed[N];

bool cmp(edge x, edge y) {
  if (x.l / sq != y.l / sq) return x.l / sq < y.l / sq;
  if ((x.l / sq + 1) % 2 == 1) return x.r < y.r;
  return x.r > y.r;
} 

unordered_map<int, int> vis;
int pp;
int Sum, Cnt[3 * N], St[3 * N];

void add(int x) {
  St[x] ^= 1;
  if (St[x] == 0) {
    _for(i, 1, szb[x]) {
      int u = cntb[x][i];
      Cnt[u]--;
      if (Cnt[u] == 0) Sum--;
    }
  }
  else {
    _for(i, 1, szb[x]) {
      int u = cntb[x][i];
      if (Cnt[u] == 0) Sum++;
      Cnt[u]++;
    }
  }
}

int read() {
  char c = ' ';
  int f = 1, x = 0;
  while (c < '0' || c > '9') {
    if (c == '-') f = -1;
    c = getchar();
  }
  while (c >= '0' && c <= '9') {
    x = x * 10 + c - '0';
    c = getchar();
  }
  return x * f;
}

void wr(int x) {
  if (x < 0) x = -x, putchar('-');
  if (x > 9) wr(x / 10);
  putchar(x % 10 + '0');
}

signed main() {
//  freopen("1.in", "r", stdin);
//  freopen("1.ans", "w", stdout);
  cin >> n >> q; init(M - 5);
  _for(i, 2, 300) {
    if (st[i] == 0) cntp++, id[i] = cntp;
  }
  _for(i, 1, n) a[i] = read();
  _for(i, 1, n) {
    int t = a[i];
    while (t != 1) {
      int u = minn[t];
      if (u <= 300) cnt[i][id[u]]++;  
      else {
        if (!vis[u]) vis[u] = ++pp;
        cntb[i][szb[i] + 1] = vis[u];
        szb[i]++;
      }
      while (t % u == 0) t /= u;
    }
  }
  _for(i, 1, n - 1) {
    int u, v;
    u = read(), v = read();
    G[u].push_back(v);
    G[v].push_back(u);
  }
  dfs(1, 0, 1);
  _for(cas, 1, q) {
    int u, v;
    u = read(), v = read(); int lc = get_lca(u, v);
    _for(i, 1, 62) {
      res[cas] += ((cnt[u][i] + cnt[v][i] - cnt[jump[lc][0]][i] - cnt[lc][i]) > 0);
    } 
    if (din[u] > din[v]) swap(u, v);
    if (u == lc || v == lc) ed[cas] = {din[u], din[v], 0, cas};
    else ed[cas] = {dout[u], din[v], lc, cas};
  }
  sq = max(1, (int)(sqrt(q) * 2.3));
  sort(ed + 1, ed + q + 1, cmp);
  int L = 1, R = 0;
  _for(i, 1, q) {
    while (L > ed[i].l) L--, add(Euler[L]);
    while (R < ed[i].r) R++, add(Euler[R]);
    while (L < ed[i].l) add(Euler[L]), L++;
    while (R > ed[i].r) add(Euler[R]), R--;
    if (ed[i].op) add(ed[i].op);
    res[ed[i].id] += Sum;
    if (ed[i].op) add(ed[i].op);
  }
  _for(i, 1, q) wr(res[i]), putchar('\n');
}
```
