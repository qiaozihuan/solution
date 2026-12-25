考虑没有向右下边的情况。

考虑 $u=\frac{x(x+1)}{2}$，不难发现其实就是卡特兰数。

考虑 $u\neq\frac{x(x+1)}{2}$，思考卡特兰数的证明方式，也就是在第一次出界之后的所有边全部翻转。


考虑坐标 $(i,j)$，利用同样的方法，在第一次出界之后所有边翻转，容易得到答案是 $\binom{i+j}{i}-\binom{i+j}{i+1}$。

考虑有向右下边的情况。枚举所有 $(i-k,j-k)$，计算到这个点的位置，然后将右下边插入即可。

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
signed main(){
	init();
	int t; cin>>t;
	while(t--){
		int n; cin>>n;
		int x,y=0;
		for(int i=1;;i++){
			if(n<=i) break;
			y++; n-=i;
		}
		x=n-1;
//		cout<<x<<" "<<y<<"\n";
		int ans=0;
		for(int l=0;l<=min(x,y);l++){
			(ans+=(C(x-l+y-l,x-l)+mod-C(x-l+y-l,x-l-1))*C(x+y-l,l))%=mod;
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```
