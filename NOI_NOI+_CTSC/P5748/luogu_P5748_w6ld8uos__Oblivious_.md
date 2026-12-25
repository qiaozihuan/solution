有趣的推法。

首先我们知道斯特林数通项公式：

$$
\left\{n\atop m\right\}
=\sum_{i= 0}^m\frac{(-1)^{m-i}i^{n}}{i!(m-i)!}\\
$$

特别地，这个通项公式同样适用于 $m>n$ 的情况。

因此，我们有如下推导：

$$\begin{aligned}
B_n&=\sum\limits_{m\ge 1}\left\{n\atop m\right\}\\
&=\sum\limits_{m\ge 1}\sum_{i= 0}^m\frac{(-1)^{m-i}i^{n}}{i!(m-i)!}\\
&=\sum_{i=0}^n\frac{i^{n}}{i!}\sum\limits_{m=i}^{n}\frac{(-1)^{m-i}}{(m-i)!}\\
&=\sum_{i=0}^n\frac{i^{n}}{i!}\sum\limits_{j=0}^{n-i}\frac{(-1)^{j}}{j!}\\
\end{aligned}$$


由于 $i^n$ 是积性函数所以我们容易用线性筛筛出在素数处的值。于是做完了。时间复杂度 $O(Tn)$。

代码：
```cpp
#include "bits/stdc++.h"
using namespace std;
using ll=long long;
const int maxn=1e5+5,P=998244353;
inline ll fp(ll a,int k) {
    ll r=1;
    for(;k;k>>=1,a=a*a%P) if(k&1) r=r*a%P;
    return r;
}
ll f[maxn],inv[maxn],sum[maxn];
int pw[maxn],mn[maxn],cnt;
inline void prep(int n) {
    f[1]=1; inv[0]=inv[1]=1;
    for(int i=2;i<=n;++i) {
        if(!mn[i]) pw[++cnt]=i,mn[i]=i;
        for(int j=1;j<=cnt&&pw[j]*i<=n;++j) {
            mn[i*pw[j]]=pw[j];
            if(i%pw[j]==0) break;
        }
    }
    for(int i=2;i<=n;++i) inv[i]=inv[P%i]*(P-P/i)%P;
    for(int i=2;i<=n;++i) inv[i]=inv[i-1]*inv[i]%P;
    sum[0]=1;
    for(int i=1;i<=n;++i) sum[i]=((i&1?P-inv[i]:inv[i])+sum[i-1])%P;
}
inline void sol() {
    int n; cin>>n;
    for(int i=1;i<=cnt&&pw[i]<=n;++i) f[pw[i]]=fp(pw[i],n);
    for(int i=3;i<=n;++i) f[i]=f[i/mn[i]]*f[mn[i]]%P;
    ll ans=0;
    for(int i=0;i<=n;++i) ans=(ans+f[i]*sum[n-i]%P*inv[i])%P;
    cout<<ans<<'\n';
}
int main() {
    ios::sync_with_stdio(0);
    prep(maxn-5);
    int T; cin>>T; while(T--) sol();
}
```
