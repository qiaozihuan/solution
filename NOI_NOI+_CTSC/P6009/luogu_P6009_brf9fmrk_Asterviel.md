静态区间查询并且 $N$ 较小 $M$ 较大，容易想到猫树。

# 建树

考虑在猫树上做 dp，因为要考虑在查询时合并 $[l, mid]$ 和 $[mid + 1, r]$ 这两个区间，所以我们定义:

- 当 $i \leq mid$ 时：

  $dp_{dep, i, j}$ 表示在猫树深度为 $dep$ 时，在 $[i, mid]$ 的范围内，以 $i$ 为第一位，最后一位的值为 $j$ 的不下降子序列数量。

- 当 $mid < i$ 时：

  $dp_{dep, i, j}$ 表示在猫树深度为 $dep$ 时，在 $[mid + 1, i]$ 的范围内，第一位的值为 $j$，最后一位是 $i$ 的不下降子序列数量。

为了方便描述，之后所写的都是 $i \leq mid$ 的情况，另一种情况同理。

这里有一个 $O(N)$ 的转移：$dp_{dep, i, j} = \sum\limits^{mid}_{l = i + 1} (dp_{dep, l, j} \times [a_l > a_i])$。

> 注：此处及后文的中括号表示若括号中的表达式成立，表达式的值为 $1$，反之值为 $0$。

容易发现这样转移非常的不优秀，注意到值域 $k$ 是极小的，所以我们考虑定义 $sum_{dep, i, j, l}$ 表示在 $[i, mid]$ 的范围内，第一位的值为 $j$，最后一位的值为 $l$ 的不下降子序列数量。

于是有了 $O(K)$ 的转移方程：

$$dp_{dep, i, j} = \sum\limits ^ j _ {l = a_i} sum _ {dep, i, l, j}$$

$$sum_{dep, i, j, l} = sum_{dep, i + 1, j, l} + [j = a_i] \times \sum\limits ^ l _ {q = a_i} sum_{dep, i + 1, i + 1, q, l}$$

整个过程是 $O(N \times K ^ 2)$，建树时空复杂度为 $O(N \log N \times K ^ 2)$。

这样是会爆空间的，所以我们考虑把询问离线下来。我们对于询问按照深度从小到大排序，如果第 i 次询问的深度与第 $i - 1$ 次的深度不同，那么就建这一层。

因为深度排过序了，所以同一层不会建第二次，时间复杂度不变，空间复杂度少了个 $\log N$，变得可以接受。

# 处理询问

朴素查询：$O(K ^ 4)$ 暴力枚举 $i$，$j$，$q$，$p$，$res = \sum\limits ^ k _ {i = 1}\sum\limits ^ k _ {j = i}\sum\limits ^ k _ {q = j}\sum\limits ^ k _ {p = q}sum_{l, i, j} \times sum_{r, q, p} (i \leq j \leq q \leq p)$。

~~非常好做法，爱来自瓷器。~~

首先考虑怎么 $O(K ^ 2)$ 地去做：定义 $ans_{i, j}$ 表示在 $[mid + 1, i]$ 的范围内开头的值 $\geq j$，结尾的值 $\leq k$ 的不下降子序列数量。

那么递推式子是：
$$ans_{i, j} = \sum\limits ^ k _ {q = j} \sum\limits ^ k _ {p = q} sum_{i, q, p}$$

做个差即可得到：

$$ans_{i, j} - ans_{i, j + 1} = \sum\limits ^ k _ {q = j} \sum\limits ^ k _ {p = q} sum_{i, q, p} - \sum\limits ^ k _ {q = j + 1} \sum\limits ^ k _ {p = q} sum_{i, q, p}$$

$$ans_{i, j} - ans_{i, j + 1} = \sum\limits ^ k _ {q = j} sum_{i, j, q}$$

就可以愉快 $O(K ^ 2)$ 递推了。那么答案 $res = \left(\sum\limits ^ k _ {i = 1} \sum\limits ^ k _ {j = i} sum_{l, i, j} \times (ans_{r, j} + 1)\right) + ans_{r, 1} + 1$

事情到这步已经可以结束了，但是还可以做到 $O(K)$ 计算答案。我们再次观察计算答案的式子：

$$res = \left(\sum\limits ^ k _ {i = 1} \sum\limits ^ k _ {j = i} sum_{l, i, j} \times (ans_{r, j} + 1)\right) + ans_{r, 1} + 1$$

它也可以写成：

$$res = \left(\sum\limits ^ k _ {j = 1} \sum\limits ^ j _ {i = 1} sum_{l, i, j} \times (ans_{r, j} + 1)\right) + ans_{r, 1} + 1$$

利用乘法分配律打个括号：

$$res = \left(\sum\limits ^ k _ {j = 1} \left(\sum\limits ^ j _ {i = 1} sum_{l, i, j}\right) \times (ans_{r, j} + 1)\right) + ans_{r, 1} + 1$$

显然 $\sum\limits ^ j _ {i = 1} sum_{l, i, j}$ 可以预处理为 $ans_{l, i}$，最后得到式子：$res = \left(\sum\limits ^ k _ {j = 1} ans_{l, j} \times (ans_{r, j} + 1)\right) + ans_{r, 1} + 1$

