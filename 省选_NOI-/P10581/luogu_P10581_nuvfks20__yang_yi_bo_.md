感觉题解区讲得够详细了。

再补充一点小细节。

首先考虑 $n\le 10^5$ 的时候，暴力的写法。

我们定义 $dp_{i,j,k}$ 表示我们算了字符串的前 $i$ 位（注意是计算方案数的字符串，不是原字符串），匹配成功了输入的字符串 $j$ 次（包括之前的匹配成功）后又在末尾处匹配了前 $k$ 位（也就是说，输入的字符串的长度为 $k$ 的前缀是计算方案数的字符串的长度为 $k$ 的后缀）。

此时我们需要计算的是加入 $i$ 后的 $k$。

枚举 $i$ 加入的字符，我们需要找原字符串 $k-1$ 的长度的前缀的一个公共前后缀（可以为原串），使得加入的字符可以和第 $k$ 个字符匹配。

公共前后缀可以枚举去求，也可以使用 KMP 去求最长公共前后缀，一直枚举最长公共前后缀的最长公共前后缀即可。

注意当匹配完成了 $j$ 要加一，$k$ 为原字符串的最长公共前后缀（注意这个最长公共前后缀不包含原串）。

这里是暴力代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e5 + 5, mod = 998244353;
int n, len;
string s;
int dp[100005][5][35];
int nxt[35];
void getnxt(string s) {
  nxt[0] = -1;
  int i = 0, j = -1;
  while (i < s.size()) {
    if (j == -1 || s[i] == s[j]) {
      i++, j++, nxt[i] = j;
    } else {
      j = nxt[j];
    }
  }
}
signed main() {
  cin >> s >> n;
  dp[0][0][0] = 1;
  getnxt(s);
  len = s.size();
  // cout << nxt[1] << " ";
  s = " " + s;
  for (int i = 1; i <= n; i++) {
    for (int j = 'a'; j <= 'z'; j++) {
      for (int k = 0; k < len; k++) {
        for (int l = 0; l <= 2; l++) {
          int x = k;
          while (x >= 0 && j != s[x + 1]) {
            x = nxt[x];
          }
          if (x + 1 == len) {
            dp[i][l + 1][nxt[len]] += dp[i - 1][l][k];
            continue;
          }
          dp[i][l][x + 1] += dp[i - 1][l][k];
          dp[i][l][x + 1] %= mod;
        }
      }
    }
  }
  int ans = 0;
  for (int i = 0; i < len; i++) {
    // cout << dp[n][2][i] << " ";
    ans += dp[n][2][i];
    ans %= mod;
  }
  cout << ans;
  return 0;
}
/*
ababa

aba
*/
```

由于我们的转移只会从 $i-1$ 转移过来，考虑矩阵快速幂优化。

将二维的状态通过哈希的方式变成一位的状态方便矩阵快速幂。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e5 + 5, mod = 998244353;
int n, len;
string s;
int dp[100005][5][35];
int nxt[35];
void getnxt(string s) {
  nxt[0] = -1;
  int i = 0, j = -1;
  while (i < s.size()) {
    if (j == -1 || s[i] == s[j]) {
      i++, j++, nxt[i] = j;
    } else {
      j = nxt[j];
    }
  }
}
int getsum(int x, int y) {
  return x * (len + 1) + y;
}
struct kkk {
  int n, m;
  int a[105][105];
  kkk(int x, int y) : n(x), m(y) {
    memset(a, 0, sizeof(a));
  }
  kkk operator*(const kkk &b) const {
    kkk c(n, b.m);
    for (int i = 0; i <= n; i++) {
      for (int j = 0; j <= b.m; j++) {
        for (int k = 0; k <= m; k++) {
          c.a[i][j] = (c.a[i][j] + a[i][k] * b.a[k][j]) % mod;
        }
      }
    }
    return c;
  }
};
kkk qpow(kkk a, int b) {
  kkk ans(a.n, a.n);
  for (int i = 0; i <= a.n; i++) ans.a[i][i] = 1;
  // for (int i = 0; i <= a.n; i++) {
  //   for (int j = 0; j <= a.n; j++) {
  //     cout << a.a[i][j] << " ";
  //   }
  //   cout << "\n";
  // }
  while (b) {
    if (b & 1) ans = ans * a;
    a = a * a;
    b >>= 1;
  }
  // for (int i = 0; i <= ans.n; i++) {
  //   for (int j = 0; j <= ans.n; j++) {
  //     cout << ans.a[i][j] << " ";
  //   }
  //   cout << "\n";
  // }
  return ans;
}
signed main() {
  cin >> s >> n;
  dp[0][0][0] = 1;
  getnxt(s);
  len = s.size();
  // cout << nxt[1] << " ";
  s = " " + s;
  kkk a(getsum(2, len), getsum(2, len));
  for (int j = 'a'; j <= 'z'; j++) {
    for (int k = 0; k < len; k++) {
      for (int l = 0; l <= 2; l++) {
        int x = k;
        while (x >= 0 && j != s[x + 1]) {
          x = nxt[x];
        }
        if (x + 1 == len) {
          // cout << l << " " << k << " " << l + 1 << " " << nxt[len] << "\n";
          a.a[getsum(l, k)][getsum(l + 1, nxt[len])]++;
          continue;
        }
        a.a[getsum(l, k)][getsum(l, x + 1)]++;
      }
    }
  }
  kkk ans(0, getsum(2, len));
  ans.a[0][0] = 1;
  ans = ans * qpow(a, n);
  int sum = 0;
  for (int i = 0; i < len; i++) sum = (sum + ans.a[0][getsum(2, i)]) % mod;
  cout << sum;
  return 0;
}
/*
ababa

aba
*/
```
