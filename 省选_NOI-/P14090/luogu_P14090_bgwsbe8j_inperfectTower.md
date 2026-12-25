给个略有不同的。

直接考虑答案显然是依托构式，注意到答案的形式是对于所有穿过了某些点的区间，所以不难想到容斥变成最小化没有任何点的区间。

离散化坐标，然后可以设 $dp_{x, k}$ 表示刚刚在 $x$ 放完点并且只考虑 $r$ 在 $x$ 之前的区间的答案。那么显然 $dp_{x, k} = \min \limits_{0 \le i < k} (dp_{i, k - 1} + |\{y : i < A_y \land B_y < x\}|)$（后面的东西是所有 $n$ 个区间中，严格在 $(i, x)$ 之间的区间，也就是我们要加的答案）。

这个结构一看就很扫描线（而且已经离线好了），所以可以对于每一个 $k$ 求出所有 $dp_{x, k}$。求的时候对着区间扫描线，用一棵线段树维护区间加区间 $\min$ 即可。

答案不太好求，所以在离散化之后的值中加上一个 $\infty$，最后答案就是 $\min \limits_{1 \le i \le k + 1} dp_{V, i}$。注意我们加了一个占位符所以这个 $\min$ 的上界是 $k + 1$。

```cpp
#include <bits/stdc++.h>
//#define int ll
//#define DEBUG
using namespace std;
using ll = long long;

const int kInf = 1000000000;

struct node {
  int l, r;
}arr[10010];

int n, k, d[160016], t[160016], dp[40040][55], tmp[40040], tc;

void pushdn(int id) {
  d[id * 2] += t[id], d[id * 2 + 1] += t[id];
  t[id * 2] += t[id], t[id * 2 + 1] += t[id];
  t[id] = 0;
}
void build(int cur, int id = 1, int l = 0, int r = tc) {
  t[id] = 0;
  if(l == r) {
    d[id] = dp[l][cur];
    return ;
  }
  int mid = (l + r) >> 1;
  build(cur, id * 2, l, mid);
  build(cur, id * 2 + 1, mid + 1, r);
  d[id] = min(d[id * 2], d[id * 2 + 1]);
}
void modify(int ml, int mr, int v, int id = 1, int l = 0, int r = tc) {
  if(r < ml || mr < l) return ;
  if(ml <= l && r <= mr) {
    d[id] += v, t[id] += v;
    return ;
  }
  pushdn(id);
  int mid = (l + r) >> 1;
  modify(ml, mr, v, id * 2, l, mid);
  modify(ml, mr, v, id * 2 + 1, mid + 1, r);
  d[id] = min(d[id * 2], d[id * 2 + 1]);
}
int query(int ql, int qr, int id = 1, int l = 0, int r = tc) {
  if(r < ql || qr < l) return kInf;
  if(ql <= l && r <= qr) return d[id];
  pushdn(id);
  int mid = (l + r) >> 1;
  return min(query(ql, qr, id * 2, l, mid), query(ql, qr, id * 2 + 1, mid + 1, r));
}

signed main() {
  //freopen("lucky.in", "r", stdin);
  //freopen("lucky.out", "w", stdout);
#ifndef DEBUG
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
#endif
  cin >> n >> k;
  for(int i = 1; i <= n; i++) {
    cin >> arr[i].l >> arr[i].r;
    tmp[++tc] = arr[i].l, tmp[++tc] = arr[i].l - 1;
    tmp[++tc] = arr[i].r, tmp[++tc] = arr[i].r + 1;
  }
  tmp[++tc] = kInf;
  sort(tmp + 1, tmp + tc + 1);
  tc = unique(tmp + 1, tmp + tc + 1) - tmp - 1;
  for(int i = 1; i <= tc; i++) dp[i][0] = kInf;
  for(int i = 1; i <= n; i++) {
    arr[i].l = lower_bound(tmp + 1, tmp + tc + 1, arr[i].l) - tmp;
    arr[i].r = lower_bound(tmp + 1, tmp + tc + 1, arr[i].r) - tmp;
  }
  sort(arr + 1, arr + n + 1, [](node a, node b) {return a.r < b.r;});
  int ans = kInf;
  for(int i = 1; i <= k + 1; i++) {
    build(i - 1);
    for(int j = 1, x = 1; j <= tc; j++) {
      for(; x <= n && arr[x].r < j; x++) modify(0, arr[x].l - 1, 1);
      dp[j][i] = query(0, j - 1);
    }
    ans = min(ans, dp[tc][i]);
  }
  cout << n - ans << '\n';
  return 0;
}
```
