不是你都 $n\le20$ 了为什么不暴力枚举最大独立集，要用这个雷霆随机算法。

认为比其他题解都好理解的做法。

假设当前选出集合为 $S$，显然与 $S$ 相邻的节点都不会被加入，设不属于 $S$ 且不与 $S$ 相邻的所有点构成的集合为 $U$。

在随机排列中，$U$ 中的点会均匀随机地出现。下一个被成功加入 $S$ 的点，就是 $U$ 中第一个出现的点。因此，每个 $v\in U$ 成为下一个加入点的概率都是 $\frac{1}{|U|}$。

显然有状压 dp。设 $f_{mask}$ 表示当前已经选出的独立集为 $mask$ 时，最终得到最大独立集的概率。

记 $N(mask)$ 为 $mask$ 中所有点的邻居的并集。那么：

- 如果 $mask$ 不是独立集，则不会访问到，忽略。
- 如果 $|mask|=K$（$K$ 为最大独立集大小），则已经成功，$f_{mask}=1$。
- 否则，令 $U = V\setminus(mask\cup N(mask))$。
  - 若 $U=\varnothing$，则无法再扩展，$f_{mask}=0$。
  - 否则：
    $$
    f_{mask}=\frac{1}{|U|}\sum_{v\in U}f_{mask\cup\{v\}}
    $$

最终答案就是 $f_0$，时间复杂度 $O(2^n\cdot n)$。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 21;
const int mod = 998244353;
ll dp[1 << N], inv[N];
int n, m, full, maxn, neighbor[N], allneighbor[1 << N];
ll qpow(ll x, ll y)
{
    ll res = 1;
    while(y)
    {
        if(y & 1) res = res * x % mod;
        x = x * x % mod;
        y >>= 1;
    }
    return res;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> n >> m;
    for(int i = 1, u, v; i <= m; i++)
    {
        cin >> u >> v;
        --u, --v;
        neighbor[u] |= (1 << v), neighbor[v] |= (1 << u);
    }
    full = (1 << n) - 1;
    allneighbor[0] = 0;
    for(int mask = 1, lowbit; mask <= full; lowbit = (mask & -mask), allneighbor[mask] = (allneighbor[mask ^ lowbit] | neighbor[__builtin_ctz(lowbit)]), mask++);
    for(int mask = 0; mask <= full; mask++)
    {
        if(!(mask & allneighbor[mask])) maxn = max(maxn, __builtin_popcount(mask));
    }
    for(int i = 1; i <= n; inv[i] = qpow(i, mod - 2), i++);
    for(int mask = full; mask >= 0; mask--)
    {
        if(mask & allneighbor[mask]) continue;
        int sz = __builtin_popcount(mask);
        if(sz == maxn) 
        {
            dp[mask] = 1;
            continue;
        }
        int U = full ^ (mask | allneighbor[mask]);
        if(U == 0)
        {
            dp[mask] = 0;
            continue;
        }
        ll res = 0;
        int cnt = __builtin_popcount(U);
        for(int i = 0; i < n; i++)
        {
            if((U >> i) & 1) res = (res + dp[mask | (1 << i)]) % mod;
        }
        dp[mask] = res * inv[cnt] % mod;
    }
    cout << dp[0];
    return 0;
}
```
:::
