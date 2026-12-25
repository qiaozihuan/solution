### 题意：
给定长度为 $n$ 的一个 $x$ 数组和一个 $y$ 数组，任意一个长度为 $n$ 的排列 $p$，会从前往后遍历，对于第 $i$ 个位置，若 $i\ge x_{p_i}$ 或第 $i$ 个位置前面放的最大值 $maxn\ge y_{p_i}$，那么将 $a_i$ 变为 $p_i$。求所有排列 $p$ 中有多少个可以使 $a$ 成为排列。

### 题目分析：
由于要使 $a$ 成为排列，那么说明所有 $p_i$ 都要满足使 $a_i$ 更新为 $p_i$ 的条件，即 $x_{p_i}\le i$ 或者 $y_{p_i}\le maxn$，那么问题就转化为求均满足条件的排列 $p$ 的个数。由于条件只和当前填到那个位置和前面填的最大值有关，那么我们可以涌动太规划，设 $dp_{i,j}$ 表示已经填了 $i$ 个数最大值是 $j$ 的方案数。

我们考虑 $dp_{i}$ 肯定是从 $dp_{i-1}$ 转移过来，那么对于同一个 $j$ 有两种可能转移：

第一种是当前填的数就是最大值 $j$，这种情况需要判断 $j$ 的可行性，若 $i\ge x_j$ 就直接填，转移方程为：
$$dp_{i,j}\leftarrow \sum_{k=1}^{j-1}{dp_{i-1,k}}$$
否则就只能从 $k\ge y_j$ 的转移，方程式为：
$$dp_{i,j}\leftarrow \sum_{k=y_i}^{j-1}{dp_{i-1,k}}$$
由于以上两个转移都是从上一个的连续一段转移过来的，我们直接前缀和就可以做到 $O(n^2)$。

第二种是当前填的数小于最大值 $j$，我们需要求出能选的个数，即满足 $v<j$ 且满足 $y_v\le j$ 和 $x_v\le i$ 的 $v$ 的个数，我们设这个个数为 $num$，那么状态转移方程即为：
$$dp_{i,j}\leftarrow dp_{i-1,j}\times num$$
我们现在考虑如何在 $O(n^2)$ 内的时间复杂度求出这个个数。如果我们直接正着求，我们发现这个不等式是不好转化的，那我们逆向思维先求出不合法的个数，即满足 $v<j$ 且 $y_v>j$ 且 $x_v>i$ 的个数，然后用总的来减。我们发现前两个不等式有一个中间项 $j$，那么他们是可以合并的，即为 $y_v>v+1$。我们将满足条件的 $y_v$ 加入一个桶，先枚举 $i$，维护一个 $c$ 表示对于当前 $i$ 时，不合法的个数。遍历 $j$，对于每个 $j$ 判断是否是不合法的，即当 $x_j>i$ 且 $y_j>j+1$ 时，让不合法个数 $c$ 加一。然后遍历第 $j+1$ 个桶中元素，$j+1$ 时它们都会变得合法，我们需要减去之前加入过的数，即 $x_k>i$ 的个数。

预处理完后我们就可以在动态规划时，算出合法个数，即为 $j-1-bad_{i,j}-(i-2)$，总共小于 $j$ 的有 $j-1$ 个，有 $bad_{i,j}$ 个不合法不能选，前面有 $i-2$ 个已经填过了不能选。

### 代码：
```cpp

#include<bits/stdc++.h>
using namespace std;
#define ll long long 
const int N=5e3+10,mod=998244353;
int t,n,x[N],y[N],sum[N];
ll dp[N][N],bad[N][N];
vector<int> g[N];
signed main(){
	// step 1、读题、声明变量
	cin.tie(0);cout.tie(0);
	ios::sync_with_stdio(false);
	// step 2、输入
	cin>>t;
	// step 3、处理
	while(t--){
		cin>>n;
		for(int i=1;i<=n+1;i++) g[i].clear();
		for(int i=1;i<=n;i++) cin>>x[i];
		for(int i=1;i<=n;i++) cin>>y[i];
		for(int i=0;i<=n+1;i++) for(int j=0;j<=n+1;j++) dp[i][j]=bad[i][j]=0;
		for(int i=1;i<=n;i++) if(y[i]>i+1) g[y[i]].push_back(x[i]);
		for(int i=2;i<=n;i++){
			int c=0;
			for(int j=1;j<=n;j++){
				bad[i][j]=c;
				if(x[j]>i && y[j]>j+1) c++;
				for(auto now:g[j+1]) if(now>i) c--;
			}
		}
		for(int i=1;i<=n;i++) if(x[i]<=1) dp[1][i]=1;
		for(int i=2;i<=n;i++){
			sum[0]=0;
			for(int j=1;j<=n;j++) sum[j]=(sum[j-1]+dp[i-1][j])%mod;
			for(int j=1;j<=n;j++){
				if(dp[i-1][j]>0){
					int num=(j-1)-bad[i][j]-(i-2);
					if(num>0) dp[i][j]=(dp[i][j]+num*dp[i-1][j])%mod;
				}
				if(i>=x[j]) dp[i][j]=(dp[i][j]+sum[j-1])%mod;
				else if(y[j]<=j) dp[i][j]=(dp[i][j]+sum[j-1]-sum[y[j]-1]+mod)%mod;
			}
		}
		ll ans=0;
		for(int i=1;i<=n;i++) ans=(ans+dp[n][i])%mod;
		cout<<ans<<'\n';
	}
	// step 4、输出
	
	return 0;
}
```
