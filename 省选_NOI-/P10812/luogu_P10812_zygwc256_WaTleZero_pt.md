2024.7.30 对一处错误进行了修正。

~~我这个蒟蒻写了整整 2h 才通过。~~

显然我们一看就知道这是 dp 题。

### 思路分析

我们可以将题目倒过来看，即从点 $1$ 出发，可以从点 $x$ 跳到点 $x+1$（操作 $1$），点 $x-1$（操作 $2$） 或者点 $kx$（操作 $3$，其中 $k$ 为大于等于 $2$ 的正整数），最终要跳到第 $n$ 个点。每个点最多进 $1$ 次。

按照上述规则，我们不难发现从点 $x$ 进行几次（可以为 $0$ 次）操作 $2$ 后一定要至少进行 $1$ 次操作 $3$ 立刻跳过点 $x$，才能进行其他操作（如图），因此我们可以把操作 $2$ 和操作 $3$ 放在一起考虑。

![Picture Cannot Be Loaded Correctly](https://cdn.luogu.com.cn/upload/image_hosting/r0oraie6.png)

接下来考虑 dp。我们将第一维设置为当前所在的点，第二维设置为上一次所在的点。依据题意，初始化为 $dp_{1,0}=1$。我们可以得到状态转移方程和答案 $ans$ 如下：

操作 $1$：

$$dp_{i+1,i} \leftarrow dp_{i+1,i}+dp_{i,j}$$

操作 $2$ 与 操作 $3$ （注意要满足 $k(i-a) > i$）：

$$dp_{k(i-a),i} \leftarrow dp_{k(i-a),i}+dp_{i,j}$$

答案：

$$ans = \sum_{i=1}^{n-1} dp_{n,i}$$

这样做对于操作 $2$ 与 $3$ 来说是 $O(n^{3} \log n)$，应该怎么优化呢？

不难想到前缀和。令 $s_{i,j}= \sum_{k=1}^{j-1} dp_{i,k}$，则可优化如下：

$$dp_{k(i-a),i} \leftarrow dp_{k(i-a),i}+s_{i,i-a}$$

太好了！优化后的时间复杂度是 $O(n^{2} \log n)$，可以通过本题。注意尽可能使用 $32$ 位整型变量，避免超时。

### AC CODE

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,p;
int dp[5010][5010];
int qzh[5010];
int main(){
	scanf("%d%d",&n,&p);
	dp[1][0]=1;
	for(int i=1;i<=n;i++){
		memset(qzh,0,sizeof(qzh));
		for(int j=0;j<i;j++){
			dp[i+1][i]=(dp[i][j]+dp[i+1][i])%p;
			qzh[i]=(qzh[i]+dp[i][j])%p;
			qzh[j]=(qzh[j]-dp[i][j]+p)%p;
		}
		for(int j=i;j>0;j--){
			qzh[j]=((qzh[j]+qzh[j+1])%p+p)%p;
			for(int k=(i+j-1)/j*j;k<=n;k+=j){
				if(k<=i) continue;
				dp[k][i]=(dp[k][i]+qzh[j])%p;
			}
		}
	}
	int ans=0;
	for(int i=0;i<n;i++)
		ans=(ans+dp[n][i])%p;
	printf("%d",ans);
}
```
