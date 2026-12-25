**[~~无耻地推销个人博客 qwq~~](https://www.luogu.com.cn/blog/ling-XAIqwq/solution-p3335)**

**[题目传送门](https://www.luogu.com.cn/problem/P3335)**

------------

## 题意

给定一个 $n \times m$ 的矩阵，你需要从中选出一个有 $k$ 个凹陷的“凹”型区域，使得区域内的数和最大。

## 解法

可能只有蓝题 dp 的难度？

由于选出的区域的底部是水平的，所以可以考虑枚举这条水平线及其右边界（也可以看作是枚举右下角），从而确定一个大致的区域。

在这个思路下，我们可以把要求的区域看作是在这条水平线上将 $k+1$ 个高于两侧的矩阵和 $k$ 个低于两侧的矩阵交替拼在一起，这样我们可以初步得到一个 $\Theta(n ^ 4 k)$ 的动态规划柿子：

令 $m$ 为原矩阵，$f_{i,j,k,h}$ 表示取到以 $(i,j)$ 为右下角的高度为 $h$ 的第 $k$ 个高矩阵时已取区域的和最大值，同理 $g_{i,j,k,h}$ 表示取到第 $k$ 个矮矩阵时已取区域的和最大值，

则有 

$g_{i,j,0,h}=0,$

$f_{i,j,k,h}=\max(f_{i,j-1,k,h},\max_{l<h}g_{i,j-1,k-1,l})+\sum_{x=i-h+1}^{i}m_{x,j},$

$g_{i,j,k,h}=\max(g_{i,j-1,k,h},\max_{l>h}f_{i,j-1,k,l})+\sum_{x=i-h+1}^{i}m_{x,j}$

思路也很明显，即每一列要么和等高的上列所在矩阵融为一体，要么作为一个从上个比它高或矮的矩阵的下个矩阵的第一列转移。

接下来就是优化这个式子了，首先对于后面的求和我们可以使用前缀和预处理优化，而因为对于每个固定的 $i,j,k$，前一列的dp区间最大值是固定的，那么我们可以从上往下和从下往上各预处理一边最大值，那么对于每个 $h$，式子中的 $\max_{l<h}g_{i,j-1,k-1,l}$ 或 $\max_{l>h}f_{i,j-1,k,l}$ 就可以常数时间复杂度求出，这样我们就通过两个优化将这个式子优化掉了一维，时间复杂度 $\Theta(n ^ 3 k)$。

同时，我们发现在转移中 $i$ 始终为一个常数，因此可以不存储 $i$ 这一维，空间复杂度也优化到了 $\Theta(n ^ 3)$。

最后，因为我们转移时依赖于从上个比它高或矮的矩阵转移，因此最终按照这个式子求出来的区域高度一定不小于二，但当 $k=0$，即该区域为矩形时，其高度可能为一，因此对于 $k=0$ 的情况需要进行特判处理。

将上述情况全部考虑一遍后，这道题就结束了。

最后代码如下：

```cpp
#include <bits/stdc++.h>
#define maxn 110
#define maxk 15
using namespace std;
template < typename T >
inline void read(T &X)
{
    X = 0; bool f = false; char ch = getchar();
    while (!isdigit(ch)) {f |= ch == '-'; ch = getchar();}
    while (isdigit(ch)) {X = (X * 10) + (ch ^ 48); ch = getchar();}
    X = f ? -X : X;
}
template < typename T >
inline void write(T X)
{
    if (X == 0) {putchar('0'); return;}
    if (X < 0) {putchar('-'); X = -X;}
    static char cnt = 0, num[20];
    while (X) {num[cnt++] = (X % 10) ^ 48; X /= 10;}
    while (cnt) putchar(num[--cnt]);
}
int n, m, k;
int mp[maxn][maxn], dpup[maxn][maxn][maxk], dpdown[maxn][maxn][maxk], maxup[maxn], maxdown[maxn];
int ans = -INT_MAX;
int main()
{
#ifndef ONLINE_JUDGE
    freopen("P3335.in", "r", stdin);
    freopen("P3335.out", "w", stdout);
#endif
    memset(dpup, 0x80, sizeof(dpup)); memset(dpdown, 0x80, sizeof(dpdown));
    memset(maxup, 0x80, sizeof(maxup)); memset(maxdown, 0x80, sizeof(maxdown));
    read(n); read(m); read(k);
    ++k;
    for (int i = 1; i <= n; ++i)
    {
        for (int j = 1; j <= m; ++j)
        {
            read(mp[i][j]); mp[i][j] += mp[i - 1][j];
            dpdown[j - 1][i][0] = 0;
        }
    }
    for (int i = 2; i <= n; ++i)
    {
        for (int j = 1; j <= m; ++j)
        {
            for (int a = 1; a <= k; ++a)
            {
                for (int b = 1; b <= i; ++b) maxup[b] = max(maxup[b - 1], dpup[j - 1][b][a]);
                for (int b = i; b > 0; --b) maxdown[b] = max(maxdown[b + 1], dpdown[j - 1][b][a - 1]);
                for (int b = 2; b <= i; ++b) dpdown[j][b][a] = max(dpdown[j - 1][b][a], maxup[b - 1]) + mp[i][j] - mp[b - 1][j];
                for (int b = i - 1; b > 0; --b) dpup[j][b][a] = max(dpup[j - 1][b][a], maxdown[b + 1]) + mp[i][j] - mp[b - 1][j];
            }
            for (int b = 1; b <= i; ++b) ans = max(ans, dpup[j][b][k]);
        }
    }
    if (k == 1)
    {
        for (int i = n; i > 0; --i)
        {
            for (int j = 1; j <= m; ++j)
            {
                mp[i][j] = mp[i][j] - mp[i - 1][j] + mp[i][j - 1];
                for (int l = 0; l < j; ++l) ans = max(ans, mp[i][j] - mp[i][l]);
            }
        }
    }
    write(ans);
    return 0;
}
```

至此，愉快 AC，完结撒花
