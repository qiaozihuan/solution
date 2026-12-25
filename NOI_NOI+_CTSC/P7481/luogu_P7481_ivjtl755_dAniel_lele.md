容易发现 $\oplus$ 是没有性质的，也就是要求所有 $F(a,b)$。

考虑递推。

$$F(a,b)=\sum_{i=0}^b\binom{b}{i}\binom{n-i}{a}$$

$$=\sum_{i=0}^b(\binom{b-1}{i-1}+\binom{b-1}{i})\binom{n-i}{a}$$

$$=\sum_{i=0}^b\binom{b-1}{i-1}\binom{n-i}{a}+F(a,b-1)$$

$$=\sum_{i=0}^{b-1}\binom{b-1}{i}\binom{n-(i+1)}{a}+F(a,b-1)$$

$$=\sum_{i=0}^{b-1}\binom{b-1}{i}(\binom{n-i}{a}+\binom{n-(i+1)}{a-1})+F(a,b-1)$$

$$=-\sum_{i=0}^{b-1}\binom{b-1}{i}\binom{n-(i+1)}{a-1}+F(a,b-1)+F(a,b-1)$$

$$=-\sum_{i=0}^{b-1}\binom{b-1}{i}(\binom{n-i}{a-1}-\binom{n-(i+1)}{a-2})+F(a,b-1)+F(a,b-1)$$

$$=\sum_{i=0}^{b-1}\binom{b-1}{i}\binom{n-(i+1)}{a-2}+F(a,b-1)+F(a,b-1)-F(a-1,b-1)$$

$$=\dots$$

$$=F(a,b-1)+F(a,b-1)-F(a-1,b-1)+F(a-2,b-1)-F(a-3,b-1)+\dots$$

容易 $O(m^2)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int mod=998244353;
//Combinatorics
int qp(int a,int b){
	if(b<0){
		return qp(qp(a,mod-2),-b);
	}
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
int fac[3000005],inv[3000005];
void init(){
	fac[0]=1; for(int i=1;i<=3000000;i++) fac[i]=fac[i-1]*i%mod;
	inv[3000000]=qp(fac[3000000],mod-2); for(int i=2999999;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
}
int C(int i,int j){
	if(i<0||j<0||i<j) return 0;
	return fac[i]*inv[j]%mod*inv[i-j]%mod;
}
//Fast input/output
int read(){
	char c; int ans=0; int z=1;
	while(!isdigit(c=getchar()))z-=2*(c=='-');
	do{ans=(ans*10+c-'0');}while(isdigit(c=getchar()));
	return ans*z;
}
void print(int x){
	if(x<0) putchar('-');
	if(llabs(x)>=10) print(llabs(x)/10);
	putchar((llabs(x)%10)+'0');
}
void endl(){
	putchar(10);
}
int f[5005][5005];
signed main(){
	init();
	int n,m,tmp=1,ans=0; cin>>n>>m;
	f[0][0]=1;
	for(int i=1;i<=m;i++) (tmp*=(n-i+1))%=mod,f[i][0]=tmp*inv[i]%mod;
	for(int i=1;i<=m;i++){
		f[0][i]=f[0][i-1]*2%mod;
		int tmp=f[0][i-1];
		for(int j=1;j<=m;j++){
			tmp=(f[j][i-1]+mod-tmp)%mod;
			f[j][i]=(tmp+f[j][i-1])%mod;
			ans^=f[j][i];
		}
	}
	cout<<ans;
	return 0;
}

```
