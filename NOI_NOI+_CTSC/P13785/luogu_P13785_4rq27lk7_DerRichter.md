## 题意
给定一个长度为 $n$ 的序列 $a$。定义一个序列 $b$ 为不友好的，当且仅当：
- 不存在下标对 $(i, j)$ 使得 $|i - j| \le 2$ 且 $b_i = b_j$。

求 $a$ 中最长不友好子序列长度。

## 思路
如果依然沿用常规子序列 DP 的状态：$dp_i$ 表示最后一个选取 $i$ 的最优方案，你会发现这个很没前途啊，因为转移过于复杂，不便优化，这里也不写了，毕竟是错误做法。

我们先不考虑在 $N$ 为十万级别能够通过的做法，先来想暴力状态设计。我们发现，如果记录选出子序列的后两个元素，就可以简化转移。于是尝试定义状态：
- $dp_{i, j}$ 表示选取的子序列最后两个元素依次为 $a_j, a_i$（$a_j$ 先于 $a_i$）时的最优方案。

显然 $j < i$ 且 $a_i \neq a_j$ 时这个状态才能合法。于是转移：

$$
dp_{i, j} \leftarrow \max \Big \{ 2, 1 + \max _ {\substack{k < j \\ a_k \neq a_j, a_k \neq a_i}} dp_{j, k} \Big \}
$$

这显然是 $O(n ^ 3)$ 的，无法通过此题。这个应该可以优化到 $O(n ^ 2 \log n)$ 级别，但因为状态空间有 $O(n ^ 2)$，所以还是去不掉这个平方。

于是考虑优化状态。我们发现，$j$ 只需取值于 $[1, i)$ 区间内离 $i$ 最近的 **5 个不同数的最后出现位置**，令其为 $pre_i$。证明如下：
1. 首先，我们可以钦定所有 $j$ 都是 $a_j$ 在 $[1, i)$ 中的最后出现位置。因为子序列的合法性与其中数值在原序列中的下标无关，只与数值有关，且取最后一个一定不会比取前面的更劣；
2. 我们考虑把某个位置 $p$ 插入当前子序列：
   $$
   \dots, h, j, \color {red} p \color {black}, i, s, \dots
   $$
   依照要求，有：
   $$
   a_p \notin \{ a_h, a_j, a_i, a_s \}
   $$
   由鸽巢原理，一定存在至少一个 $p \in pre_i$，使得其满足上述要求。因为 $a_h, a_j, a_i, a_s$ 至多有 $4$ 种取值，如果候选集合大小至少为 $5$，那么一定可以找到符合要求的转移。

证毕。于是我们可以把状态定义改为：
- $dp_{i, j}$ 表示选取的子序列最后两个元素依次为 $a_{\color {red} pre_{i, j}}, a_i$ 时的最优方案。

转移变为：

$$
dp_{i, j} \leftarrow \max \Big \{ 2, 1 + \max _ {\substack{k < j \\ a_k \neq a_{\color {red} pre_{i, j}}, a_k \neq a_i}} dp_{\color {red} pre_{i, j} \color {black}, k} \Big \}
$$

这样时间复杂度就由 $O(n ^ 3)$ 变为了 $O(25n) = O(n)$，状态空间也大幅缩减。

关于如何维护 $pre_i$，可以参照下面代码的实现，无须 set、离散化等技巧。

:::info[代码]
```cpp

#include <bits/stdc++.h>

using namespace std;
using pii = pair<int, int>;

const int MAXN = 2e5 + 10;

int n, a[MAXN], pre[MAXN][5], sz[MAXN], dp[MAXN][5];
pii rc[5];

void Solve() {
  cin >> n;
  int cnt = 0, ans = 1;
  for (int i = 1; i <= n; i++) {
    cin >> a[i];
    sz[i] = cnt;
    for (int j = 0; j < cnt; j++) {
      int p = pre[i][j] = rc[j].second;
      dp[i][j] = 0;
      if (a[p] == a[i]) continue;
      dp[i][j] = 2;
      for (int k = 0; k < sz[p]; k++) {
        int q = pre[p][k];
        if (!dp[p][k] || a[q] == a[i]) continue;
        dp[i][j] = max(dp[i][j], dp[p][k] + 1);
      }
      ans = max(ans, dp[i][j]);
    }
    int pos = -1;
    for (int j = 0; j < cnt; j++) if (rc[j].first == a[i]) pos = j;
    if (~pos) {
      for (int j = pos; j < cnt - 1; j++) rc[j] = rc[j + 1];
      cnt--;
    }
    for (int j = min(cnt, 4); j > 0; j--) rc[j] = rc[j - 1];
    rc[0] = {a[i], i};
    cnt = min(cnt + 1, 5);
  }
  cout << ans << '\n';
}

int main() {
  cin.tie(0)->sync_with_stdio(0);
  int T;
  for (cin >> T; T--; Solve());
  return 0;
}
```
:::
