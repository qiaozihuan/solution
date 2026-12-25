dp of dp 模板题。内层 dp 是经典 LCS 问题，设 $g_{i,j}$ 表示考虑到 $S$ 的前 $i$ 位和 $T$ 的前 $j$ 位的 LCS，有转移

$$g_{i,j}=\begin{cases}
g_{i-1,j-1}+1 & s_i=t_j \\
\max(g_{i-1,j},g_{i,j-1}) & \text{otherwise}
\end{cases}
$$

对于外层 dp，记 $f_{i,R}$ 表示 dp 到 $T$ 的第 $i$ 位，与串 $S$ 的内层 dp 数组是 $R$ 的方案数，考虑维护 $R$。发现差分最多为 1，于是 $R$ 这一维可以做到 $2^{|S|}$ 的。对于这一层的 dp，记 $nxt_{S,c}$ 表示 $g$ 的状态为 $S$ 时 $T$ 后面加上一个字符 $c$ 后的 $g'$，有 $f_{i+1,nxt_{S,c}}\leftarrow f_{i,S}$。

code

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 16, M = 1005, mod = 1e9 + 7;
inline void add(int &x, int y) { x = (x + y) % mod; }
int n, m, f[M][1 << N], g[N], a[N], nxt[1 << N][4], h[N], ans[N];
char s[N];
inline int append(int S, int op)
{
 for (int i = 1; i <= n; i++) g[i] = g[i - 1] + ((S >> (i - 1)) & 1);
 for (int i = 1; i <= n; i++)
 {
  if (a[i] == op) h[i] = g[i - 1] + 1;
  else h[i] = max(h[i - 1], g[i]);
 }
 int ans = 0;
 for (int i = 1; i <= n; i++) ans += (1 << i - 1) * (h[i] - h[i - 1]);
 return ans;
}
inline void solve()
{
 cin >> s >> m, n = strlen(s);
 for (int i = 1; i <= n; i++)
 {
  if (s[i - 1] == 'A') a[i] = 0;
  else if (s[i - 1] == 'C') a[i] = 1;
  else if (s[i - 1] == 'G') a[i] = 2;
  else a[i] = 3;
 }
 for (int i = 0; i < (1 << n); i++)
  for (int j = 0; j < 4; j++) nxt[i][j] = append(i, j);
 f[0][0] = 1;
 for (int i = 0; i < m; i++)
  for (int S = 0; S < (1 << n); S++)
   for (int j = 0; j < 4; j++) add(f[i + 1][nxt[S][j]], f[i][S]);
 for (int i = 0; i <= n; i++) ans[i] = 0;
 for (int S = 0; S < (1 << n); S++) add(ans[__builtin_popcount(S)], f[m][S]);
 for (int i = 0; i <= n; i++) cout << ans[i] << '\n';
 for (int i = 0; i <= m; i++)
  for (int S = 0; S < (1 << n); S++) f[i][S] = 0;
}
int main()
{
 cin.tie(0)->sync_with_stdio(false);
 cout.tie(0);
 int T;
 cin >> T;
 while (T--) solve();
 return 0;
}
```
