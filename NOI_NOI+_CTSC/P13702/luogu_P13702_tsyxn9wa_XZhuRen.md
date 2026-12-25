模拟赛遇到了这题，$^{4000+}$ 搬题$_{人}$造的数据可以 $\mathcal{O}(n^2)$ 过，写了正解，感觉亏了。

---

`+` 操作可以打偏移标记。

对于 `*` 操作，考虑可以直接计算位置的条件：$\gcd(n,x)=1$，即对于 $\forall i\in [0,n)$，$i$ 有模 $n$ 意义下的逆元。

考虑更强的限制：记当前有效位置个数为 $m$，则一定有 $m|n$，且对于环上任意相邻两个有效位置 $p_1,p_2$ 总是满足 $(p_1-p_2) \equiv \frac{n}{m} \pmod{n}$。

考虑若 $\gcd(x,m)=1$，此时也**不会产生矛盾**，而是直接在模 $m$ 的环上置换。

反之 $\gcd(x,m)\not= 1$，最多操作 $\mathcal{O}(\log n)$ 次，暴力修改原数组即可。

记 $len=\frac{n}{m}$，记 $ad,mu$ 分别表示在 $n$ 环上的偏移量，在 $m$ 环上位置变化的乘数。

此时查询一个位置 $x$，记 $p= (x-ad)\bmod n$，则原位置为 $p_0=len\times(\frac{ \left\lfloor\frac{p}{len}\right\rfloor}{mu}\bmod m)+p\bmod len$，直接查询原数组 $p_0$ 位置上的值即可。

```cpp
#include "bits/stdc++.h"
using namespace std;
typedef long long ll1;
const int N=1e6+5,inf=1e9+7;
namespace GCD{
	ll1 x,y;
	ll1 gcd(ll1 x,ll1 y){return !y?x:gcd(y,x%y);}
	void exgcd(ll1 a,ll1 b){if(!b){x=1,y=0;return;}exgcd(b,a%b);ll1 tx=x,ty=y;x=ty,y=tx-ty*(a/b);}
	ll1 getinv(ll1 a,ll1 mod){exgcd(a,mod);return (x%mod+mod)%mod;}
}using GCD::gcd;
int n,m,q,a[N],b[N],c[N],adn=0,mum=1;
int inv(int x){return GCD::getinv(x,m);}
int qry(int x){
	int p=1ll*(n+x-adn)%n,len=n/m;
	int p1=p/len,p2=p%len;
	p=(len*(1ll*p1*inv(mum)%m)+p2)%n;
	return a[p];
}
void add(int x){(adn+=x)%=n;}
void rebuild(int x){
	for(int i=0;i<n;i++)b[i]=qry(i);
	adn=0,mum=1;
	for(int i=0;i<n;i++)c[i]=inf;
	for(int i=0;i<n;i++){
		if(b[i]==-1)continue;
		c[1ll*i*x%n]=min(c[1ll*i*x%n],int(1ll*((1ll*i*x%n)+n-i)%n));
	}
	m=0;
	for(int i=0;i<n;i++){
		if(c[i]==inf){c[i]=-1;}
		else{
			++m;
			if(m==1)adn=i;
			c[i]=b[(n+i-c[i])%n];
		}
	}
	for(int i=0;i<n;i++)a[(n+i-adn)%n]=c[i];

}
void mul(int x){
	int g=gcd(x,m);
	if(g!=1){rebuild(x);return;}
	else{
		adn=(1ll*adn*x)%n,mum=(1ll*mum*x)%m;
	}
}
void work(){
	scanf("\n");
	char opt;int x;
	while(q--){
		scanf("%c %d\n",&opt,&x);
		if(opt=='+')add(x);
		if(opt=='*')mul(x);
		if(opt=='?'){
			int Ans=qry(x);if(Ans==0)Ans=n;
			printf("%d\n",Ans);
		}
	}
}
int main(){
	scanf("%d%d",&n,&q),m=n;
	for(int i=0;i<n;i++)a[i]=i;
	adn=0,mum=1;work();
	return 0;
}
```
