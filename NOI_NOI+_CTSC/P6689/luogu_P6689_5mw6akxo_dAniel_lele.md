考虑 $dp_{i,j}$ 表示用了 $i$ 次有效操作，有 $j$ 个右括号的概率。

* $dp_{i,j}\times\frac{n}{j}\to dp_{i,j-1}$；
* $dp_{i,j}\times\frac{n-j}{j}\to dp_{i+1,j+1}$。

不难发现所有有 $j$ 个右括号的序列在 $dp_{k,j}$ 中随机。

将 `(` 看作 $1$，`)` 看作 $-1$，枚举右括号数量与前缀和的 $\min$，分别记为 $j,p$。问题转化为从 $(0,0)$ 每次走到 $(x+1,y+1)$ 或 $(x+1,y-1)$ 走到 $(n,n-2j)$ 且不碰到 $y=-p-1$ 的方案数，显然可以反射法解决。

总复杂度 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
const int mod=998244353;
int qp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
int f[5005][5005],C[5005][5005],invC[5005];
int binom(int i,int j){
	if(i<0||j<0||i<j) return 0;
	return C[i][j];
}
signed main(){
	for(int i=0;i<=5000;i++) C[i][0]=1;
	for(int i=1;i<=5000;i++) for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
    int n,k; cin>>n>>k;
    for(int i=0;i<=n;i++) invC[i]=qp(C[n][i],mod-2);
    int invn=qp(n,mod-2);
    f[0][0]=1;
    for(int i=0;i<k;i++){
    	for(int j=n;j>=0;j--){
    		if(j!=0) (f[i][j-1]+=f[i][j]*invn%mod*j)%=mod;
    		if(j!=n) (f[i+1][j+1]+=f[i][j]*invn%mod*(n-j))%=mod;
		}
	}
	int ans=0;
	for(int i=0;i<=n;i++){
		//to (n,n-2i)
		for(int j=-i+1;j<=min(0ll,n-2*i);j++){
			//to (n,2j-(n-2i)-2)
			(ans+=f[k][i]*invC[i]%mod*(binom(n,i)-binom(n,i+j-1)+mod)%mod)%=mod;
		}
	}
	cout<<ans*2%mod;
	return 0;
}
```
