可以先预处理出一个点的所有被管辖方案能带来的代价，然后考虑树上背包，设 $dp _ {i,j}$ 表示第 $i$ 个点的子树中有且仅有 $j$ 的二进制表示中的分部，从下往上枚举子树分部情况转移即可。


```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, k;
vector<int> v[105];
int cost[105][105];
const int kMaxN = (1 << 12);
pair<int, int> q[kMaxN];
int sum[kMaxN];
int dp[105][kMaxN];
void dfs(int x, int y) {
  for (int i = 0; i < v[x].size(); i++) {
    if (v[x][i] != y) {
      dfs(v[x][i], x);
      for (int j = (1<< m)-1;j;j--) {
        for (int k = j; k; k = (k - 1) & j) {
          dp[x][j] = max(dp[x][j], dp[v[x][i]][k] + dp[x][j ^ k]);
        }
      }
    }
  }
  for (int i = 0; i < kMaxN; i++) {
    dp[x][i] += sum[i];
  }
}
signed main() {
  cin >> n >> m;
  for (int i = 1; i < n; i++) {
    int x, y;
    cin >> x >> y;
    v[x].push_back(y);
    v[y].push_back(x);
  }
  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++) {
      cin >> cost[i][j];
    }
  }
  cin >> k;
  for (int i = 1; i <= k; i++) {
    int x, y, num = 0;
    cin >> x >> y;
    for (int j = 1; j <= y; j++) {
      int z;
      cin >> z;
      num += (1 << (z - 1));
    }
    q[i] = make_pair(x, num);
  }
  for (int i = 0; i < kMaxN; i++) {
    for (int j = 1; j <= n; j++) {
      for (int k = 1; k <= m; k++) {
        if (i & (1 << (k - 1))) dp[j][i] -= cost[j][k];
      }
    }
    for (int j = 1; j <= k; j++) {
      if ((i | q[j].second) == i) {
        sum[i] += q[j].first;
      }
    }
  }
  dfs(1, 0);
  cout << dp[1][(1 << m)-1];
}
```
