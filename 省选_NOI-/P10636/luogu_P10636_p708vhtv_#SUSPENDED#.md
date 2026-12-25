[题目传送门](https://www.luogu.com.cn/problem/P10636)。

规定 $n\le m$。

考虑分别计算横着三点共线的，竖着三点共线的，和斜着三点共线的，容易发现，向右下的直线只需对称一下即可得到向左下的直线，于是我们只需计算向右下直线中有多少个三点共线。

横着三点共线的方案是 $n\binom{m}{3}$，竖着三点共线的方案是 $m\binom{n}{3}$。

对于斜着的三点共线，考虑枚举线段的两个端点，假设线段经过的整点有 $h$ 个，那么这条线段的贡献是 $h-2$，对于两个端点 $(x_1,y_1),(x_2,y_2)$，令 $a=|x_1-x_2|+1,b=|y_1-y_2|+1$，那么线段经过的整点数量为 $\gcd(a,b)+1$，贡献就是 $\gcd(a,b)-1$，也就是说，我们只需关心两个端点横纵坐标差，我们可以轻松写出答案式子：

$$\sum_{i=1}^{n-1} \sum_{j=1}^{m-1}(n-i)(m-j)(\gcd(i,j)-1)$$

考虑欧拉反演。

$$
\begin{aligned}
\sum_{i=1}^{n-1}\sum_{j=1}^{m-1}(n-i)(m-j)\sum_{d\mid \gcd(i,j)}\varphi(d)-\sum_{i=1}^{n-1}\sum_{j=1}^{m-1}(n-i)(m-j)
\end{aligned}
$$

后面的式子是 $\left(\dfrac{n(n-1)}{2}\right)\left(\dfrac{m(m-1)}{2}\right)$，前面的式子继续反演：

$$\sum_{d=1}^{n-1}\varphi(d)\sum_{i=1}^{(n-1)/d}\sum_{j=1}^{(m-1)/d}(n-id)(m-jd)$$

继续反演可以做到 $O(\sqrt n)$，但是 $O(n\ln n)$ 已经足够了。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Mod=1e9+7,Maxn=1e5+7,N=1e5;
ll n,m;
ll ans;
int phi[Maxn];

inline ll binom(ll x){
    return x*(x-1)*(x-2)/6%Mod;
}

int main(){
    scanf("%lld%lld",&n,&m);
    if(n>m) swap(n,m);
    ans=(n*binom(m)+m*binom(n))%Mod;

    for(int i=1;i<=n;i++){
        phi[i]+=i;
        for(int j=i+i;j<=n;j+=i) phi[j]-=phi[i];
    }

    ll res=-(n*(n-1)/2)%Mod*(m*(m-1)/2)%Mod;
    for(int d=1;d<n;d++){
        ll res1=0,res2=0;
        for(int i=1;i<=(n-1)/d;i++) res1+=(n-i*d),res1%=Mod;
        for(int i=1;i<=(m-1)/d;i++) res2+=(m-i*d),res2%=Mod;
        res=(res+1ll*phi[d]*res1%Mod*res2%Mod)%Mod;
    }
    ans=(ans+res*2)%Mod;
    
    printf("%lld",ans);
    return 0;
}
```
