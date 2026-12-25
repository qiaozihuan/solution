我来组成本题第一篇题解！
## 思路分析：
首先排除诈骗条件：由于每个物品体积都是 $1$，所以中途放掉换一个物品不会更优，换句话说，我可以一开始就拿我想要的那个，这样走的总路程不会更长。

那么题目变成：我们总共可以走 $d$，每次最多拿 $w$ 个，最大化总价值。有一个显然的结论就是，除去走出去最近的一次，每次都拿满 $w$ 个一定更优，因为假设从右往左拿，下一次就走的更少了。

于是可以设计 DP 状态为：$dp_{i,j,k}$ 表示考虑了物品 $i\sim n$，共要了 $j$ 个并且共走了 $k$ 步的最大价值。转移时发现，$j$ 的限制仅与 $j\bmod w$ 有关，不妨将 $j$ 设为 $1\sim w$，表示这是本次拿的第几个物品，有且仅有最右边的（即 $j=1$）需要增加步数：
$$dp_{i,1,k}=\max(dp_{i+1,1,k},dp_{i+1,w,k-2\times(i-1)}+a_i)$$
$$dp_{i,j,k}=\max^{j\ne 1}(dp_{i+1,j,k},dp_{i+1,j-1,k}+a_i)$$

初始化是 $dp_{n+1,w,0}=0$，其他为 $-inf$。而最终答案为 $\max\{dp_{2,j,k}\}$。

注意到 $i$ 这一维可以滚动数组优化，空间复杂度 $O(n^2w)$，也就是 $O(n^3)$ 可以接受。但是时间复杂度达到了 $O(n^3w)$，也就是 $O(n^4)$，这似乎不可接受，但转移似乎也难以优化了。

这个时候我们大胆猜想自己写对了！直觉上，$d$ 与 $w$ 负相关，我们可以预先算一下如果拿走所有物品需要最大的步数。可以这样计算：

```cpp
int x=0,p=n;while(p>1)x+=(p-1)*2,p-=w;
```

$x$ 就是最大需要的 $d$，不难发现是 $\frac{n^2}{w}$ 级别的。于是我们直接特判 $d>x$ 的情况，这样剩下的情况就是 $O(n^3)$ 的了，于是就可以 AC 了。事实上在这基础上，也可以使用 `vector` 把空间压缩为 $O(n^2)$ 的，但是 luogu 用多少算多少的方式自动帮我们优化了这里就不改了。
## AC Code：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=460;
int n,w,d,ans,dp[2][N][N*N],a[N];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>w>>d;
	for(int i=2;i<=n;i++)cin>>a[i];
	int x=0,p=n;
	while(p>1)x+=(p-1)*2,p-=w;
	if(x<=d){
		for(int i=2;i<=n;i++)
			ans+=a[i];
		cout<<ans;
		return 0;
	}
#define u (i&1)
#define v (!u)
	memset(dp,-0x3f,sizeof(dp));
	dp[!(n&1)][w][0]=0;
	for(int i=n;i>1;i--){
		for(int k=0;k<i*2-2;k++)
			dp[u][1][k]=dp[v][1][k];
		for(int k=i*2-2;k<=d;k++)
			dp[u][1][k]=max(dp[v][1][k],dp[v][w][k-i*2+2]+a[i]);
		if(w==1)continue;
		for(int j=2;j<=w;j++)
			for(int k=0;k<=d;k++)
				dp[u][j][k]=max(dp[v][j][k],dp[v][j-1][k]+a[i]);
	}
	for(int j=1;j<=w;j++)
		for(int k=0;k<=d;k++)
			ans=max(ans,dp[0][j][k]);
	cout<<ans;
	return 0;
}
```
完结撒花！！！
