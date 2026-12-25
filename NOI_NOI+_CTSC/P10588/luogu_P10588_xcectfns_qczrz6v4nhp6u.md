怎么都是 FWT 大神。

### Solution

显然每一维是独立的，那么限制就只有前 $l$ 维走的步数是奇数，后 $n-l$ 维走的步数是偶数。根据 EGF 的组合意义直接列出答案的 EGF：

$$m![z^m]\Big(\frac{{\rm e}^z-{\rm e}^{-z}}{2}\Big)^l\Big(\frac{{\rm e}^z+{\rm e}^{-z}}{2}\Big)^{n-l}$$

然后看起来不太会优化啊，先试试看 $l=0$ 怎么做。此时的答案就是

$$\frac{m!}{2^n}[z^m]({\rm e}^z+{\rm e}^{-z})^n$$

拆一下二项式

$$\begin{aligned}
&\frac{m!}{2^n}[z^m]\sum_{i=0}^n{n\choose i}{\rm e}^{iz-(n-i)z}\\
=&\frac{m!}{2^n}[z^m]\sum_{i=0}^n{n\choose i}{\rm e}^{(2i-n)z}\\
=&\frac{m!}{2^n}[z^m]\sum_{i=0}^n{n\choose i}\sum_{j\ge 0}\frac{(2i-n)^jz^j}{j!}\\
=&\frac{1}{2^n}\sum_{i=0}^n{n\choose i}(2i-n)^m\\
\end{aligned}$$

这样 $l=0$ 的部分可以直接 $O(n\log m)$ 搞定。

然后尝试推广到 $l>0$。故技重施：

$$\begin{aligned}
&m![z^m]\Big(\frac{{\rm e}^z-{\rm e}^{-z}}{2}\Big)^l\Big(\frac{{\rm e}^z+{\rm e}^{-z}}{2}\Big)^{n-l}\\
=&\frac{m!}{2^n}[z^m]({\rm e}^z-{\rm e}^{-z})^l({\rm e}^z+{\rm e}^{-z})^{n-l}\\
=&\frac{m!}{2^n}[z^m]\Big(\sum_{i=0}^l{l\choose i}\sum_{j\ge 0}\frac{(2i-l)^jz^j}{j!}\Big)\Big(\sum_{i=0}^{n-l}{n-l\choose i}\sum_{j\ge 0}\frac{(2i-n+l)^jz^j}{j!}\Big)\\
=&\frac{1}{2^n}\sum_{k=0}^m{m\choose k}\Big(\sum_{i=0}^l{l\choose i}(-1)^{l-i}(2i-l)^k\Big)\Big(\sum_{i=0}^{n-l}{n-l\choose i}(2i-n+l)^{m-k}\Big)\\
=&\frac{1}{2^n}\sum_{i=0}^l\sum_{j=0}^{n-l}{l\choose i}{n-l\choose j}(-1)^{l-i}\sum_{k=0}^m{m\choose k}(2i-l)^k(2j-n+l)^{m-k}\\
=&\frac{1}{2^n}\sum_{i=0}^l\sum_{j=0}^{n-l}{l\choose i}{n-l\choose j}(-1)^{l-i}(2i+2j-n)^m
\end{aligned}$$

设 $a_k=\sum_{i=0}^l\sum_{j=0}^{n-l}{l\choose i}{n-l\choose j}(-1)^{l-i}$，则答案即为

$$\sum_{k=0}^na_k(2k-n)^m$$

于是一个 NTT 就 $O(n\log n)$ 做完了。可以使用经典的微分解递推式做到线性。

### Code

```cpp
bool Mst;
#include<bits/stdc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
#define fi first
#define se second
constexpr int N=(1<<21)+5,mod=998244353;
inline ll add(ll x,ll y){return (x+=y)>=mod&&(x-=mod),x;}
inline ll Add(ll &x,ll y){return x=add(x,y);}
inline ll sub(ll x,ll y){return (x-=y)<0&&(x+=mod),x;}
inline ll Sub(ll &x,ll y){return x=sub(x,y);}
inline ll qpow(ll a,ull b){
	ll res=1;
	for(;b;b>>=1,a=a*a%mod)
		if(b&1)res=res*a%mod;
	return res;
}
int lim,rev[N];ll ilim,w[N];
inline void initNTT(int n){
	lim=1;
	while(lim<=n)lim<<=1;
	ilim=qpow(lim,mod-2);
	rev[0]=0;
	for(int i=1;i<lim;i++)
		rev[i]=(rev[i>>1]>>1)|((i&1)*(lim>>1));
	for(int i=1;i<lim;i<<=1){
		ll cur=1,wn=qpow(3,(mod-1)/(i<<1));
		for(int j=0;j<i;j++,cur=cur*wn%mod)
			w[i|j]=cur;
	}
}
inline void NTT(ll *F,int type){
	for(int i=0;i<lim;i++)
		if(i<rev[i])
			swap(F[i],F[rev[i]]);
	for(int i=1;i<lim;i<<=1)
		for(int j=0;j<lim;j+=i<<1)
			for(int k=0;k<i;k++){
				ll x=F[j|k],y=w[i|k]*F[i|j|k]%mod;
				F[j|k]=add(x,y),F[i|j|k]=sub(x,y);
			}
	if(type==1)return;
	reverse(F+1,F+lim);
	for(int i=0;i<lim;i++)F[i]=F[i]*ilim%mod;
}
ll fac[N],ifac[N];
inline ll binom(int n,int m){
	if(m<0||m>n)return 0;
	return fac[n]*ifac[m]%mod*ifac[n-m]%mod;
}
void init(int n){
	fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
	ifac[n]=qpow(fac[n],mod-2);
	for(int i=n;i>=1;i--)ifac[i-1]=ifac[i]*i%mod;
}
int n,l;ull m;
ll F[N],G[N];
bool Med;
int main(){
	cerr<<abs(&Mst-&Med)/1048576.0<<endl;
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	init(1<<21);
	int _Test;cin>>_Test;
	while(_Test--){
		cin>>n>>m>>l;
		initNTT(n);
		for(int i=0;i<lim;i++)F[i]=G[i]=0;
		for(int i=0;i<=l;i++)F[i]=(l-i)&1?mod-binom(l,i):binom(l,i);
		for(int i=0;i<=n-l;i++)G[i]=binom(n-l,i);
		NTT(F,1),NTT(G,1);
		for(int i=0;i<lim;i++)F[i]=F[i]*G[i]%mod;
		NTT(F,-1);
		ll ans=0;
		for(int i=0;i<=n;i++)ans=(ans+F[i]*qpow(sub(i<<1,n),m))%mod;
		cout<<ans*qpow(2,mod-n-1)%mod<<'\n';
	}
	return 0;
}
```
