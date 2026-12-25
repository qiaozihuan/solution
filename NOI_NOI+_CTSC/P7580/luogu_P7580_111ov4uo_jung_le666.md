# P7580 「RdOI R2」因数和(sum)

这本来只是草稿，顺手改成题解了。

## 题意

令 $x=\prod\limits_{i=1}^{k_x}p_{x,i}^{c_{x,i}}$，其中 $p_{x,i}$ 为质数。  
给定长为 $n$ 的序列 $a_i$，定义 $f(x)=\sum\limits_{d|x}{(a_{\frac{x}{d}} \prod\limits_{i=1}^{k_d}{\binom{c_{d,i}+m}{m}} )}$，求 $f(i)(i\in [1,n])$。  
$$
\color{#00FF00}\text{Sub1}\color{#000000}1\le m\le10^5,1\le n\le10^6\\
\color{#FF0000}\text{Sub2 }\color{#000000}1\le m\le3,1\le n\le10^7\\
$$

## 思路

### sub1

看着很白给。  
先筛出所有质数，然后每个 $x$ 都求出对应的 $c_{x,i}$ 和 $\prod\limits_{i=1}^{k_d}{\binom{c_{d,i}+m}{m}}$，复杂度是 $O(n\log n)$，其中分解质因数只要用线性筛求出的每个合数的最小质因子除即可，单次显然是 $O(\log n)$。然后随便用手调和级数暴力即可。  
预计 30pts。

### sub2

刚才的 $O(n\log n)$ 算是坠飞了。  
设 $S(x)=\prod\limits_{i=1}^{k_d}{\binom{c_{d,i}+m}{m}}$，然后惊喜发现这玩意是积性函数，意味着可以线性筛预处理。  
考虑当 $p\mid x$ 时 $S(xp)$ 是何物。  
考虑一并处理 $g(x)$ 为 $x$ 最小质因子的次数。于是
$$
S(xp)=S(x)\frac{\binom{g(x)+1+m}{m}}{\binom{g(x)+m}{m}}\\
=S(x)\frac{(g(x)+1+m)!m!(g(x))!}{m!(g(x)+1))!(g(x)+m))!}\\
=S(x)\frac{g(x)+1+m}{g(x)+1}\\
$$
然后就只剩下一个 dirichlet 卷积了。
于是做完了，复杂度为 $O(n\log \log n)$。

## code
```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define MAXN 200005
#define mod 998244353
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
#define uint unsigned int
uint seed;
inline uint randomdigit(){
	seed^=seed<<13;
	seed^=seed>>17;
	seed^=seed<<5;
	return seed;
}

ll n,m,jc[10000005],ny[10000005],a[10000005],val[10000005],nyone[10000005],lastp,cnt;
ll top;
int prim[10000005],nxt[10000005],g[10000005];
void shai2(ll lim){
    nxt[0]=nxt[1]=0;
    val[1]=1;
    for(int i=2;i<=lim;i++){
        if(!nxt[i]){
            nxt[i]=i;
            g[i]=1;
            val[i]=(m+1)%mod;
            prim[++top]=i;
        }
        for(int j=1;j<=top&&i*prim[j]<=lim;j++){
            nxt[i*prim[j]]=prim[j];
            if(i%prim[j]==0){
                g[i*prim[j]]=g[i]+1;
                val[i*prim[j]]=val[i]*(g[i]+1+m)%mod*nyone[g[i]+1]%mod;
                break;
            }else{
                g[i*prim[j]]=(prim[j]<nxt[i]?1:g[i]);
                val[i*prim[j]]=val[i]*val[prim[j]]%mod;
            }
        }
    }
}
void solve2(){
    jc[0]=1;
    for(int i=1;i<=10000000;i++)jc[i]=jc[i-1]*i%mod;
    ny[10000000]=ksm(jc[10000000],mod-2);
    for(int i=10000000;i>=1;i--)ny[i-1]=ny[i]*i%mod;
    for(int i=1;i<=10000000;i++)nyone[i]=ny[i]*jc[i-1]%mod;
    shai2(10000000);
    cnt=0;
    for(ll i=1;i<=top;i++){
        for(ll j=n/prim[i];j>=1;j--){
            for(ll k=prim[i]*j,t=prim[i];k<=n;k*=prim[i],t*=prim[i]){
                a[k]=(a[k]+a[j]*val[t]%mod)%mod;
            }
        }
    }
    for(int i=1;i<=n;i++){
        cnt^=a[i];
    }
    cout<<cnt<<'\n';
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>m>>seed;
	for(int i=1;i<=n;i++){
        a[i]=randomdigit()%mod;
    }
    solve2();
    return 0;
}
```
