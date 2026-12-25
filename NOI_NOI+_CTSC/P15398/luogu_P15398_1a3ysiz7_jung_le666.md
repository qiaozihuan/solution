# [P15398 前缀和与差分 / coprime](https://www.luogu.com.cn/problem/P15398)

## 题意

设 $f(n,m)$ 为所有长度为 $n$、值域为 $[1,m]$ 的正整数数组的最大公约数的平方求和，既  
$$\sum_{a_1=1}^{m}\sum_{a_2=1}^{m}\sum_{a_3=1}^{m}...\sum_{a_n=1}^{m}(\gcd(a_1,a_2,a_3,...,a_n)^2)$$
给定 $N,M$ 对于 $m\in [1,M]$ 求所有的 $f(N,m)$，输出做简化。

## 想法

### 化简 $f(n,m)$

考虑莫反。  
$$
\sum_{a_1=1}^{m}\sum_{a_2=1}^{m}\sum_{a_3=1}^{m}...\sum_{a_n=1}^{m}(\gcd(a_1,a_2,a_3,...,a_n)^2)\\
\sum_{d=1}^{m}d^2\sum_{a_1=1}^{m}\sum_{a_2=1}^{m}\sum_{a_3=1}^{m}...\sum_{a_n=1}^{m}[\gcd(a_1,a_2,a_3,...,a_n)=d]\\
\sum_{d=1}^{m}d^2\sum_{a_1=1}^{\lfloor\frac{m}{d}\rfloor}\sum_{a_2=1}^{\lfloor\frac{m}{d}\rfloor}\sum_{a_3=1}^{\lfloor\frac{m}{d}\rfloor}...\sum_{a_n=1}^{\lfloor\frac{m}{d}\rfloor}[\gcd(a_1,a_2,a_3,...,a_n)=1]\\
\sum_{d=1}^{m}d^2\sum_{a_1=1}^{\lfloor\frac{m}{d}\rfloor}\sum_{a_2=1}^{\lfloor\frac{m}{d}\rfloor}\sum_{a_3=1}^{\lfloor\frac{m}{d}\rfloor}...\sum_{a_n=1}^{\lfloor\frac{m}{d}\rfloor}\sum_{x\mid a_i}\mu(x)\\
\sum_{d=1}^{m}d^2\sum_{x=1}^{\lfloor\frac{m}{d}\rfloor}\mu(x)\sum_{a_1=1}^{\lfloor\frac{m}{dx}\rfloor}\sum_{a_2=1}^{\lfloor\frac{m}{dx}\rfloor}\sum_{a_3=1}^{\lfloor\frac{m}{dx}\rfloor}...\sum_{a_n=1}^{\lfloor\frac{m}{dx}\rfloor}1\\
\sum_{d=1}^{m}d^2\sum_{x=1}^{\lfloor\frac{m}{d}\rfloor}\mu(x)\lfloor\frac{m}{dx}\rfloor^n\\
\sum_{T=1}^{m}\sum_{d|T}d^2\mu(\frac{T}{d})\lfloor\frac{m}{T}\rfloor^n\\
\sum_{T=1}^{m}\lfloor\frac{m}{T}\rfloor^n \sum_{d|T}d^2\mu(\frac{T}{d})\\
$$
其中 $s(T)=\sum_{d|T}d^2\mu(\frac{T}{d})$ 为积性函数，可以线性筛。

### 求所有的 $f(n,i)$

算一个的话，我们可以 $O(\sqrt{m})$ 做，但是原问题显然不能 $O(\sum_{i=1}^{m}\sqrt{i})=O(m^{\frac{3}{2}})$ 做。  
考虑递推，

$$
f(N,m)-f(N,m-1)\\
=\sum_{T=1}^{m}\lfloor\frac{m}{T}\rfloor^n s(T)-\sum_{T=1}^{m-1}\lfloor\frac{m-1}{T}\rfloor^n s(T)\\
=s(m)+\sum_{T=1}^{m-1}s(T)(\lfloor\frac{m}{T}\rfloor^n-\lfloor\frac{m-1}{T}\rfloor^n)
$$

