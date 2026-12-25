注：下文中 $a_0=0$。

原问题可等价于：将序列分成两个集合，其中一个集合的贡献为这个集合内的相邻两个数之差，特别的，还要算上第一个元素的值（可以理解为两个集合原本里面就有一个元素 $0$），求两个集合贡献之和最小值。

则设 $f_{i,j}$ 表示其中一个集合的最后一个元素为 $a_i$，另一个集合的最后一个元素为 $a_j$，且 $i>j$，则对于 $f$ 数组动态转移方程有：

$$
f_{i,j}=\begin{cases} f_{i-1,j}+\left| a_i-a_{i-1} \right| & (j<i-1) \\ \min\left\{ f_{i-1,k}+\left| a_i-a_k \right| \right\} & (j=i-1) \end{cases}
$$

枚举所有的状态是 $O(n^2)$ 的，对于 $j=i-1$ 时的转移，最多只会有 $n$ 次，每次转移都是 $O(n)$，所以总时间复杂度是 $O(n^2)$。

代码部分：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5010,inf=1ll<<60;
int n,a[N],dp[N][N],ans=inf;
signed main()
{
	scanf("%lld",&n);
	for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
	for(int i=0;i<=n;i++)
	  for(int j=0;j<i;j++)
	    dp[i][j]=inf;
	dp[0][0]=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<i;j++)
		{
			if(j<i-1||!(i-1)) dp[i][j]=dp[i-1][j]+abs(a[i]-a[i-1]);
			else
			{
				for(int k=0;k<i-1;k++)
				  dp[i][j]=min(dp[i][j],dp[i-1][k]+abs(a[i]-a[k]));
			}
		}
	}
	for(int i=0;i<n;i++) ans=min(ans,dp[n][i]);
	printf("%lld",ans);
	return 0; 
}
```

可以发现，对于第一种情况，我们可以用类似前缀和的方法求出，因此我们只需要处理第二种情况就行了。

设 $g_i$ 表示上文 $f_{i,i-1}$ 的情况，则对于 $g$ 数组的状态转移方程有：

$$
g_i=\begin{cases} \min\left\{ g_j+sum_{i-1}-sum_j+a_i-a_{j-1} \right\} & (a_i \ge a_{j-1})\\ \min\left\{ g_j+sum_{i-1}-sum_j+a_{j-1}-a_i \right\} & (a_i < a_{j-1}) \end{cases}
$$

其中 $sum_i=\sum\limits_{j=1}^{i} \left| a_j-a_{j-1} \right|$。

或许有些人对于这个式子有疑问，大抵就是 $g_i$ 此时此刻表示为哪个集合的结尾。在 $f$ 数组中，我们可以发现对于这种转移，实际上就是交换第一维和第二维所表示的集合结尾，最后的答案集合一定可以通过这样子的方法表示。放到 $g$ 数组中就是 $g_i$ 和 $g_j$ 所表示的集合结尾不一样，再根据 $g$ 数组的定义，在 $g_i$ 中 $a_i$ 和 $a_{i-1}$ 所属的集合不一样，因此才能直接用前缀和计算出 $g_i$ 和 $g_j$ 中间那一段的贡献。

整理上述式子得到：

$$
g_i=\begin{cases} \min\left\{ g_j-sum_j-a_{j-1} \right\}+sum_{i-1}+a_i & (a_i \ge a_{j-1}) \\ \min\left\{ g_j-sum_j+a_{j-1} \right\}+sum_{i-1}-a_i & (a_i < a_{j-1}) \end{cases}
$$

则现在只需要用数据结构维护一下 $g_j-sum_j-a_{j-1}$ 和 $g_j-sum_j+a_{j-1}$ 就行了（我用的是树状数组）。

最后的答案是 $\min\left\{ g_i+sum_n-sum_i \right\}$，时间复杂度为 $O(n \log n)$。

代码部分：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+10,inf=1ll<<60;
int n,ls,a[N],sum[N],tot,num[N],dp[N],ans=inf;
int tr[2][N];//tr[0] 是维护 a[j-1]<=a[i] 的情况；tr[1] 是维护 a[j-1]>a[i] 的情况
struct lsh{
	int x,y;
}s[N];
bool cmp(lsh aa,lsh bb) {return aa.x<bb.x;}
int lowbit(int x) {return x&(-x);}
void update(int x,int y,int z) {for(;x<=tot;x+=lowbit(x)) tr[z][x]=min(tr[z][x],y);}
int MIN(int x,int y) {int mini=inf;for(;x;x-=lowbit(x)) mini=min(mini,tr[y][x]);return mini;}
signed main()
{
	scanf("%lld",&n),s[++ls]=(lsh){0,0};
	for(int i=1;i<=n;i++)
	{
		scanf("%lld",&a[i]);
		sum[i]=sum[i-1]+abs(a[i]-a[i-1]);
		s[++ls]=(lsh){a[i],i};
	}
	sort(s+1,s+1+ls,cmp),s[0].x=-1;
	for(int i=1;i<=ls;i++)
	{
		tot+=(s[i].x!=s[i-1].x);
		a[s[i].y]=tot;
		num[tot]=s[i].x;
	}
	memset(tr,127/3,sizeof(tr));
	memset(dp,127/3,sizeof(dp)),dp[0]=0;
	update(1,0,0);update(tot,0,1);//先放 0 是因为集合一开始里就有 0
	for(int i=1;i<=n;i++)
	{
		int min1=MIN(a[i],0)+sum[i-1]+num[a[i]];
		int min2=MIN(tot-a[i]+1,1)+sum[i-1]-num[a[i]];
		dp[i]=min(min1,min2);
		ans=min(ans,dp[i]+sum[n]-sum[i]);
		update(a[i-1],dp[i]-sum[i]-num[a[i-1]],0);
		update(tot-a[i-1]+1,dp[i]-sum[i]+num[a[i-1]],1);
	}
	printf("%lld",ans);
	return 0;
}
```
