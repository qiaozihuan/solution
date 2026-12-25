显然是推式子。

首先套路地枚举 $\gcd$，得到：

$$
\sum_{d = 1}^{n} \sum_{i = 1}^{\lfloor \frac{n}{d} \rfloor} \sum_{j = 1}^{\lfloor \frac{n}{d} \rfloor} [\gcd(i, j) = 1] d^{d(i + j)}
$$

观察到前面有条件 $\gcd(i,j) = 1$，考虑进行莫比乌斯反演，得到：

$$
\sum_{d = 1}^{n} \sum_{i = 1}^{\lfloor \frac{n}{d} \rfloor} \sum_{j = 1}^{\lfloor \frac{n}{d} \rfloor} \sum_{p \mid \gcd(i, j)} \mu(p) d^{d(i + j)}
$$

交换求和顺序，得到：

$$
\sum_{d = 1}^{n} \sum_{p = 1}^{\lfloor \frac{n}{d} \rfloor} \sum_{i = 1}^{\lfloor \frac{n}{d} \rfloor} \sum_{j = 1}^{\lfloor \frac{n}{d} \rfloor} [p \mid i] [p \mid j] \mu(p) d^{d(i + j)}
$$

把 $\mu(p)$ 往前提，得到：

$$
\sum_{d = 1}^{n} \sum_{p = 1}^{\lfloor \frac{n}{d} \rfloor} \mu(p) \sum_{i = 1}^{\lfloor \frac{n}{d} \rfloor} \sum_{j = 1}^{\lfloor \frac{n}{d} \rfloor} [p \mid i] [p \mid j] d^{d(i + j)}
$$

把条件消去，得到：

$$
\sum_{d = 1}^{n} \sum_{p = 1}^{\lfloor \frac{n}{d} \rfloor} \mu(p) \sum_{i = 1}^{\lfloor \frac{n}{dp} \rfloor} \sum_{j = 1}^{\lfloor \frac{n}{dp} \rfloor} d^{dp(i + j)}
$$

由于前面可以预处理莫比乌斯函数，并且求和 $d, p$ 的部分是一个调和级数。

所以现在只需要考虑 $\displaystyle \sum_{i = 1}^{\lfloor \frac{n}{dp} \rfloor} \sum_{j = 1}^{\lfloor \frac{n}{dp} \rfloor} d^{dp(i + j)}$ 怎么搞出来就行。

你考虑由于 $i, j$ 地位等同，所以我们只处理一边，答案就是一边值的平方，于是变成：

$$
(\sum_{i = 1}^{\lfloor \frac{n}{dp} \rfloor} d^{dpi}) ^ 2
$$

于是只需要求 

$$
\sum_{i = 1}^{\lfloor \frac{n}{dp} \rfloor} d^{dpi}
$$

即可。

考虑这玩意是个等比数列求和，套公式就行，这样复杂度是 2log 的，理论上过不去，事实上确实需要一定卡常。我主要是 $\mu(p) = 0$ 时跳过以及加上了 Barrert 约减。但是由于我不会写 Barrert 约减，所以代码不是我自己写的，由 AI 提供了帮助。但是思路确实完全是我自己想出来的。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1.5e6+5;
int pri[N],mu[N],tot;
bool vis[N];

struct Barrett{
    unsigned long long mod;
    unsigned __int128 mu;
    void init(unsigned long long m){
        mod=m;
        mu=((unsigned __int128)1ULL << 64)/mod;
    }
    inline unsigned long long reduce(unsigned __int128 x)const{
        unsigned long long q=(unsigned long long)(x*mu>>64);
        unsigned long long r=(unsigned long long)(x-(unsigned __int128)q*mod);
        if(r>=mod) r-=mod;
        return r;
    }
} bar;

ll qpow(ll a,ll b){
    unsigned long long res=1;
    unsigned long long base=(unsigned long long)a;
    while(b){
        if(b&1){
            res=bar.reduce((unsigned __int128)res*base);
        }
        base=bar.reduce((unsigned __int128)base*base);
        b>>=1;
    }
    return (ll)res;
}

void init(){
    mu[1]=1;
    for(int i=2;i<N;i++){
        if(!vis[i]){
            pri[++tot]=i;
            mu[i]=-1;
        }
        for(int j=1;j<=tot&&1LL*i*pri[j]<N;j++){
            vis[i*pri[j]]=true;
            if(i%pri[j]==0){
                mu[i*pri[j]]=0;
                break;
            }
            mu[i*pri[j]]=-mu[i];
        }
    }
}

ll get(ll d,ll p,ll n){
    ll w=d*p;
    ll m=n/w;
    ll q=qpow(d,w);
    if(q==1){
        return bar.reduce(m);
    }
    ll qm=qpow(q,m);
    ll numer= bar.reduce( (__int128)q * ((qm-1+bar.mod)%bar.mod) );
    ll inv= qpow( (q-1+bar.mod)%bar.mod, (ll)bar.mod-2 );
    return bar.reduce( (__int128)numer * inv );
}

inline ll sq(ll x){
    return bar.reduce( (__int128)x*x );
}

void solve(){
    ll n,pmod;
    cin>>n>>pmod;
    bar.init((unsigned long long)pmod);
    ll ans=0;
    for(ll d=1;d<=n;d++){
        ll maxp=n/d;
        for(ll p=1;p<=maxp;p++){
            if(mu[p]==0) continue;
            ll rt=get(d,p,n);
            rt=sq(rt);
            if(mu[p]==1){
                ans= bar.reduce( (__int128)ans + rt );
            }else{
                ans= bar.reduce( (__int128)ans + bar.mod - rt );
            }
        }
    }
    cout<<ans<<'\n';
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    init();
    int T;cin>>T;
    while(T--) solve();
    return 0;
}
```
