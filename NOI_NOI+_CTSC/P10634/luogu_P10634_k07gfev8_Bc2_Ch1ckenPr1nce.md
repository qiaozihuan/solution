## Pre-story

惊现 KMP 模板 Ex 版本。

## Solution

这道题与 KMP 的唯一区别就在比较两个字符时不是简单相等，而是题目里的本质相同条件。

**注意到** $s \le 25$，所以考虑暴力一点匹配。

假设本次匹配的是两个元素 $p_i$ 和 $p_j$，则有前缀区间 $[1, j - 1]$ 和后缀区间 $[i - j + 1, i - 1]$。

先放结论：$p_i$ 和 $p_j$ 本质相同等价于当前区间内小于他们的元素个数、等于它们的元素个数都是相同的。

证明（其中的“字符”不是指字母而是数组元素）：

> KMP 通过变量 $j$ 和 $\text{nxt}$ 数组，始终维护着当前前缀与当前后缀已经本质相同这个状态。所以，在比较新字符之前，旧区间 $[1, j - 1]$ 和 $[i - j + 1, i - 1]$ 已经本质相同。而判断新字符是否本质相同，只需看它们在各自旧区间中的小于个数和等于个数是否一致，因为这两个数决定了新字符在区间中的相对排名。

怎么维护小于个数和等于个数？

不妨令**前缀和**数组 $s_{i, v}$ 表示在前 $i$ 个元素中 $\ge v$ 的元素个数。

容易得到：对于一个元素（值为 $v$）一个区间 $[l, r]$ 的小于个数为 $\text{less} = s_{r, v - 1} - s_{l - 1, v - 1}$，等于个数为 $\text{eq} = s_{r, v} - s_{l - 1, v} - \text{less}$。

于是，把 KMP 的字符相等的判断替换成自己建立的 Check 函数即可。

## Code

代码比较短。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;

const int kMaxN = 1e5 + 10, kMaxS = 26;

int n, m, s, ne[kMaxN], a[kMaxN], b[kMaxN], sa[kMaxN][kMaxS], sb[kMaxN][kMaxS];
vector<int> ans;

bool Check(int type, int i, int j) {
  int l = i - j + 1, r = i - 1;
  int less1 = (type? sa[r][a[i] - 1] - sa[l - 1][a[i] - 1] : sb[r][b[i] - 1] - sb[l - 1][b[i] - 1]);
  int eq1 = (type? sa[r][a[i]] - sa[l - 1][a[i]] - less1 : sb[r][b[i]] - sb[l - 1][b[i]] - less1);
  int less2 = sb[j - 1][b[j] - 1];
  int eq2 = sb[j - 1][b[j]] - less2;
  return (less1 == less2) && (eq1 == eq2);
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> m >> s;
  for (int i = 1; i <= n; ++ i) {
    cin >> a[i];
    for (int v = 1; v <= s; ++ v) {
      sa[i][v] = sa[i - 1][v] + (a[i] <= v);
    }
  }
  for (int i = 1; i <= n; ++ i) {
    cin >> b[i];
    for (int v = 1; v <= s; ++ v) {
      sb[i][v] = sb[i - 1][v] + (b[i] <= v);
    }
  }
  for (int i = 2, j = 0; i <= m; ++ i) {
    for (; j && !Check(0, i, j + 1); j = ne[j]);
    j += Check(0, i, j + 1);
    ne[i] = j; 
  }
  for (int i = 1, j = 0; i <= n; ++ i) {
    for (; j && !Check(1, i, j + 1); j = ne[j]);
    j += Check(1, i, j + 1);
    if (j == m) {
      ans.push_back(i - m + 1);
      j = ne[j];
    }
  }
  cout << ans.size() << '\n';
  for (auto i : ans) {
    cout << i << '\n';
  }
  return 0; 
}
```
