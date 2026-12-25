# 题意
给定一个长度为 $n$ 的二元序列 $(h_i,t_i)$。将每个二元组放到 $S_1$，$S_2$，$S_3$ 这 $3$ 个集合的其中之一，要求最后每个集合都不为空。求下面这个式子的最小值。

$$S=\left(\sum_{j=1}^3 \max_{i \in S_j} h_i\right) \times \left(\max_{j=1}^3 \sum_{i \in S_j} t_i\right) $$

# 题解
最优化问题，发现不仅没有单调性，而且贪心也贪不了一点，所以尝试 dp。

如果维护的是这个式子的最优值，那么右边括号里的式子我们是搞不了一点的，因为继承的值变化很大。所以我们来思考对部分进行维护。如果维护右边括号，由于最大值内部变化后继承十分不明显，我们放弃。对于左边括号，我们要解决的无非是里面最大值的继承。

突破口：放置与顺序无关。我们将二元序列按 $h$ 从大到小排序，那么集合的最大 $h$ 值就很好的继承了之前的最大值，因为每个集合第一次放入的 $h$ 将永远贡献到答案里。

这还不够，因为右边的式子会约束左边的式子，同时也要方便最后的统计。这就要用上数据范围了。$\sum_{i \in S_j} t_i$ 的值不会超过 $2100$。我们可以把三个集合的 $\sum_{i \in S_j} t_i$ 的值作为状态就好了。当然了，实际上只要维护两个两个集合就好了，第三个集合可以由前两个集合的情况做个全集容斥就好了。

整理一下思路。我们维护 $dp_{i,j,k}$ 表示排序后的前 $i$ 个二元组，$\sum_{i \in S_1} t_i=j$，$\sum_{i \in S_2} t_i=k$，$\sum_{j=1}^3 \max_{i \in S_j} h_i$ 的最小值。转移式也很简单，这里以其中一种决策为例。把二元组 $(h_i,t_i)$ 放到 $S_1$ 中：

$$dp_{i,j,k}=\min(dp_{i,j,k},dp_{i-1,j-t_i,k})(j>t_i)$$

$$dp_{i,j,k}=\min(dp_{i,j,k},dp_{i-1,0,k}+h_i)(j=t_i)$$

当然了，最后统计答案的时候要注意只考虑不存在空集的情况。

另外，考虑到空间复杂度的问题，要用滚动数组优化。
# AC code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=80;
const int M=2110;
const int inf=1e9;
int n,sum[N],now,pre;
int dp[2][M][M],ans=inf;
struct node {
	int h,t;
}a[N];
bool cmp(node x,node y) {
	return x.h>y.h;
}
void init(int x) {
	for(int i=0;i<M;i++)
		for(int j=0;j<M-i;j++) dp[x][i][j]=inf;
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i].h>>a[i].t;
	sort(a+1,a+n+1,cmp);
	for(int i=1;i<=n;i++) sum[i]=sum[i-1]+a[i].t;
	init(0);
	dp[0][0][0]=0;
	for(int i=1;i<=n;i++) {
		now=i&1,pre=now^1;
		init(now);
		for(int j=0;j<=sum[i];j++)
			for(int k=0;k<=sum[i]-j;k++) {
				if(j>=a[i].t) {
					if(j==a[i].t) dp[now][j][k]=min(dp[now][j][k],dp[pre][0][k]+a[i].h);
					else dp[now][j][k]=min(dp[now][j][k],dp[pre][j-a[i].t][k]);
				}
				if(k>=a[i].t) {
					if(k==a[i].t) dp[now][j][k]=min(dp[now][j][k],dp[pre][j][0]+a[i].h);
					else dp[now][j][k]=min(dp[now][j][k],dp[pre][j][k-a[i].t]);
				}
				if(sum[i]-j-k>=a[i].t) {
					if(sum[i]-j-k==a[i].t) dp[now][j][k]=min(dp[now][j][k],dp[pre][j][k]+a[i].h);
					else dp[now][j][k]=min(dp[now][j][k],dp[pre][j][k]);
				}
			}
	}
	for(int i=1;i<sum[n];i++)
		for(int j=1;j<sum[n]-i;j++) ans=min(ans,max(max(i,j),sum[n]-i-j)*dp[now][i][j]);
	cout<<ans;
	return 0;
}

```
