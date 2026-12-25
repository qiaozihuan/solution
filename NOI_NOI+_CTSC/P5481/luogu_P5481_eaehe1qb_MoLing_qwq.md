简单 MO 一试组合计数。

每行填 $m$ 个值域 $[1,k]$ 的单调不减的数。设这 $m$ 个数为 $f_{1\dots m}$，并令 $f_0=1$，$f_{m+1}=k$。

令 $g_i=f_{i+1}-f_{i}\ge 0$，则一组 $g_i$ 与 $f_i$ 一一对应，且

$$
\sum_{i=0}^m g_i=\sum_{i=0}^m(f_{i+1}-f_i)=f_{m+1}-f_0=k-1
$$

这是，将 $k-1$ 拆分成 $m+1$ 个自然数之和，求方案数。

简单的插板法可知，方案数为

$$
\binom{m+k-1}{m}
$$

现在要填 $n$ 行且任意两行不相同，则方案数为

$$
\binom{m+k-1}{m}^{\underline n}
$$

其中 $x^{\underline n}=\prod_{i=0}^{n-1}(x-i)$ 为下降幂。

欲求此式模 $p$ 的值，只需求 $\binom{m+k-1}{m}$ 模 $p$ 的值。可惜 $p$ 不一定是质数。

考虑

$$
\binom{m+k-1}{m}=\frac{(m+k-1)^{\underline m}}{m!}
$$

$m!$ 中所有质因子均不超过 $m$。将分子中不超过 $m$ 的质因子的部分提取并约分，剩余部分再乘上去即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 100009
ll n,m,k,p,a[N],cnt[N],x,y;
bool isp[N];
int main(){
    cin>>n>>m>>k>>p;
    for(int i=2;i<=m;++i)isp[i]=1;
    for(int i=2;i<=m;++i)if(isp[i])for(int j=i+i;j<=m;j+=i)isp[j]=0;
    for(int i=0;i<m;++i)a[i]=k+i;
    for(int i=1;i<=m;++i)if(isp[i])for(int j=i-1-(k-1)%i;j<m;j+=i)
        while(a[j]%i==0)a[j]/=i,++cnt[i];
    for(int i=1;i<=m;++i)if(isp[i])for(int j=m/i;j;j/=i)cnt[i]-=j;
    x=1;
    for(int i=1;i<=m;++i)if(isp[i])for(int j=1;j<=cnt[i];++j)x=x*i%p;
    for(int i=0;i<m;++i)x=x*a[i]%p;
    y=1;
    for(int i=0;i<n;++i)y=y*(x+p-i)%p;
    printf("%lld\n",y);
    return 0;
}
```