考虑 $\lfloor\frac{m}{T}\rfloor^n-\lfloor\frac{m-1}{T}\rfloor^n$ 何时产生贡献。当且仅当 $\lfloor\frac{m}{T}\rfloor\ne\lfloor\frac{m-1}{T}\rfloor \Leftrightarrow T\mid m$。
所以

$$
f(N,m)-f(N,m-1)\\
=s(m)+\sum_{T=1}^{m-1}s(T)(\lfloor\frac{m}{T}\rfloor^n-\lfloor\frac{m-1}{T}\rfloor^n)\\
=s(m)+\sum_{T|m}^{m-1}s(T)(\lfloor\frac{m}{T}\rfloor^n-\lfloor\frac{m-1}{T}\rfloor^n)\\
=\sum_{T|m}s(T)((\frac{m}{T})^n-(\frac{m}{T}-1)^n)\\
$$

设 $h(x)=x^n-(x-1)^n$，于是 $f(N,m)-f(N,m-1)
=\sum_{T|m}h(T)s(\frac{m}{T})$，我超，卷。  
于是考虑 dirichlet 卷积。

还有一个问题，这个雷霆 $h(x)$ 要是每个都跑一边前缀和那就是雷霆 $O(n\log n)$ 的了。考虑把 $h(x)$ 视为 $x^n$ 的差分。而 $x^n$ 是积性函数，于是线性筛预处理，复杂度 $O(n+w\log n)$，其中 $w$ 为质数个数，为 $O(\frac{n}{\log n})$，所以是线性的。

时间复杂度 $O(n\log \log n)$。

## code

```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define MAXN 20000000
#define mod 998244353
#define MOD 1000000007
#define vec vector<ll>
#define pii pair<ll,ll>
using namespace std;
ll min(ll a,ll b){return (a<b?a:b);}
ll max(ll a,ll b){return (a>b?a:b);}
ll ksm(ll a,ll d){
    ll ans=1;
    for(;d;d>>=1){
        if(d&1){ans=ans*a%mod;}
        a=a*a%mod;
    }
    return ans;
}
void add(ll &a,ll b){
    a=a+b;
    if(a<0)a+=mod;
    if(a>=mod)a-=mod;
}
ll n,m,s[MAXN+5],h[MAXN+5],powe[MAXN+5],prim[MAXN+5],top,ans;
bool vis[MAXN+5];
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>m;
	vis[0]=vis[1]=s[1]=h[1]=1;
    for(ll i=2;i<=MAXN;i++){
        if(!vis[i]){
            prim[++top]=i;
            s[i]=(i*i-1)%mod;
            h[i]=ksm(i,n);
        }
        for(ll j=1;j<=top && i*prim[j]<=MAXN;j++){
            vis[i*prim[j]]=1;
            h[i*prim[j]]=h[i]*h[prim[j]]%mod;
            if(i%prim[j]==0){
                s[i*prim[j]]=s[i]*prim[j]%mod*prim[j]%mod;
                break;
            }else{
                s[i*prim[j]]=s[i]*s[prim[j]]%mod;
            }
        }
    }
    for(ll i=m;i>=1;i--){
        h[i]=(h[i]-h[i-1]+mod)%mod;
    }
    for(ll i=1;i<=top;i++){
        for(ll j=m/prim[i];j>=1;j--){
            for(ll k=prim[i]*j,t=prim[i];k<=m;k*=prim[i],t*=prim[i]){
                add(h[k],h[j]*s[t]%mod);
            }
        }
    }
    powe[0]=1;
    for(int i=1;i<=MAXN;i++){
        powe[i]=powe[i-1]*mod%MOD;
    }
    for(int i=1;i<=m;i++){
        add(h[i],h[i-1]);
        ans=(ans+powe[m-i]*h[i]%MOD)%MOD;
    }
    cout<<ans;
    return 0;
}
```
