空间被卡了，没法线性筛。考虑直接搜每个数的质因数分解，同时维护这个 $g$，有 $g(xp^k)=g(x)^{k+1}g(p^k)^{d(x)}$，其中 $d(x)$ 为 $x$ 的因数个数。

现在瓶颈是这 $n$ 次快速幂。考虑只对 $\leq\sqrt n$ 的质因数搜索，记忆化快速幂的结果。此部分不超过 $O(\frac{\sqrt n}{\log n}d(n)\log n)\leq O(n)$。最后恢复最大质因数 $>\sqrt n$ 的部分，此时只有 $g(xp)=g(x)^2g(p)^{d(x)}$。枚举 $p>\sqrt n$，则 $x\leq\sqrt n$，此时 $d(x)$ 不超过 $60$，可以直接算出来，里面的 $g(xp)$ 变为 $O(1)$。

现在简单分析一下 $g(p)^{d(x)}$ 的复杂度是 $\sum_{\sqrt n\leq p\leq n}\operatorname{maxd}(\frac np)$。事实上我们有 $\operatorname{maxd}(n)=n^{o(1)}$，则 

$$\begin{aligned}&\sum_{\sqrt n\leq p\leq n}\operatorname{maxd}(\frac np)\\&\sim\sum_{i=1}^{\sqrt n}\operatorname{maxd}(i)\left(\pi(\frac ni)-\pi(\frac n{i+1})\right)\\&\sim\sum_{i=1}^{\sqrt n}\operatorname{maxd}(i)\frac n{i^2\log n}\\&=\Theta\left(\frac n{\log n}\right)\end{aligned}$$

因此总复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=1000000007;
int n,bn,prime[3001139],cnt,gpd[913][26][341],tg[7076],td[7076],maxd[7076],pre[65],ans;
bitset<50000005>vis;
template<typename T>T qpow(T a,T b,T n,T ans=1){
  for(a%=n;b;b>>=1)b&1&&(ans=1ll*ans*a%n),a=1ll*a*a%n;
  return ans;
}
int prime_init(int n,int cnt=0){
  vis.set(),vis[0]=vis[1]=0;
  for(int i=2;i<=n;i++){
    if(vis[i])prime[++cnt]=i;
    for(int j=1,v,p;i*prime[j]<=n;j++){
      p=prime[j],v=i*p,vis[v]=0;
      if(i%p==0)break;
    }
  }
  return cnt;
}
void dfs(int dep,int now,int g,int d){
  ans^=g;
  if(now<=bn)tg[now]=1ll*g*g%mod,td[now]=d;
  for(int i=dep;i<=cnt&&prime[i]<=bn&&1ll*prime[i]*now<=n;i++){
    int p=prime[i];
    for(int j=1,nxt=now*p,pk=p,gk=1ll*g*g%mod,gp=(1ll*p*p+1)%mod;;j++,nxt*=p,pk*=p,gk=1ll*gk*g%mod,gp=1ll*gp*(1ll*pk*pk%mod+j)%mod){
      if(!gpd[i][j][d])gpd[i][j][d]=qpow(gp,d,mod);
      dfs(i+1,nxt,1ll*gk*gpd[i][j][d]%mod,d*(j+1));
      if(1ll*nxt*p>n)break;
    }
  }
}
int main(){
  pre[0]=1,cin>>n,bn=sqrt(n),cnt=prime_init(n),dfs(1,1,1,1);
  for(int i=1;i<=bn;i++)maxd[i]=max(maxd[i-1],td[i]);
  for(int p=bn+1;p<=n;p++){
    if(!vis[p])continue;
    int gp=(1ll*p*p+1)%mod,d=maxd[n/p];
    for(int i=1;i<=d;i++)pre[i]=1ll*pre[i-1]*gp%mod;
    for(int i=1;i*p<=n;i++)ans^=1ll*tg[i]*pre[td[i]]%mod;
  }
  return cout<<ans<<'\n',0;
}
```
