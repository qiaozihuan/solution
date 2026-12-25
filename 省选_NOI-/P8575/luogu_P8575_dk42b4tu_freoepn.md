首先考虑用 dfs 序把这个树的限制拍到序列上，则对于点  $x$ 来说，点 $y$ 如果满足满足 $a_y \leq a_x $ 和 $b_y \leq b_x$ 和 $dfn_x < dfn_y < dfn_x + siz_x$，就能对 $x$ 的答案产生贡献，这是一个经典的的三位偏序问题，可以用 cdq 分治解决，区间的限制插入两个不同 $dfn$ 的相同点即可，注意排序时遇到 $a,b$ 相同要考虑 $dfn$ 大小。


```cpp
#include <bits/stdc++.h>
using namespace std;
const int kMaxN = 5e5 + 5;
struct node {
  int x, y, z, v, e, id;
} a[kMaxN];
int n, m;
bool vis[kMaxN];
int c[kMaxN];
int lowbit(int x) {
  return x & (-x);
}
void updata(int i, int k) {
  while (i <= n) {
    c[i] += k;
    i += lowbit(i);
  }
}
int getsum(int i) {
  long long ans = 0;
  while (i) {
    ans += c[i];
    i -= lowbit(i);
  }
  return ans;
}
bool cmp(node i, node j) {
  return i.y != j.y ? i.y < j.y : (i.z != j.z ? i.z > j.z : i.v < j.v);
}
bool CMP(node i, node j) {
  return i.x != j.x ? i.x < j.x : (i.y != j.y ? i.y < j.y : i.z > j.z);
}
long long ans[kMaxN];
void cdq(int l, int r) {
  if (l == r) {
    return;
  }
  int mid = (l + r) >> 1;
  cdq(l, mid), cdq(mid + 1, r);
  int p = l;
  for (int i = mid + 1; i <= r; i++) {
    while (p <= mid && a[i].y >= a[p].y) {
      updata(a[p].z, a[p].e);
      p++;
    }
    ans[a[i].id] += a[i].v * (long long)(getsum(n) - getsum(a[i].z - 1));
  }
  for (int i = l; i < p; i++) {
    updata(a[i].z, -a[i].e);
  }
  stable_sort(a + l, a + r + 1, cmp);
}
vector<int> v[kMaxN];
int p[kMaxN], siz[kMaxN];
int tot;
void dfs(int x, int y) {
  p[x] = ++tot;
  siz[x] = 1;
  for (int i = 0; i < v[x].size(); i++) {
    if (v[x][i] != y) {
      dfs(v[x][i], x);
      siz[x] += siz[v[x][i]];
    }
  }
}
signed main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i < n; i++) {
    int x, y;
    cin >> x >> y;
    v[x].push_back(y);
    v[y].push_back(x);
  }
  dfs(1, 0);
  for (int i = 1; i <= n; i++) {
    cin >> a[i].x >> a[i].y;
  }
  int e = n;
  for (int i = 1; i <= e; i++) {
    a[i].z = p[i], a[i].v = 1, a[i].e = 1, a[i].id = i;
    a[++n].x = a[i].x, a[n].y = a[i].y, a[n].z = p[i] + siz[i], a[n].v = -1, a[n].e = 0, a[n].id = i;
  }
  stable_sort(a + 1, a + 1 + n, CMP);
  cdq(1, n);
  for (int i = 1; i <= n; i++) {
    if (ans[i]) cout << ans[i] << '\n';
  }
  return 0;
}
```
