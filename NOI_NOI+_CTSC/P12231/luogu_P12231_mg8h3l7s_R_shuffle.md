服了，逆，$\ln$，$\exp$ 三题都被卡常。

-------------------------
由于集合幂级数本就是由形式幂级数引申来的，所以集合幂级数绕不开形式幂级数的操作。

虽然但是，我认为集合幂级数可以定义相当多的运算，然后方法类比逆，$\ln$，$\exp$ 即可。且这些运算大多都是有意义的。

所以实际上这种运算的方式也十分套路，先对原集合幂级数 $F$ 进行一些变换（如 FWT，FMT），再枚举集合 $S$，对 $F_{*,S}$ 这 $n+1$ 个数看做形式幂级数的系数，进行运算，再套回去得到 $\hat G$，对 $G$ 做前面变换的反演即可。这是由集合幂级数定义这些运算的方式所带来的一个比较自然的结果，但是我不会从更加抽象的角度证明对于任意这样定义的运算都有这样的性质。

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
        static int F[25],G[25];
        for(int i=0;i<=n;i++) F[i]=f[i][s];
        G[0]=0;
        for(int i=1;i<=n;i++)
        {
            G[i]=0;
            for(int j=1;j<i;j++) G[i]=(G[i]+1ll*j*G[j]%mod*F[i-j])%mod;
            G[i]=(F[i]+mod-1ll*inv[i]*G[i])%mod;
        }
        for(int i=0;i<=n;i++) g[i][s]=G[i];
    }
    for(int i=0;i<=n;i++) FMT(g[i],-1);
    for(int i=0;i<(1<<n);i++) cout<<g[__builtin_popcount(i)][i]<<' ';
}
```
