[猜你想看：Lagrange 插值](https://www.luogu.com.cn/article/mwqpv9v6)

***

给你 $[0,n]$ 的点值以及一个 $m$，让你求 $[m,m+n]$ 的点值。

先代入式子：

$$f(m+k)=\sum\limits_{i=0}^n y_i\prod\limits_{j\ne i}\dfrac{m+k-j}{i-j}=\sum\limits_{i=0}^n y_i\dfrac{\frac{(m+k)!}{(m+k-n-1)!}}{(m+k-i)(-1)^{n-i}i!(n-i)!}$$

右上角那坨显然是可以递推的，不管它，我们把它记作 $\Delta(k)$。

注意到模数 $998244353$，考虑构造成多项式乘法然后 NTT。

定义 $A(i)=\dfrac{y_i}{(-1)^{n-i}i!(n-i)!}(A(i)=0\ \text{if}\ i>n),B(i)=\dfrac{1}{m+i}$。

有：

$$F(k)=\sum\limits_{i=0}^kA(i)B(k-i)=\sum\limits_{i=0}^{k}\dfrac{y_i}{i!(-1)^{n-i}(n-i)!(m+k-i)}$$

但是我们最初的目的是求和求到 $n$，$A(i)$ 显然是不能动的。

于是我们平移 $B$，令新的 $B'(i)=B(i-n)=\dfrac{1}{m+i-n}$ 即可。

注意到 $m>n$ 所以 $B$ 是有定义的。

即：

$$F(n+k)=\sum\limits_{i=0}^{n+k}A(i)B(n+k-i)=\sum\limits_{i=0}^n\dfrac{y_i}{(m+k-i)(-1)^{n-i}i!(n-i)!}$$

因为 $A(i)=0(i>n)$ 所以你和式是可以求和到 $n+k$ 的。

上式是一个明显的卷积形式，NTT 即可。

最后的答案：

$$f(m+k)=\Delta(k)F(n+k)$$

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,g=3,invg=332748118,N=(1<<19);
int n,m,f[N],delta[N],rev[N],a[N],b[N],c[N],up,B,fac[N],inv[N];
int qpow(int a,int b){
    int s=1;
    while(b){
        if(b&1) s=s*a%mod;
        a=a*a%mod,b>>=1;
    }
    return s;
}
void NTT(const int n,int *a,const int op){
	for(int i=0;i<n;++i) if(i<rev[i]) swap(a[i],a[rev[i]]);
	for(int mid=1;mid<n;mid<<=1){
		const int Wn=qpow(op==1?g:invg,(mod-1)/(mid<<1));
		for(int i=0;i<n;i+=(mid<<1)) for(int j=0,w=1;j<mid;++j,w=w*Wn%mod){
			int y=w*a[i+j+mid]%mod;
			a[i+j+mid]=(a[i+j]-y+mod)%mod;
			a[i+j]=(a[i+j]+y)%mod;
		}
	}
}
void init(int L){ 
    up=1,B=0;
    while(up<=L) up<<=1,++B;
    for(int i=0;i<(1<<B);++i) rev[i]=(rev[i>>1]>>1)|((i&1)<<(B-1)); 
} 
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=0;i<=n;++i) cin>>a[i];
    delta[0]=1;
    for(int i=m-n;i<=m;++i) delta[0]=delta[0]*i%mod;
    for(int i=1;i<=n;++i) delta[i]=delta[i-1]*qpow(m+i-n-1,mod-2)%mod*(m+i)%mod;
    init(n<<1|1);
    fac[0]=1;
    for(int i=1;i<=n;++i) fac[i]=fac[i-1]*i%mod;
    inv[n]=qpow(fac[n],mod-2);
    for(int i=n-1;~i;--i) inv[i]=inv[i+1]*(i+1)%mod;
    for(int i=0;i<=n;++i){
        a[i]=a[i]*inv[i]%mod*inv[n-i]%mod;
        if(n-i&1) a[i]=(mod-a[i])%mod;
    }
    for(int i=0;i<=(n<<1);++i) b[i]=qpow(m+i-n,mod-2);
	NTT(up,a,1),NTT(up,b,1);
	for(int i=0;i<up;++i) a[i]=a[i]*b[i]%mod;
	NTT(up,a,-1);
	const int INV=qpow(up,mod-2);
	for(int i=0;i<up;++i) a[i]=a[i]*INV%mod;
    for(int i=0;i<=n;++i) cout<<a[n+i]*delta[i]%mod<<' ';
    cout<<endl;
    return 0;
}
```
