> [full version](https://www.luogu.com.cn/blog/Moeebius/noip-2023-sol)

考虑一个显然的 $O(\sum n^2)$ DP：记 $f_i$ 表示第 $i$ 天结束最后一轮跑步所得到的最大能量值，然后从 $[1,i-k-1]$ 进行转移。

考虑在值域与 $m$ 同阶的情况下进行优化：对于 $f_i$ 的转移，我们只需要知道 $[1, i-k-1]$ 中 $f$ 的最大值，以及对应的起始时间所对应的 **跑步减少的能量值** 和 **吃饭增加的能量值**。

把所有贡献都挂到最后一次跑步的起始点上：

- $f$ 的贡献是好维护的，搞个前缀 $\max$ 就行；

- 吃饭增加的能量值也是好维护的；

- 唯一略显困难的是跑步减少的能量值，注意到其是一个等差数列的形式，因此可以先把每个位置赋上一个基准值，第 $i$ 个位置为 $di$，查的时候只要减去末位置的基准值即可。

因此我们只需要单点改区间 $\max$，线段树即可，时间复杂度 $O(\sum n \log n)$。

---

但是值域很大，发现只有 $m$ 个挑战涉及到的位置以及前后 $\pm 1$ 的位置有用，离散化即可。时间复杂度 $O(\sum m \log m)$。

```cpp
constexpr ll MAXN = 4e5 + 5;
int n, m;
ll K, d, f[MAXN];
tuple<ll, ll, ll> a[MAXN];
vector<ll> pool;
struct Node {
    int l, r;
    ll val, tag;
    Node() : l(0), r(0), val(0), tag(0) {}
} T[MAXN << 2];
#define lc(p) ((p) << 1)
#define rc(p) ((p) << 1 | 1)
il void pushUp(int p) { T[p].val = max(T[lc(p)].val, T[rc(p)].val); }
il void __f(int p, ll tg) { T[p].val += tg, T[p].tag += tg; }
il void pushDown(int p) {
    __f(lc(p), T[p].tag);
    __f(rc(p), T[p].tag);
    T[p].tag = 0;
}
void build(int p, int l, int r) {
    T[p] = {};
    T[p].l = l, T[p].r = r;
    if (l == r) {
        T[p].val = pool[l - 1] * d; // 基准值
        return;
    }
    int mid = (l + r) >> 1;
    build(lc(p), l, mid), build(rc(p), mid + 1, r);
    pushUp(p);
}
void update(int p, ll ql, ll qr, ll val) {
    int l = T[p].l, r = T[p].r;
    if (ql <= l && qr >= r)
        return __f(p, val), void();
    int mid = (l + r) >> 1;
    pushDown(p);
    if (ql <= mid)
        update(lc(p), ql, qr, val);
    if (qr > mid)
        update(rc(p), ql, qr, val);
    pushUp(p);
}
ll query(int p, ll ql, ll qr) {
    int l = T[p].l, r = T[p].r;
    if (ql <= l && qr >= r)
        return T[p].val;
    int mid = (l + r) >> 1;
    ll ans = 0;
    pushDown(p);
    if (ql <= mid) ans = max(ans, query(lc(p), ql, qr));
    if (qr > mid) ans = max(ans, query(rc(p), ql, qr));
    return ans;
}
il ll trans(ll x) {
    return lower_bound(pool.begin(), pool.end(), x) - pool.begin() + 1;
}
il ll trans2(ll x) {
    return upper_bound(pool.begin(), pool.end(), x) - pool.begin();
} // 处理边界问题

il void solve() {
    pool.clear(), pool.eb(1);
  read(n, m, K, d);
  For(i, 1, m) {
    ll x, y, v;
    read(x, y, v);
    a[i] = {x, y, v};
    pool.eb(x), pool.eb(x - y + 1), pool.eb(max(x - K + 1, 1ll));
  }
  sort(pool.begin(), pool.end());
  pool.erase(unique(pool.begin(), pool.end()), pool.end());

  sort(a + 1, a + 1 + m);
  build(1, 1, pool.size());
  fill(f + 1, f + 1 + pool.size(), 0);
  int id = 1;
  for (int _i = 0; _i < pool.size(); _i++) {
    ll cur = pool[_i];
    while (id <= m && get<0>(a[id]) == cur) {
      update(1, 1, trans(get<0>(a[id]) - get<1>(a[id]) + 1), get<2>(a[id]));
      id++;
    }
    if (cur > 2) update(1, _i + 1, _i + 1, f[trans2(cur - 2)]);
    f[_i + 1] = query(1, trans(max(1ll, cur - K + 1)), _i + 1) - 1ll * (cur + 1) * d;
    f[_i + 1] = max(f[_i], f[_i + 1]);
  }
  cout << f[pool.size()] << endl;
}
il void Main() {
  freopen("run.in", "r", stdin);
  freopen("run.out", "w", stdout);
  int c, T;
  read(c, T);
  while (T--) solve();
}
```
