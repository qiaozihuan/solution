设 $f_k = \sum_{i=1}^n i^k a^i$。

考虑扰动得出 $f_k$ 的递推式。

$$
\begin{aligned}
f_k &= \sum_{i=1}^n i^k a^i \\
&= \sum_{i=1}^n (i+1)^k a^{i+1}-(n+1)^k a^{n+1}+a \\
&= \sum_{i=1}^n a^{i+1} \sum_{j=0}^k {k\choose j} i^j - (n+1)^k a^{n+1} + a \\
&= \sum_{j=0}^k a {k\choose j} \sum_{i=1}^n a^{i+1} i^j  - (n+1)^k a^{n+1}+a \\
&= \sum_{j=0}^k a {k\choose j} f_j - (n+1)^k a^{n+1}+a \\
&= \sum_{j=0}^{k-1} a {k\choose j} f_j + a f_k - (n+1)^k a^{n+1} + a 
\end{aligned}
$$

显然 $f_k = \frac{(n+1)^k a^{n+1} -a -\sum_{j=0}^{k-1} a {k\choose j}f_j}{a-1}$。

但是对于 $a=1$ 上面的式子就无法计算了，但是 $(n+1)^k - 1 - \sum_{j=0}^{k-1} {k\choose j}f_j=0$。

相当于 $f_{k-1} = \frac{(n+1)^{k+1} -1 - \sum_{j=0}^{k-2} {k\choose j} f_{j}}{k}$，也是可以递推计算的。

最后预处理组合数 $O(k^2)$ 递推即可。



```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
inline int read(){
	char c=getchar();
	int f=1,ans=0;
	while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
const int N=2e3+10,mod=1e9+7;
inline void add(int &x,int y){x=(x+y)%mod;}
int n,a,k,f[N],c[N][N];
inline int qpow(int a,int b){a%=mod;int s=1;while(b){if (b&1) s=s*a%mod;a=a*a%mod;b>>=1;}return s;}
void exgcd(int a,int b,int &x,int &y){if (!b) x=1,y=0;else exgcd(b,a%b,y,x),y-=a/b*x;}
inline int inv(int a){int x,y;exgcd(a,mod,x,y);return (x%mod+mod)%mod;}
main(){
	n=read(),a=read(),k=read();
	c[0][0]=1;for (int i=1;i<=k+1;i++){c[i][0]=1;for (int j=1;j<=i;j++) c[i][j]=(c[i-1][j]+c[i-1][j-1])%mod;}
	if (a==1){
		f[0]=n%mod;
		for (int i=1;i<=k;i++){
			f[i]=(qpow(n+1,i+1)-1+mod)%mod;
			for (int j=0;j<i;j++) add(f[i],mod-c[i+1][j]*f[j]%mod);
			f[i]=f[i]*inv(i+1)%mod;
		}
		cout <<f[k]<<endl;
		return 0;
	}
	f[0]=(qpow(a,n+1)-a+mod)*inv(a-1)%mod;
	for (int i=1;i<=k;i++){
		f[i]=(qpow(n+1,i)*qpow(a,n+1)%mod-a+mod)%mod;
		for (int j=0;j<i;j++) add(f[i],mod-a*c[i][j]%mod*f[j]%mod);
		f[i]=f[i]*inv(a-1)%mod;
	} 
	cout <<f[k]<<endl;
	return 0;
}
```
