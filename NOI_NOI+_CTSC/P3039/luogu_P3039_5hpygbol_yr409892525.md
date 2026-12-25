## 题解：P3039 [USACO12JAN] Delivery Route S
如果没有每个点只能走一次的条件，则答案为曼哈顿距离。          

但是每个点只能走一次，也就是说，两个点的最短路上有可能障碍。             

所以就要绕道而行，最优情况就是贴着边走。            

所以可以对每个点的四周建立虚点。          

当两个点之间不能通过一次转折到达，则可以通过虚点连接。              

两个点是否可以通过一次转折到达，说明路径为两条线段，判断中间是否有障碍即可。

加上数据 $n \le 100$，让我们想到了全源最短路，所以不妨跑 Floyd。                
```cpp
#include <bits/stdc++.h>

using namespace std;
using Pii = pair<int,int>;

const int kMaxN = 501, kD[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

int _n, n, f[kMaxN][kMaxN], ans;
Pii a[kMaxN];
set<Pii> s;

bool C(int i, int j) {
  bool b[2] = {0, 0};
  for (int k = 0; k < _n; k++) {
    if (k != i && k != j) {
      b[0] |= a[k].first == a[i].first && min(a[i].second, a[j].second) <= a[k].second && a[k].second <= max(a[i].second, a[j].second);
      b[1] |= a[k].first == a[j].first && min(a[i].second, a[j].second) <= a[k].second && a[k].second <= max(a[i].second, a[j].second);
      b[0] |= a[k].second == a[j].second && min(a[i].first, a[j].first) <= a[k].first && a[k].first <= max(a[i].first, a[j].first);
      b[1] |= a[k].second == a[i].second && min(a[i].first, a[j].first) <= a[k].first && a[k].first <= max(a[i].first, a[j].first);
    }
  }
  return !b[0] || !b[1];
}

int main() {
  cin.tie(0) -> sync_with_stdio(false);
  cin >> _n;
  for (int i = 0; i < _n; i++) {
    cin >> a[i].first >> a[i].second;
    s.insert(a[i]);
  }
  n = _n;
  for (int i = 0; i < _n; i++) {
    for (int j = 0; j < 4; j++) {
      Pii k = {a[i].first + kD[j][0], a[i].second + kD[j][1]};
      if (s.count(k) == 0) {
        s.insert(k);
        a[n++] = k;
      } 
    }
  }
  for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
      f[i][j] = C(i, j) ? abs(a[i].first - a[j].first) + abs(a[i].second - a[j].second) : 1e9;
    }
  }
  for (int k = _n; k < n; k++) {
    for (int i = 0; i < n; i++) {
      for (int j = 0; j < n; j++) {
        f[i][j] = min(f[i][j], f[i][k] + f[k][j]);
      }
    }
  }
  for (int i = 0; i < _n; i++) {
    ans += f[i][(i + 1) % _n];
    if (ans > 1e9) {
      cout << -1;
      return 0;
    }
  }
  cout << ans;
  return 0;
}
```
