提供一个 $\mathcal{O}(n \alpha(n) + m + h)$ 的做法，目前是最优解。

如果对优化没有兴趣可以只看前面部分。

## 常规解法

对于一个限制 $(l, r, x)$，我们发现需要满足两点：

1. $[l, r]$ 中存在 $x$。
2. $\max_{i = l} ^ r a_i \le x$，即 $[l, r]$ 中不存在大于 $x$ 的数。

第一点需要讨论复杂的区间关系，我们不妨先处理第二点。

考虑求出 $lim_i$ 表示 $a_i$ 能取的最大值，注意到 $i$ 点能取的最大值就是 $\min_{l_j \le i \le r_j} x_j$，线段树维护区间取 $\min$ 和 $\mathcal{O}(n)$ 查询序列即可。

再考虑限制 $(l, r, x)$，容易发现只有 $lim_i = x$ 的 $i$ 满足条件，因为 $[l, r]$ 间不会存在 $lim_i > x$，且 $lim_i < x$ 无法贡献答案。

这启发我们把所有 $lim_i = x$ 的位置和所有限制 $(l, r, x)$ 放在一起动态规划，设 $dp_{i, j}$ 表示考虑了前 $i$ 个位置，上一个 $a_i = x$ 位置为 $j$。

当没有限制时，有转移：

$dp_{i, i} = \sum_{j = 1} ^ {i - 1} dp_{i - 1, j}$，即 $a_i = x$ 的方案数。

$dp_{i, j} = x \times dp_{i - 1, j}$，即 $a_i \not = x$ 的方案数。

加上限制，容易发现限制 $(l, r,  x)$ 就相当于 $[l, r]$ 间必须有一个 $a_i = x$，将限制挂在 $r$ 上面，当遍历到 $r$ 时清空所有 $j < l$ 的 $dp_{i, j}$ 即可。

这部分是单点修改、全局乘和前缀清空。

可以维护全局和，全局乘法标记，最长清空前缀，时间复杂度 $\mathcal{O}(n \log n)$。

