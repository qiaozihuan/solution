![image.png](https://cdn.luogu.com.cn/upload/image_hosting/ltieydx7.webp)

如何用单次根号的暴力 PN 筛草过这题（详细揭秘）

显然 $f(p)=p$，直接令 $g=\text{id},h=f/g$，那 $h$ 就只有 PN 处有值，

省略经典操作，$\sum\limits_{i=1}^nf(i)=\sum\limits_{d\in\text{PN}}h(d)\sum\limits_{i=1}^{n/d}g(i)$，

然后就做完了。。。

---

直接对着式子算就是根号的了啊，然而过不去，所以:

1. 多测每次搜 PN 常数太大，直接搜一次把所有 PN 和它们的 $h$ 值预处理出来，然后每组数据直接枚举 PN
2. 然而这 PN 还是太多，只保留 $h$ 值非 $0$ 的 PN 即可
3. 然后直接写的话取模太多，全程使用 int128 可以不用取模
4. 结果还是过不去，瓶颈变成了难绷的 $10^9$ 次整除，但是经常卡常的朋友都知道，浮点乘法比整除快，所以预处理每个 PN 浮点型的倒数就可以把整除变成浮点乘法了
5. 然而这样可能会爆精度，没关系我们直接检查结果加减一就可以确保整除能算对了

神秘小代码：

```cpp
#include <cstdio>
#include <cstring>
#include <ctime>
#define M 998244353
#define int long long
using namespace std;
bool b[10000050];
int T, n, c, L, R, CN, p[10000050], h[1000050][50], U[10000050], HU[10000050];
long double IU[1000050];
void PN(int u, int hu, int l)
{
    if (hu)
        U[++CN] = u, HU[CN] = hu, IU[CN] = ((long double)1.0) / u;
    for (int i = l; u * p[i] * p[i] <= n; ++i)
        for (int o = p[i] * p[i], k = 2; (__int128)u * o <= n; o *= p[i], ++k)
        {
            if (h[i][k] == -1)
            {
                h[i][k] = k & 1 ? p[i] : 1;
                for (int j = 1, g = p[i]; j <= k; ++j)
                    h[i][k] = (h[i][k] + M - g * h[i][k - j] % M) % M, g = g * p[i] % M;
            }
            PN(u * o, hu * h[i][k] % M, i + 1);
        }
}
signed main()
{
    for (int i = 2; i <= 1e7; ++i)
    {
        if (!b[i])
            p[++c] = i;
        for (int j = 1; i * p[j] <= 1e7; ++j)
        {
            b[i * p[j]] = 1;
            if (!(i % p[j]))
                break;
        }
    }
    memset(h, -1, sizeof h);
    for (int i = 1; p[i] <= 1e6; ++i)
        h[i][0] = 1, h[i][1] = 0;
    n = 1e12, PN(1, 1, 1);
    scanf("%lld", &T);
    while (T--)
    {
        scanf("%lld%lld", &L, &R);
        __int128 Z = 0;
        for (int i = 1; i <= CN; ++i)
        {
            int LL = (L - 1) * IU[i] + 1e-13, RR = R * IU[i] + 1e-13;
            int PLL = LL * U[i];
            if (PLL + U[i] <= L - 1)
                ++LL;
            else if (PLL > L - 1)
                --LL;
            int PRR = RR * U[i];
            if (PRR + U[i] <= R)
                ++RR;
            else if (PRR > R)
                --RR;
            if (LL < RR)
                Z += ((__int128)(RR - LL) * (LL + RR + 1) >> 1) * HU[i];
        }
        printf("%lld\n", (int)(Z % M));
    }
    return 0;
}
```
