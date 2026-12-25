验题人来了。

## Subtask #1

直接枚举所有操作序列。

## Subtask #2

我们可以考虑计算每个数对答案的贡献。

每个数有两种对答案贡献的方式：

1. 直接从队列里去可重集里

2. 从栈到可重集里

### 第一种情况的统计

对于第一种我们可以算出操作序列前 $i-1$ 项弹出了序列的前 $j-1$ 项的方案数。

此时如果第 $i$ 次操作可以直接把第 $j$ 个数弹进可重集里，那么不管后面的数如何操作都可以使第 $j$ 个数产生贡献。

所以前面的贡献我们可以 dp 得出。

::::info[具体 dp]
设 $f_{i,j}$ 为操作序列前 $i$ 项操作完了，使队列中前 $j$ 项弹出的方案数。

第一种操作的转移方程是 $dp_{i,j}\leftarrow dp_{i-1,j-1}$。

第二种操作的转移方程也是 $dp_{i,j}\leftarrow dp_{i-1,j-1}$。

第三种操作的转移方程是 $dp_{i,j}\leftarrow dp_{i-1,j}$。
::::

后面的话根据乘法原理，就是每个操作的选项数乘积。

这一部分贡献就可以 $O(n^2)$ 算出了（设 $n$ 和 $m$ 同阶）。

### 第二种情况的统计

这里还是得枚举操作序列的第 $i$ 项刚好弹出了序列的第 $j$ 项。

此时我们因为 $a_j$ 直接被弹进栈里了，所以 $a_j$ 被弹出栈就说明后面有一时刻弹栈数大于进栈数了。

::::info[第一种统计方法]

此时我们可以对于每对 $i$ 和 $j$，直接硬着头皮往后 dp。

设 $dp_{k,j,t,0/1}$ 为枚举到第 $k$ 个操作了，$j$ 表示操作序列 $[i+1,k]$ 中的进栈数减去弹栈数，$t$ 表示队列里第 $t$ 个已经出去了，$0/1$ 表示是否有一时刻 $j<0$ 过。

然后进栈相当于是 $j \to j+1$，弹栈相当于 $j\to j-1$，栈不动就是 $j\to j$，每次直接将 $j$ 为负数的 $dp_{k,j,0}$ 清零并把贡献加到 $dp_{k,j,1}$ 上。

如果 $t=n$，此时就不能进栈了，栈就没有变化。

然后最后统计答案的时候就直接把所有 $dp_{n,j,t,1}$ 求和就行。

这种方法很不优雅，我们还有第二种。
::::

::::info[第二种统计方法]

此时我们可以对于每对 $i$ 和 $j$，往后 dp。

先容斥一下，$a_j$ 出栈的方案数等于总方案数减去 $a_j$ 没有出栈的方案数。

设 $dp_{k,j,t}$ 为枚举到第 $k$ 个操作了，$j$ 表示操作序列 $[i+1,k]$ 中的进栈数减去弹栈数，且 $[i+1,k]$ 中的进栈数减去弹栈数一直 $\ge 0$，$t$ 表示队列里第 $t$ 个已经出去了。

然后进栈相当于是 $j \to j+1$，弹栈相当于 $j\to j-1$，栈不动就是 $j\to j$，还是要注意 $t=n$ 的情况不能进栈。

此时 $j$ 就不能为负数了。

然后最后统计答案的时候就直接把所有 $dp_{n,j,t}$ 求和就行。
::::

时间复杂度 $O(n^5)$（设 $n$ 和 $m$ 同阶）。

## Subtask #3

优化第二种情况的统计。

发现其实我们不管从哪个 $a_j$ 开始，只要操作序列的开始位置一样，贡献都一样，所以只用搞 $n$ 次 DP。

时间复杂度 $O(n^4)$。

### Subtask #4

我们发现因为最后的终点都是一样的，所以我们可以直接考虑从终点开始倒序 DP。

此时只用进行一次 DP，所以时间复杂度 $O(n^3)$。

代码就很简单了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int mod=998244353;
int n,m,a[210],o[410];
int dp[410][210][210],f[410][210];
inline void solve(){
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=m;i++) cin>>o[i];
	for(int i=0;i<=m;i++) for(int j=0;j<=n;j++) for(int k=0;k<=n;k++) dp[i][j][k]=0;
	for(int i=0;i<=m;i++) for(int j=0;j<=n;j++) f[i][j]=0;
	int ans=0;
	for(int i=0;i<=n;i++) for(int j=0;j<=n;j++) dp[m+1][i][j]=1;
	for(int i=m;i>=1;i--){
		for(int j=0;j<=n;j++){
			for(int k=0;k<=n;k++){
				if(o[i]&1) dp[i][j][k]=(dp[i][j][k]+dp[i+1][max(0ll,j-1)][k])%mod;
				if(o[i]&2) dp[i][j][k]=(dp[i][j][k]+dp[i+1][max(0ll,j-1)][k+bool(j)])%mod;
				if((o[i]&4) && k>=2) dp[i][j][k]=(dp[i][j][k]+dp[i+1][j][k-1])%mod;
			}
		}
	}
	f[0][0]=1;
	for(int i=1;i<=m;i++){
		for(int k=0;k<=n;k++){
			if((o[i]&1) && k>=1) f[i][k]=(f[i][k]+f[i-1][k-1])%mod;
			if((o[i]&2) && k>=1) f[i][k]=(f[i][k]+f[i-1][k-1])%mod;
			if(o[i]&4) f[i][k]=(f[i][k]+f[i-1][k])%mod;
		}
	}
	for(int i=1;i<=m;i++){
		int cnt=1;
		for(int j=m;j>i;j--) cnt=cnt*__builtin_popcount(o[j])%mod;
		for(int j=1;j<=n;j++){//遍历到 a 哪个数了 
			if(o[i]&1) ans=(ans+a[j]*cnt%mod*f[i-1][j-1]%mod)%mod;//操作 1 
			if(o[i]&2) ans=(ans+a[j]*f[i-1][j-1]%mod*(cnt-dp[i+1][n-j][1]+mod)%mod)%mod;
		}
	}
	cout<<ans<<"\n";
}
signed main() { 
	int t,c;
	cin>>t>>c;
	while(t--) solve(); 
	return 0;
} 
```
