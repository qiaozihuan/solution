首先设三个字符串为 $s_1,s_2,s_3$，三个字符串的长度为 $l_1,l_2,l_3,n=\max(l_1,l_2,l_3)$。

首先我们要用一种字典序比 `a` 还要小的字符来填充第 $s_i(1 \le i \le 3)$ 的 $l_i+1 \thicksim n$ 的位置。

接下来我们用 $0 \thicksim 25$ 依次表示 `a` $\thicksim$ `z` 字符，$26$ 表示那个比 `a` 小的字符，$27$ 表示 `?` 字符。

然后我们考虑 $s_1,s_2,s_3$ 的其中一位：预处理出 $cnt_{i,j,k,a,b}$ 表示原来字符串中 $s_1$ 的这一位为 $i$，$s_2$ 的为 $j$，$s_3$ 的为 $k$，$a$ 代表 $i$ 是否在字典序上小于 $j$，$b$ 代表 $j$ 是否在字典序上小于 $k$ 的填法数量。

然后我们枚举把 $27$ 填成 $0 \thicksim 25$ 之后的结果，也就是 $27^3$ 种情况，设枚举到的字符是 $c$，如果 $c \not= 26$ 那么原字符有可能是 $c$ 或 $27$，如果 $c=26$ 那只可能是 $26$。

考虑一个 dp，设 $f_{i,0/1,0/1}$ 表示现在考虑到第 $i$ 位，第二维表示 $s_1$ 是否小于 $s_2$，第三维表示 $s_2$ 是否小于 $s_3$，这样 dp 过去，转移的时候 $
s_{1,i},s_{2,i},s_{3,i}$ 已经定了，我们枚举 $a,b$（预处理部分的字母），除掉不合法的情况（就是现在 $s_1$ 还没有小于 $s_2$ 就填了个 $s_{1,i}>s_{2,i}$），然后直接乘上转移即可。如果原来第二维（第三维同理）是 $0$ 枚举到 $0$ 那么转移后还是 $0$，如果遇到了 $1$ 那么就是 $1$，如果原来就是 $1$ 那么不会改变字典序关系，还是 $1$。（建议配合代码理解）

总时间复杂度 $O(k^3+n)$。

代码：
```cpp
#include <bits/stdc++.h>
template < typename T > inline void read (T &x) {
  x = 0;
  bool f = false;
  char c = std :: getchar ();
  for ( ; c < '0' || c > '9' ; c = std :: getchar ()) f |= (c == '-');
  for ( ; c >= '0' && c <= '9' ; c = std :: getchar ()) x = (x << 1) + (x << 3) + (c & 15);
  x = f ? -x : x;
  return ;
}
#define debug(fmt, ...) fprintf(stderr, fmt, ##__VA_ARGS__)
using i64 = long long;
const i64 mod = static_cast < i64 > (1e9) + 9;
const int N = static_cast < int > (1e6) + 25;
char s[3][N];
int n;
i64 f[N][2][2], cnt[28][28][28][3][3];
/*
0 ~ 25: a ~ z
26: empty
27: ?
*/
int cmp (int i, int j) {
  if (i == j) return 1;
  if (i == 26) return 0;
  if (j == 26) return 2;
  return (i < j) ? 0 : 2;
}
void init () {
  for (int i = 0;i <= 26; ++ i) {
    for (int j = 0;j <= 26; ++ j) {
      for (int k = 0;k <= 26; ++ k) {
        int a = cmp (i, j);
        int b = cmp (j, k);
        std :: vector < int > st[3];
        if (i < 26) st[0] = {i, 27};
        else st[0] = {26};
        if (j < 26) st[1] = {j, 27};
        else st[1] = {26};
        if (k < 26) st[2] = {k, 27};
        else st[2] = {26};
        for (auto A : st[0]) {
          for (auto B : st[1]) {
            for (auto C : st[2]) {
              cnt[A][B][C][a][b] ++;
            }
          }
        }
      }
    }
  }
  return ;
}
int zip (char ch) {
  if (ch >= 'a' && ch <= 'z') return ch - 'a';
  else if (ch == '?') return 27;
  else return 26;
}
void solve () {
  for (int i = 0;i <= n; ++ i) {
    for (int j = 0;j < 2; ++ j) {
      for (int k = 0;k < 2; ++ k) {
        f[i][j][k] = 0;
      }
    }
  }
  f[0][0][0] = 1;
  for (int i = 0;i < n; ++ i) {
    int A = zip (s[0][i + 1]);
    int B = zip (s[1][i + 1]);
    int C = zip (s[2][i + 1]);
    for (int j = 0;j < 2; ++ j) {
      for (int k = 0;k < 2; ++ k) {
        for (int n_j = 0;n_j < 3; ++ n_j) {
          for (int n_k = 0;n_k < 3; ++ n_k) {
            int j_ = j, k_ = k;
            if (!j_ && n_j == 2) continue;
            if (!k_ && n_k == 2) continue;
            if (n_j == 0) j_ = 1;
            if (n_k == 0) k_ = 1;
            f[i + 1][j_][k_] = (f[i + 1][j_][k_] + f[i][j][k] * cnt[A][B][C][n_j][n_k]) % mod;
          }
        }
      }
    }
  }
  return ;
}
signed main () {
  init ();
  int _;
  read (_);
  while (_ --) {
    scanf ("%s", s[0] + 1);
    scanf ("%s", s[1] + 1);
    scanf ("%s", s[2] + 1);
    n = 0;
    int len[3] = {0, 0, 0};
    for (int i = 0;i <= 2; ++ i) len[i] = std :: strlen (s[i] + 1), n = std :: max (n, len[i]);
    for (int i = len[0] + 1;i <= n; ++ i) s[0][i] = 'a' - 1;
    for (int i = len[1] + 1;i <= n; ++ i) s[1][i] = 'a' - 1;
    for (int i = len[2] + 1;i <= n; ++ i) s[2][i] = 'a' - 1;
    solve ();
    printf ("%lld\n", f[n][1][1]);
  }
  return 0;
}
```
