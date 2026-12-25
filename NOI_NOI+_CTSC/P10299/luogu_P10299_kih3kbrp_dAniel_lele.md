显然每个连通块的平均值是确定的，考虑计算出来，并化为整数（即，乘 $2n$）。

考虑 $dp_{i,0/1/2}$ 表示 $i$ 列前缀，本列与下一列任意/第一行向外连接/第二行向外连接时，最多分成多少个块。

考虑枚举两行中距离 $i$ 最近的一个结束点，该结束点在第一行/第二行。然后判断一下该行加进去，是否可以得到前缀和之和为 $0$。同时，也可以将两行放开并延伸至下一列。

这样做是 $O(n^2)$ 的，考虑优化。

注意到对于同行的一个连续段，相同前缀和的位置对后面的影响相同。对于一个跨越两行的连续段的最后一小段，另一行前缀和的相反数位相同的位置对后面的影响也相同。故记 $mpa_i$ 表示第一行可以转移到前缀和为 $i$ 位置的 $dp_j$ 的 $\max$，$mpb_i$ 同理。

此时 $dp_{i,1/2}$ 可以省去，借用 $mpa,mpb$ 进行转移即可。$dp_{i,0}$ 以下简写为 $dp_i$。

显然 $dp_i\to dp_{i+1}$，$mpa_{prea_i}+1\to dp_{i+1}$，$mpb_{preb_i}+1\to dp_{i+1}$。

分为以下两种情况转移：

* $prea_i+preb_i=0$ 时：

此时显然会选择上下两列都不与后面连通。故可以将新的 $dp_i$ 赋值为已经进行前序转移的 $dp_i$ 与 $mpa_{prea_i}$ 与 $mpb_{preb_i}$ 的最大值加一。

* $prea_i+preb_i\neq0$ 时：

此时上下两行至少连出去一个。如果说都连出去已经在 $dp_i\to dp_{i+1}$ 中转移了。考虑只连出去一个，不妨以第一行为例。也就是说，$prea_j+preb_i=0$，即 $prea_j=-preb_i$，于是 $dp_i\to mpa_{-preb_i}$。当然，我们也接受刚刚连了一个到 $i$ 列截止的第二行的转移，即 $mpb_{preb_i}+1\to mpa_{-preb_i}$。

同时，还有一种转移以上两种情况同时需要，即，以第一行或第二行第 $i$ 列为开头，连出去一个连续段。对于第一行来说就是 $\max(mpa_{prea_i}+1,dp_i)\to mpa_{prea_i}$。

总复杂度 $O(n\log n)$，可以使用更加快速的哈希表（例如，`gp_hash_table` 期望 $O(1)$）做到 $O(n)$。

```cpp

#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
int a[1000005],b[1000005];
int prea[1000005],preb[1000005];
int dp[1000005];
unordered_map<int,int> mpa,mpb;
unordered_map<int,int> tga,tgb;
signed main(){
	int n,sum=0; cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],sum+=a[i],a[i]*=2*n;
	for(int i=1;i<=n;i++) cin>>b[i],sum+=b[i],b[i]*=2*n;
	for(int i=1;i<=n;i++) a[i]-=sum,prea[i]=prea[i-1]+a[i];
	for(int i=1;i<=n;i++) b[i]-=sum,preb[i]=preb[i-1]+b[i];
	tga[0]=1,tgb[0]=1;
	for(int i=1;i<=n;i++){
		if(tga[prea[i]]) dp[i+1]=max(dp[i+1],mpa[prea[i]]+1);
		if(tgb[preb[i]]) dp[i+1]=max(dp[i+1],mpb[preb[i]]+1);
		dp[i]=max(dp[i],dp[i-1]);
		if(prea[i]+preb[i]==0){
			if(tga[prea[i]]) dp[i]=max(dp[i],mpa[prea[i]]+1);
			if(tgb[preb[i]]) dp[i]=max(dp[i],mpb[preb[i]]+1);
			dp[i]++;
			if(!tga[prea[i]]) tga[prea[i]]=1,mpa[prea[i]]=dp[i];
			else mpa[prea[i]]=max(dp[i],mpa[prea[i]]+1);
			if(!tgb[preb[i]]) tgb[preb[i]]=1,mpb[preb[i]]=dp[i];
			else mpb[preb[i]]=max(dp[i],mpb[preb[i]]+1);
		}
		else{
			if(!tga[-preb[i]]) tga[-preb[i]]=1;
			mpa[-preb[i]]=max(mpa[-preb[i]],dp[i]);
			if(tgb[preb[i]]) mpa[-preb[i]]=max(mpa[-preb[i]],mpb[preb[i]]+1);
			if(!tgb[-prea[i]]) tgb[-prea[i]]=1;
			mpb[-prea[i]]=max(mpb[-prea[i]],dp[i]);
			if(tga[prea[i]]) mpb[-prea[i]]=max(mpb[-prea[i]],mpa[prea[i]]+1);
			if(!tga[prea[i]]) tga[prea[i]]=1,mpa[prea[i]]=dp[i];
			else mpa[prea[i]]=max(dp[i],mpa[prea[i]]+1);
			if(!tgb[preb[i]]) tgb[preb[i]]=1,mpb[preb[i]]=dp[i];
			else mpb[preb[i]]=max(dp[i],mpb[preb[i]]+1);
		}
	}
	cout<<dp[n];
	return 0;
}```
