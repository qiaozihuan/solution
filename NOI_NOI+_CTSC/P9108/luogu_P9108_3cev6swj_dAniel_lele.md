考虑 $dp_{i,j,k}$ 表示看到第 $i$ 列，涂了 $j\sim k$ 行的方案数。

考虑 $j\sim k$ 转移到 $j'\sim k'$ 有哪些情况：

* $j'\leq j$，$k\leq k'$；
* $j<j'\leq k'<k$；
* $j<j'\leq k$，$k\leq k'$；
* $j'\leq j$，$j\leq k'<k$。

分别使用前缀和/差分即可在 $O(nm^2)$ 时间内解决。

考虑优化，设 $dp_{i,j}$ 表示看到第 $i$ 列，对于所有 $k$，涂了 $k\sim j$ 行的方案数之和。考虑转移：

* $dp_{i,j}\times j\to dp_{i,k}$，其中 $j\leq k$；
* $dp_{i,j}\times k\to dp_{i,k}$，其中 $j>k$；

然而，在第二种转移中，$k<k'\leq j$ 的涂了 $k'\sim j$ 行的方案数应当被扣减。不难发现被扣减的其实是以 $j>k$ 的所有 $j$ 为左端点的方案。由对称性可以转化为 $j\leq m-k$ 的 $dp_{i,j}$ 之和。扣减即可。

可以使用前缀和优化到 $O(nm)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
int dp[10000005],tmp[10000005];
signed main(){
	int n,m,mod; cin>>n>>m>>mod;
	for(int i=1;i<=m;i++) dp[i]=i;
	for(int i=2;i<=n;i++){
		for(int j=1;j<=m;j++) tmp[j]=0;
		int prex=0,prey=0,prez=0;
		for(int j=1;j<=m;j++){
			(prex+=dp[j])%=mod;
			(prey+=dp[j]*j)%=mod;
			(prez+=dp[m-j+1])%=mod;
			tmp[j]=(prey+(prez-prex+mod)*j)%mod;
		}
		for(int j=1;j<=m;j++) dp[j]=tmp[j];
	}
	int ans=0;
	for(int j=1;j<=m;j++) (ans+=dp[j])%=mod;
	cout<<ans;
	return 0;
}

```
