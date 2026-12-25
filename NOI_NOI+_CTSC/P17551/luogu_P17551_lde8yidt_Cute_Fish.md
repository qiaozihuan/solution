counting 好题喵。

$f(T)$ 一脸不好求的样子，根据经典 trick，有 $\sum f(T)=\sum_i \sum [f(T)\ge i]$。考虑枚举 $i$ 计数有多少 $T$ 满足 $f(T)\ge i$，不难想到拿出前 $i$ 个 A，然后类似栈维护括号序列那样，每扫到一个 B 就凑成一对 AB 否则就能和之前的 AB 凑成 ABA 使得个数加一，不难设计出 dp 方程，设 $f_{t,j,k}$ 表示当前扫到第 $t$ 位，前 $i$ 个 A 中还未被 B 匹配的有 $j$ 个，凑成的 AB 有 $k$ 个的方案数。

这样还是 $O(n^4)$ 的。但发现根本不需要枚举 $i$，dp 里再记一维 $0/1$ 表示下一个 A 是加到前 $i$ 个里还是与 AB 匹配掉即可，转移是平凡的：


- 以下转移条件是 $S_{i+1}\ne \operatorname{B}$。
   + $f_{i+1,j+1,k,0} \leftarrow f_{i,j,k,0}$
   + $f_{i+1,j+1,k,1} \leftarrow f_{i,j,k,0}$
   + $f_{i+1,j,\max(k-1,0),1} \leftarrow f_{i,j,k,1}$
- 以下转移条件是 $S_{i+1}\ne \operatorname{A}$。

  + $f_{i+1,\max(j-1,0),k+[j>0],0} \leftarrow f_{i,j,k,0}$
  
  + $f_{i+1,\max(j-1,0),k+[j>0],1} \leftarrow f_{i,j,k,1}$
 
时间复杂度 $O(n^3)$ 常数极小可以通过。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
const int mod = 998244353;
string s;
int n, f[2][1003][1003][2];
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> s;
    s = '#' + s;
    int n = s.size() - 1;
    f[0][0][0][0] = 1;
    for (int i = 0; i <= n; i++)
    {
        for (int j = 0; j <= i + 1; j++)
            for (int k = 0; k <= (i - j) / 2 + 1; k++)
                for (int l = 0; l < 2; l++)
                    f[(i & 1) ^ 1][j][k][l] = 0;
        for (int j = 0; j <= i; j++)
            for (int k = 0; k <= (i - j) / 2; k++)
            {
                if (s[i + 1] != 'B')
                    (f[(i & 1) ^ 1][j + 1][k][0] += f[i & 1][j][k][0]) %= mod, (f[(i & 1) ^ 1][j + 1][k][1] += f[i & 1][j][k][0]) %= mod, (f[(i & 1) ^ 1][j][max(k - 1, 0ll)][1] += f[i & 1][j][k][1]) %= mod;
                if (s[i + 1] != 'A')

                    (f[(i & 1) ^ 1][max(j - 1, 0ll)][k + (j > 0)][0] += f[i & 1][j][k][0]) %= mod, (f[(i & 1) ^ 1][max(j - 1, 0ll)][k + (j > 0)][1] += f[i & 1][j][k][1]) %= mod;
            }
    }
    cout << f[n & 1][0][0][1];
}
```
:::