~~撒花~~

但如果你按部就班一步一步做，会得到 `TLE` + `MLE` 的结果。

有没有发现一个问题：我们从头到尾计算 $sum$，推 $ans$，得到结果 $res$，都没有用到 $dp$ 数组。所以我们直接删掉就过了。

处理询问时间复杂度 $O(Q \times K)$

排序时间复杂度 $O(Q \log Q)$

总时间复杂度：$O(N \log N \times K ^ 2 + Q \log Q + Q K)$

CODE：
---

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5.0e+4 + 5, M = 2.0e+5 + 5, mod = 1.0e+9 + 7;
int n, k, m, a[N], len(1), lg2[N << 2];
int pos[N << 1], res[M], sum[N << 1][22][22], ans[N << 1][22];
struct node{int l, r, dep, id;}q[M];
inline int read()
{
    int x(0), f(1); char ch(getchar());
    while(!isdigit(ch))f = (ch == '-'? -1: f), ch = getchar();
    while( isdigit(ch))x = x * 10 + ch - '0' , ch = getchar();
    return x * f;
}
inline void build(int l, int r)
{
    if(l == r)return ;
    int mid((l + r) >> 1);
    if(mid >= n)return ;//切记一定要处理空间溢出，这题空间卡的紧
    sum[mid][a[mid]][a[mid]] = 1, sum[mid + 1][a[mid + 1]][a[mid + 1]] = 1;
    for(int i(1); i <= k; i++)for(int j(1); j <= i; j++)ans[mid][i] = (ans[mid][i] + sum[mid][j][i]) % mod;
    for(int i(1); i <= a[mid + 1]; i++)ans[mid + 1][i] = 1;
    for(int i(mid - 1); i >= l; i--)
    {
        for(int j(1); j <= k; j++)for(int l(j); l <= k; l++)
            sum[i][j][l] = sum[i + 1][j][l];
        sum[i][a[i]][a[i]] = (sum[i][a[i]][a[i]] + 1) % mod;
        for(int j(a[i]); j <= k; j++)
        {
            int num(0);
            for(int l(j); l >= a[i]; l--)num = (0ll + num + sum[i + 1][l][j]) % mod;
            sum[i][a[i]][j] = (0ll + sum[i][a[i]][j] + num) % mod;
        }
        for(int j(1); j <= k; j++)for(int l(1); l <= j; l++)ans[i][j] = (ans[i][j] + sum[i][l][j]) % mod;
    }
    for(int i(mid + 2); i <= r; i++)
    {
        if(i > n)break;//处理空间溢出
        for(int j(1); j <= k; j++)for(int l(j); l <= k; l++)
            sum[i][j][l] = sum[i - 1][j][l];
        sum[i][a[i]][a[i]] = (sum[i][a[i]][a[i]] + 1) % mod;
        for(int j(a[i]); j >= 1; j--)
        {
            int num(0);
            for(int l(j); l <= a[i]; l++)num = (0ll + num + sum[i - 1][j][l]) % mod;
            sum[i][j][a[i]] = (0ll + sum[i][j][a[i]] + num) % mod;
        }
        ans[i][k] = sum[i][k][k];
        for(int j(k - 1); j >= 1; j--)
        {
            ans[i][j] = ans[i][j + 1];
            for(int l(j); l <= k; l++)ans[i][j] = (ans[i][j] + sum[i][j][l]) % mod;
        }
    }
}
signed main()
{
    n = read(), k = read();
    for(int i(1); i <= n; i++)a[i] = read();
    for(;len < n; len <<= 1);
    lg2[1] = 1;
    for(int i(2); i <= (len << 1); i++)lg2[i] = lg2[i >> 1] + 1;
    for(int i(1); i <= n; i++)pos[i] = i + len - 1;
    m = read();
    for(int i(1); i <= m; i++)
    {
        int l(read()), r(read());
        q[i] = {l, r, lg2[pos[l]] - lg2[pos[l] ^ pos[r]], i};//预处理深度
    }
    sort(q + 1, q + m + 1, [&](node x, node y){return x.dep < y.dep;});//按深度排序
    for(int i(1); i <= m; i++)
    {
        if(q[i].l == q[i].r){res[q[i].id] = 2; continue;}// 若是只有一个点就特判
        int dep(q[i].dep);
        if(dep != q[i - 1].dep)
        {
            // 若是深度不同，那就把这一层新建出来
            memset(sum, 0, sizeof(sum)), memset(ans, 0, sizeof(ans));
            int num(len >> (dep - 1));
            for(int u(1); u <= (1 << (dep - 1)) && num * (u - 1) + 1 <= n; u++)build(num * (u - 1) + 1, num * u);
            // 这一步最多只会进行 logN 次，因为深度最多只有 logN层。
        }
        int num(0);
        for(int j(1); j <= k; j++)num = (1ll * ans[q[i].l][j] * (ans[q[i].r][j] + 1ll) % mod + num) % mod;
        res[q[i].id] = (1ll + num + ans[q[i].r][1]) % mod;
    }
    for(int i(1); i <= m; i++)cout << res[i] << "\n";
    return 0;
}
```
