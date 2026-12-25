首先一个区间 $[l_i,r_i]$ 关灯，不可能从中间开始关，则一定是以一个端点开始一个个关。那么只需要存储 $l_i$ 和 $r_i$ 这两盏灯，因为若这两盏灯都关了，那么整个区间也随之关闭。

同时探讨关灯轨迹。首先是关一段前缀的灯，然后绕开中间部分去关后缀的灯。总的来说，未被关的灯是一段区间。

那么这样就很好 dp 了，定义 $f_{i,j,0/1}$ 表示还有 $[i,j]$ 的灯未被关闭，当前在 $i$ 或者 $j$。复杂度 $O(n^2)$。

同时发现这样空间复杂度较高，可以滚动一维，我们将区间 $(i,j)$ 的状态替换为 $(i,j-i+1)$，也就是变成区间长度。因为区间 dp 的区间长度是逐渐增加，则可以滚动。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long
const int N = 10005;

int n, tot, f[2][N][2], INF = 4e18, res = INF;

struct edge {
  int x, t;
}ed[N];

int dist(int l, int r) {
  return abs(ed[l].x - ed[r].x);
}

signed main() {
  cin >> n;
  _for(i, 1, n) {
    int l, r, t;
    cin >> l >> r >> t;
    ed[++tot] = {l, t};   
    ed[++tot] = {r, t}; 
  }
  sort(ed + 1, ed + tot + 1, [](edge x, edge y) { return x.x < y.x; });
  f[tot & 1][1][0] = max(ed[1].x, ed[1].t);
  f[tot & 1][1][1] = max(ed[tot].x, ed[tot].t);
  _pfor(len, tot - 1, 1) {  
    _for(l, 1, tot - len + 1) {
      int r = l + len - 1; 
      f[len & 1][l][0] = min(((l >= 2) ? max(f[(len + 1) & 1][l - 1][0] + dist(l - 1, l), ed[l].t) : INF), 
        ((r + 1 <= tot) ? max(f[(len + 1) & 1][l][1] + dist(r + 1, l), ed[l].t) : INF));
      f[len & 1][l][1] = min(((l >= 2) ? max(f[(len + 1) & 1][l - 1][0] + dist(l - 1, r), ed[r].t) : INF), 
        ((r + 1 <= tot) ? max(f[(len + 1) & 1][l][1] + dist(r + 1, r), ed[r].t) : INF)); 
      if (len == 1) res = min(res, min(f[len & 1][l][1], f[len & 1][l][0])); 
    }
  }
  cout << res << endl;
}
```
