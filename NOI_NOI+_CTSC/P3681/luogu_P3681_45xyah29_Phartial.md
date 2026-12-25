# P3681 [CERC2016] 舞动的盘子 Dancing Disks 题解

如果除 $(6,6)$ 外的其他格子上的盘子自底向上递增，那么我们就可以使用类似选择排序的方式（先找到 $n$，将其移到 $(6,6)$，然后找到 $n-1$，将其移到 $(6,6)$，以此类推）将其全部移到 $(6,6)$，并使 $(6,6)$ 上的盘子自底向上递减。

进一步的，如果所有满足 $i\le x,j\le y,(i,j)\ne(x,y)$ 的格子 $(i,j)$ 的顶部有 $c_{i,j}$ 个盘子自底向上递增/递减，那么我们可以使用类似选择排序的方式（先将最大/小值移至 $(x,y)$，然后是次大/小值，依次类推）将这些盘子移到 $(x,y)$ 上，同时使得这些盘子自底向上递减/递增。

设 $f_{x,y}$ 为格子 $(x,y)$ 中最多能排序的盘子个数，显然 $f_{1,1}=1$，同时有转移方程：

$$
f_{x,y}=\sum_{i\le x,j\le y,(i,j)\ne(x,y)} f_{i,j}
$$

此时 $f_{6,6}=26928$，但 $n\le 40000$，考虑优化。

发现在此转移方程中 $f_{1,2}=f_{2,1}=1$，但我们实际上可以将其优化到 $2$：考察 $(1,1)$ 顶端的两个盘子，如果它的顺序就是我们想要的顺序的话就直接一起移到 $(1,2)$ 或 $(2,1)$，否则分成两步移到 $(1,2)$ 或 $(2,1)$。

那么我们就将 $f_{1,2}$ 和 $f_{2,1}$ 优化到了 $2$，此时 $f_{6,6}=42960$，可以通过此题。

```cpp
#include <queue>
#include <iostream>
#include <vector>

using namespace std;

const int kV = 4e4 + 1, kN = 7;

struct Q {
  int v, x, y;
  bool operator<(const Q &o) const { return v < o.v; }
};
int n;
vector<int> a[kN][kN];

void M(int i, int j, int x, int y, int c = 1) {
  for (; i < x; ++i) {
    cout << i << ' ' << j << " D " << c << '\n';
  }
  for (; j < y; ++j) {
    cout << i << ' ' << j << " R " << c << '\n';
  }
}
int S(int x, int y, bool d) {  // d=0 自底向上递增，d=1 自底向上递减
  if (x == 1 && y == 1) {
    return !a[1][1].empty();
  }
  if (x + y == 3) {
    if (a[1][1].empty()) {
      return 0;
    }
    if (a[1][1].size() == 1) {
      M(1, 1, x, y);
      a[x][y].push_back(a[1][1].back()), a[1][1].pop_back();
      return 1;
    }
    int v1 = a[1][1].back();
    a[1][1].pop_back();
    int v2 = a[1][1].back();
    a[1][1].pop_back();
    if (d ^ (v2 < v1)) {
      M(1, 1, x, y, 2);
      a[x][y].push_back(v2), a[x][y].push_back(v1);
    } else {
      M(1, 1, x, y), M(1, 1, x, y);
      a[x][y].push_back(v1), a[x][y].push_back(v2);
    }
    return 2;
  }
  int s = 0;
  priority_queue<Q> q;
  for (int i = x; i >= 1; --i) {
    for (int j = y; j >= 1; --j) {
      if (i != x || j != y) {
        int c = S(i, j, !d);
        s += c;
        for (; c--; a[i][j].pop_back()) {
          q.push({(d ? 1 : -1) * a[i][j].back(), i, j});
        }
      }
    }
  }
  for (; !q.empty(); q.pop()) {
    Q v = q.top();
    M(v.x, v.y, x, y);
    a[x][y].push_back(abs(v.v));
  }
  return s;
}

int main() {
  ios_base::sync_with_stdio(0), cin.tie(0);
  cin >> n;
  a[1][1].resize(n);
  for (int &i : a[1][1]) {
    cin >> i;
  }
  S(6, 6, 1);
  return 0;
}
```
