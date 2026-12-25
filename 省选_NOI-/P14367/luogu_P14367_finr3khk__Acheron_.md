水个题解。

一切开始之前先算一个东西：

记 $f_{i,j}$ 表示在 $i$ 行 $j$ 列里的网格放任意个帐篷，每个帐篷出口有 $4$ 个方向，并且任意两个帐篷不在同一行同一列的方案数。

可以 dp。考虑最后一行，可以不放，方案数为 $f_{i-1,j}$，也可以放一个，方案数为 $4jf_{i-1,j-1}$。

初始化 $f_{0,i}=f_{i,0}=1$。

回到正题：

发现所有帐篷只有三种放法：两个同行、两个同列、单独一个（不与其它在同行同列）。

枚举同行个数 $i$，同列个数 $j$，考虑方案数。

首先会有 $\dbinom{n}{i}\dbinom{m}{2i}\dbinom{n-i}{2j}\dbinom{m-2i}{j}$ 这四个显然的系数。

然后相当于选出 $2i$ 列分成 $i$ 组，选出 $2j$ 行分成 $j$ 组，方案数就是多重集组合数 $\dbinom{2i}{2,2\dots}\dbinom{2j}{2,2\dots}$，也就是 $\dfrac{(2i)!(2j)!}{2^{i+j}}$。

最后还有 $n-i-2j$ 行，$m-2i-j$ 列可以任意放，方案数就是 $f_{n-i-2j,m-2i-j}$。

最后别忘了减一，因为不算空。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e3+5;
const int mod=1e9+7;
int n,m,res,pes,des,ans,C[N][N],fac[N],p[N],invp[N],f[N][N];
void init(int n){
	for(int i=0;i<=n;i++){
		C[i][0]=1;
		for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
	fac[0]=p[0]=invp[0]=1;
	for(int i=1;i<=n;i++){
		fac[i]=1ll*fac[i-1]*i%mod;
		p[i]=2ll*p[i-1]%mod;
		invp[i]=500000004ll*invp[i-1]%mod;
	}
	for(int i=0;i<=n;i++) f[i][0]=f[0][i]=1;
	for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) f[i][j]=(f[i-1][j]+4ll*j*f[i-1][j-1]%mod)%mod;
}
int main(){
	scanf("%d%d",&n,&m);
	init(3000);
	for(int i=0;i<=n&&2*i<=m;i++){//枚举一行两个
		res=1ll*C[n][i]*C[m][2*i]%mod*fac[2*i]%mod*invp[i]%mod;
		for(int j=0;2*j<=n-i&&j<=m-2*i;j++){//枚举一列两个 
			pes=1ll*C[n-i][2*j]*C[m-2*i][j]%mod*fac[2*j]%mod*invp[j]%mod;
			des=f[n-i-2*j][m-2*i-j]%mod;
			ans=(ans+1ll*res*pes%mod*des%mod)%mod;
		}
	}
	printf("%d",(ans-1+mod)%mod);
	return 0;
}
```
