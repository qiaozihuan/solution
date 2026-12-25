# [那一年的秘密基地](https://www.luogu.com.cn/problem/P16957)

推销我的[博客园](https://www.cnblogs.com/wnsyou-blog/p/22879755/P16957_solution)。
## 题意

给定一棵大小为 $n$ 的无根树，给出一个排列 $a$。

定义以 $r$ 为根的树的代价为 $f_r=\sum\limits_{1\leqslant i < j \leqslant n}[lca(a_i,a_j)=a_j]$，而这棵无根树的最小代价为 $\min\limits_{1\leqslant i\leqslant n} f_i$。

现有 $q$ 次操作，每次操作交换 $a_x$ 和 $a_{x+1}$，求操作前和每次操作后无根树的最小代价。

### 数据范围

- $1\leqslant n,q\leqslant 2\times 10^5$。

## 思路

首先考虑没有交换操作怎么做。

既然需要计算以每个点为根时的代价，考虑换根 dp，不妨令 $1$ 为根，树上逆序对，用树状数组记录一下原始情况和算完子树后的情况然后差分即可。换根则需要记录一下每个节点子树对其父亲的贡献。

然后考虑一次交换操作 $(x,x+1)$，由于只交换相邻的两个，那么只会影响两者之间的逆序对情况。然后看具体会对以哪些点为根的情况造成什么贡献。

令 $u=a_x,v=a_{x+1}$，接着会分为以下三种情况：

### 情况 1

$u,v$ 无祖先关系，即 $lca(u,v)\neq u,v$，可以发现仅有当根为 $u,v$ 子树内节点时才有影响，其余情况下 $u,v$ 之间不形成祖先关系。

具体的，当根为 $u$ 子树内节点时，$u$ 为 $v$ 的祖先，交换后会 $+1$ 代价。反之，$v$ 为 $u$ 的祖先，交换后 $-1$ 代价。

### 情况 2

$u$ 为 $v$ 的祖先，即 $lca(u,v)=u$。当根为 $u,v$ 间路径时（不含端点），$u,v$ 不形成祖先关系，交换后无影响。

而对于根为 $v$ 子树内节点的情况，$v$ 为 $u$ 的祖先，交换后 $-1$ 代价。而对于根不在上述两者内的情况，$u$ 为 $v$ 的祖先，交换后 $+1$ 代价。

### 情况 3

类似情况 $2$。

$v$ 为 $u$ 的祖先，即 $lca(u,v)=v$。当根为 $u,v$ 间路径时（不含端点），$u,v$ 不形成祖先关系，交换后无影响。

对于根为 $u$ 子树内节点的情况，$u$ 为 $v$ 的祖先，交换后 $+1$ 代价。而对于根不在上述两者内的情况，$v$ 为 $u$ 的祖先，交换后 $-1$ 代价。

---

不难发现操作可以转成子树差分的形式，用预处理 dfs 序加线段树维护即可，实现较长。

### 复杂度

- 时间：$O((n+q)\log n)$。
- 空间：$O(n\log n)$。

## Code

::::info[点击查看带注释代码]
```cpp
#include <iostream>
#include <vector>
#define _1 (__int128)1

using namespace std;
using ll = long long;
using pii = pair<int, int>;

void FileIO (const string s) {
  freopen((s + ".in").c_str(), "r", stdin);
  freopen((s + ".out").c_str(), "w", stdout);
}

const int N = 2e5 + 10;

struct SegTree {
  ll mi, lzy;
} tr[N * 4];

int n, q, a[N], b[N], tr_[N], p[N], all[N], fa[N][20], dep[N], dfn[N], mx[N], dfncnt, rdfn[N];
ll dp[N];
vector<int> g[N];

inline int lowbit (int x) {
  return x & -x;
}

void modify_ (int x) {
  while (x <= n) tr_[x]++, x += lowbit(x);
}

int Query (int x) {
  int ret = 0;
  while (x) ret += tr_[x], x -= lowbit(x);
  return ret;
}

void init (int x) { // 预处理 dfs序、倍增数组、dp
  dep[x]++, dfn[x] = mx[x] = ++dfncnt, rdfn[dfncnt] = x;
  for (int i = 1; i <= 17; i++) fa[x][i] = fa[fa[x][i - 1]][i - 1];
  int t = Query(b[x] - 1);
  for (int i : g[x]) if (i != fa[x][0]) {
    fa[i][0] = x, dep[i] = dep[x], init(i), p[i] = Query(b[x] - 1) - t;
    all[x] += p[i], t += p[i], dp[x] += dp[i] + p[i], mx[x] = mx[i];
  }
  modify_(b[x]);
}

void dfs (int x) { // 换根 dp
  dp[x] += b[x] - 1 - all[x]; // 算上换根后与 x 形成的逆序对数
  for (int i : g[x])
    if (i != fa[x][0])
      dp[i] += dp[x] - p[i] - dp[i], dfs(i);
}

void pushup (int id) {
  tr[id].mi = min(tr[id * 2].mi, tr[id * 2 + 1].mi);
}

void pushdown (int id) {
  tr[id * 2].mi += tr[id].lzy, tr[id * 2].lzy += tr[id].lzy;
  tr[id * 2 + 1].mi += tr[id].lzy, tr[id * 2 + 1].lzy += tr[id].lzy;
  tr[id].lzy = 0;
}

void build (int id, int l, int r) {
  if (l == r) {
    tr[id].mi = dp[rdfn[l]];
    return ;
  }
  int mid = (l + r) >> 1;
  build(id * 2, l, mid), build(id * 2 + 1, mid + 1, r);
  pushup(id);
}

void modify (int id, int l, int r, int x, int y, int z) {
  if (l >= x && r <= y) {
    tr[id].mi += z, tr[id].lzy += z;
    return ;
  } else if (l > y || r < x) return ;
  int mid = (l + r) >> 1;
  pushdown(id);
  modify(id * 2, l, mid, x, y, z), modify(id * 2 + 1, mid + 1, r, x, y, z);
  pushup(id);
}

int lca (int x, int y) {
  if (dep[x] < dep[y]) swap(x, y);
  for (int i = 17; i >= 0; i--)
    if ((dep[x] - dep[y]) >> i & 1)
      x = fa[x][i];
  if (x == y) return x;
  for (int i = 17; i >= 0; i--)
    if (fa[x][i] != fa[y][i])
      x = fa[x][i], y = fa[y][i];
  return fa[x][0];
}

int Get (int x, int y) { // 差分时需要找到 x 位于 y 的哪个儿子的子树内
  for (int i = 17; i >= 0; i--)
    if ((dep[x] - dep[y] - 1) >> i & 1)
      x = fa[x][i];
  return x;
}

signed main () {
  ios::sync_with_stdio(0), cin.tie(0);
  // FileIO("");
  cin >> n >> q;
  for (int i = 1; i <= n; i++)
    cin >> a[i], b[a[i]] = i;
  for (int i = 1, x, y; i < n; i++)
    cin >> x >> y, g[x].push_back(y), g[y].push_back(x);
  init(1), dfs(1), build(1, 1, n);
  cout << tr[1].mi << '\n';
  for (int i = 1, u, x, y; i <= q; i++) {
    cin >> u, x = a[u], y = a[u + 1];
    int t = lca(x, y);
    if (t == x) { // 差分维护即可
      int t_ = Get(y, x);
      modify(1, 1, n, 1, n, 1), modify(1, 1, n, dfn[t_], mx[t_], -1), modify(1, 1, n, dfn[y], mx[y], -1);
    } else if (t == y) {
      int t_ = Get(x, y);
      modify(1, 1, n, 1, n, -1), modify(1, 1, n, dfn[t_], mx[t_], 1), modify(1, 1, n, dfn[x], mx[x], 1);
    } else {
      modify(1, 1, n, dfn[x], mx[x], 1), modify(1, 1, n, dfn[y], mx[y], -1);
    }
    swap(a[u], a[u + 1]);
    cout << tr[1].mi << '\n';
  }
  return 0;
}
```
::::
