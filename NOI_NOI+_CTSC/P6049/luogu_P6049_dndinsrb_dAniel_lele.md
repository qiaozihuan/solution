考虑 $dp_{i,j}$，表示 $i$ 个点的所有子树中，有 $j$ 种不同权值的方案数。也就是说，我们只关心权值的相对大小，而不关心究竟最大权值是多少。

不难发现答案就是 $\sum_{j=1}^ndp_{n,j}\binom{m}{j}$。

考虑转移，记录一个 $f_{i,j}$ 表示一些子树大小总和为 $i$，$j$ 种不同权值的方案数。直接转移需要枚举两边子树大小，分别不同权值数和共用的权值数，是 $O(n^5)$ 的。

考虑优化，利用容斥的思想，重新定义 $f_{i,j}$ 表示一些子树大小总和为 $i$，所有权值在钦定的 $j$ 种不同权值内的方案数。此时我们可以直接将相同的 $j$ 的 $f_{i,j}$ 转移。同时维护一个 $g_{i,j}$ 表示 $i$ 个点的所有子树中，所有权值在钦定的 $j$ 种不同权值内的方案数。根据有标号的树计数的转移方式，每次在 $f_{i,j}$ 上拼上一个 $g_{i',j}$ 转移到 $f_{i+i',j}$。转移 $dp_{i,j}$ 时只需要将 $f_{i-1,j}$ 容斥一遍即可。总复杂度 $O(n^3)$。

理论上来讲 $f_{i,j}$，$g_{i,j}$ 的转移和每一位的容斥都可以利用半在线卷积做到 $O(n^2\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int mod=998244353;
int dp1[405][405],dp2[405][405],dp3[405][405],C[405][405];
int qp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
signed main(){
	for(int i=0;i<=400;i++) C[i][0]=1;
	for(int i=1;i<=400;i++) for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	int n,m; cin>>n>>m;
	dp1[1][1]=1;
	for(int i=1;i<=n;i++) dp2[1][i]=i;
	for(int i=2;i<=n;i++){
		int tmp[405];
		tmp[0]=0;
		for(int j=1;j<=n;j++){
			tmp[j]=(dp2[i-1][j]+dp3[i-1][j])%mod;
		}
		for(int j=1;j<=n;j++){
			for(int k=j-1;k>=1;k--){
				(tmp[j]+=tmp[k]*C[j][k]%mod*(mod-1))%=mod;
			}
		}
		for(int j=1;j<=n;j++){
			(dp1[i][j]+=(tmp[j]+tmp[j-1])*i)%=mod;
		}
		for(int j=1;j<=n;j++){
			for(int k=j;k<=n;k++){
				(dp2[i][k]+=dp1[i][j]*C[k][j])%=mod;
			}
		}
		for(int j=1;j<=n;j++){
			for(int k=1;k<i;k++){
				(dp3[i][j]+=(dp2[k][j]+dp3[k][j])*dp2[i-k][j]%mod*C[i-1][k])%=mod;
			}
		}
	}
	int ans=0,tot=1;
	for(int i=1;i<=n;i++){
		(tot*=(m-i+1))%=mod;
		(tot*=qp(i,mod-2))%=mod;
		(ans+=dp1[n][i]*tot)%=mod;
	}
	cout<<ans;
	return 0;
}
```
