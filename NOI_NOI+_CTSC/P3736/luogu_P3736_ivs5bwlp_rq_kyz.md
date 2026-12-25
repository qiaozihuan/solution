# 【题解】 P3736 [HAOI2016] 字符合并

### 传送门

[P3736 [HAOI2016] 字符合并](https://www.luogu.com.cn/problem/P3736)

---

### 题意

给定一个长度为 $n$ 的 `01` 字符串，进行若干次操作，每次将连续 $k$ 个字符合并，已知每种合并之后的字符和价值，问最大价值为多少。

---

### 分析

首先我们需要知道一段长度为 $len$ 的 `01` 字符串合并后的长度 $len1$ 为多少。每一次我们合并时，会把长度为 $k$ 的字符串变为长度为 $1$ 的字符串，也就是将长度减去 $k-1$。所以我们可以得到公式：

$len1=(len-1)\bmod(k-1)+1$。

然后，我们就可以推导状态转移方程。本题数据范围很小，所以我们可以使用区间 DP 和状态压缩 DP，$dp_{l,r,s}$ 表示 $l$ 到 $r$ 这段区间合并为 $s$ 的最大价值。转移时，我们可以考虑最后一位，将最后一位从 $s$ 中单独分出来，分成两端分别进行递推。这样是可以保证正确性的，因为前面的 $len1-1$ 位又会被同样的分割，所以方案不会遗漏。

所以状态转移方程为：

$dp_{l,r,s}=\max(dp_{l,r,s},dp_{l,i,s\div2}+dp_{i+1,r,s\bmod2})$

（$i$ 为循环的中间节点。）

但是这样会 TLE，因为时间复杂度为 $O(n^32^k)$。我们可以想到，中间节点 $i$ 不需要从 $l$ 到 $r-1$ 全部循环，只需要循环那些合并之后长度为 $len1-1$ 的 $i$ 就可以了。另外，我们的 $s$ 可以循环去掉末位之后的 $s$，在更新时分别更新最后一位为 $0$ 或 $1$ 两种情况。

最终的状态转移方程为：

$dp_{l,r,s\times2}=\max(dp_{l,r,s\times2},dp_{l,i,s}+dp_{i+1,r,0})$

$dp_{l,r,s\times2+1}=\max(dp_{l,r,s\times2+1},dp_{l,i,s}+dp_{i+1,r,1})$

（$s$ 是去掉末位之后的 $s$。）

---

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll a[301];
ll v[1<<8],w[1<<8];
ll dp[301][301][1<<8];
int main(){
	ll n,k;
	scanf("%lld%lld",&n,&k);
	for(ll i=1;i<=n;i++)
		scanf("%lld",&a[i]);
	for(ll s=0;s<(1<<k);s++)
		scanf("%lld%lld",&v[s],&w[s]);
	for(ll l=1;l<=n;l++)
		for(ll r=1;r<=n;r++)
			for(ll s=0;s<(1<<k);s++)
				dp[l][r][s]=-1e18;
	for(ll l=1;l<=n;l++)
		dp[l][l][a[l]]=0;//初始化
	for(ll len=2;len<=n;len++)
		for(ll l=1,r=len;r<=n;l++,r++){
			ll len1=(len-1)%(k-1)+1;
			for(ll i=r-1;i>=l;i-=k-1)//循环中间节点，保证l~i区间合并后长度为len1-1
				for(ll s=0;s<(1<<(len1-3+k)%(k-1)+1);s++){//循环前len1-1位的情况
					//这里的“(len1-3+k)%(k-1)+1”等价与“len1-1==0?k-1:len1-1”，请读者自行思考公式推导方法
					dp[l][r][s<<1]=max(dp[l][r][s<<1],dp[l][i][s]+dp[i+1][r][0]);
					dp[l][r][s<<1|1]=max(dp[l][r][s<<1|1],dp[l][i][s]+dp[i+1][r][1]);
				}
			if(len1==1){//当合并后长度为1时，需要单独处理，注意要用临时数组存储
				ll ls[2];
				ls[0]=ls[1]=-1e9;
				for(ll s=0;s<(1<<k);s++)
					ls[v[s]]=max(ls[v[s]],dp[l][r][s]+w[s]);
				dp[l][r][0]=max(dp[l][r][0],ls[0]);
				dp[l][r][1]=max(dp[l][r][1],ls[1]);
			}
		}
	ll ans=-1e18;
	for(ll s=0;s<(1<<(n-1)%(k-1)+1);s++)
		ans=max(ans,dp[1][n][s]);//统计答案
	printf("%lld",ans);
	return 0;
}
```
