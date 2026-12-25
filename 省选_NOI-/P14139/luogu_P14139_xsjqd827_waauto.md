### 转换

$$
\begin{aligned}
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \left\lfloor \sqrt{nx} \right\rfloor

&=\sum_{y=0}^{n-1} y \left( \left\lfloor \sqrt{n(y+1)} \right\rfloor - \left\lfloor \sqrt{ny} \right\rfloor \right) + \sum_{x=1}^{n}\left[n \mid x^2\right]+ \sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor\\

&= \sum_{y=0}^{n-1} y\left( \left\lfloor \sqrt{n(y+1)} \right\rfloor - \left\lfloor \sqrt{ny} \right\rfloor \right) + \left\lfloor \sqrt{n(y+1)} \right\rfloor  + \sum_{x=1}^{n}\left[n \mid x^2\right]\\

&= \sum_{y=0}^{n-1} - \left\lfloor \sqrt{ny} \right\rfloor \times y + \left\lfloor \sqrt{n(y+1)} \right\rfloor \times (y+1) + \sum_{x=1}^{n}\left[n \mid x^2\right]\\

&= n^2 + \sum_{x=1}^{n}\left[n \mid x^2\right]

\end{aligned}
$$

::::info[证明]
主要证明
$$\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor = \sum_{y=0}^{n-1} y\left( \left\lfloor \sqrt{n(y+1)} \right\rfloor - \left\lfloor \sqrt{ny} \right\rfloor\right) + \sum_{x=1}^{n}\left[n \mid x^2\right]$$

令函数 $f(x)$ 为 $1$ 当且仅当 $x$ 是完全平方数，否则为 $0$。

考虑按照 $\left\lfloor \frac{x^2}{n} \right\rfloor$ 的值分段，则

$$
\begin{aligned}
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor
&= \sum_{y=0}^{n} y \sum_{x=1}^{n} \left[ \left\lfloor \frac{x^2}{n} \right\rfloor=y\right]\\ 

&=\sum_{x=1}^{n} \left[ \left\lfloor \frac{x^2}{n} \right\rfloor=y \right] \\

&= \left\lfloor \sqrt{n(y+1)} \right\rfloor - \left\lfloor \sqrt{ny} \right\rfloor - f(n(y+1) )+f(ny)
\end{aligned}
$$

考虑 $- f(n(y+1) )+f(ny)$ 的意义，即为将所有 $ny$ 为平方数的情况的贡献加 $1$，即贡献加 $\sum\limits_{x=1}^{n}\left[n \mid x^2\right]$。于是将其移到后面计算。

由此可得 
$$\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor = \sum_{y=0}^{n-1} y\left( \left\lfloor \sqrt{n(y+1)} \right\rfloor - \left\lfloor \sqrt{ny} \right\rfloor\right) + \sum_{x=1}^{n}\left[n \mid x^2\right]$$
::::

### Subtask 1

直接模拟题意即可，复杂度 $O(Tn)$。

### Subtask 2

答案为 $n^2+1$。

### Subtask 3

考虑计算 $\sum\limits_{x=1}^{n}\left[n \mid x^2\right]$，其意义为 $n$ 的最大平方因子开根号，易证。

所以答案为 $n^2+n$。

### Subtask 4

设 $a=\sum\limits_{x=1}^{n}\left[n \mid x^2\right]$，此时有 $n=a^2 \times b$，考虑到 $\min(a,b) \le n^{\frac{1}{3}}$，直接枚举即可，复杂度 $O\left(Tn^{\frac{1}{3}}\right)$。

### Subtask 5

考虑还有一个更优的做法，就是只枚举质数干一遍分解 $a$ 或 $b$ 质因数的活，效果一样，复杂度 $O\left(\frac{Tn^{\frac{1}{3}}}{\ln{n}}\right)$，可以通过。

### 代码
```
#include<bits/stdc++.h>
using namespace std;
const long long mod=1e9+7;
const int N=1e6;
int prime[N+5],np[N+5],vist;
long long tt,n;
inline void init(){
    for(int i=2;i<=N;i++){
        if(!np[i]) prime[++vist]=i;
        for(int j=1;j<=vist&&i*prime[j]<=N;j++){
            np[i*prime[j]]=1;
            if(i%prime[j]==0) break;
        }
    }
    return;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>tt; init();
    for(int o=1;o<=tt;o++){
        cin>>n; long long ans,a=1,b=n,d,nf=n,ns=n;
        for(int i=1;i<=vist;i++){
            long long num=1ll*prime[i]*prime[i],cnt=0;
            while(nf%num==0) nf/=num,a*=prime[i];
            while(ns%prime[i]==0) ns/=prime[i],cnt^=1;
            if(cnt) b/=prime[i];
        }
        d=floor(sqrt(b)),ans=a;
        if(d*d==b) ans=max(ans,d);
        cout<<(ans+(n%mod)*(n%mod))%mod<<"\n";
    }
    return 0;
}
```
