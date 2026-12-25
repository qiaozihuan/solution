人类智慧…………

首先可以发现最优解一定不会将 y 乘 2。

然后容易想到分类讨论~~一点也不容易~~。

设变化过程中一共将 $x$ 乘了 $k$ 次 2。

有三种情况：

1. 存在 $k$ 使得 $2^k \times x=y$, 直接输出 $k$ 即可。

2. $2^k \times x > y$ 需要将 $y$ 加上 $2^k \times x-y$ 次，显然此时 $k$ 越小越好。

3. $2^k \times x < y$ 需要将 $x$ 加上 $y - 2^k \times x$。

显然前两种情况是好处理的，最难的是第三种情况。**注意，在第三种情况中，答案并不是 $k + y - 2^k \times x$**。因为可以在过程中将 $x$ 加一，所以要补上 $y - 2^k \times x$ 的最小代价其实是 $\lfloor \frac{y - 2^k \times x}{2^k} \rfloor + popcount((y - 2^k \times x) \mod 2^k$ 其中 popcount 表示一个数的二进制表示中一的个数。

**但是，如果你这么写样例都过不了**。原因是如果在加一的时候给 $x$ 多加了 $a$ 的话，代价会变成 $a + \lfloor \frac{y - 2^k \times x + a}{2^k} \rfloor + popcount((y - 2^k \times x + a) \mod 2^k)$ 由于 popcount 可能会变小，所以无法判断原来的是否一定比新的代价小，所以需要枚举 $a$ 并取 $\min$。不难发现如果 $a > \log 10^{18}$，则一定不会成为最优解，因为 $popcount$ 最多只会减少 $\log 10^{18}$ 如果 $a > \log10^{18}$ 则 $popcount$ 的减少一定无法抵消加 $a$ 产生的多余代价。

因此，可以枚举每个 $[0,64]$ 中的数，然后对这些数作为 $a$ 时的代价取 $\min$ 作为答案，时间复杂度 $O(T \times \log^2 {10^{18}}) \approx O(T*64^2)$，可以获得 84 分。

然后思考 $popcount$ 的性质，显然要使一个数加上另一个数的 $popcount$ 最小，则应该每次加上原数的 $lowbit$。用这种思路考虑上面的式子，结合 $a \le \log {10^{18}}$ 这一限制，不难发现加 $a$ 最多只能影响 $y - 2^k \times x$ 最低的六位。

于是可以继续分类讨论。

1. 加 $a$ 后将 $y - 2^k \times x$ 后六位全部变为 $0$，此时代价为 $k+popcount((x \lor 63)+1)+(x \lor 63)+1-x$。

2. 不将后六位全部变为 $0$，与上面得出的 $a \le \log {10^{18}}$ 同理可知，加的数一定小于 6, 可以对每个 64 以内的数在 0\~6 中枚举加上的数，然后直接打表记录每个数最多能使代价减少多少。

这样做复杂度是 $O(T*\log{10^{18}})$ 的，可以获得 96 分。但是实测 \_\_builtin\_popcountll 复杂度小于 $\log$，可以通过，打表计算 popcount 反而更慢，最后一组数据会 T。

代码

```cpp
#include <bits/stdc++.h>

#define ll long long

using namespace std;

int p[80],maxn[80];

void init(int c,int t)
{
    for(int i=1;i<=79;i++) p[i]=__builtin_popcount(i);
    for(int i=0;i<64;i++)
        for(int j=0;j<=6;j++)
            maxn[i]=max(maxn[i],p[i]-p[i+j]-j);
}

int solve(ll x)
{
    if(!x) return 0;
    return min(__builtin_popcountll((x|63)+1)+((x|63)+1)-x,1LL*__builtin_popcountll(x)-maxn[x&63]);
}

ll binary(ll x,ll y)
{
    int k=log2(y)-log2(x);
    x<<=k;
    if(x>y) 
    {
        x/=2;
        k--;
    }
    return k+min(x*2-y+1,((y-x)>>k)+solve((y-x)&((1LL<<k)-1)));
}
```
