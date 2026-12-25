# $\textup{Description}$

每次抽奖选择两种奖品中数量较少的类型（若数量相同则选择编号较小的），且排除任何奖品类型数量超过 $m$ 的组合。

求使用完所有抽奖券后，任何奖品类型数量不超过 $m$ 的合法方案数。

# $\textup{Solution}$

先考虑怎么计算总方案数，之后推广到不合法的方案数。

于是我们对再找出什么时候会出现不合法的情况进行考虑。

最后，我们需要把总组合数和不合法的组合数算出，相减即为答案。

考虑容斥计算。

插板法得出总方案数：
$$
sum1 = \sum_{ i=0 }^{ \min(\lfloor \frac{k}{m+1} \rfloor , n ) } (-1)^i \binom{n}{i} \binom{k - i \times (m+1) + n - 1}{n - 1}
$$

解释：

$\binom{n}{i}$ 选择 $i$ 个类型超过 $m$。  

$\binom{k - i(m+1) + n - 1}{n - 1}$ 剩余抽奖券的分配方式。

不合法方案数：

存在某个奖品类型为 $i_0$，为最大值 $r$。

+ 所有左边的（$i<i_0$）的 $a_i \le r-1$；
+ 所有右边的（$i>i_0$）的 $a_i \le r-2$； 

解释：

最后一次让 $a_{i_0}$ 增加到 $r$ 的那次抽奖，发生了什么？

第 $r$ 次获得 $i_0$ 类型时，必须是在某次抽奖中，从 $(i_0,j)$ 中选择了 $i_0$。

但是，此时所有比 $i_0$ 编号小的数量和它相同，所有比 $i_0$ 编号大的数量比它小，无法实现。  

因此，这种就是不合法的情况。

同样利用容斥，在没有放最后一张的时候，限制每一个 $a_i \le m-1$，然后在其中一个位置加一得到不合法的组合，公式如下：

$$
sum2=\sum_{i=0}^{\min(\lfloor \frac{(k-1)}{m} \rfloor,n)} (-1)^i \binom{n}{i} \binom{(k-1)-i \times m+n-1}{n-1}
$$

解释：其实就是总组合数的变形，换了限制条件。

$$
ans=sum1-sum2
$$


# $\textup{Code}$
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e6+5;
const int mod=998244353;
int fac[N],inv[N],ifac[N];
int C(int x,int y){
    return 1ll*fac[x]%mod*ifac[y]%mod*ifac[x-y]%mod;
}
void add(int &x,int y){
    x=(x+y)%mod;
    if(x<0)x+=mod;
}
signed main(){
    fac[0]=fac[1]=inv[0]=inv[1]=ifac[0]=ifac[1]=1;
    for(int i=2;i<N;i++){
        fac[i]=1ll*fac[i-1]*i%mod;
        inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
        ifac[i]=1ll*ifac[i-1]*inv[i]%mod;
    }
    int n,k,m;
    int sum1=0,sum2=0,ans;
    cin>>n>>k>>m;
    for(int i=0;i<=n;i++){
        if(k-i*(m+1)<0)break;
        ans=C(n,i)*C(k-i*(m+1)+n-1,n-1);
        if(i%2) add(sum1,mod-ans);
        else add(sum1,ans);
    }
    for(int i=0;i<=n;i++){
        if(((k-1)-i*m)<0)break;
        ans=C(n,i)*C((k-1)-i*m+n-1,n-1);
        if(i%2) add(sum2,mod-ans);
        else add(sum2,ans);
    }
    ans=(sum1-sum2+mod)%mod;
    cout<<ans;
    return 0;
}
```

完结，撒花~
