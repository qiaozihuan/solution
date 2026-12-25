## 算法介绍

求解 $x^2\equiv n\pmod p$（$p$ 为质数），本题中 $p$ 为奇素数。

前置知识：快速幂，费马小定理。

特判 $n=0$。下面讨论 $n\neq 0$。

若 $x^2\equiv n\pmod p$，则 $(p-x)^2\equiv p^2-2px+x^2\equiv x^2\equiv n\pmod p$，因此解一定是 $x_1,x_2=p-x_1$ 的形式。

于是有解的数的个数为 $\frac{p-1}{2}$，无解的数的个数为 $\frac{p-1}{2}$。

若 $x^2\equiv n\pmod p$，则 $n^{\frac{p-1}{2}}\equiv x^{p-1}\equiv 1\pmod p$。设原根为 $g$，若 $n=g^k$，则 $g^{k\frac{p-1}{2}}\equiv 1\pmod p$，则 $p-1\mid k\frac{p-1}{2},2\mid k$，则 $x_1=g^{\frac{k}{2}}$ 为解。

于是有解等价于 $n^{\frac{p-1}{2}}\equiv 1\pmod p$，可以判断是否有解。

随机找到 $a$ 使得 $a^2-n$ 无解。

扩域，令 $i^2=a^2-n$，则 $x_1=(a+i)^{\frac{p+1}{2}}$。

## 正确性证明

引理 1：$i^p\equiv -i \pmod p$。

证：$i^p=(i^2)^{\frac{p-1}{2}}i=(a^2-n)^{\frac{p-1}{2}}i=-i$。

引理 2：$(a+b)^p\equiv a^p+b^p\pmod p$。

证：$(a+b)^p\equiv \sum_{i=0}^{p}a^ib^{p-i}\binom{p}{i}\equiv a^p+b^p \pmod p$。

于是 $x_1^2\equiv (a+i)^{p+1}\equiv (a+i)^p(a+i)\equiv (a^p+i^p)(a+i)\equiv (a-i)(a+i)\equiv a^2-i^2\equiv n\pmod p$，证毕。

只需考虑期望随机次数，设 $(a^2-n)^{\frac{p-1}{2}}$ 中 $x$ 的个数为 $c_x$，则：

- $c_{1}+c_{0}+c_{-1}=p-1$。

不加证明地有结论：$\sum_{a=0}^{p-1}(a^2-n)^{\frac{p-1}{2}}=-1$。

- $c_{-1}=c_1+1$。

$(a^2-n)^{\frac{p-1}{2}}=0$ 时 $a^2\equiv n\pmod p$。

- $c_0=2$。

容易解得 $c_1=\frac{p-3}{2},c_{-1}=\frac{p-1}{2}$。

于是单次成功率为 $\frac{p-1}{2p}$，期望 $2+\frac{2}{p-1}\le 3$ 次可成功，时间复杂度 $O(\log p)$。

## 代码实现

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define repll(i,l,r) for(ll i=(l),qwp=(r);i<=qwp;i++)
#define perll(i,r,l) for(ll i=(r),qwp=(l);i>=qwp;i--)
#define pb push_back
#define ins insert
#define clr clear
#define rem(S,X) (S).erase((S).find((X)))
#define uset unordered_set
#define umap unordered_map
#define mset multiset
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef long long ll;
typedef double db;
typedef pair<ll,ll> pii;
mt19937_64 rng(time(0));
ll ksm(ll a,ll b,ll p){
	a=a%p;
	ll r=1;
	while(b){
		if(b&1)r=r*a%p;
		a=a*a%p,b>>=1;
	}
	return r%p;
}
ll n,mod,ii;
pii operator * (pii p,pii q){
	return {(p.first*q.first%mod+p.second*q.second%mod*ii%mod)%mod,(p.first*q.second+p.second*q.first)%mod};
}
pii operator ^ (pii a,ll b){
	pii r={1,0};
	while(b){
		if(b&1)r=r*a;
		a=a*a,b>>=1;
	}
	return r;
}
void slv(int _csid,int _csi){
	scanf("%lld %lld",&n,&mod);
	if(!n){
		puts("0");
		return ;
	}
	if(ksm(n,(mod-1)/2,mod)==mod-1){
		puts("Hola!");
		return ;
	}
	ll a=rng()%mod;
	while(ksm((a*a%mod-n+mod)%mod,(mod-1)/2,mod)!=mod-1)a=rng()%mod;
	ii=(a*a%mod-n+mod)%mod;
	ll x1=((pii){a,1}^((mod+1)/2)).first,x2=(mod-x1)%mod;
	if(x1>x2)swap(x1,x2);
	printf("%lld %lld\n",x1,x2);
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=-1;
	// scanf("%d",&csid);
	scanf("%d",&T);
	// scanf("%d",&csid);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
