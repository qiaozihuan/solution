合法排列的判断条件为对于对于每个 $p_i$，$a_ {p_i}$ 都要在其前面出现，可以按照拓扑序 $i \rightarrow a_i$ 建出图，有环则一定无解，不然就肯定是一颗森林。

用优先队列尝试每次将编号最小的点 $x$ 放在序列最前面，如果 $x$ 有父亲，就将 $x$ 和父亲合并后重新加入优先队列，直到每个点都被放入序列即可。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int kMaxN = 5000005;
int n, a[kMaxN], b[kMaxN],fa[kMaxN], siz[kMaxN];
struct node {
  int x, y, z;
  const bool operator<(const node &x) const { return y * x.z < z * x.y; }
};
priority_queue<node> q;
int find(int x) { return x == fa[x] ? x : fa[x] = find(fa[x]); }
void merge(int x, int y) {
  int fx = find(x), fy = find(y);
  if (fx == fy) {
    cout << "-1";
    exit(0);
  }
  fa[fx] = fy;
}
signed main() {
  cin >> n;
  for (int i = 1; i <= n; i++) {
    fa[i] = i;
  }
  for (int i = 1; i <= n; i++) {
    cin >> a[i];
    merge(i, a[i]);
  }
  for (int i = 1; i <= n; i++) {
    cin >> b[i];
    q.push({i, 1, b[i]});
  }
  for (int i = 0; i <= n; i++) {
    fa[i] = i, siz[i] = 1;
  }
  int ans = 0;
  while (!q.empty()) {
    node x = q.top();
    q.pop();
    int p = find(x.x);
    if (siz[p] == x.y) {
      int y = find(a[p]);
      fa[p] = y;
      ans += siz[y] * b[p];
      siz[y] += siz[p], b[y] += b[p];
      if (y) {
        q.push({y, siz[y], b[y]});
      }
    }
  }
  cout << ans;
  return 0;
}
```
