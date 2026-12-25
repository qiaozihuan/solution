# 题面分析

设计状态很精妙。

给出的两个限制表明：如果在一个位置 $(i,j)$ 放置帐篷则会限制第 $i$ 行第 $j$ 列的帐篷摆放方法。

设 $f_{i,j}$ 为考虑在 $i$ 行 $j$ 列放帐篷的方案数。

这里并不是在“第 $i$ 行第 $j$ 列”，因为我们注意到我们并不关心具体的行和列而只需关心行列的数量。

于是我们有转移：

$$
f_{i,j} = f_{i - 1,j} + 4j \times f_{i - 1,j - 1} + \binom{j}{2} \times f_{i - 1,j - 2} + j(i - 1) \times f_{i - 2,j - 1}
$$

一个一个说：

+ $f_{i - 1,j}$：这一行一个帐篷也没有，于是有一行不能填。
+ $4j \times f_{i - 1,j - 1}$：这一行有一个帐篷，于是有一行一列不能填。
+ $\binom{j}{2} \times f_{i - 1,j - 2}$：这一行有两个符合限制的帐篷，于是有一行两列不能填。
+ $j(i - 1) \times f_{i - 2,j - 1}$：这一行有一个帐篷且该帐篷所在的列上有另一个帐篷，这两个帐篷符合限制，于是有两行一列不能填。

最后由于将军（JOI 君）说：“营地一定要有帐篷！”所以减去一种全不放帐篷的方案。

::::success[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define db double
#define fi first
#define se second
#define pii pair<int,int>
#define vi vector<int>
#define vii vector<pii>

int rd()
{
    int x = 0,w = 1;
    char ch = 0;
    while(ch < '0' || ch > '9')
    {
        if(ch == '-') w = -1;
        ch = getchar();
    }
    while(ch >= '0' && ch <= '9')
    {
        x = x * 10 + (ch - '0');
        ch = getchar();
    }
    return x * w;
}

const int N = 3005;
const int mod = 1e9 + 7;

int n,m;
int f[N][N];

signed main()
{
    n = rd(),m = rd();
    for(int i = 0;i <= n;i++) f[i][0] = 1;
    for(int j = 0;j <= m;j++) f[0][j] = 1;
    for(int i = 1;i <= n;i++)
    {
        for(int j = 1;j <= m;j++)
        {
            f[i][j] = f[i - 1][j];
            f[i][j] += f[i - 1][j - 1] * 4 * j % mod;
            if(j >= 2) f[i][j] += f[i - 1][j - 2] * (j * (j - 1) / 2 % mod) % mod;
            if(i >= 2) f[i][j] += f[i - 2][j - 1] * j % mod * (i - 1) % mod;
            f[i][j] %= mod;
        }
    }
    cout << (f[n][m] - 1 + mod) % mod;
    return 0;
}
```
