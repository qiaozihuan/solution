# 前言
这是一道数学 $+$ Lucas定理的题目。
## 暴力 $25$ 分
直接使用Lucas定理。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL mod=2333;
int t;
LL n,k;
LL fastpow(LL x,LL p){
	LL res=1;
	while(p){
		if(p&1) res=res*x%mod;
		x=x*x%mod;
		p>>=1;
	}
	return res;
}
LL c(LL n,LL m){
	LL res=1;
	for(int i=1,j=n;i<=m;i++,j--){
		res=res*j%mod;
		res=res*fastpow(i,mod-2)%mod;
	}
	return res;
}
LL lucas(LL n,LL m){
	if(n<mod&&m<mod) return c(n,m);
	return c(n%mod,m%mod)*lucas(n/mod,m/mod)%mod;
}
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	scanf("%d",&t);
	while(t--){
		scanf("%lld%lld",&n,&k);
		LL sum=0;
		for(int i=0;i<=k;i++) sum=(sum+lucas(n,i))%mod;
		printf("%lld\n",sum); 
	}
	return 0;
}
```
## 优化一点 $50$分
题目中告诉我们答案要模 $2333$，那么我们可以运用公式：$C_{n}^{m}=C_{n-1}^{m}+C_{n-1}^{m-1}$ 进行打表，然后再用Lucas定理。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL mod=2333;
const int N=3010;
int t;
LL n,k,c[N][N];
LL lucas(LL n,LL m){
	if(n<mod&&m<mod) return c[n][m];
	return c[n%mod][m%mod]*lucas(n/mod,m/mod)%mod;
}
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	for(int i=0;i<N;i++) c[i][0]=1ll;
	for(int i=1;i<N;i++) for(int j=1;j<=i;j++) c[i][j]=(c[i-1][j]+c[i-1][j-1])%mod;
	scanf("%d",&t);
	while(t--){
		scanf("%lld%lld",&n,&k);
		LL sum=0;
		for(int i=0;i<=k;i++) sum=(sum+lucas(n,i))%mod;
		printf("%lld\n",sum); 
	}
	return 0;
}
```
## 正解
需要一点数学推导。

设 $f(n,k)=\sum_{i=0}^{k}C_{n}^{i}$，$p=2333$。

$\begin{aligned}
  f(n,k) &=\sum_{i=0}^{k}C_{n}^{i}\\
  &= \sum_{i=0}^{k}C_{n/p}^{i/p}\times C_{n \bmod p}^{i \bmod p} \\
  &= C_{n/p}^{0} \times \sum_{i=0}^{p-1}C_{n \bmod p}^{i}+C_{n/p}^{1} \times \sum_{i=0}^{p-1}C_{n \bmod p}^{i}+ \dots +C_{n/p}^{k/p} \times \sum_{i=0}^{k \bmod p}C_{n \bmod p}^{i}\\
  &= \sum_{i=0}^{p-1}C_{n \bmod p}^{i} \times (C_{n/p}^{0}+C_{n/p}^{1}+ \dots +C_{n/p}^{k/p-1})+C_{n/p}^{k/p} \times \sum_{i=0}^{k \bmod p}C_{n \bmod p}^{i}\\
  &= f(n \bmod p,p-1) \times f(n/p,k/p-1)+C_{n/p}^{k/p} \times f(n \bmod p,k \bmod p)
\end{aligned}$

由于 $n \bmod p$ 和 $k \bmod p$ 的值小于 $2333$ 可以直接做预处理。对于最终结果 $f(n,k)$ 只需做递归就好了。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL mod=2333;
const int N=3010;
int t;
LL n,k,c[N][N],f[N][N];
LL lucas(LL n,LL m){
	if(n<mod&&m<mod) return c[n][m];
	return c[n%mod][m%mod]*lucas(n/mod,m/mod)%mod;
}
LL F(LL n,LL m){
	if(m<0) return 0;
	if(!n||!m) return 1;
	if(n<mod&&m<mod) return f[n][m];
	return (f[n%mod][mod-1]*F(n/mod,m/mod-1)%mod+lucas(n/mod,m/mod)*f[n%mod][m%mod]%mod)%mod;
}
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	for(int i=0;i<N;i++) c[i][0]=c[i][i]=1ll;
	for(int i=1;i<N;i++) for(int j=1;j<i;j++) c[i][j]=(c[i-1][j]+c[i-1][j-1])%mod;
	for(int i=0;i<N;i++) f[i][0]=1;
	for(int i=0;i<N;i++) for(int j=1;j<N;j++) f[i][j]=(c[i][j]+f[i][j-1])%mod;
	scanf("%d",&t);
	while(t--){
		scanf("%lld%lld",&n,&k);
		printf("%lld\n",F(n,k)); 
	}
	return 0;
}
```
