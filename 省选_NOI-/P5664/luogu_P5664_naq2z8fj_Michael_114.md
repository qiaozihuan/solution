这道题很有难度，~~本人卡了3天才做出来~~。

如果只有第一个和第二个限制，怎么做？在每一个烹饪方法中，选择出至多一个菜，也可以不选。因为这些选择是独立的，所以可以用乘法原理叠加。

第 $i$ 个烹饪方法总共可以得到 $\sum_{j = 1}^{m} a_{i,j}$ 个物品，由于可以不选，对乘积贡献为 $1 +\sum_{j = 1}^{m} a_{i,j}$ 。对所有 $i$ 相乘得到 $\prod_{i=1}^n (1 +\sum_{j = 1}^{m} a_{i,j}) $ 。但如果所有烹饪方法都不选，就违反了限制 $1$ ，因此答案需要在此基础上减一，即 $\prod_{i=1}^n (1 +\sum_{j = 1}^{m} a_{i,j})-1$ 。将这些方案设为全集，那么违反限制 $3$ 的方案与满足限制 $3$ 的方案互为补集。要求解后者，只需求出前者即可。

接下来，去除违反限制 $3$ 的方案。发现最多有一个食材出现次数大于 $\lfloor \frac{k}{2} \rfloor$ ，否则菜肴的总数至少为 $(\lfloor \frac{k}{2} \rfloor+1) \times 2 > k$ ，矛盾。于是，可以直接枚举哪个食材被用大于 $\lfloor \frac{k}{2} \rfloor$ 次。考虑动态规划，令该食材为 $x$ ， $dp_{i,k,c}$ 表示前 $i$ 个烹饪方法，总共选出来 $k$ 个菜，其中 $c$ 个菜用食材 $x$ 。枚举所有烹饪方法、菜肴数量和使用食材 $x$ 的菜的数量，尝试转移。由于每一个烹饪方法至多选一个食材，所以要么选一个食材，要么什么都不选。

1. 如果选一个食材，转移为：如果 $j = x$ ，则共 $a_{i,j} \times dp_{i-1,k-1,c-1}$ 种；如果 $j \ne x$ ，则共 $a_{i,j} \times dp_{i-1,k-1,c}$ 种。
2. 如果什么都不选，共 $dp_{i-1,k,c}$ 种。

最后，对所有 ${c,k}$ 的 $dp_{n,k,c}$ 求和，其中 $c > \lfloor \frac{k}{2} \rfloor$ 且 $0<k$ 。这样，时间复杂度为 $O(m \times n^3m)$ （因为 $k$ 和 $c$ 的范围都在 $n$ 以内）不可接受。

考虑 $c>\lfloor \frac{k}{2} \rfloor$ 实际上意味着什么。注意，这条件等价于 $c>\lfloor \frac{k}{2} \rfloor$ ：

1. 如果 $k$ 是偶数，则 $\lfloor \frac{k}{2} \rfloor = \frac{k}{2}$ 。
2. 如果 $k$ 是奇数， $c>\frac{k}{2}-\frac{1}{2}$ ，对于整数 $c$ 这等价于 $c>\frac{k}{2}$ 。

整理表达式，得到 $2c - k > 0$ ，或者 $c-(k-c)>0$ 。这的实际意义是 $j=x$ 的物品数量，减掉 $j \ne x$ 的物品数量，大于 $0$ 。所以只需要关心这两个值的差，而不关心菜肴的数量。动态规划就可以进行以下的修改：

  当烹饪方法为 $i$ ，食材为 $j$ ，转移为：
1.   如果 $j=x$ ，则 $dp_{i,Δc+1} ← a_{i,j} \times dp_{i-1,Δc}$ （代表将 $a_{i,j} \times dp_{i-1,Δc}$ 加到 $dp_{i,Δc+1}$ ）。
2.   如果 $j \ne x$ ，则 $dp_{i,Δc-1} ← a_{i,j} \times dp_{i-1,Δc}$ 。

当不选， $dp_{i,Δc} ← dp_{i-1,Δc}$ 。最后对所有正整 $Δ$ 取 $dp_{n,Δc}$ 之和。

注意优化到这里就可以把很多转移累积到一起。不必枚举所有 $j$ ，而可以直接分 $j=x$ ， $j\ne x$ 与不选这三个方式转移：
1. 对于 $j=x$ ， $dp_{i,Δ+1}← a_{i,x}dp_{i-1,Δ}$ 。
2. 对于 $j\ne x$ ， $dp_{i,Δ-1}←(-a_{i,x}+\sum_{j = 1}^{m} a_{i,j})dp_{i-1,Δ}$ 。
3. 对于不选， $dp_{i,Δ}←dp_{i-1,Δ}$ 。

虽然最终 $Δc$ 只取正的部分，在中途， $Δc$ 为负也可以对答案贡献，所以需要同时维护正和负 $Δc$ 。由于坐标可能为负，因此可以将其加上一个数，以保证坐标为正。在本蒟蒻的代码里，我加的是 $101$ ，大家可以另寻己见，但切记数组一定不要越界。

最终时间复杂度为 $O(n
^2m)$ 。参考代码如下：


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define maxn 105
#define maxm 2005
const int mod = 998244353;
int s[maxn];
int a[maxn][maxm];
int dp[maxn][maxn<<1];
int ops,mats;
int prod = 1;
int main(){
	cin>>ops>>mats;
	for(int i = 1;i<=ops;i++){
		for(int j = 0;j<mats;j++){
			cin>>a[i][j];
			s[i] = (s[i]+a[i][j])%mod;
		}
		prod = 1ll*prod*(s[i]+1)%mod;
	}
	int ans = (prod+mod-1)%mod;
	for(int x = 0;x<mats;x++){
		memset(dp,0,sizeof(dp));
		dp[0][0+101] = 1;
		int no = 0;
		for(int i = 1;i<=ops;i++){
			int re = (s[i]+mod-a[i][x])%mod;
			for(int d = 1;d<=201;d++){
				dp[i][d+1] = (dp[i][d+1]+1ll*a[i][x]*dp[i-1][d])%mod;
				dp[i][d-1] = (dp[i][d-1]+1ll*re*dp[i-1][d])%mod;
				dp[i][d] = (dp[i][d]+dp[i-1][d])%mod;
			}
		}
		for(int d  =1;d<=ops;d++){
			no = (no+dp[ops][d+101])%mod;
		}
		ans = (ans+mod-no)%mod;
	}
	cout<<ans<<endl;
	return 0;
}
```

管理大大求过，qwq。
