先别管题目里超多的计数，给定血量和类型怎么做。

把往右走的人 $i$ 看作 $b_i$ 个左括号，把不动的人 $i$ 看作 $b_i$ 个右括号。变成括号匹配，最后一定是这样：`))))((((`，即左边一些连续的不动的人，右边一些连续的往右走的人。

算贡献的话，只要这个人有一个括号剩余，则答案乘 $p_i$。

拆分一个最终化简为 `))))((((` 的序列，我们总可以找到一个唯一的分割点 $L$，使得：
- 左半部分（$1 \dots L$）完全化简为只剩 `)`，且不含任何残留的 `(`。
- 右半部分（$L+1 \dots n$）完全化简为只剩 `(`，且其在任何前缀中都不会被后续的 `)` 完全消除。

说人话，分割点 $L$ 是从左往右遍历时，未匹配的 `(` 数量最后一次归零的位置。

左半部分 DP：我们从左到右扫描，维护当前未匹配的 `(` 数量 $u$。若遇到 `)` 且数量大于 $u$，则发生“清空”，此时该位置的人幸存（贡献乘 $p_i$），随后 $u \gets 0$。若数量小于 $u$，则单纯相减 $u \gets u - a_i$。左半部分以 $u=0$ 结尾。

右半部分 DP：由于右半部分只产出幸存的 $1$（即 `(` ），左右是对称的，我们可以从右往左扫描，维护未匹配的 `)` 数量 $u$。右半部分的终点（即原序列从左数起的第 $L+1$ 步）必须是一个 `(`，且其数量必须严格大于当时累积的 $u$。

设 $dp_{i,j,k}$ 状态为枚举到第 $i$ 位时当前序列的总和 $j$ 以及未匹配的数量 $k$。当遇到 $a_i = 0$ 时，直接枚举会 $O(m^3)$，用二维前缀和（对角线、反对角线和垂直方向）可以优化成 $O(m^2)$ 转移。

时间复杂度为 $O(nm^2)$。空间把 $i$ 滚掉为 $O(m^2)$。

我们发现左右 DP 有部分是同构的，所以可以直接~~复制粘贴~~。当然有专门处理右半部分的起始边界：保证 $a_i$ 严格大于当前右向左累积的 $u$。

算出后我们分 $lans,rans$ 存一下，最后乘起来累加即是答案。

