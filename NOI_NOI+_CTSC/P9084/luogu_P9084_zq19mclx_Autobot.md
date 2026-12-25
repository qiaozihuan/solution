首先容易发现 $k>\log n$ 时无解，因为每次删除至少会删除 $\dfrac{n}{2}$ 个数。

考虑对于一个排列，怎样求出进行操作的次数。

我们发现对于一个排列而言，它的最大值是无法为删除的。

这启示我们可以把最大值提出来，这样就分成了左右两个区间，分别进行考虑且互不影响。

这还是难以进行刻画，然而我们注意到这恰恰符合笛卡尔树的性质。

对于一个排列，建出对应的笛卡尔树。对于点 $i$，其子树形成的区间对应的最大值就是 $i$。

若点 $i$ 的左右子树其中一个被删除，那么 $i$ 也会被删除。

具体地，设 $f_i$ 为 $i$ 子树被删除的操作次数。有

$$
f_i=\max(f_{l_i},f_{r_i},\min(f_{l_i},f_{r_i})+1)
$$

值得注意的是，如果 $i$ 是边界，那么必须要左右子树均被删除。

那么接下来考虑根据判定条件求答案。

设 $dp_{i,t,0/1}$ 表示笛卡尔树大小为 $i$，删除的操作次数为 $j$，是否为边界的方案数。

转移考虑枚举左子树的大小 $L$，则右子树大小 $R=i-L-1$，再枚举左右子树操作次数 $t_l$ 和 $t_r$，则 $t=\max(t_l,t_r,\min(t_l,t_r)+1)$。

对于 $dp_{i,t,0}$，有

$$
dp_{i,t,0}\longleftarrow dp_{L,t_l,0}\times dp_{R,t_r,0}\times \dbinom{i-1}{L}
$$

其中 $\dbinom{i-1}{L}$ 表示左子树的编号组成的方案数。

对于 $dp_{i,t,1}$，有

$$
dp_{i,t,1}\longleftarrow dp_{L,t_l,1}\times dp_{R,t_r,0}\times \dbinom{i-1}{L}
$$

左子树是边界和右子树是边界本质上没有区别，这里不妨钦定左子树为边界。

求最终答案同样的考虑枚举最大值，简单统计即可，时间复杂度 $O(n^2k^2)$，最大为 $O(n^2\log^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,m;
long long C[1010][1010],mod;
__int128 dp[1010][15][2];
int main(){
	scanf("%lld%lld%lld",&n,&m,&mod);
	if(m>10){printf("0");return 0;}
	C[0][0]=1;
	for(int i=1;i<=n;i++){
		C[i][0]=1;
		for(int j=1;j<=i;j++)C[i][j]=(C[i-1][j-1]+C[i-1][j])%mod;
	}
	dp[0][0][0]=dp[0][0][1]=1;
	for(int i=1;i<=n;i++){
		for(int L=0;L<i;L++){
			for(int tl=0;tl<=m;tl++){
				for(int tr=0;tr<=m;tr++){
					long long t=max(tl,max(tr,min(tl,tr)+1)),R=i-L-1;
					dp[i][t][0]+=dp[L][tl][0]*dp[R][tr][0]%mod*C[i-1][L]%mod;
					t=max(tl,tr+1);
					dp[i][t][1]+=dp[L][tl][1]*dp[R][tr][0]%mod*C[i-1][L]%mod;
				}
			}
		}
		for(int t=0;t<=m;t++)dp[i][t][0]%=mod,dp[i][t][1]%=mod;
	}
	long long ans=0;
	for(int i=1;i<=n;i++){
		for(int tl=0;tl<=m;tl++){
			for(int tr=0;tr<=m;tr++){
				if(tl!=m&&tr!=m)continue;
				ans+=dp[i-1][tl][1]*dp[n-i][tr][1]%mod*C[n-1][i-1]%mod;
				ans%=mod;
			}
		}
	}
	printf("%lld",ans);
	return 0;
}
```
