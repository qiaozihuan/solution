妙妙题。

先考虑没有竖着的长方形的情况。

用 $m$ 个长方形填满 $2\times n$ 的方格的情况。

发现如果不填，会有两个 $1\times n$ 的方格，每插一块板，就会多一个长方形，共有 $2\times n-2$ 个地方可以插板，所以方案为 $\binom{2\times n-2}{m-2}$。

设选择了 $i$ 个竖着的长方形，将方格分成了 $j$ 个长方形，运用插板法，在每个竖着的长方形的左右两边都可以插入一个长方形，方案数为 $\binom{i+1}{j}$。

接着将 $2\times (n-i)$ 的方格分给 $j$ 个长方形，方案为 $\binom{n-i-1}{j-1}$。

然后考虑 $j$ 个长方形该怎么填，这是一个范德蒙德卷积的形式，方案为 $\binom{2\times(n-i-j)}{k-i-2\times j}$。

特殊情况，当 $n=k$ 时，可以全填竖着的长方形。

答案为 $\sum\limits_{i=0}^n\sum\limits_{j=1}^n\binom{2\times(n-i-j)}{k-i-2\times j}\times\binom{n-i-1}{j-1}\times\binom{i+1}{j}+[n=k]$。


```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=4e7+5;
const int inf=4e7;
const int mod=998244353;
int n,k,ans=0,fac[N],inv[N];
int ksm(int a,int b){
	int sum=1;
	while(b){
		if(b&1)sum=1ll*sum*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return sum;
}
int c(int n,int m){
	if(n<0||m<0||n<m)return 0;
	return 1ll*(1ll*fac[n]*inv[m]%mod)*inv[n-m]%mod;
}
int main(){
	fac[0]=1;
	for(int i=1;i<=inf;i++)fac[i]=1ll*fac[i-1]*i%mod;
	inv[inf]=ksm(fac[inf],mod-2);
	for(int i=inf-1;i>=0;i--)inv[i]=1ll*inv[i+1]*(i+1)%mod;
	cin >>n>>k;
	for(int i=0;i<=k;i++){
		for(int j=0;j<=k;j++){
			int cnt=1ll*(1ll*c(2*n-2*i-2*j,k-i-2*j)*c(n-i-1,j-1)%mod)*c(i+1,j)%mod;
			ans=(ans+cnt)%mod;
		}
	}
	cout <<(ans+(n==k))%mod;
	return 0;
}

```
