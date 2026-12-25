### Analysis

考虑确定一个颜色序列，怎么计算集章卡种类数。显然的，我们只需要在一个颜色第一次出现时计算它的贡献，它对答案的影响就是它后面的颜色种类数。设这个颜色的位置为 $i$，设 $cnt$ 为这个颜色后面的第一次出现的颜色数量，那么它的贡献就是 $2n - i - cnt$。记第一次出现的所有颜色的位置集合为 $S$，那么总的集章卡种类数就是：

$$(\sum\limits_{i \in S} 2n - i) -\frac{n(n + 1)}{2}$$

因此我们可以根据每次询问需要的集章卡种类数推出 $\sum_{i \in S} i$ 的上界。

考虑交换操作对 $\sum_{i \in S} i$ 有什么影响。简单手玩后发现交换一个第二次出现的颜色到第一次出现的颜色后面一定可以让这个值减少 $1$。那么，我们发现对于每个起点，算出它的 $\sum_{i \in S} i$ 是不难的，记为 $ret_i$。接下来对于每次询问，记它需要的上界是 $need$，那么它的最小代价就是这个式子：

$$\min_{i = 1} ^{2n} C_i +X \cdot \max(0, ret_i - need)$$

随便做即可。

### Code 

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; i++)
#define per(i, x, y) for (int i = x; i >= y; i--)
#define chkmax(x, y) (x = max(x, y))
#define chkmin(x, y) (x = min(x, y))
#define pb push_back
#define int long long
using namespace std;

const int MAXN = 1e6 + 5;

int n, x, a[MAXN], c[MAXN], q;
int p[MAXN][2], t[MAXN];
int ret[MAXN], id[MAXN], _ret[MAXN];
int precmn[MAXN];
int sufmn[MAXN];

signed main() {
#ifndef ONLINE_JUDGE
  // freopen("Sample\\P11987_6.in", "r", stdin);
  // freopen(".in", "r", stdin);
#endif
  // freopen(".out", "w", stdout);
  cin.tie(0)->ios::sync_with_stdio(0);
  cin >> n >> x;
  rep(i, 1, 2 * n) {
    cin >> a[i], id[i] = i;
    p[a[i]][t[a[i]] ^= 1] = i;
  }
  rep(i, 1, 2 * n) cin >> c[i];
  int sum = 0;
  rep(i, 1, n) sum += min(p[i][0], p[i][1]);
  rep(i, 1, 2 * n) {
    ret[i] = sum;
    if (i < 2 * n) sum -= n, sum += min((p[a[i]][0] + 2 * n - (i + 1)) % (2 * n), (p[a[i]][1] + 2 * n - (i + 1)) % (2 * n)) + 1;
  }

  sort(id + 1, id + 1 + 2 * n, [](int x, int y) { return ret[x] < ret[y]; });
  precmn[0] = 2e18;
  rep(i, 1, 2 * n) _ret[i] = ret[id[i]], precmn[i] = min(precmn[i - 1], c[id[i]]);
  sufmn[2 * n + 1] = 2e18;
  per(i, 2 * n, 1) sufmn[i] = min(sufmn[i + 1], c[id[i]] + _ret[i] * x);
  cin >> q;
  rep(i, 1, q) {
    int k;
    cin >> k;
    int need = 2 * n * n - n * (n - 1) / 2 - k;
    int pos = upper_bound(_ret + 1, _ret + 1 + 2 * n, need) - _ret - 1;
    int res = 2e18;
    if (_ret[pos] <= need) chkmin(res, precmn[pos]);
    if (pos < 2 * n) chkmin(res, sufmn[pos + 1] - need * x);
    cout << res << '\n';
  }
  return 0;
}
```