可以结合代码食用，这部分的代码：

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
using namespace std;
using ll = long long;
constexpr int N = 2e6 + 10, mod = 1e9 + 7;
inline int rd() {
  int x = 0, f = 1; char ch = getchar();
  while (ch < '0' || ch > '9'){ if (ch == '-') f = -1; ch = getchar();}
  while (ch >= '0' && ch <= '9'){ x = (x << 3) + (x << 1) + ch - 48; ch = getchar();}
  return x * f;
}
inline int qpow(int x, int y = mod - 2) {
  int res = 1;
  for (; y; x = (ll) x * x % mod, y >>= 1) if (y & 1) res = (ll) res * x % mod;
  return res;
}
int n, m, h, lim[N];
int ans = 1;
int l[N], r[N], x[N];
int val[N], cntv;
vector<pair<int, int>> qry[N];
vector<int> pt[N];
struct SegTree {
  int t[N << 2];
  #define lc(p) p << 1
  #define rc(p) p << 1 | 1
  void build() {
    for (int i = 1; i <= (n << 2); i++) t[i] = h;
  }
  void modify(int p, int l, int r, int ql, int qr, int v) {
    if (l > qr || ql > r) return ;
    if (ql <= l && r <= qr) return t[p] = min(t[p], v), void();
    int mid = l + r >> 1;
    modify(lc(p), l, mid, ql, qr, v), modify(rc(p), mid + 1, r, ql, qr, v);
  } 
  void pushdown(int p) {
    t[lc(p)] = min(t[lc(p)], t[p]);
    t[rc(p)] = min(t[rc(p)], t[p]);
  }
  void query(int p, int l, int r) {
    if (l == r) return lim[l] = t[p], void();
    int mid = l + r >> 1;
    pushdown(p);
    query(lc(p), l, mid), query(rc(p), mid + 1, r);
  }
} t;
int sum, zero, tag[N], mx[N], f[N]; 
int calc(int x) {
  sum = 1, tag[0] = 1, zero = 0;
  for (auto [l, r] : qry[x]) {
    l = lower_bound(pt[x].begin(), pt[x].end(), l) - pt[x].begin() + 1;
    r = upper_bound(pt[x].begin(), pt[x].end(), r) - pt[x].begin();
    if (l > r) return 0;
    mx[r] = max(mx[r], l);
  }
  f[0] = 1;
  for (int i = 1; i <= pt[x].size(); i++) {
    f[i] = sum;
    tag[i] = 1ll * tag[i - 1] * x % mod;
    sum = (sum + (1ll * sum * x % mod)) % mod;
    for (; zero < mx[i]; zero++) 
      sum = ((sum - (1ll * f[zero] * qpow(tag[zero]) % mod * tag[i] % mod)) + mod) % mod;
  }
  for (int i = 0; i <= pt[x].size(); i++)
    f[i] = tag[i] = mx[i] = 0;
  return sum;
}
int main() {
  n = rd(), m = rd(), h = rd();
  t.build();
  for (int i = 1; i <= m; i++) {
    l[i] = rd(), r[i] = rd(), x[i] = rd();
    t.modify(1, 1, n, l[i], r[i], x[i]);
    qry[x[i]].pb(l[i], r[i]);
    val[++cntv] = x[i];
  }
  t.query(1, 1, n);
  for (int i = 1; i <= n; i++) {
    pt[lim[i]].pb(i), val[++cntv] = lim[i];
    if (lim[i] == h) ans = 1ll * ans * h % mod;
  }
  sort(val + 1, val + cntv + 1);
  cntv = unique(val + 1, val + cntv + 1) - val - 1;
  for (int i = 1; i <= cntv; i++) {
    if (val[i] < h) 
      ans = 1ll * ans * calc(val[i]) % mod;
  }
  cout << ans << endl;
}
```

## 优化

你需要先阅读上方的代码。

注：因为 $h \le 10 ^ 6$，所以下面的排序都是 $\mathcal{O}(n + h)$ 的计数排序。

考虑上边代码的复杂度瓶颈：

1. 线段树求 $lim$ 数组。

2. 二分 $l, r$ 在 $lim_i = x$ 点中的位置。

3. $\mathcal{O}(\log n)$ 求逆元。

用并查集替换线段树：

按限制 $x$ 从小到大处理，用并查集维护下一个未赋值的位置，每次赋值时用并查集跳过已经赋过值的位置。

每个位置最多赋值一次，时间复杂度 $\mathcal{O}(n \alpha(n))$。

用双指针替换二分：

将询问数组复制两遍，记为 $q_1, q_2$。

以 $x$ 为第一关键字，$l$ 为第二关键字排序 $q_1$。

计算 $lim_i = v$ 的答案时取出 $q_1$ 中 $x_i = v$ 的部分，这部分的 $l_i$ 也是有序的，所以我们可以用双指针扫描 $l_i$ 和 $lim_i = v$ 的 $i$，算出最后一个 $\le l_i$ 的位置。

以 $x$ 为第一关键字，$r$ 为第二关键字排序 $q_2$，可以用同样的方法算出第一个 $\ge r_i$ 的位置。

逆元比较简单，因为 $lim_i = x$ 时的第 $i$ 个位置的懒标记是 $x ^ i$，所以第 $i$ 个位置的懒标记的逆元是 $x ^ {-i} = (x ^ {-1}) ^ i$，直接预处理出 $x$ 的逆元，dp 的时候暴力乘即可。

时间复杂度 $\mathcal{O}(n \alpha(n) + m + h)$。

代码：

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
using namespace std;
using ll = long long;
constexpr int N = 2e6 + 10, mod = 1e9 + 7;
inline int rd() {
  int x = 0, f = 1; char ch = getchar();
  while (ch < '0' || ch > '9'){ if (ch == '-') f = -1; ch = getchar();}
  while (ch >= '0' && ch <= '9'){ x = (x << 3) + (x << 1) + ch - 48; ch = getchar();}
  return x * f;
}

int n, m, h, lim[N];
int inv[N];
int ans = 1;
int lb[N], le[N], re[N], rb[N];
int l[N], r[N], x[N];
vector<int> qry[N];
vector<int> pt[N];
struct DSU {
  int fa[N];
  void init() { 
    for (int i = 1; i <= n + 1; i++) fa[i] = i;
  }
  int find(int u) {
    return fa[u] == u ? u : fa[u] = find(fa[u]);
  }
  void merge(int u, int v) {
    u = find(u), v = find(v);
    fa[u] = v;
  }
} t;
void init() {
  inv[1] = 1;
  for (int i = 2; i <= h; i++) {
    inv[i] = 1ll * (mod - mod / i) * inv[mod % i] % mod;
  }
}
int cnt[N], ordl[N], ordr[N], tmp[N];
void qsort(int *order, int key[], int v) { 
  for (int i = 0; i <= v; i++) cnt[i] = 0;
  for (int i = 1; i <= m; i++) cnt[key[order[i]]]++;
  for (int i = 1; i <= v; i++) cnt[i] += cnt[i - 1];
  for (int i = m; i >= 1; i--) {
      int id = order[i];
      tmp[--cnt[key[id]]] = id;
  }
  for (int i = 1; i <= m; i++) order[i] = tmp[i - 1];
}

int sz, sum, zero, ix, tag[N], itag[N], mx[N], f[N]; 
pair<int, int> seg[N];
inline int calc(int x) {
  sz = pt[x].size(), sum = 1, zero = 0, ix = inv[x], tag[0] = itag[0] = 1;
  int p = 0;
  for (int i = lb[x]; i <= le[x]; i++) {
    int id = ordl[i];
    while (p < sz && pt[x][p] < l[id]) p++;
    seg[id].first = p + 1;
  }
  int q = 0;
  for (int i = rb[x]; i <= re[x]; i++) {
    int id = ordr[i];
    while (q < sz && pt[x][q] <= r[id]) q++;
    seg[id].second = q;
  }
  for (auto v : qry[x]) {
    int l = seg[v].first, r = seg[v].second;
    if (l > r) return 0;
    mx[r] = max(mx[r], l);
  }
  f[0] = 1;
  for (int i = 1; i <= sz; i++) {
    f[i] = sum;
    tag[i] = 1ll * tag[i - 1] * x % mod;
    itag[i] = 1ll * itag[i - 1] * ix % mod;
    sum = (sum + (1ll * sum * x % mod)) % mod;
    for (; zero < mx[i]; zero++) 
      sum = ((sum - (1ll * f[zero] * itag[zero] % mod * tag[i] % mod)) + mod) % mod;
  }
  for (int i = 0; i <= sz; i++)
    f[i] = tag[i] = mx[i] = 0;
  return sum;
}
int main() {
  n = rd(), m = rd(), h = rd();
  for (int i = 1; i <= m; i++) {
    l[i] = rd(), r[i] = rd(), x[i] = rd();
    qry[x[i]].pb(i);
  }
  t.init();
  for (int i = 1; i <= n; i++) lim[i] = h;
  for (int v = 0; v < h; v++) 
    for (auto id : qry[v]) {  
      for (int p = t.find(l[id]); p <= r[id]; p = t.find(p + 1)) {
        lim[p] = v;
        t.merge(p, p + 1);
      }
    }
  for (int i = 1; i <= n; i++) {
    pt[lim[i]].pb(i);
    if (lim[i] == h) ans = 1ll * ans * h % mod;
  }
  for (int i = 1; i <= m; i++) ordl[i] = ordr[i] = i;
  qsort(ordl, l, n);
  qsort(ordl, x, h - 1);
  qsort(ordr, r, n);
  qsort(ordr, x, h - 1);
  for (int i = 1; i <= m; i++) {
    int v = x[ordl[i]];
    if (!lb[v]) lb[v] = i;
    le[v] = i;
  } 
  for (int i = 1; i <= m; i++) {
    int v = x[ordr[i]];
    if (!rb[v]) rb[v] = i;
    re[v] = i; 
  }
  init();
  for (int v = 1; v < h; v++) {
    if (!pt[v].empty()) 
      ans = 1ll * ans * calc(v) % mod;
  }
  cout << ans << endl;
}
```
