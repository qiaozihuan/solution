数据结构学傻警告。

下面 $ans \gets x$ 均表示 `ans += x`。

设 $ans_k = \sum\limits_{i = 1}^{n - k + 1} \max\limits_{j = i}^{i + k - 1} a_j$，先考虑没有修改，但是求所有 $ans_k$ 怎么做。

考察一个数字 $a_i$ 对某个 $ans_k$ 的贡献：

- 设 $L_i$ 表示 $i$ 左边第一个大于 $a_i$ 的数，$R_i$ 表示 $i$ 右边第一个不小于 $a_i$ 的数。

- 显然在开区间 $\big(  \max(L_i, i - k), \min(R_i, i + k) \big) $ 中任选一个长度为 $k$ 的区间，$a_i$ 都是最大值。

- 于是 $ans_k \gets a_i \max \big(0, \min\{k, R_i - L_i - k, i - L_i, R_i - i\} \big)$。

这个看上去可以做，所以我们先放在一边，考虑加入修改操作后怎么做：

假设我们做了 $a_p \gets a_p + 1$，一个区间的 $\max$ 要么不变，要么加 $1$。而且一个区间的 $\max$ 加 $1$ 当且仅当，修改操作后区间中除 $a_p$ 外，没有 $\ge a_p$ 的数。

于是找 $a_p$ 之前第一个 $\ge a_p$ 的位置，记为 $L$；$a_p$ 之后第一个 $\ge a_p$ 的位置，记为 $R$（找 $L, R$ 可以线段树二分），在 $\big(\max(L, p - k), \min(R, p + k)\big)$ 中任意长度为 $k$ 的区间 $\max$ 都加 $1$。

所以相当于对于所有 $k$，执行 $ans_k \gets \max\big(0, \min\{k, R - L - k, i - L, R - i\}\big)$。

设 $i - L = p, R - i = q$，那么 $ans_k \gets \max\big(0, \min\{p, q, k, p + q - k\} \big)$。

令 $p \le q$，当 $k \in [1, p]$ 时 $ans_k \gets k$；当 $k \in (p, q]$ 时 $ans_k \gets p$，当 $k \in (q, p + q]$ 时 $ans_k \gets p + q - k$，于是可以用线段树维护关于 $k$ 的一次函数。

求初始时 $ans_k$ 的问题是一样的。

时间复杂度 $O(n \log n)$。

```cpp
#include <iostream>
#include <algorithm>
#include <stack>

using namespace std;
using LL = long long;
using Pii = pair<LL, LL>;

const int kN = 5e5 + 5; 
const int kT = kN * 4; 

int n, q;
int a[kN];

struct Seg {
  #define lc (k << 1)
  #define rc ((k << 1) | 1)

  int mx[kT];

  void Build (int k, int L = 1, int R = n) {
    if (L == R) {
      mx[k] = a[L];
      return; 
    }
    int mid = (L + R) >> 1;
    Build(lc, L, mid);
    Build(rc, mid + 1, R);
    mx[k] = max(mx[lc], mx[rc]);
  }

  void Add (int k, int x, int L = 1, int R = n) {
    if (L == R) return ++mx[k], void();
    int mid = (L + R) >> 1;
    if (x <= mid) Add(lc, x, L, mid);
    else Add(rc, x, mid + 1, R);
    mx[k] = max(mx[lc], mx[rc]);
  }

  int Subtree_pre (int k, int x, int L, int R) {
    if (L == R) return L;
    int mid = (L + R) >> 1;
    if (mx[rc] >= a[x]) return Subtree_pre(rc, x, mid + 1, R);
    else return Subtree_pre(lc, x, L, mid);
  }

  int Find_pre (int k, int x, int L = 1, int R = n) {
    if (L == R) return -1;
    int mid = (L + R) >> 1;
    if (x <= mid) return Find_pre(lc, x, L, mid);
    int ret = Find_pre(rc, x, mid + 1, R);
    if (ret != -1) return ret;
    if (mx[lc] >= a[x]) return Subtree_pre(lc, x, L, mid); 
    return -1;
  }

  int Subtree_nex (int k, int x, int L, int R) {
    if (L == R) return L; 
    int mid = (L + R) >> 1;
    if (mx[lc] >= a[x]) return Subtree_nex(lc, x, L, mid);
    else return Subtree_nex(rc, x, mid + 1, R);
  }

  int Find_nex (int k, int x, int L = 1, int R = n) {
    if (L == R) return -1;
    int mid = (L + R) >> 1;
    if (x > mid) return Find_nex(rc, x, mid + 1, R);
    int ret = Find_nex(lc, x, L, mid);
    if (ret != -1) return ret;
    if (mx[rc] >= a[x]) return Subtree_nex(rc, x, mid + 1, R);
    return -1;
  }

  #undef lc
  #undef rc
} seg;

Pii operator+ (Pii a, Pii b) {
  return {a.first + b.first, a.second + b.second};
}

struct Seg2 {
  #define lc (k << 1)
  #define rc ((k << 1) | 1)

  Pii tag[kT];

  void Add (int k, int l, int r, Pii a, int L = 1, int R = n) {
    if (l <= L && r >= R) {
      tag[k] = tag[k] + a;
      return;  
    } 
    int mid = (L + R) >> 1;
    if (l <= mid) Add(lc, l, r, a, L, mid);
    if (r > mid) Add(rc, l, r, a, mid + 1, R);
  }

  Pii Query (int k, int x, int L = 1, int R = n) {
    Pii res = tag[k];
    if (L != R) {
      int mid = (L + R) >> 1;
      if (x <= mid) res = res + Query(lc, x, L, mid);
      else res = res + Query(rc, x, mid + 1, R);
    }
    return res;
  }

  #undef lc 
  #undef rc
} seg2;

void Add (int p, int q, int v) {
  int a = min(p, q), b = p + q;
  seg2.Add(1, 1, a, {v, 0});
  if (p != q) seg2.Add(1, a + 1, b - a, {0, 1ll * v * a});
  if (max(p, q) != n) seg2.Add(1, b - a + 1, min(b, n), {-v, 1ll * v * b});
  // for (int k = 1; k <= n; ++k) {
  //   arr[k] += 1ll * v * max(0, min({p, q, k, p + q - k}));
  // }
}

LL Query (int k) {
  Pii line = seg2.Query(1, k);
  return line.first * k + line.second;
}

int main () {
  cin.tie(0)->sync_with_stdio(0);
  cin >> n >> q;
  for (int i = 1; i <= n; ++i) cin >> a[i];
  stack<int> st;
  static int L[kN], R[kN];
  for (int i = 1; i <= n; ++i) {
    while (!st.empty() && a[i] > a[st.top()]) {
      R[st.top()] = i; 
      st.pop();
    }
    L[i] = (st.empty() ? 0 : st.top());
    st.push(i);
  }
  while (!st.empty()) R[st.top()] = n + 1, st.pop();
  for (int i = 1; i <= n; ++i) {
    Add(i - L[i], R[i] - i, a[i]);
  }
  seg.Build(1);
  for (int i = 1; i <= q; ++i) {
    char o;
    int x;
    cin >> o >> x;
    if (o == '?') {
      // cout << arr[x] << '\n';
      cout << Query(x) << '\n';
    }
    else {
      ++a[x], seg.Add(1, x);
      int L = seg.Find_pre(1, x), R = seg.Find_nex(1, x);
      if (L == -1) L = 0; 
      if (R == -1) R = n + 1;
      Add(x - L, R - x, 1);
    }
  }
  return 0; 
}
```
