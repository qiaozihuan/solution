$$\begin{aligned}\sum_{i=1}^n\sum_{j=1}^n\gcd(i,j)^{i+j}&=\sum_{d=1}^n\sum_{i=1}^n\sum_{j=1}^nd^{i+j}[\gcd(i,j)=d]\\&=\sum_{d=1}^n\sum_{i=1}^{\lfloor\frac n d\rfloor}\sum_{j=1}^{\lfloor\frac n d\rfloor}d^{d(i+j)}[\gcd(i,j)=1]\\&=\sum_{d=1}^n\sum_{i=1}^{\lfloor\frac n d\rfloor}\sum_{j=1}^{\lfloor\frac n d\rfloor}d^{d(i+j)}\sum_{p\mid i,p\mid j}\mu(p)\\&=\sum_{d=1}^n\sum_{p=1}^{\lfloor\frac n d\rfloor}\mu(p)\sum_{p\mid i}\sum_{p\mid j}d^{di}d^{dj}\\&=\sum_{d=1}^n\sum_{p=1}^{\lfloor\frac n d\rfloor}\mu(p)\sum_{i=1}^{\lfloor\frac n{dp}\rfloor}\sum_{j=1}^{\lfloor\frac n{dp}\rfloor}d^{dpi}d^{dpj}\text{(枚举 $\frac i p,\frac j p$)}\\&=\sum_{d=1}^n\sum_{p=1}^{\lfloor\frac n d\rfloor}\mu(p)\left(\sum_{i=1}^{\lfloor\frac n{dp}\rfloor}\left(d^{dp}\right)^i\right)^2\end{aligned}$$

外层的两个求和号的复杂度是调和级数 $O(n\log n)$。

$\sum_{i=1}^{\lfloor\frac n{dp}\rfloor}\left(d^{dp}\right)^i$ 是一个等比数列求和，首项和公比 $d^{dp}$，项数 $\lfloor\frac n{dp}\rfloor$。

如果用求和公式需要算一个逆元，复杂度 $O(n\log n\log p)$。考虑分治，设首项为 $q$（这个在外层可以维护出来），前 $n$ 项和为 $S_n$，则 $S_n=S_{\lfloor\frac n 2\rfloor}(q^{\frac n 2}+1)+q^n[2\nmid n]$。其中求 $q^n$ 可以和 $S_n$ 一起递归。

复杂度看似是 $O(n\log^2n)$ 的，但我们可以再分析一下。有一个经典形式：令 $T(n)=\sum_{i=1}^n\log\frac ni$，则有

$$\begin{aligned}T(2n)&=\sum_{i=1}^n\log\frac{2n}i+\sum_{i=n+1}^{2n}\log\frac{2n}i\\&\leq 2n\ln2+T(n)\\&=O(n)+T(n)\\&=O(n)\\\sum_{ij\leq n}\log\frac n{ij}&\sim\sum_{i=1}^n\frac ni\\&=O(n\log n)\end{aligned}$$

