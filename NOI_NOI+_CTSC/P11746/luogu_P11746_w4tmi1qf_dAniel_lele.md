首先我们注意到要求的即为所有方案数中，$(-1)^s$ 之和，其中 $s$ 为同色的行或列。然后算出答案是容易的。

考虑容斥，钦定一些行列同色。

先考虑钦定 $x$ 行/列的容斥系数 $c_x$，$c_x=(-1)^x-\sum_{i=0}^{x-1}c_i\binom{x}{i}$。

我们声称 $c_i=(-2)^i$，以下是归纳证明：

$$c_x=(-1)^x-\sum_{i=0}^{x-1}(-2)^i\binom{x}{i}$$
$$=(-1)^x-\sum_{i=0}^{x}(-2)^i\binom{x}{i}+(-2)^x$$
$$=(-1)^x-(-2+1)^x+(-2)^x$$
$$=(-2)^x$$

设钦定了 $x_1$ 行 $x_2$ 列，分以下三类讨论：

* $x_1=x_2=0$ 时，显然为 $2^{nm}$。
* $x_1=0$ 时（$x_2=0$ 同理），答案为 $\binom{n}{x_1}2^{x_1}2^{m(n-x_1)}$，直接计算即可，即选出钦定行，分别选出钦定颜色，然后剩下的任意。
* 否则，答案为 $2\binom{n}{x_1}\binom{m}{x_2}2^{(n-x_1)(m-x_2)}$（注意到钦定的颜色必须相同）。这是无法暴力计算的。

考虑如何计算 $\sum_{x_1=1}^n\sum_{x_2=1}^m2\binom{n}{x_1}\binom{m}{x_2}2^{(n-x_1)(m-x_2)}(-2)^{x_1+x_2}$。暴力枚举 $x_1$，提出无关项，对剩下部分推式子：

$$\sum_{x_2=1}^m\binom{m}{x_2}2^{(n-x_1)(m-x_2)}(-\frac{1}{2})^{m-x_2}$$
$$=\sum_{x_2=1}^m\binom{m}{x_2}(-2^{n-x_1-1})^{m-x_2}$$
$$=\sum_{x_2=0}^m\binom{m}{x_2}(-2^{n-x_1-1})^{m-x_2}-(-2^{n-x_1-1})^m$$
$$=(-2^{n-x_1-1}+1)^{m-x_2}-(-2^{n-x_1-1})^m$$

然后就可以计算了。总复杂度 $O(T\max(n,m)\log p)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
using namespace std;
const int mod=998244353,inv2=(mod+1)/2;
int qp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
int fac[2000005],inv[2000005];
void init(){
	fac[0]=1; for(int i=1;i<=2000000;i++) fac[i]=fac[i-1]*i%mod;
	inv[2000000]=qp(fac[2000000],mod-2); for(int i=1999999;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
}
int C(int i,int j){
	if(i<0||j<0||i<j) return 0;
	return fac[i]*inv[j]%mod*inv[i-j]%mod;
}
int pw2[2000005],pw2m[2000005];
int tpw[2000005];
void solve(){
	int n,m; cin>>n>>m;
	if(!((n+m)&1)){
		cout<<0<<"\n";
		return ;
	}
	int ans=qp(2,n*m);
	tpw[0]=1; for(int i=1;i<=n;i++) tpw[i]=tpw[i-1]*pw2[m]%mod;
	for(int i=1;i<=n;i++) (ans+=C(n,i)*pw2[i]%mod*tpw[n-i]%mod*pw2m[i])%=mod;
	tpw[0]=1; for(int j=1;j<=m;j++) tpw[j]=tpw[j-1]*pw2[n]%mod;
	for(int j=1;j<=m;j++) (ans+=C(m,j)*pw2[j]%mod*tpw[m-j]%mod*pw2m[j])%=mod;
	for(int i=1;i<=n;i++){
		if(i!=n) (ans+=2*C(n,i)*pw2m[m+i]%mod*(qp(mod+1-pw2[n-i-1],m)+mod-qp(mod-pw2[n-i-1],m)))%=mod;
		else (ans+=2*C(n,i)*pw2m[m+i]%mod*(qp(mod+1-inv2,m)+mod-qp(mod-inv2,m)))%=mod;
	}
	cout<<(ans+qp(2,n*m))*inv2%mod<<"\n";
}
signed main(){
	init();
	pw2[0]=1; for(int i=1;i<=2000000;i++) pw2[i]=pw2[i-1]*2%mod;
	pw2m[0]=1; for(int i=1;i<=2000000;i++) pw2m[i]=pw2m[i-1]*(mod-2)%mod;
	int t; cin>>t;
	while(t--) solve();
	return 0;
}
```
