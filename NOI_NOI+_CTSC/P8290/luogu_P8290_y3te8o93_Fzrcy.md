> 简要题意：我们可以对树上的任意一条链上的点赋值，对于在链上的点 $i$，满足 $val_i\in [L_i,R_i]$，且 $\max\{val_i\}-\min\{val_i\}\le K$（$val_i$ 表示点 $i$ 的权值），求其赋值的方案数及其权值之和。

首先，求权值之和和求方案数的过程类似，所以这里只讨论如何求方案数。

设 $f_{L,R}$ 表示链上的点的权值要满足简要题意中的要求以外还要满足 $val_i\in [L,R]$ 的方案数，我们可以 $O(n)$ 的复杂度内计算 $f_{L,R}$。

可以发现 $f_{L,R}-f_{L+1,R}$ 表示使得 $\min\{val_i\}=L$ 的方案数，所以答案为 $\sum_{w}f_{w,w+K}-f_{w+1,w+K}$。

然而 $w$ 的范围很大，达到了 $10^9$ 级别，所以我们要尽量减少对 $w$ 的枚举次数，当 $w,w+K,L_i,R_i$ 的相对顺序不变时，函数 $G(w)=f_{w,w+K}$ 可以表示为一个 $n$ 项的多项式，可以用拉格朗日算法快速计算其连续和，而 $w,w+K,L_i,R_i$ 的相对顺序只会变化 $O(n)$ 次，所以总时间复杂度为 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
constexpr ll p=1e9+7,N=2e4+11;
vector<ll> e[N];
ll L[N],R[N],f[N],g[N],F[N],G[N];
void link(ll u,ll v){e[u].push_back(v),e[v].push_back(u);}
ll J(ll l,ll r,ll x,ll y){return max(0ll,min(r,y)-max(l,x));}
ll JJJ(ll x){return ((x)*(x+1)/2)%p;}
ll JJ(ll l,ll r){return (JJJ(r)-JJJ(l-1)+p)%p;}
void dp1(ll u,ll fa,ll l,ll r,ll &Ans1,ll &Ans2){
  ll LL=max(l,L[u]),RR=min(r,R[u]);
  if(LL>RR) LL=1,RR=0;
  ll sum=JJ(LL,RR),len=RR-LL+1;
  f[u]=F[u]=len, g[u]=G[u]=sum;
  for(ll v:e[u]){
    if(v==fa)continue;
    dp1(v,u,l,r,Ans1,Ans2);
    F[u]+=f[u]*f[v]%p;
    G[u]+=(f[u]*g[v]+g[u]*f[v])%p;
    f[u]=(f[u]+len*f[v])%p;
    g[u]=(g[u]+sum*f[v]+len*g[v])%p;
  }
  F[u]%=p;G[u]%=p;
  Ans1+=F[u],Ans2+=G[u];
  Ans1%=p,Ans2%=p;
}
ll n,K,pos[N];
void js(ll l,ll r,ll opt,ll &a1,ll &a2){
  ll a,b; a=b=0;
  dp1(1,0,l,r,a,b);
  a1+=a*opt,a2+=b*opt;
  a1%=p,a2%=p;
}
ll ksm(ll x,ll y){
  ll cur=1;
  for(;y;y>>=1,x=x*x%p)if(y&1)cur=cur*x%p;
  return cur;
}
ll lglr(ll total,ll pos,ll *x,ll *y){
  ll ans=0;
  for(ll i=0; i<total; i++){
    ll c1=1,c2=1;
    for(ll j=0; j<total; j++){
      if(i==j)continue;
      c1=c1*(pos-x[j])%p;
      c2=c2*(x[i]-x[j])%p;
    }
    c1=y[i]*c1%p*ksm(c2,p-2)%p;
    ans+=c1;
  }
  ans%=p;
  return ans;
}
ll a[N],b[N],c[N];
int main(){
  ll ans1=0,ans2=0;
  cin>>n>>K;
  ll m=1;
  for(ll i=1; i<=n; i++){
    cin>>L[i]>>R[i];
    pos[++m]=L[i];
    pos[++m]=R[i];
    pos[++m]=max(L[i]-K,0ll);
    pos[++m]=max(R[i]-K,0ll);
    pos[1]=max(pos[1],R[i]+1);
  }
  for(ll i=1; i<n; i++){
    ll u,v;
    cin>>u>>v;
    link(u,v);
  }
  sort(pos+1,pos+m+1);
  m=unique(pos+1,pos+m+1)-pos-1;
  for(ll i=1,j; i+1<=m; i++){
    ll l=pos[i],r=pos[i]+K;
    for(j=0; j<n+2; j++,r++){
      if(pos[i]+j==pos[i+1])break;
      js(l,r,1,ans1,ans2);
      l++;
      js(l,r,-1,ans1,ans2);
      a[j]=pos[i]+j,b[j]=ans1,c[j]=ans2;
    }
    if(pos[i]+j<pos[i+1]){
      ans1=lglr(j,pos[i+1]-1,a,b);
      ans2=lglr(j,pos[i+1]-1,a,c);
    }
  }
  cout<<(ans1%p+p)%p<<endl<<(ans2%p+p)%p<<endl;
  return 0;
}
```
