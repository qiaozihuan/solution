考虑对于一个确定的 $T$ 如何求出答案。考虑把每个区间挂在拆分出的 $O(\log n)$ 个树结点上，考虑一个自下而上的过程，对于一个结点，如果没挂区间不需要管他；否则，如果已经选择的结点足以分别拼成左右孩子，也不需要选择；否则选择他一定不劣。

这种方法得到的选择是确定的，把贡献挂在每个结点 $u$ 上，计算有多少个 $T$ 需要选择他。考虑每种区间的限制：

- 包含 $u$ 父亲的区间：没有限制。设这类区间有 $x$  个。

- 包含 $u$ 但不包含 $u$ 父亲的区间，即挂在了 $u$ 上的：这些区间至少选择一个。设这类区间有 $y$ 个。

- 与 $u$ 有交但不包含 $u$ 的区间，即挂在了 $u$ 的某几个子孙上的：这些区间会使得子树中的一些结点被选择，如果他们能分别拼成左右孩子那么 $u$ 就不会被选择了。所以限制是不能拼出，这个限制比较奇怪。设这类区间有 $z$ 个。

显然这三部分是独立的。第一部分的方案数是 $2^x$，第二部分是 $2^y - 1$，第三部分比较困难，考虑正难则反，用 $2^z$ 减去可以拼出的方案数。

不难发现充要条件是，这些区间的并包含 $u$。必要性显然，如果你发现不了充分性，反证法易证。

于是转化成：在 $z$ 个区间中选择若干个使得区间的并包含 $[l,r]$ 的方案数，并且所有问题的 $\sum z$ 是 $O(m \log n)$ 级别的，$\sum r - l + 1$ 是 $O(n \log n)$ 级别的。考虑按右端点扫描所有区间，并维护 $f_i$ 表示最长的已被覆盖的前缀为 $[l,i]$ 的方案数，转移考虑是否选择这个区间，需要进行：区间求和、单点修改、区间乘 $2$，使用线段树维护即可。

这样以 $O((m+n) \log^2 n)$ 的复杂度做完了。

:::info[这是一份正确性大概没有问题但是被卡常的代码，懒得卡了，《请注意你的时间常数》]

```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define dF(i, a, b) for (int i = (a); i >= (b); --i)

using namespace std;
using i64 = long long;
using i128 = __int128;
using u32 = unsigned int;
using u64 = unsigned long long;
using pii = array<int, 2>;
const int N = 1e5 + 5, M = 3e5 + 5;
const int P = 998244353;

int qpow(int x, int y) {
  int res = 1;
  for (; y; x = 1ll * x * x % P, y >>= 1)
    if (y & 1) res = 1ll * res * x % P;
  return res;
}
int sub(int x, int y) { return x -= y, min<u32>(x + P, x); }
int add(int x, int y) { return x += y, min<u32>(x - P, x); }

int n, m, qp[M], ans;

int t[N * 4], f[N]; vector<pii> p[N * 4];
void upd(int ql, int qr, int l = 1, int r = n, int u = 1) {
  if (ql <= l && r <= qr) return ++t[u], void();
  p[u].push_back({max(ql, l), min(qr, r)});
  int mid = l + r >> 1;
  if (ql <= mid) upd(ql, qr, l, mid, u * 2);
  if (qr > mid) upd(ql, qr, mid + 1, r, u * 2 + 1);
}

int s[N * 4], a[N * 4];
void pu(int u) { s[u] = add(s[u * 2], s[u * 2 + 1]); }
void pt(int u, int k) { s[u] = 1ll * s[u] * k % P, a[u] = 1ll * a[u] * k % P; }
void pd(int u) { if (a[u] != 1) pt(u * 2, a[u]), pt(u * 2 + 1, a[u]), a[u] = 1; }
void updy(int ql, int qr, int k, int l = 0, int r = n, int u = 1) {
  if (ql <= l && r <= qr) return pt(u, k), void();
  pd(u); int mid = l + r >> 1;
  if (ql <= mid) updy(ql, qr, k, l, mid, u * 2);
  if (qr > mid) updy(ql, qr, k, mid + 1, r, u * 2 + 1);
  pu(u);
}
void updx(int x, int k, int l = 0, int r = n, int u = 1) {
  if (l == r) return s[u] = k, void();
  pd(u); int mid = l + r >> 1;
  if (x <= mid) updx(x, k, l, mid, u * 2);
  else updx(x, k, mid + 1, r, u * 2 + 1);
  pu(u);
}
int qry(int ql, int qr, int l = 0, int r = n, int u = 1) {
  if (ql <= l && r <= qr) return s[u];
  pd(u); int mid = l + r >> 1, res = 0;
  if (ql <= mid) res = add(res, qry(ql, qr, l, mid, u * 2));
  if (qr > mid) res = add(res, qry(ql, qr, mid + 1, r, u * 2 + 1));
  return res;
}
void bld(int l = 0, int r = n, int u = 1) {
  a[u] = 1; if (l == r) return ;
  int mid = l + r >> 1;
  bld(l, mid, u * 2), bld(mid + 1, r, u * 2 + 1);
}

void solve(int l = 1, int r = n, int u = 1) {
  ans = add(ans, 1ll * sub(qp[t[u]], 1) * qp[m - t[u]] % P);
  if (!p[u].empty()) {
    sort(p[u].begin(), p[u].end(), [&](pii x, pii y) -> bool { return x[1] == y[1] ? x[0] > y[0] : x[1] < y[1]; });
    int res = 0, cnt = p[u].size();
    updy(1, n, 0), updx(l - 1, 1);
    F(i, l - 1, r) f[i] = 0; f[l - 1] = 1;
    for (auto [ql, qr] : p[u]) {
      int tmp = add(qry(ql - 1, qr), qry(qr, qr)); updx(qr, tmp);
      if (l - 1 <= ql - 2) updy(l - 1, ql - 2, 2);
    }
    res = qry(r, r);
    ans = sub(ans, 1ll * res * sub(qp[t[u]], 1) % P * qp[m - t[u] - cnt] % P);
  }
  if (l == r) return ;
  int mid = l + r >> 1;
  solve(l, mid, u * 2);
  solve(mid + 1, r, u * 2 + 1);
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n >> m, qp[0] = 1;
  F(i, 1, m) qp[i] = 2ll * qp[i - 1] % P;
  F(i, 1, m) { int l, r; cin >> l >> r, upd(l, r); }
  bld(), solve(), cout << ans << "\n";
  return 0;
}
```

:::
