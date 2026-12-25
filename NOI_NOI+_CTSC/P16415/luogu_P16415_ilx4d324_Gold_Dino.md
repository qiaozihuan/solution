什么~~神经~~找规律题。

## Part1：初步观察

先把表放出来：

$$
\begin{array}{|c|c|}
\hline
1 & 0 \\
\hline
0 & 0 \\
\hline
\end{array}
$$

发现毫无性质。

考虑如何判断一个串是否合法。那么如果我们知道了一个串能否通过若干次操作变成 $\mathtt{0}$ 或者 $\mathtt{1}$，便可以 dp 来判断一个串的合法性。下面都在着重讨论这一点。

进行一些观察，举点例子，比如 $\mathtt{001}$：按照从左到右的顺序可以变成 $\mathtt{0}$，而倒过来则可以变成 $\mathtt{1}$。但是比如 $\mathtt{010}$，无论正着还是倒着操作都只能变成 $\mathtt{1}$。

稍微手完一点串长 $\ge4$ 的例子，发现都可以操作到 $\mathtt{0}$ 以及 $\mathtt{1}$。我们猜测所有长度 $\ge4$ 的串，都可以变成 $\mathtt{0}$ 以及 $\mathtt{1}$。打个表，发现确实如此。

这是一件重要的事：我们只需要特殊考虑长度 $<4$ 的串。

## Part2：猜测结论

因此事实是：这个串越长，对我们的匹配越有利。

一个贪心策略呼之欲出：每次匹配最短的前缀，使之能够操作到 $\mathtt{0}$ 或者 $\mathtt{1}$。我们试图声称这样一定可以找到最短的匹配上的前缀。

发现是假的，hack 如下：$S=\mathtt{10011}$，待匹配串为 $\mathtt{01}$，贪心匹配出来应该是 $\mathtt{10}|\mathtt{011}$，但实际上更优的是 $\mathtt{100}|\mathtt{1}$。

## Part3：进一步观察

虽然上面的结论是假的，但我们肯定还是希望每次匹配一个前缀。

假如某一次字符为 $\mathtt{0}$，匹配到了一个长度为 $4$ 的前缀，那么肯定这个串长度为 $3$ 的前缀不可能变成 $\mathtt{0}$。发现这种情况只有 $\mathtt{010}$ 这种情况，但是 $\mathtt{010}$ 包含一个 $\mathtt{0}$ 最为前缀，也就是说最小的匹配上的前缀长度为 $1$，而非 $4$。

进而，通过打表，我们发现一定可以找到一个长度 $\le3$ 的前缀能够匹配上。

但是这有用吗。

## Part4：修正策略

前面已经说了，直接贪心是假的。

这时我们发现：如果存在两个前缀 $p_1$ 和 $p_2$ 分别是合法的匹配，且 $p_2-p_1\ge3$。假设从 $p_2$ 开始匹配，匹配到了一个 $p'>p_2$，这时有 $p'-p_1\ge4$，因此从 $p_1$ 开始，也能够匹配到 $p'$。这说明 $p_1$ 完全偏序掉了 $p_2$。

于是，我们只需要修改一下贪心策略：目标不变，还是希望最小化匹配到的前缀长度，但是记录下最小前缀向后两个位置是否为合法匹配，就可以在线性时间内知道一个串是否合法。

## Part5：DP 套 DP

我觉得应该可以叫 dp 套 dp 吧。

状态：设 $f_{i,s}$ 表示按照贪心策略，当前最小匹配前缀为 $i$，且 $i$ 向后两个位置是否合法的位掩码为 $s$，此时的方案数。

转移：容易枚举当前保留的最多 $3$ 个合法匹配位置以及向后最多 $6$ 步，来转移到下一个状态。

答案：当 $n-i\ge3$ 时，显然如果最小匹配前缀为 $i$，那么肯定可以匹配长度为 $n$ 的。否则，$n-i\le2$，发现 $n$ 是否合法已经记录在 $s$ 中了。因此直接把合法的状态累加即可。

时间复杂度：线性。

注意，不要使用 `std::set`，不然会获得 TLE 78 分。

## Part6：

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
const i64 mod = 998244353;

const int N = 2e5 + 7;

int main() {
  ios::sync_with_stdio(false), cin.tie(nullptr);

  int T;
  cin >> T;

  for (int cas = 1; cas <= T; ++cas) {
    int n;
    cin >> n;
    string str;
    cin >> str;

    auto nor = [&](int x, int y) { return !(x || y); };

    auto result = [&](const string &str) {
      if (str.size() >= 4) return 3;
      if (str.size() == 1) return 1 << (str[0] - '0');
      if (str.size() == 2) return 1 << nor(str[0] - '0', str[1] - '0');
      int res = 0;
      res |= 1 << nor(nor(str[0] - '0', str[1] - '0'), str[2] - '0');
      res |= 1 << nor(nor(str[2] - '0', str[1] - '0'), str[0] - '0');
      return res;
    };

    i64 ans = 0;
    static i64 dp[N][4];
    for (int i = 0; i <= n; ++i) memset(dp[i], 0, sizeof(dp[i]));
    dp[0][0] = 1;
    for (int i = 0; i <= n; ++i) {
      for (int s = 0; s < 4; ++s) {
        set<int> cur({i});
        if (s & 1) cur.emplace(i + 1);
        if (s & 2) cur.emplace(i + 2);
        int ban = 0;
        for (int p : cur)
          if (p > n) ban = 1;
        if (ban) continue;
        for (int g : {0, 1}) {
          int nxt = 0;
          for (int p : cur) {
            assert(p <= n);
            for (int x = 1; x <= 6 && p + x <= n; ++x)
              if (result(str.substr(p, x)) & (1 << g)) nxt |= 1 << (p + x - i);
          }
          if (!nxt) continue;
          int mn = i + __lg(nxt & -nxt);
          int t = 0;
          for (int x : {1, 2})
            if (nxt & (1 << (mn + x - i))) t |= 1 << (x - 1);
          dp[mn][t] = (dp[mn][t] + dp[i][s]) % mod;
        }

        if (i) {
          if (n - i >= 3)
            ans = (ans + dp[i][s]) % mod;
          else if (i == n || (s & (1 << (n - i - 1))))
            ans = (ans + dp[i][s]) % mod;
        }
      }
    }

    cout << ans << "\n";
  }

  cout.flush();
  return 0;
}
```
