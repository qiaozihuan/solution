$O(n)$ 线性做法。

dp 总是需要刻画 $x$ 两侧数的状态，这至少需要 $O(n^2)$ 的时间。考虑从计算 `HILO` 贡献的角度入手。

考虑**数对（而非位置）** $(j,k)$ 的贡献$\,(j >x,k \le x)$，设在 $j$ 之前存在的 $\le x$ 的最大数为 $i$（显然 $i$ 要小于 $k$），则其他数的放置情况大致如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/p3zalycv.png)

注意到其他数的放置是与 $k$ 无关的，因此我们直接枚举 $i,j$，贡献就是 $A(n,n-j+\max(i-1,0))\times (x-i)\times (j-i-2)!$ 。

第一项是扣掉 $[1,i)\cup(j,n]$ 的方案，第二项是枚举 $k$ 的方案，第三项是在 $k$ 后方任意放 $(i,j)/\{k\}$ 的方案。

先把 $i=0$ 的情况特殊处理掉去除 $\max$，那么原式变为

$$\sum\limits_{1\le i <x}\sum\limits_{x<j \le n}(x-i)\frac{n!}{(j-i+1)!}(i-j-2)!$$

整理得

$$\sum\limits_{1\le i <x}(x-i)\sum\limits_{x<j \le n}n!\frac{1}{(j-i+1)(j-i)(j-i-1)}$$

设 $g=j-i:$

$$\sum\limits_{g}n!\frac{1}{(g+1)g(g-1)}\sum\limits_{i}x-i$$

容易发现后一个 $\sum$ 中 $(x-i)$ 的取值是连续的，可以直接算出来。

于是整个式子便可以线性求了。

```cpp
#include<bits/stdc++.h>
#define il inline
using namespace std;
const int mod=1e9+7;
const int maxn=1000010;
il int fpow(int n,int m,int x=1){
    for(;m;m>>=1,n=1ll*n*n%mod)
        if(m&1) x=1ll*x*n%mod;
    return x;
}
int n,x;
int fac[maxn],ifac[maxn];
il int C(int n,int m){return 1ll*fac[n]*ifac[m]%mod*ifac[n-m]%mod;}
il int A(int n,int m){return 1ll*fac[n]*ifac[n-m]%mod;}
int S(int l,int r){
    return 1ll*(r-l+1)*(l+r)/2%mod;
}
int main(){
    scanf("%d%d",&n,&x);
    fac[0]=ifac[0]=1;
    for(int i=1;i<=n;i++) fac[i]=1ll*fac[i-1]*i%mod;
    for(int i=1;i<=n;i++) ifac[i]=fpow(fac[i],mod-2);
    int ans=0;
    for(int j=x+1;j<=n;j++)
        ans=(ans+1ll*x*fac[j-2]%mod*A(n,n-j))%mod;
    for(int g=2,tmp,l,r;g<n;g++){
        tmp=fpow(1ll*(g-1)*g%mod*(g+1)%mod,mod-2);
        r=x-max(x-g+1,1),l=x-min(n-g,x-1);
        tmp=1ll*tmp*fac[n]%mod*S(l,r)%mod;
        (ans+=tmp)%=mod;
    }
    printf("%d\n",ans);
    return 0;
}
```
