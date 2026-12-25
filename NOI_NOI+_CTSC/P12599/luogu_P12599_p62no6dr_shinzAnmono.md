考虑 $\mu(ij)$ 在 $\gcd(i,j)\neq 1$ 时为 $0$，即原式可变形为：

$$
\begin{aligned}
&\sum_{i=1}^n\sum_{j=1}^nij\mu(i)\mu(j)\epsilon(\gcd(i,j))\\
=&\sum_{i=1}^n\sum_{j=1}^nij\mu(i)\mu(j)\sum_{d\mid\gcd(i,j)}\mu(d)\\
=&\sum_{d=1}^n \mu(d)\left(\sum_{k=1}^{\left\lfloor\frac{n}{d}\right\rfloor}\mu(kd)kd\right)^2
\end{aligned}
$$

记 $f(n,k)=\displaystyle\sum_{i=1}^n\mu(ik)ik$，则答案式为 $\displaystyle \sum_{d=1}^n\mu(d)f^2\left(\left\lfloor\frac{n}{d}\right\rfloor,d\right)$。而所有有用的 $f$ 只有 $O(n\log n)$ 个，可以预处理解决问题，此时可以做到 $O(Tn)$。这个式子可以整除分块（预处理 $\mu$ 前缀和和 $f(N,k)$ 的前缀和），故可以做到 $O(T\sqrt {n})$。

```cpp
#include<iostream>
#include<algorithm>
using ll=long long;
const int sz=1e6+10;
const int mod=998244353;
int mu[sz],sum[sz];
bool vis[sz];
std::basic_string<int>prime;
void get(int N){
  mu[1]=1;
  for(int i=2;i<=N;i++){
    if(!vis[i])prime+=i,mu[i]=-1;
    for(int j=0;j<prime.size()&&i*prime[j]<=N;j++){
      vis[i*prime[j]]=true;
      if(i%prime[j]==0){
        mu[i*prime[j]]=0;
        break;
      }
      mu[i*prime[j]]=-mu[i];
    }
  }
  for(int i=1;i<=N;i++)sum[i]=sum[i-1]+mu[i];
}
ll b[sz<<6],*ptr=b,*f[sz],*g[sz];
int main(){
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);
  int t;
  std::cin>>t;
  int V=1e6;
  get(V);
  f[0]=ptr,ptr=b+V+1;
  for(int i=1;i<=V;i++){
    f[i]=ptr++;
    for(int j=1;j<=V/i;j++)f[i][j]=(f[i-1][j]+mu[i*j]*i*j)%mod,ptr++;
  }
  for(int i=1;i<=V;i++){
    g[i]=ptr++;
    for(int j=1;j<=V/i;j++)g[i][j]=(g[i][j-1]+f[i][j]*f[i][j]*mu[j])%mod,ptr++;
  }
  while(t--){
    int n;
    std::cin>>n;
    ll ans=0;
    for(int l=1,r;l<=n;l=r+1)
      r=n/(n/l),ans=(ans+g[n/l][r]-g[n/l][l-1])%mod;
    std::cout<<(ans+mod)%mod<<"\n";
  }
  return 0;
}
```

Bonus：可以做到 $O(T+n\log n)$。

考虑答案的式子，对于每一个 $d$，其 $f^2\left(\left\lfloor\frac{n}{d}\right\rfloor,d\right)$ 的值只会在 $\left\lfloor\frac{n}{d}\right\rfloor$ 个位置改变，其总数为 $O(n\log n)$ 个，对这 $O(n\log n)$ 个改变的位置进行维护即可预处理出所有的答案。

```cpp
#include<iostream>
#include<algorithm>
using ll=long long;
const int sz=1e6+10;
const int mod=998244353;
int mu[sz],sum[sz];
bool vis[sz];
std::basic_string<int>prime;
void get(int N){
  mu[1]=1;
  for(int i=2;i<=N;i++){
    if(!vis[i])prime+=i,mu[i]=-1;
    for(int j=0;j<prime.size()&&i*prime[j]<=N;j++){
      vis[i*prime[j]]=true;
      if(i%prime[j]==0){
        mu[i*prime[j]]=0;
        break;
      }
      mu[i*prime[j]]=-mu[i];
    }
  }
  for(int i=1;i<=N;i++)sum[i]=sum[i-1]+mu[i];
}
ll res[sz];
int main(){
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);
  int t;
  std::cin>>t;
  int V=1e6;
  get(V);
  for(int i=1;i<=V;i++){
    ll sum=0;
    for(int j=i;j<=V;j+=i){
      sum+=mu[j]*j,res[j]=(res[j]+sum*sum*mu[i])%mod;
      if(j+i<=V)res[j+i]=(res[j+i]-sum*sum*mu[i])%mod;
    }
  }
  for(int i=1;i<=V;i++)res[i]=(res[i]+res[i-1])%mod;
  while(t--){
    int n;
    std::cin>>n;
    std::cout<<(res[n]+mod)%mod<<"\n";
  }
  return 0;
}
```
