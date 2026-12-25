直接考虑整个点集是困难的，考虑先将其拆成左部点集和右部点集。

> 定理：一个点集 $S$ 能出现在某个匹配中，当且仅当其左部点集 $X$ 能出现在某个匹配中，且其右部点集 $Y$ 也能出现在某个匹配中。

证明：考虑将 $X$ 所在的匹配和 $Y$ 所在的匹配并起来形成一张新的二分图，我们需要在这张二分图里找到一个匹配同时包含左部点集和右部点集。

显然这张二分图里每个点的度数 $\le 2$，所以这张二分图实际上只是若干个环和若干条链的组合。环只能是偶环，隔一条边选一条边即可得到这个环的完美匹配，奇链同理。而对于偶链，假设其从左部开始，于左部结束（将左部换成右部后是对称的），那么这条偶链上必然存在一个左部点不在 $X$ 中（否则我们就找不到包含 $X$ 的一个匹配了），把它删掉后这条偶链就会变成两条奇链，容易找到一组完美匹配。

综上，我们总是能在这张新的二分图中找到同时包含 $X$ 和 $Y$ 的匹配，也就是包含 $S$ 的匹配，而这张二分图显然是原二分图的子集，所以我们就在原二分图中找到了包含 $S$ 的一组匹配。

如何判定一个左部点集 $X$ 能否出现在某个匹配中？显然我们只需判定 $X$ 能不能恰好出现在某个匹配中。如果在左部点中只保留 $X$ 中的点，那么这就相当于判定剩下的部分有没有左部点的完美匹配。使用 Hall 定理，只需判定是否对所有 $T\subseteq X$，有 $|T|\le|N(T)|$（其中 $N(T)$ 表示与 $T$ 中的点有边直接相连的右部点集），$|T|\le|N(T)|$ 这个条件可以直接预处理，跑一遍高维前缀与即可。右部点同理。

最后跑一遍双指针即可算出权值不小于 $t$ 的所有合法点集 $S$。时间复杂度 $\mathcal{O}(n2^n+m2^m)$。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

using namespace std;
using LL = long long;

const int kN = 20;

int n[2], t, e[2][kN], a[kN];
bool v[1 << kN];
int ne[1 << kN], s[1 << kN];
vector<int> l[2];
LL ans;

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n[0] >> n[1];
  for (int i = 0; i < n[0]; ++i) {
    for (int j = 0; j < n[1]; ++j) {
      char ch;
      cin >> ch;
      e[0][i] |= (ch - '0') << j;
      e[1][j] |= (ch - '0') << i;
    }
  }
  for (int o = 0; o < 2; ++o) {
    for (int i = 0; i < n[o]; ++i) {
      cin >> a[i];
    }
    v[0] = 1;
    for (int i = 1; i < (1 << n[o]); ++i) {
      int j = __builtin_ctz(i), _i = i ^ (1 << j);
      ne[i] = (ne[_i] | e[o][j]);
      v[i] = (__builtin_popcount(i) <= __builtin_popcount(ne[i]));
      s[i] = s[_i] + a[j];
    }
    for (int i = 0; i < n[o]; ++i) {
      for (int j = 0; j < (1 << n[o]); ++j) {
        if (j >> i & 1) {
          v[j] &= v[j ^ (1 << i)];
        }
      }
    }
    for (int i = 0; i < (1 << n[o]); ++i) {
      if (v[i]) {
        l[o].push_back(s[i]);
      }
    }
  }
  cin >> t;
  sort(l[0].begin(), l[0].end());
  sort(l[1].begin(), l[1].end(), greater<int>());
  auto p = l[1].begin();
  for (int i : l[0]) {
    for (; p != l[1].end() && i + *p >= t; ++p) {
    }
    ans += p - l[1].begin();
  }
  cout << ans;
  return 0;
}
```
