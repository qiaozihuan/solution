相信做这道题的一定做过了子集卷积的模板。

考虑子集卷积的过程，本质上是或卷积，但是为了保证两个集合不交的条件，我们加了一维表示集合中的元素个数。

写成式子，不妨设子集卷积的两个参与运算的集合幂级数为 $f,g$，设结果为 $h$，则有：

$$
h_{i,S}=\sum_{j=0}^i\sum_{T\subset S}f_{j,T}g_{i-j,S-T}
$$

在知道了 $f,h$ 的情况下我们要求 $g$，考虑用 $[0,2^n-1]$ 表示每一个集合，考虑一个一个求 $g$。假设枚举到 $g_S$（此处就把 $S$ 变成对应的数），且 $g_0,g_1,\ldots,g_{S-1}$ 已经求出来了，考虑 $h_S$ 的表达式，不难发现变成了关于 $g_S$ 的一元一次方程。

所以考虑用类似的递推的思路求 $g$。显然不能暴力枚举，考虑还是利用 FMT 的方法。

在子集卷积的时候，我们把 $f_{i}$ 和 $g_{i}$ 当做单独的集合幂级数，对其 FMT 后得到 ${\hat{f_i}}$，$\hat {g_i}$。则有:
$$
\hat{h_{i,S}}=\sum_{j=0}^i\hat {f_{j,S}}\hat{g_{i-j,S}}
$$
由于我们是递推的方式求解，显然只需要知道 $[0,i-1]$ 的 $\hat {g_{j,S}}$ 就可以推出来 $\hat {g_{i,S}}$.
。

所以考虑枚举第一维，每次可以用 $O(n2^n)$ 的时间算出来 $\hat{g_{i,S}}$，然后 IFMT 回去，把前面的系数除掉之后 FMT 回来即可。

然后发现最后一个点可能会被卡常，这时候就需要一个常用的思路。

由于 FMT 的本质是高维前缀和，所以实际上 FMT 之后的每个数是之前的每个数的线性组合，所以乘上系数可以直接在 FMT 之后的数组上做，最后再 IFMT。

时间复杂度和子集卷积相同，为 $O(n^22^n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int mod=998244353;
int n;
int f[25][1<<20],g[25][1<<20];
int pct[1<<20];
int ksm(int a,int b)
{
    int k=1;
    while(b)
    {
        if(b&1) k=1ll*k*a%mod;
        a=1ll*a*a%mod;
        b/=2;
    }
    return k;
}
void FMT(int *a,int tp)
{
    for(int i=0;i<n;i++)
    {
        for(int s=0;s<(1<<n);s++)
        {
            if(s&(1<<i)) continue;
            a[s|(1<<i)]=(a[s|(1<<i)]+mod+1ll*tp*a[s])%mod;
        }
    }
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    n=read();
    f[0][0]=read();
    for(int i=1;i<(1<<n);i++) f[pct[i]=pct[i-(i&(-i))]+1][i]=read();
    for(int i=0;i<=n;i++) FMT(f[i],1);
    g[0][0]=ksm(f[0][0],mod-2);
    FMT(g[0],1);
    int tmp=mod-g[0][0];
    for(int i=1;i<=n;i++)
    {
        for(int j=0;j<i;j++)
        {
            for(int s=0;s<(1<<n);s++) g[i][s]=(g[i][s]+1ll*g[j][s]*f[i-j][s])%mod;
        }
        for(int s=0;s<(1<<n);s++) g[i][s]=1ll*g[i][s]*tmp%mod;
	}
    for(int i=0;i<=n;i++) FMT(g[i],-1);
    for(int i=0;i<(1<<n);i++) cout<<g[pct[i]][i]<<' ';
}

```
