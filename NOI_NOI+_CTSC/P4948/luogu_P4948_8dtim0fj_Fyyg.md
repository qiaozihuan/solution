## 题意：

求一个等比数列和一个幂函数的乘积的和。

## 思路：

刚才说到其中有一个是等比数列，根据高中数学的技巧，比较自然的可以想到错位相减法。~~相信各位都会高中数列~~

## 推式子：

我们如下定义$S(m)$:

$S(m)=\sum_{i=1}^n i^ma^i$

那么，根据上面提到的错位相减法，我们将$S(m)$乘以$a$，再与$S(m)$相减，得到：

$$ \begin{aligned}\ S(k)-aS(k)+A &= \sum_{i=1}^n [i^k-(i-1)^k]\times a^i \\ &=\sum_{i=1}^n\sum_{j=1}^k\ [i^{k-1} C(k,1)-i^{k-2}C(k,2)+\cdot\cdot\cdot-{(-1)}^k]\times a^i\\&=-\sum_{i=1}^k S(k-j)\times {(-1)}^jC(k,j)\end{aligned} $$

其中宗量的定义是：

$$A=n^ka^{n+1}$$

$$A$$的作用是消去右边的非求和项。

上面得到了递推式，即可开始$O(k^2)$的递推了。

附：

如果你被Hack掉了，请好好考虑为什么。

根据上面的方法，应该是有$a-1$的逆元需要算出的。

但$a=1$的时候哪来的逆元呢？

至此我们顺理成章的得出了本题的正确思路：

对于$a=1$，我们按照幂函数求和的方式计算（因为$a=1$），参见OIwiki[伯努利数](https://oi-wiki.org/math/combinatorics/bernoulli)

至此所有情况讨论完毕。附上AC代码。

```cpp
#include<iostream>
#include<cstdio>
using namespace std;
#define int long long
#define ll long long
const ll N=2005;
const ll M=1000000007;
ll n,a,k,s[N],pwa;
ll inva,jc[N],inv[N],b[N];
inline ll qpow(ll a1,ll b1,ll m1){
	if(a1>=m1) a1%=m1;
	ll res=1;
	while(b1){
		if(b1&1) res=(res*a1)%m1;
		a1=(a1*a1)%m1;
		b1>>=1;
	}
	return res;
}
inline ll c(int x,int y){
	int res=jc[x];
	res=(res*inv[y]%M)*inv[x-y]%M;
	return res;
}
signed main(){
	ll x,res;
	scanf("%lld%lld%lld",&n,&a,&k);
	jc[0]=1;
	for(int i=1;i<=k+1;i++) jc[i]=(jc[i-1]*i)%M;
	inv[k+1]=qpow(jc[k+1],M-2,M);
	inva=qpow(a-1,M-2,M);
	pwa=qpow(a,n,M);
	for(int i=k;i>=0;i--) inv[i]=(inv[i+1]*(i+1))%M;
	s[0]=((pwa-1)*inva%M)*a%M;
	if(a==1){
		b[0]=1;
		for(int i=1;i<=k;i++){
    		res=0;
    		for(int j=0;j<i;j++){
      			res+=c(i+1,j)*b[j]%M;
      			res%=M;
    		}
    		res=(M-res)%M;
    		b[i]=(res*qpow(i+1,M-2,M))%M;
  		}
		for(int i=0;i<=k;i++){
			s[k]+=c(k+1,i)*b[i]%M*qpow(n+1,k-i+1,M)%M;
			s[k]%=M;
		}
		s[k]=(s[k]*qpow(k+1,M-2,M))%M;
		printf("%lld\n",s[k]);
		return 0;
	}
	for(int i=1;i<=k;i++){
		res=qpow(n,i,M)*(pwa*a%M)%M;
		for(int j=1;j<=i;j++){
			x=s[i-j]*c(i,j)%M;
			if(j&1) x=-x;
			res=(res+x+M)%M;
		}
		s[i]=res*inva%M;
	}
	printf("%lld\n",s[k]);
	return 0;
}
```
