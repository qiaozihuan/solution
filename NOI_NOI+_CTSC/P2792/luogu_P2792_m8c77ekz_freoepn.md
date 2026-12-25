考虑使用最小树形图，将所有物品连接到超级源上，边权为买齐该物品所需的代价，再按照优惠关系将物品之间连边，边权为按优惠价买齐该物品所需的代价。但有可能出现先购买一部分物品 $A$ 来解锁物品 $B$ 的优惠，然后购买物品 $B$ ，再用购买物品 $B$ 所得到的物品 $A$ 的优惠来买齐剩余的物品 $A$ 的情况，这样就会出现同一种物品购买价格不一样的情况，考虑到一种物品买了一件后就能解锁购买该物品的所有优惠，所以一种物品中顶多只有一件物品购买价格不同，将每种物品拆点成一件和 $m-1$ 件拆点做即可。


```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, r, k;
double ans = 0;
const int kMaxN = 10005;
struct node {
  int x, y;
  double z;
} e[kMaxN];
int num[kMaxN];
double mini[kMaxN];
int fa[kMaxN], cir[kMaxN], faa[kMaxN];
double solve() {
  while (1) {
    // cout << n << '\n';
    int sum = 0;
    for (int i = 1; i <= n; i++) {
      mini[i] = 1e9, cir[i] = faa[i] = fa[i] = 0;
    }
    for (int i = 1; i <= m; i++) {
      if (e[i].x != e[i].y && mini[e[i].y] > e[i].z) {
        mini[e[i].y] = e[i].z;
        fa[e[i].y] = e[i].x;
      }
    }
    mini[r] = fa[r] = 0;
    for (int i = 1; i <= n; i++) {
      if (!cir[i]) {
        int x = i;
        while (x != r && faa[x] != i && !cir[x]) faa[x] = i, x = fa[x];
        if (x != r && !cir[x]) {
          int y = x;
          cir[x] = ++sum, x = fa[x];
          while (x != y) {
            cir[x] = sum;
            x = fa[x];
          }
        }
      }
    }
    for (int i = 1; i <= n; i++) {
      if (!cir[i]) cir[i] = ++sum;
    }
    for (int i = 1; i <= n; i++) {
      ans += mini[i];
    }
    if (sum == n) {
      return ans;
    }
    for (int i = 1; i <= m; i++) {
      e[i].z -= mini[e[i].y], e[i].x = cir[e[i].x], e[i].y = cir[e[i].y];
    }
    r = cir[r], n = sum;
  }
}
int id[kMaxN][2];
int p = 1;
int c(int x, int y) {
  return (id[x][y] ? id[x][y] : id[x][y] = ++p);
}
int main() {
  cin >> n;
  r = 1;
  for (int i = 1; i <= n; i++) {
    double x;
    cin >> x >> num[i];
    if (num[i]) {
      e[++m] = {1, c(i, 0), x};
    }
    if (num[i] > 1) {
      e[++m] = {1, c(i, 1), x * (double)(num[i] - 1)};
    }
  }
  cin >> k;
  for (int i = 1; i <= k; i++) {
    int x, y;
    double z;
    cin >> x >> y >> z;
    if (num[x] > 0 && num[y] > 0) {
      e[++m] = {c(x, 0), c(y, 0), z};
    }
    if (num[x] > 1 && num[y] > 0) {
      e[++m] = {c(x, 1), c(y, 0), z};
    }
    if (num[x] > 0 && num[y] > 1) {
      e[++m] = {c(x, 0), c(y, 1), z * (double)(num[y] - 1)};
    }
    if (num[x] > 1 && num[y] > 1) {
      e[++m] = {c(x, 1), c(y, 1), z * (double)(num[y] - 1)};
    }
  }
 //for(int i = 1;i <= m;i++){
 //  cout << e[i].x << " "<< e[i].y <<" "<< e[i].z<< '\n';
 //}
  n = p;
 printf("%.2lf",solve());
}
```
