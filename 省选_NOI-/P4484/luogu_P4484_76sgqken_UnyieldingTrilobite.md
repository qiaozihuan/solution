[题面](https://www.luogu.com.cn/problem/P4484)。

不难发现最长上升子序列是这个排列的杨表的第一行长度。根据 Robinson–Schensted correspondence 可知两个同形态的杨表双射排列，所以本质上我们就是要对于每种不同的大小为 $n$ 的杨表形状，求出它有多少种填数方案，平方后乘上第一行长度，最后所有加起来除以 $n!$ 即为答案。

杨表形状这个事情本质上就是 $n$ 的正整数拆分数。这个东西不太好估但我们可以直接打个暴搜发现 $n\le 28$ 时至多 $3718$，所以直接嗯做就完事了。至于给定形状杨表填数，这个可以直接上钩长公式做掉。

于是做完了。代码非常好写。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
constexpr int mod = 998244353;
int n, *a, ans;
int calcf(int t) {
  __int128 ans = 1;
  for (int i = 1; i <= n; ++i) ans *= i;
  for (int i = 0; i < t; ++i)
    for (int j = t - 1, k = 0; k < a[i]; ++k) {
      while (a[j] <= k) --j;
      ans /= a[i] - k + j - i;
    }
  ans %= mod;
  return ans * ans % mod;
}
void dfs(int i, int m) {
  if (!m)
    (ans += calcf(i) * a[0]) %= mod;
  else if (int& x = a[i] = i ? min(a[i - 1], m) : m)
    while (x) dfs(i + 1, m - x), --x;
}
signed main() {
  cin.tie(nullptr)->sync_with_stdio(false);
  cin >> n, a = new int[n], dfs(0, n);
  for (int i = 1; i <= n; ans /= i++)
    while (ans % i) ans += mod;
  return cout << ans << endl, delete[] a, 0;
}
```