因此是 $O(n\log n)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,mod,prime[114160],mu[1500005],ans;
bool vis[1500005];
struct qmod{
  unsigned long long b,m;
  qmod(unsigned long long mod){
    b=mod,m=(unsigned long long)(((unsigned __int128)1<<64)/b);
  }
  unsigned long long operator()(unsigned long long a){
    unsigned long long q=(unsigned long long)(((unsigned __int128)m*a)>>64),r=a-q*b;
    return r>=b?r-b:r;
  }
}R(2);
template<typename T>T qpow(T a,T b,T ans=1){
  for(a=R(a);b;b>>=1)b&1&&(ans=R(1ll*ans*a)),a=R(1ll*a*a);
  return ans;
}
int mu_init(int n,int prime[],int mu[],bool vis[],int cnt=0){
  mu[1]=1;
  for(int i=2;i<=n;i++)vis[i]=1;
  for(int i=2;i<=n;i++){
    if(vis[i])prime[++cnt]=i,mu[i]=-1;
    for(int j=1,v,p;i*prime[j]<=n;j++){
      p=prime[j],v=i*p,vis[v]=0;
      if(i%p==0){
        mu[v]=0;
        break;
      }
      else mu[v]=-mu[i];
    }
  }
  return cnt;
}
int Sn(int q,int n,int ans=0){
  for(int qn=1,s=q;n;n>>=1){
    if(n&1)ans=R(ans+1ll*qn*s),qn=R(1ll*qn*q);
    s=R(s*(q+1ll)),q=R(1ll*q*q);
  }
  return ans;
}
int main(){
  mu_init(1500000,prime,mu,vis),cin>>t;
  while(t--){
    cin>>n>>mod,R=qmod(mod);
    for(int i=1;i<=n;i++){
      for(int j=1,p=qpow(i,i),q=p;i*j<=n;j++,q=R(1ll*q*p)){
        if(!mu[j])continue;
        int sum=Sn(q,n/i/j);
        ans=R(ans+1ll*(mu[j]==1?sum:mod-sum)*sum);
      }
    }
    cout<<ans<<'\n',ans=0;
  }
  return 0;
}
```

下面的做法由 AI 提出。

然而，还可以做的更精细。化为 $\sum_{T=1}^n\sum_{d\mid T}\mu(d)\left(\sum_{i=1}^{\lfloor\frac nT\rfloor}(\frac nd)^{iT}\right)^2$。考虑当 $\frac nT$ 很小时，暴力把平方展开为 $\sum_{T=1}^n\sum_{i=2}^{2\lfloor\frac nT\rfloor}\min(i-1,2\lfloor\frac nT\rfloor-i+1)\sum_{d\mid T}\mu(d)(\frac nd)^{iT}$。这么干的意图是变成了若干积性函数 $\mu\ast\operatorname{Id}^{iT}$ 的和，算一个是 $O(\omega(T))$ 而不是暴力的 $O(2^{\omega(T)})$。

设一个阈值 $B$，分析两部分：

$$\begin{aligned}T_1&=\sum_{i=1}^B2^{\omega(i)}\log\frac ni\\&\sim\sum_{j=1}^{\log B}(j+\log\frac nB)\sum_{\frac B{2^{j+1}}<i\leq\frac B{2^j}}2^{\omega(i)}\\&\leq\sum_{j=1}^{\log B}(j+\log\frac nB)\sum_{\frac B{2^{j+1}}<i\leq\frac B{2^j}}d(i)\\&\sim\sum_{j=1}^{\log B}(j+\log\frac nB)\frac{B\log B}{2^j}\\&=O(B\log B\log\frac nB)\\T_2&=\sum_{i=B+1}^n\omega(i)\frac ni\\&\sim\sum_{j=1}^{\log\frac nB}2^j\sum_{2^jB\leq i<2^{j+1}B}\omega(i)\\&\sim\sum_{j=1}^{\log\frac nB}\frac nLO(L\log\log L)(L=2^jB)\\&=O(n\log\log n\log\frac nB)\end{aligned}$$

取 $B=\frac n{\log n}$ 得最优复杂度 $O(n(\log\log n)^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,mod,prime[114160],cnt,mu[1500005],o[1500005],fpk[1500005][7],gpk[1500005][7],ans;
bool vis[1500005];
struct qmod{
  unsigned long long b,m;
  qmod(unsigned long long mod){
    b=mod,m=(unsigned long long)(((unsigned __int128)1<<64)/b);
  }
  unsigned long long operator()(unsigned long long a){
    unsigned long long q=(unsigned long long)(((unsigned __int128)m*a)>>64),r=a-q*b;
    return r>=b?r-b:r;
  }
}R(2);
template<typename T>T qpow(T a,T b,T ans=1){
  for(a=R(a);b;b>>=1)b&1&&(ans=R(1ll*ans*a)),a=R(1ll*a*a);
  return ans;
}
int prime_init(int n,int cnt=0){
  mu[1]=1;
  for(int i=2;i<=n;i++)vis[i]=1,o[i]=0;
  for(int i=2;i<=n;i++){
    if(vis[i]){
      prime[++cnt]=i,mu[i]=-1;
      int v1=qpow(i,i);
      for(int j=i,v=v1;j<=n;j+=i,v=R(1ll*v*v1)){
        int pk=1,g=1;
        for(int now=j/i;now%i==0;now/=i)pk*=i,g=R(1ll*g*v);
        fpk[j][o[j]]=R(1ll*g*v),gpk[j][o[j]++]=g;
      }
    }
    for(int j=1,v,p;i*prime[j]<=n;j++){
      p=prime[j],v=i*p,vis[v]=0;
      if(i%p==0){
        mu[v]=0;
        break;
      }
      else mu[v]=-mu[i];
    }
  }
  return cnt;
}
int Sn(int q,int n,int ans=0){
  for(int qn=1,s=q;n;n>>=1){
    if(n&1)ans=R(ans+1ll*qn*s),qn=R(1ll*qn*q);
    s=R(s*(q+1ll)),q=R(1ll*q*q);
  }
  return ans;
}
int main(){
  cin>>t;
  while(t--){
    cin>>n>>mod,R=qmod(mod),prime_init(n);
    int bn=n/__lg(n+1);
    for(int i=1;i<=bn;i++){
      for(int j=1,p=qpow(i,i),q=p;i*j<=bn;j++,q=R(1ll*q*p)){
        if(!mu[j])continue;
        int sum=Sn(q,n/i/j);
        ans=R(ans+1ll*(mu[j]==1?sum:mod-sum)*sum);
      }
    }
    for(int i=bn+1;i<=n;i++){
      int f[7],g[7];
      for(int j=0;j<o[i];j++)f[j]=fpk[i][j],g[j]=gpk[i][j];
      for(int j=2;j<=n/i*2;j++){
        int v=1;
        for(int k=0;k<o[i];k++)f[k]=R(1ll*f[k]*fpk[i][k]),g[k]=R(1ll*g[k]*gpk[i][k]),v=R(v*(1ll*f[k]-g[k]+mod));
        ans=R(ans+1ll*v*min(j-1,n/i*2-j+1));
      }
    }
    cout<<ans<<'\n',ans=0;
  }
  return 0;
}
```
