~~怎么没多少人发题解呀~~

看题面这个诡异的式子容易想到二叉树，不难写出树形 dp，$f_{i,j}$ 表示 $i$ 子树内每条链的和对 $m$ 取模都为 $j$ 时的最小花费。一定要从下往上推，不然没法合并。

然后发现 $2^k$ 和 $n$ 的范围不一样，显然对于 $x\ge 2^{k+1}$ 的点来说值固定与前 $k$ 层的某个点相同，因为 $x$ 父亲的那条链相比 $x$ 的链多了 $\lfloor\frac{x}{2^{k+1}}\rfloor$，少了 $x$，而这两条链模 $m$ 后相同，也就是说 $x$ 和 $\lfloor\frac{x}{2^{k+1}}\rfloor$ 相同。

所以只需要 dp 推出前 $k$ 层即可，再开个数组，$g_{i,j}$ 表示 $i$ 取值 $j$ 时的花费。然后把 $a_i$ 相同的点放在一起计算即可。

时间复杂度 $O(2^km^2+n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e7 + 5;
const int M = 2055;
int T, n, m, s, P, A, B;
ll f[M][205], g[M][205], a[N], b[N], sum[M][205];
uint SA, SB, SC;
inline uint rng61()
{
    SA ^= SA << 16, SA ^= SA >> 5, SA ^= SA << 1;
    uint t = SA;
    SA = SB, SB = SC, SC ^= t ^ SA;
    return SC;
}
inline void gen()
{
    cin >> n >> s >> m >> P >> SA >> SB >> SC >> A >> B;
    for (int i = 1; i <= P; i++)
        cin >> a[i] >> b[i];
    for (int i = P + 1; i <= n; i++)
        a[i] = rng61() % A + 1, b[i] = rng61() % B + 1;
}
inline int ls(int p) { return p << 1; }
inline int rs(int p) { return p << 1 | 1; }
inline void chk(ll &x, ll k) { x = min(x, k); }
inline void dfs(int x)
{
    if (x >= 1 << s + 1)
        return;
    if (x >= 1 << s)
    {
        memcpy(f[x], g[x], sizeof(g[x]));
        return;
    }
    dfs(ls(x)), dfs(rs(x));
    for (int i = 0; i < m; i++)
        for (int j = 0; j < m; j++)
            chk(f[x][(i + j) % m], f[ls(x)][j] + f[rs(x)][j] + g[x][i]);
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> T;
    while (T--)
    {
        memset(f, 0x3f, sizeof(f));
        memset(sum, 0, sizeof(sum));
        memset(g, 0, sizeof(g));
        gen();
        for (int i = 1; i <= n; i++)
            a[i] %= m;
        for (int i = 1; i < 1 << s + 1; i++)
            for (ll k = 1; i * k <= n; k *= 1 << s + 1)
                for (int j = i * k; j <= min(n, int(k) * (i + 1) - 1); j++)
                    sum[i][a[j]] += b[j];
        for (int i = 1; i < 1 << s + 1; i++)
            for (int j = 0; j < m; j++)
                for (int k = 0; k < m; k++)
                    g[i][j] += (j - k + m) % m * sum[i][k];
        dfs(1);
        cout << f[1][0] << '\n';
    }
    return 0;
}
```
