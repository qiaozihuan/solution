**注：这是我之前很久写的斜率优化 dp 详解，过来投题解**。

# 前置知识

单调队列

dp

单调队列优化 dp

# 正文

首先，来一道题 [Cats Transport](https://www.luogu.com.cn/problem/CF311B)。

因为这里着重讲斜率优化，dp 方程就简单讲一下。

首先，每只猫刚等待就被接走的饲养员的出发时间是 $a_i=t_i-\sum_{j=1}^i d_j$。

对 $a_i$ 排序。

状态定义 $dp_{i,j}$ 为用前 $i$ 个饲养员接走 $j$ 只猫的最小等待时间之和。

贪心一下，转移过程中，第 $i$ 个饲养员的出发时间为 $a_j$。

于是第 $u$ 只猫的等待时间为 $a_j-a_u$。

就可以写出转移方程。

$$dp_{i,j}=\min_{0 \le k <j}\{dp_{i-1,k}+\sum_{u=k+1}^j a_j-\sum_{u=k+1}^j a_u\}$$

前缀和优化，设 $s_i=\sum_{j=1}^i a_i$。

$$dp_{i,j}=\min_{0 \le k <j}\{dp_{i-1,k}+a_j\times j-a_j\times k-s_j+s_k\}$$

但这样是 $O(m^2p)$ 的，过不了。

考虑斜率优化，先提出常量。

$$dp_{i,j}=a_j\times j-s_j\min_{0 \le k <j}\{dp_{i-1,k}-a_j\times k+s_k\}$$

转化为 $y-bx$ 的一次函数形式。

设 $x=k$，$y=dp_{i-1,k}+s_k$，$b=a_j$。

$$dp_{i,j}=a_j\times j-s_j\min_{0 \le k <j}\{y-bx\}$$

那我们需要求 $y$ 的最小值。

我们那我们就是需要求 $(x,y)$ 的 $y$ 轴截距的最小值。

我们找一条斜率为 $b$ 的直线，从下向上平移，遇到的第一个点就是斜率最小的。
![](https://cdn.acwing.com/media/article/image/2021/09/25/55909_306884c91d-Xnip2021-09-25_11-46-08.jpg)
又发现，那个点一定在下凸壳上。

我们再去凸壳里找点 $t$。

满足点 $t-1,t$ 的两点间的斜率 $p_0<b$ 小于 点 $t,t+1$ 的两点间的斜率的最小的 $t$。

写作 $\text K(t-1,t)<b<\text K(t,t+1)$ 且 $t$ 最小。

其中 $K$ 为斜率 $K(i,j)=\dfrac{y_j-y_i}{x_j-x_i}$。

点 $t$ 一定就是第一个碰到的点。

因为队列中斜率与 $b$ 都单调递增（对 $a_i$ 排过序）。

所以直接将不满足以上不等式的从队头出队就行了。

每次加入点的时候。

在队尾维护斜率的单调性。

于是 $O(pm)$ 做出来了。

## 总结

将 $dp$ 方程变成如下。

$$dp_i=k+\min/\max\{y_j-kx_j\}$$

设队头为 $h$，队尾为 $t$，手写队列为 $q$。

那我们就可以在 $\dfrac{y_{q_{h+1}}-y_{q_h}}{x_{q_{h+1}}-x_{q_h}} \le b$ 的情况下删掉队头。

现在，队头就是最优答案。

在 $\dfrac{y_i-y_{q_t}}{x_i-x_{q_t}}\le\dfrac{y_{q_t}-y_{q_{t-1}}}{x_{q_t}-x_{q_{t-1}}}$ 的情况下删掉队尾。

最后，向队列里加入 $i$。

代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,p;
int sd[100010],h[100010],t[100010];
int s[100010],a[100010],q[200010];
int dp[110][100010];
signed main() {
	cin>>n>>m>>p;
	for(int i=2;i<=n;i++) cin>>sd[i],sd[i]+=sd[i-1];
	for(int i=1;i<=m;i++) cin>>h[i]>>t[i],a[i]=t[i]-sd[h[i]];
	sort(a+1,a+m+1);
	for(int i=1;i<=m;i++) s[i]=s[i-1]+a[i];
	memset(dp,0x3f,sizeof dp);
	for(int i=0;i<=p;i++) dp[i][0]=0;
	for(int i=1;i<=p;i++){
		int head=1,tail=0;
		q[++tail]=0;
		for(int j=1;j<=m;j++){
			while(head<tail && dp[i-1][q[head+1]]+s[q[head+1]]-dp[i-1][q[head]]-s[q[head]]<=a[j]*(q[head+1]-q[head])) head++;
			dp[i][j]=j*a[j]-s[j]+dp[i-1][q[head]]+s[q[head]]-a[j]*q[head];
			while(head<tail && (dp[i-1][q[tail]]+s[q[tail]]-dp[i-1][q[tail-1]]-s[q[tail-1]])*(j-q[tail])>=
			(dp[i-1][j]+s[j]-dp[i-1][q[tail]]-s[q[tail]])*(q[tail]-q[tail-1])) tail--;
			q[++tail]=j;
//			for(int k=0;k<j;k++)
//				dp[i][j]=min(dp[i][j],dp[i-1][k]+(j-k)*a[j]-s[j]+s[k]);
		}
	}
	cout<<dp[p][m];
	return 0;
}
```

# 附录

放下那道题。

如果 $dp$ 中 $b$ 不有序呢？

这样，队头就不是最优策略了。

需要枚举呀！但是时复会退化。

我们需要第一个 $\dfrac{y_{q_{i+1}}-y_{q_i}}{x_{q_{i+1}}-x_{q_i}} > b$ 的 $i$。

因为队尾维护着的呢！

所以 $\dfrac{y_{q_{i+1}}-y_{q_i}}{x_{q_{i+1}}-x_{q_i}}$ 单调。

在凸壳里二分即可。

习题：

[Acwing301](https://www.acwing.com/problem/content/description/303/)。

[Acwing302](https://www.acwing.com/problem/content/description/304/)。

习题讲解：

第一题，首先想到 $O(n^3)$，不用多讲，$dp_{i,j}$ 表示前 $i$ 个任务分为 $j$ 批。

发现需要 $j$ 的理由是要计算~~原神~~机器启动了几次，所以尝试**费用提前计算**。

每次将后面的启动时间全部累加完，这样可以 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
int sc[5010],st[5010];
int dp[5010];
signed main() {
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int c,t;
		cin>>t>>c;
		sc[i]=sc[i-1]+c,st[i]=st[i-1]+t;
	}
	dp[0]=0;
	for(int i=1;i<=n;i++){
		dp[i]=1e15;
		for(int j=0;j<i;j++)//以 [j+1,i] 作为 1 批 
			dp[i]=min(dp[i],dp[j]+st[i]*(sc[i]-sc[j])+m*(sc[n]-sc[j]));
	}
	cout<<dp[n];
	return 0;
}
```

然后直接斜优。

第二题可以二分斜优。