:::info[Code]

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
const int N=5e2+5;
int n,m;
int a[N],p[N];
int lans[N][N],rans[N][N];
int dp[2][N][N],f[N][N];
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int i=1;i<=n;i++)
		cin>>p[i];
	dp[0][0][0]=1;
	lans[0][0]=1;
	for(int i=1,t=1;i<=n;i++,t^=1){
		memset(dp[t],0,sizeof(dp[t]));
		if(a[i]>0){
			for(int j=0;j<=m-a[i];j++){
				for(int k=0;k<=j;k++){
					if(!dp[t^1][j][k]) continue;
					// 添加当前的括号类型 (增加未匹配数 u)
					if(k+a[i]<=m)
						dp[t][j+a[i]][k+a[i]]=(dp[t][j+a[i]][k+a[i]]+dp[t^1][j][k])%mod;
					// 消除对向的括号类型 (减少 u)
					if(a[i]>k)
						dp[t][j+a[i]][0]=(dp[t][j+a[i]][0]+dp[t^1][j][k]*p[i])%mod;
					else	dp[t][j+a[i]][k-a[i]]=(dp[t][j+a[i]][k-a[i]]+dp[t^1][j][k])%mod;
				}
			}
		}
		else{
			// a_i 未知，枚举 a_i >= 1 使得和不超过 m。使用前缀和优化至 O(m^2)
			memset(f,0,sizeof(f));
			for(int j=1;j<=m;j++)
				for(int k=1;k<=j;k++){
					f[j][k]=(f[j-1][k-1]+dp[t^1][j-1][k-1])%mod;
					dp[t][j][k]=(dp[t][j][k]+f[j][k])%mod;
				}
			memset(f,0,sizeof(f));
			for(int j=1;j<=m;j++)
				for(int k=j;k>=0;k--){
					if(k+1<=m)
						f[j][k]=(f[j-1][k+1]+dp[t^1][j-1][k+1])%mod;
					dp[t][j][k]=(dp[t][j][k]+f[j][k])%mod;
				}
			int res=0;
			for(int j=1;j<=m;j++){
				int sum=0;
				for(int k=0;k<=j-1;k++)
					sum=(sum+dp[t^1][j-1-k][k])%mod;
				res=(res+sum)%mod;
				dp[t][j][0]=(dp[t][j][0]+res*p[i])%mod;
			}
		}
		// 左边存答案直接存即可
		for(int j=0;j<=m;j++)
			lans[i][j]=dp[t][j][0];
	}
	memset(dp[0],0,sizeof(dp[0]));
	dp[0][0][0]=1;
	for(int i=n,t=1;i>=1;i--,t^=1){
		memset(dp[t],0,sizeof(dp[t]));
		// 右边存答案有点麻烦，因为要保证 a_i 严格大于当前 u
		if(a[i]>0){
			for(int j=0;j<=m-a[i];j++)
				for(int k=0;k<=j&&k<a[i];k++)
					if(dp[t^1][j][k])
						rans[i][j+a[i]]=(rans[i][j+a[i]]+dp[t^1][j][k]*p[i])%mod;
		}
		else{
			int res=0;
			for(int j=1;j<=m;j++){
				int sum=0;
				for(int k=0;k<=j-1;k++)
					sum=(sum+dp[t^1][j-1-k][k])%mod;
				res=(res+sum)%mod;
				rans[i][j]=(rans[i][j]+res*p[i])%mod;
			}
		}
		// 这部分和上面完全一样
		if(a[i]>0){
			for(int j=0;j<=m-a[i];j++){
				for(int k=0;k<=j;k++){
					if(!dp[t^1][j][k]) continue;
					if(k+a[i]<=m)
						dp[t][j+a[i]][k+a[i]]=(dp[t][j+a[i]][k+a[i]]+dp[t^1][j][k])%mod;
					if(a[i]>k)
						dp[t][j+a[i]][0]=(dp[t][j+a[i]][0]+dp[t^1][j][k]*p[i])%mod;
					else	dp[t][j+a[i]][k-a[i]]=(dp[t][j+a[i]][k-a[i]]+dp[t^1][j][k])%mod;
				}
			}
		}
		else{
			memset(f,0,sizeof(f));
			for(int j=1;j<=m;j++)
				for(int k=1;k<=j;k++){
					f[j][k]=(f[j-1][k-1]+dp[t^1][j-1][k-1])%mod;
					dp[t][j][k]=(dp[t][j][k]+f[j][k])%mod;
				}
			memset(f,0,sizeof(f));
			for(int j=1;j<=m;j++)
				for(int k=j;k>=0;k--){
					if(k+1<=m)
						f[j][k]=(f[j-1][k+1]+dp[t^1][j-1][k+1])%mod;
					dp[t][j][k]=(dp[t][j][k]+f[j][k])%mod;
				}
			int res=0;
			for(int j=1;j<=m;j++){
				int sum=0;
				for(int k=0;k<=j-1;k++)
					sum=(sum+dp[t^1][j-1-k][k])%mod;
				res=(res+sum)%mod;
				dp[t][j][0]=(dp[t][j][0]+res*p[i])%mod;
			}
		}
	}
	int ans=0;
	for(int i=0;i<=n;i++)
		for(int j=0;j<=m;j++){
			if(lans[i][j]==0)	continue;
			int res=0;
			if(i==n&&j==m)	res=1;
			if(i<n)	res=rans[i+1][m-j];
			ans=(ans+lans[i][j]*res)%mod;
		}
	cout<<ans;
	return 0;
}
```

:::
