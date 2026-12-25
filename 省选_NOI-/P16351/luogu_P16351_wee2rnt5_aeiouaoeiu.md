代数推导天地灭，组合意义保平安。

这里将 $(l,r)$ 视作 $\min(l,r)$ 到 $\max(l,r)$ 的整数构成的集合（不包括边界）。

下面默认 $n\ge 4$，对于 $n=3$ 特判即可。

手动模拟交换过程，发现第 $i$ 次交换中点 $i$ 上的数要么是 $p_1$ 要么是 $p_n$，进一步地，每次交换检查的条件实际上为 $p_1\in(p_n,p_x)$ 或 $p_n\in(p_1,p_y)$。再进一步，第一个条件里的 $x$ 构成的整数集合为 $\{x\mid 1<x<n\land x\bmod 2=0\}$，如果 $n$ 为奇数要额外带上 $3$，第二个条件里的 $y$ 同理。

先考虑 $n$ 为偶数的情况。将 $p_1,p_2,\ldots,p_n$ 列在数轴上，则需要满足两个条件。

- $p_1$ 在 $p_n$ 以及 $p_2,p_4,\ldots$ 的左侧，下称 $p_n,p_2,p_4,\ldots$ 为 $n$ 侧点。
- $p_n$ 在 $p_1$ 以及 $p_3,p_5,\ldots$ 的右侧，下称 $p_1,p_3,p_5,\ldots$ 为 $1$ 侧点。

注意这里只考虑 $p_1<p_n$ 的情况，$p_n<p_1$ 是对称且独立的，最终答案乘以 $2$ 即可。

一个自然的想法是先确定数轴上哪些位置是 $1$ 侧点哪些是 $n$ 侧点，以及确定 $p_1,p_n$ 的位置，再乘上 $\displaystyle\left(\left(\frac n2-1\right)!\right)^2$ 确定其具体下标。

枚举 $p_1$，则 $p_1$ 左侧均为 $1$ 侧点，剩余 $1$ 侧点数量为 $\displaystyle\frac n2-p_1$。一个巧妙的想法是，将 $p_n$ 暂时视作一个 $1$ 侧点，那么在确定 $1$ 侧点位置后只需要强制钦定最后一个位置是 $p_n$ 即可。于是对于一个 $p_1$，方案数为 $\displaystyle\binom{n-p_1}{\frac n2-p_1+1}$。这也可以通过用组合数递推式，或者用 [这里的 $(10)$ 式](https://oiwiki.com/math/combinatorics/combination/#%E7%BB%84%E5%90%88%E6%95%B0%E6%80%A7%E8%B4%A8--%E4%BA%8C%E9%A1%B9%E5%BC%8F%E6%8E%A8%E8%AE%BA) 化简 $\displaystyle\sum_{p_n=p_1+1}^n\binom{p_n-p_1-1}{\frac n2-p_1}$ 得到。

再考虑 $n$ 为奇数的情况。考虑 $p_1<p_n$ 并乘上 $2$ 的系数，需要满足上文条件，同时要额外满足一个条件。

- $p_2,p_3$ 必须在 $p_1,p_n$ 之间。

仿照上文，最后确定具体下标的系数是 $\displaystyle\left(\left\lfloor\frac n2\right\rfloor-1\right)!\left(\left\lfloor\frac n2\right\rfloor-2\right)!$，枚举 $p_1$，将 $p_2,p_3,p_n$ 暂时视作 $1$ 侧点，强制钦定最后一个 $1$ 侧点是 $p_n$，乘上选择 $p_2,p_3$ 在哪个位置的系数 $\displaystyle2\binom{\left\lfloor\frac n2\right\rfloor-p_1+2}{2}$，得到 $\displaystyle2\binom{\left\lfloor\frac n2\right\rfloor-p_1+2}{2}\binom{n-p_1}{\left\lfloor\frac n2\right\rfloor-p_1+3}$。

$$
\text{Answer}=\begin{cases}
4&n=3\\
\displaystyle 2\displaystyle\left(\left(\frac n2-1\right)!\right)^2\sum_{p_1=1}^{\frac n2}\binom{n-p_1}{\frac n2-p_1+1}&n\bmod 2=0\\
\displaystyle 4\left(\left\lfloor\frac n2\right\rfloor-1\right)!\left(\left\lfloor\frac n2\right\rfloor-2\right)!\sum_{p_1=1}^{\lfloor\frac n2\rfloor}\binom{\left\lfloor\frac n2\right\rfloor-p_1+2}{2}\binom{n-p_1}{\left\lfloor\frac n2\right\rfloor-p_1+3}&n\neq 3\land n\bmod 2=1
\end{cases}
$$

:::info[code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define mkt make_tuple
#define pob pop_back
using namespace std;
typedef long long ll;
typedef double db;
const ll maxn=1000007,ee=1e18;
ll n,p,frac[maxn],inv[maxn],ans;
ll qpow(ll a,ll b){ll E=1; for(;b;b>>=1,a=a*a%p)if(b&1) E=E*a%p; return E;}
void init(void){
	frac[0]=1;
	for(ll i=1;i<=n;i++) frac[i]=frac[i-1]*i%p;
	inv[n]=qpow(frac[n],p-2);
	for(ll i=n;i>=1;i--) inv[i-1]=inv[i]*i%p;
}
ll C(ll a,ll b){return (a<b||b<0)?0:(frac[a]*inv[b]%p*inv[a-b]%p);}
void ups(ll &a,ll b){a=(a+b>=p)?(a+b-p):(a+b);}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0);
    ll T=1; cin>>T;
    for(;T--;){
    	cin>>n>>p;
    	init();
    	if(n==3) cout<<4<<"\n";
    	else if(n&1){
    		ans=0;
    		for(ll i=1;i<=n/2;i++) ups(ans,C(n-i,n/2-i+3)*C(n/2-i+2,2)%p);
    		ans=ans*4%p*frac[n/2-1]%p*frac[n/2-2]%p;
    		cout<<(frac[n]-ans+p)%p<<"\n";
    	}else{
    		ans=0;
    		for(ll i=1;i<=n/2;i++) ups(ans,C(n-i,n/2-i+1));
    		ans=ans*2*frac[n/2-1]%p*frac[n/2-1]%p;
    		cout<<(frac[n]-ans+p)%p<<"\n";
    	}
    }
    return 0;
}
```
:::
