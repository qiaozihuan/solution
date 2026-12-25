群论题

Brunside 引理的一个常见用处：颜色的个数有限制，不可以使用 Polya 计数。

根据 Brunside 引理:

$$
L = \frac{1}{|G|}\sum_{a_i \in G}D(a_i)
$$

（其中 $L$ 为本质不同的方案数，$G$ 为置换群，$D(a_i)$ 为对于置换 $a_i$ 不变的方案数）

对于一个置换有一个方案不变当且仅当置换中的所有循环都是同一颜色。

故对于每一个置换，处理出循环个数以及每个循环长度，动态规划方案数即可。

（代码中的 $f_{i,j,k}$ 表示当前这个置换处理了若干个循环，使用了 $i$ 个 `R`，$j$ 个 `G`，$k$ 个 `B` 的方案数）。

```cpp
#include <bits/stdc++.h>
using namespace std;
int f[25][25][25];
int r, g, b, m, p;
int a[65], d[65], vis[65], cnt;
int n;
int sumd = 0;
void dp(int cnt)
{
    memset(f, 0, sizeof f);
    f[0][0][0] = 1;
    for (int i = 1; i <= cnt; i++)
    {
        for (int rr = r; rr >= 0; rr--)
        {
            for (int gg = g; gg >=0; gg--)
            {
                for(int bb = b;bb >= 0;bb--)
                {
                    if(rr >= d[i])f[rr][gg][bb] = (f[rr][gg][bb] + f[rr - d[i]][gg][bb])%p;
                    if(gg >= d[i])f[rr][gg][bb] = (f[rr][gg][bb] + f[rr][gg - d[i]][bb])%p;
                    if(bb >= d[i])f[rr][gg][bb] = (f[rr][gg][bb] + f[rr][gg][bb - d[i]])%p;
                }
            }
        }
    }
    sumd = (sumd + f[r][g][b]) % p;
}
int fpow(int a,int b)
{
    int r = 1;
    while(b)
    {
        if(b&1)r=r*a%p;
        a=a*a%p;
        b>>=1;
    }
    return r%p;
}
signed main()
{
    cin >> r >> g >> b >> m >> p;
    n = r + g + b;
    for(int i=1;i<=n;i++)
    {
        d[i] = 1;
    }
    dp(n);
    for (int k = 1; k <= m; k++)
    {
        for (int i = 1; i <= n; i++)
            cin >> a[i];
        cnt = 0;
        memset(vis, 0, sizeof vis);
        for (int i = 1; i <= n; i++)
        {
            if (vis[i])
                continue;
            vis[i] = 1;
            int tmp = 1;
            for (int j = a[i]; j != i; j = a[j])
            {
                vis[j] = 1;
                tmp++;
            }
            d[++cnt] = tmp;
        }
        dp(cnt);
    }
    cout<<(sumd * fpow(m+1,p-2) % p);
}
```
