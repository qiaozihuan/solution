# 分析
观察数据范围，$n\le 12$，并且 $n$ 为集合大小，考虑使用状态压缩动态规划。             
一个比较简单的思路是把树的高，也就是道路的长度加到状态里。那么就可以有 $f_{s,h}$，表示现在选的点集为 $s$，树高为 $h$ 的最小花费。    
状态转移方程如下：    
$$f_{s,i}=\min_{t\in s}(f_{t,i-1}+cost_{t\to s})$$
$cost_{t\to s}$ 表示的花费应当在可接受的复杂度内预处理出来，而使用 Floyd 算法求解最短路径时的时间复杂度为 $O(n^3)$，在这道题目中是完全可以接受的。因此最终的时间复杂度就是 $O(3^nn^2)$。                       
其中 $t$ 就会遍历 $s$ 的全部子集。此时的运算上限为 $531441\times 12^2=76527504$，这对于时间限制来说有点勉强。       
考虑进行优化。不难发现同一树高的所有节点可以同时转移。不妨设 $f_{s,t}$，表示已选点集为 $s$，下一层要加入的点集为 $t$ 时，新加入的所有点与原有点之间最小的边权之和。    
状态转移方程如下：
$$f_{s,t}=\min\{f_{s,t-lowbit(j)}+ cost_{k,s}\},k=\log_{2}(lowbit(j))$$
其中 $cost_{k,s}$ 表示点 $k$ 到连通块 $s$ 的最短距离。    
同时考虑对 $f$ 预处理的动态规划。设 $g_{s,h}$ 表示已选点集为 $s$，当前树高为 $h$ 的最小花费。那么有转移：
$$g_{s,h}=\sum_{i\in s} g_{s-t,h-1}+hf_{s-t,t}$$
所以最后的时间复杂度就是 $O(3^n\times n)$。而最终答案应当是对所有 $g_{2^n-1,h},h\in[1,n]$ 取最小值。
# 代码

```cpp
#include<bits/stdc++.h>
#define MAX 5005
#define MAXN 105
#define int long long
using namespace std;
int cnt,T,d[MAX][MAX],a,b,c;
int n,m,i,j,k,Log[MAX],maxn,A[MAXN][MAXN],f[MAXN][MAX],Next[MAX],ans,sup,now;
signed main()
{
	memset(A,63,sizeof(A));
	memset(f,63,sizeof(f)),ans=45121999;
	cin>>n>>m;
	maxn=(1<<n)-1;
	for(i=1;i<=m;i++)
	{
		cin>>a>>b>>c;
		A[a][b]=A[b][a]=min(c,A[a][b]);
	}
	for(i=0;i<=n;i++)Log[1<<i]=i;
	for(i=0;i<=n;i++)f[0][1<<i]=0;
	for(i=1;i<=maxn;i++)
	{
		cnt=0;
		for(j=sup=maxn^i;j;j=(j-1)&sup)Next[j]=cnt,cnt=j;
		for(j=cnt;j;j=Next[j])
		{
			now=Log[j&(-j)]+1,T=45121999;
			for(k=1;k<=n;k++)if(1<<(k-1)&i)T=min(T,A[now][k]);
			d[i][j]=d[i][j^(j&-j)]+T;
		}
	}
	for(i=1;i<n;i++)
	    for(j=1;j<=maxn;j++)
	        for(k=j;k;k=(k-1)&j)
	            f[i][j]=min(f[i][j],f[i-1][j^k]+i*d[j^k][k]);
	for(i=0;i<=n;i++)ans=min(ans,f[i][maxn]);
	cout<<ans;
	return 0;
}
```
