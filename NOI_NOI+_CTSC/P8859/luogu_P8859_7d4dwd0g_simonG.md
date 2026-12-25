对于 type1 的操作，我们先考虑如何计算最少操作数。

把数从大到小插入，如果一个数插入在第一位，那么是不贡献的；反之有 $1$ 的贡献。

不妨设 $f_{i,j}$ 表示填到 $i$，贡献为 $j$ 的方案数。转移显然。

现在考虑 type2 是一个环。那么你要求的就是所有循环同构的排列中最小值为 $k$ 的排列数。

这非常难处理。所以我们改一下条件，上述贡献为 $k$ 的条件可以写成前缀最大值有 $n-k$ 个。

我们要求所有以某位置开头，绕一圈形成的排列，前缀最大值最多有 $n-k$ 个的方案数。

因为我们要计数一个环排列，所以我们得钦定一个位置。

如果钦定最后一位是 $n$，就不用绕一圈，也就是求所有后缀的前缀最大值最多有 $n-k$ 个的排列数。

我们联想到笛卡尔树之类的结构。

所有后缀的前缀最大值最多是笛卡尔树上一条到根的链最多的向左走的边数。称为“左链”的长度。

所以我们考虑笛卡尔树来做一个 dp。对于一个区间，我们枚举其最大值的位置，分成两个小区间。

因为 $n$ 被我们钦定在最优，花费了一条左走的边，直接求向左走个数最大值 $= n-k-1$ 的方案数。

所以我们设 $dp_{len,now}$ 表示长度为 $len$ 的区间，当前左链的长度最长为 $now$ 的方案数，转移前缀和优化。

复杂度 $O(n^3)$。细节看代码。

```cpp
#include<algorithm>
#include<iostream>
#include<cstdio>
#include<cstring>
#include<vector>
using namespace std;
const int mod=1e9+7,N=505;
int n,k,type,f[N][N],sum[N][N],C[N][N];
int main() {
	scanf("%d%d%d",&n,&k,&type);
	C[0][0]=1;
	for(int i=1; i<=n; i++) {
		C[i][0]=1;
		for(int j=1; j<=i; j++)
			C[i][j]=(C[i-1][j-1]+C[i-1][j])%mod;
	}
	if(type==1) {
		f[0][0]=1;
		for(int i=1; i<=n; i++)
			for(int j=0; j<=k; j++) {
				if(j) f[i][j]=(f[i][j]+1ll*f[i-1][j-1]*(i-1))%mod;
				f[i][j]=(f[i][j]+f[i-1][j])%mod;
			}
		printf("%d\n",f[n][k]);
	} else {
		int lim=n-k-2;
		f[0][0]=f[1][0]=1;
		for(int i=0; i<=lim; i++) sum[0][i]=sum[1][i]=1;
		for(int i=2; i<=n-1; i++) {
			f[i][0]=1;
			for(int t=1; t<=lim; t++) {
				for(int j=1; j<i-1; j++) {
					int ls=j,rs=i-1-j;
					int tmp=(1ll*sum[ls][t-1]*f[rs][t]+1ll*f[ls][t-1]*sum[rs][t]-1ll*f[ls][t-1]*f[rs][t]%mod)%mod;
					f[i][t]=(f[i][t]+1ll*tmp*C[i-1][ls])%mod;
				}
				f[i][t]=(f[i][t]+(f[i-1][t-1]+f[i-1][t])%mod)%mod;
			}
			sum[i][0]=f[i][0];
			for(int t=1; t<=lim; t++) sum[i][t]=(sum[i][t-1]+f[i][t])%mod;
		}
		printf("%d\n",f[n-1][lim]);
	}
	return 0;
}
```
