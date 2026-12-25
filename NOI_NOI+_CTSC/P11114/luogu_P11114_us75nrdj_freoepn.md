设 $dp_i$ 为服务完 $i$ 号人所需的最小移动距离，考虑枚举上一次加饮料的位置 $j$ 进行转移，先考虑如何判断在 $j$ 加完饮料后能否坚持到 $i$，设到 $i$ 至少要 $a_i$ 瓶饮料，而 $i$ 之前一共喝完了 $b_i$ 杯饮料，则当 $a_i-b_j \geq m$ 时，可以从 $j$ 一直到 $i$ 不加饮料，可以发现 $j$ 越大越容易满足限制，用优先队列维护最小值即可。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int kMaxN = 1e6 + 5;
int a[kMaxN], b[kMaxN], t[kMaxN], dp[kMaxN];
int n, m, k, pp, c;
int dis(int x) {
  if (c == 1) {
    return 2 * (n - x) + 1;
  } else if (c == 2) {
    return 2 * x + 1;
  } else {
    return min(2 * x + 1, (n - x) * 2 + 1);
  }
}
signed main() {
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin >> n >> m >> k >> pp >> c;
  for (int i = 1; i <= n; i++) {
    int x;
    cin >> x;
    a[i] = a[i - 1], b[i] = b[i - 1];
    if (t[x]++ == 0) {
      a[i]++;
    }
    if (t[x] == pp) {
      b[i]++;
      t[x] = 0;
    }
  }
  priority_queue<pair<int, int>, vector<pair<int, int> >, greater<pair<int, int> > > q;
  q.push(make_pair(0, 0));
  int p = 0;
  for (int i = 1; i <= n; i++) {
    dp[i] = dp[i - 1] + (dis(i - 1));
    while (p <= i && a[i] - b[p] > m) {
      p++;
    }
    while (!q.empty() && q.top().second < p) {
      q.pop();
    }
    if (!q.empty()) {
      dp[i] = q.top().first + i;
    }
    q.push(make_pair(dp[i] + dis(i) - i - 1, i));
  }
  cout << dp[n]+1;
  return 0;
}
```
