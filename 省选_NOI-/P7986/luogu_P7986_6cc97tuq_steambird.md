这里补充一些官方题解中不容易理解的细节，~~以照顾我这种 DP 彩笔~~。

## 思路

### Step 1. 确定思维方向

将 Elsie 的询问分为两类：Bessie 会回答 `HI` 的和会回答 `LO` 的，个数分别为 $n-x$ 个与 $x$ 个。设 $dp_{latest,j,k}$ 表示上一个选择了 $latest$（用 $0$ 表示 `LO` 或连什么都无法产生贡献的东西，$1$ 表示 `HI`），当前选择时能选择 $j$ 个 `LO`，$k$ 个 `HI` 时，产生 `HILO` 个数的期望对 $10^9 + 7$ 分数取模的结果（即平均每个 Elsie 的询问序列能产生多少个 `HILO`）。

为什么用期望？因为选择一个数后将会产生很多会被跳过的数，对它们分类讨论可做，但是细节较多，很难不重不漏。通过下面的推式子可以发现，本题用期望的实现十分优雅（~~当然前提是能理解~~）。

### Step 2. 推式子

我们**倒推**，考虑当前选择的值从下一次选择的值转移过来。显然，当前我们有 $j+k$ 种选法（一次可以选一个较大或较小的数询问，使得后面某些数可以跳过，可以视作一次选择了多个连续的 `HI` 或 `LO`）。则可以列出：

- 对于 $latest = 0$，当前选什么都不会产生贡献，贡献全部来源于后面的选择（注意，期望运算时已经隐含概率，所以下面的两个求和式不需要再乘系数），即：

   $$ dp_{0,j,k} = {1 \over {j+k}} \times (\sum_{x=0}^{j-1} dp_{0, x, k} + \sum_{x=0}^{k-1} dp_{1, j, x}) $$
  
- 对于 $latest = 1$，当前选 `LO` 时能产生贡献，其它贡献来源于后面的选择，即：

   $$ dp_{1,j,k} = {j \over {j+k}} + {1 \over {j+k}} \times (\sum_{x=0}^{j-1} dp_{0, x, k} + \sum_{x=0}^{k-1} dp_{1, j, x}) $$

- 边界条件 $dp_{0,0,0} = dp_{1,0,0} = 0$。显然，什么都不能选时无法产生答案。

对于最终所求的期望 $ans$，我们要求第一个选 `HI` 或 `LO` 都不能产生贡献，也就是 $latest=0$ 的情况。因此，$ans = dp_{latest,x,n-x}$。

注意，最终我们求的是对所有序列的总数，因此最终答案是 $ans \times n!$。

### Step 3. 实现

直接计算上面的式子，时间复杂度 $O(n^3)$。注意到上面的求和式可以用前缀和优化，开前缀和数组即可，时间复杂度优化到 $O(n^2)$，可以通过本题。**注意：如果直接在 DP 数组中存前缀和值（而不是真实值），则要注意循环顺序和取最终答案的实现等细节。**

同时注意本题需要预处理一些乘法逆元，否则复杂度将变为 $O(n^2 \log V)$，其中 $V = 10^9 + 7$，$\log V \approx 30$，将会超时。

## 代码

没写线性求逆元，不过 $O(n \log V)$ 预处理足够通过本题了。

```c++
#include <bits/stdc++.h>
using namespace std;

inline void train() {
	   ios::sync_with_stdio(false);
	   cin.tie(0);
	   cout.tie(0);
}

inline int maxi(int a, int b) {
	return a > b ? a : b;
}

inline int mini(int a, int b) {
	return a < b ? a : b;
}

constexpr int N = 5003;
constexpr long long MODER = 1e9+7;
int dp[N][N][2], su0[N], su1[N], n, x, inv[N];

long long fastpow(long long a, long long b) {
	if (b <= 0) return 1ll;
	else if (b&1) return a * fastpow(a, b-1) % MODER;
	else {
		long long v = fastpow(a, b>>1);
		return v * v % MODER;
	}
}

int main() {

	train();
	
	cin>>n>>x;
	long long v = 1ll;
	for (int i = 1; i <= n; i++) v = (v * i) % MODER; 
	for (int i = 1; i <= n; i++) inv[i] = fastpow(i, MODER-2);
	for (int i = 0; i <= x; i++) {
		for (int j = 0; j <= n-x; j++) {
			dp[i][j][0] = su0[j];
			dp[i][j][1] = su1[i];
			long long bs = inv[i+j];//fastpow(i+j, MODER-2);
			dp[i][j][0] = ((1ll * dp[i][j][0] + 1ll * dp[i][j][1]) % MODER) * bs % MODER;
			dp[i][j][1] = (dp[i][j][0] + (1ll * i * bs % MODER)) % MODER;
			su0[j] = (1ll * su0[j] + dp[i][j][0]) % MODER;
			su1[i] = (1ll * su1[i] + dp[i][j][1]) % MODER; 
		}
	}
	cout<<(1ll * dp[x][n-x][0] * v % MODER)<<endl;
	
	//cout<<flush;

	return 0;
}

```
