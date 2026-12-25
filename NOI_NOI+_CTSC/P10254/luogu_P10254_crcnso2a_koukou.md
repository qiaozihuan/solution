一眼 dp。

但是这个 $i$ 会变不好直接 dp，推一下式子。

考虑对这个序列冒泡排序的过程，如果有一个 $a_i>a_{i+1}$，那么交换会产生的贡献为 $a_i-a_{i+1}$。

显然所有逆序对都会被交换，所以这个排列的权值为

$$
\sum_{i=1}^ni^2+\sum_{1\le i<j\le n}[p_i>p_j](p_i-p_j)\\
=\sum_{i=1}^ni^2+\sum_{1\le i<j\le n}[p_i>p_j]\cdot p_i-\sum_{1\le i<j\le n}[p_i>p_j]\cdot p_j
$$

第一项显然可以直接算，考虑对后两项 dp 计算。

设 $f_{i,j}$ 表示 $i$ 个数构成的排列逆序对个数为 $j$ 的数量，$g_{i,j}$ 表示这些排列里第二项的值的和。

从小到大插入最大值 $i$。如果 $i$ 后面有 $t$ 个元素，就会新增 $t$ 个逆序对，所以

$$
f_{i,j}=\sum_{t=0}^{i-1}f_{i-1,j-t}
$$

用前缀和优化做到 $O(1)$ 转移。

还是从小到大插入 $i$。此时 $i$ 是当前最大的数，新增的 $t$ 个逆序对里 $i$ 都是较大值，每个贡献 $i$，所以

$$
g_{i,j}=\sum_{t=0}^{i-1}\Big(g_{i-1,j-t}+t\cdot i\cdot f_{i-1,j-t}\Big)
$$

拆成两部分。第一部分 $\sum_t g_{i-1,j-t}$ 就是上一层的前缀和。

第二部分令 $s=j-t$，则 $t=j-s$：

$$
\sum_{t=0}^{i-1}t\cdot f_{i-1,j-t}=\sum_{s=j-i+1}^{j}(j-s)\cdot f_{i-1,s}=j\sum_{s}f_{i-1,s}-\sum_{s}s\cdot f_{i-1,s}
$$

两个求和都用前缀和 $O(1)$ 算，所以 $g$ 也能 $O(1)$ 转移。

第三项是类似的，但是要从大到小转移。

$$
\operatorname{ans}=f_{n,k}\cdot \sum_{i=1}^n i^2-g_{n,k}+h_{n,k}\pmod{998244353}
$$

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 5e4 + 5;
const int mod = 998244353;
int n, k;
ll f[2][N], g[2][N], h[2][N];
ll pref[N], preg[N], preh[N], presf[N];
void add(ll& x, ll y)
{
    x += y;
    if(x >= mod) x -= mod;
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    cin >> n >> k;
    f[0][0] = 1;
    for(int i = 1; i <= n; i++)
    {
        int now = (i & 1), lst = !now;
        pref[0] = f[lst][0], preg[0] = g[lst][0], preh[0] = h[lst][0], presf[0] = 0;
        for(int j = 1; j <= k; pref[j] = (pref[j - 1] + f[lst][j]) % mod, preg[j] = (preg[j - 1] + g[lst][j]) % mod, preh[j] = (preh[j - 1] + h[lst][j]) % mod, presf[j] = (presf[j - 1] + j * f[lst][j] % mod) % mod, j++);
        for(int j = 0; j <= k; f[now][j] = (pref[j] - (j >= i ? pref[j - i] : 0) + mod) % mod, g[now][j] = ((preg[j] - (j >= i ? preg[j - i] : 0) + mod) % mod + i * (j >= i ? ((j * (pref[j] - pref[j - i] + mod) % mod - (presf[j] - presf[j - i] + mod) % mod) % mod + mod) % mod : ((j * pref[j] % mod - presf[j]) % mod + mod) % mod) % mod) % mod, h[now][j] = ((preh[j] - (j >= i ? preh[j - i] : 0) + mod) % mod + j * f[now][j] % mod) % mod, j++);
    }
    cout << (f[n & 1][k] * n % mod * (n + 1) % mod * (2 * n + 1) % mod * 166374059 % mod - g[n & 1][k] + h[n & 1][k] + mod) % mod;
    return 0;
}
```
:::
