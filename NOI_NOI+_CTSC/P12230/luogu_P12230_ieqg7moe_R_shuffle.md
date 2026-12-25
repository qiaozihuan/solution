根据伟大的 Purslane，我们可以知道集合幂级数的 $\exp$ 实际上让我们干的事情。设 $g=\exp(f)$，有：
$$
g_S=\sum_{S_1\cup S_2\cup\ldots\cup S_k,|S_1|+|S_2|+\ldots+|S_k|=|S|}\prod_{i=1}^kf_{S_i}
$$
考虑用类似多项式的方式把这个式子重写一下，可以得到：
$$
g=\sum_{i=0}^{+\infin}\frac{f^i}{i!}
$$
不难得到这里应定义集合幂级数的乘法为子集卷积。集合幂级数的加法在 vfk 的国家集训队论文里定义，即经典的按位相加。

考虑按照子集卷积的方式重写 $f,g$ 两个集合幂级数，定义 $F_i=\sum\limits_{S}[|S|=i][x^S]f_S$，同理定义 $G_i$。

枚举 $i$，有：
$$
G_i=\sum_{j=0}^{+\infin}\frac1{j!}\sum_{x1+x2+\ldots+x_k=i}\prod_{l=1}^kF_{x_l}
$$
考虑把两个集合幂级数都 FMT 之后考虑，固定 $S$ 之后就是把 $\hat F_{*,S}$ 的形式幂级数的 $\exp$。直接用平方递推多项式 $\exp$ 可以做到 $O(2^nn^2)$。实际上这里写一个 NTT 没什么意义，显然复杂度瓶颈可以不在过程上。

同理推一下逆和 $\ln$，可以发现把此处的多项式 $\exp$ 换成对应的运算即可。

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
int n,inv[25];
int f[25][1<<20],g[25][1<<20];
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
    inv[0]=inv[1]=1;
    for(int i=2;i<=n;i++) inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
    for(int i=0;i<(1<<n);i++) f[__builtin_popcount(i)][i]=read();
    for(int i=0;i<=n;i++) FMT(f[i],1);
    for(int s=0;s<(1<<n);s++)
    {
        g[0][s]=1;
        for(int i=1;i<=n;i++)
        {
            for(int j=1;j<=i;j++) g[i][s]=(g[i][s]+1ll*f[j][s]*g[i-j][s]%mod*j)%mod;
            g[i][s]=1ll*g[i][s]*inv[i]%mod;
        }
    }
    for(int i=0;i<=n;i++) FMT(g[i],-1);
    for(int i=0;i<(1<<n);i++) cout<<g[__builtin_popcount(i)][i]<<' ';
}
```
