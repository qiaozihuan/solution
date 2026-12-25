### 题目链接：[P6918](https://www.luogu.com.cn/problem/P6918)


------------

### 思路分析：
1. 对于所求答案，首先我们需知道**任意一点到总部的最短路径**，以及**总部到任意一点的最短路径**，对于后者，直接在原图上跑单源最短路 dijkstra 得到 $dis1[i]$，而于前者，思考**反向建边**，同样操作可得到 $dis2[i]$.


2. 接下来考虑将 $b$ 个节点分成 $s$ 组，使得答案总代价最小，对于每组的代价为该组内 $ (dis1[i] + dis2[i]) \times($该组内节点个数$-1)$.




3. 令 $d[i]=dis1[i]+dis2[i]$，将 **$d$ 从小到大排序**，显然一定存在一种最优划分方案，其中每组的元素都是排完序后连续的一段(调整法证明).




4. 动态规划：状态设计 $dp[i][j]$ 表示前 $i$ 个点，分成 $j$ 段的最小代价，转移方程：

$f[i][j]=min_{k=j-1}^{i-1}(dp[k][j-1]+(d[k+1]+\dots+d[i]) \times (i-k-1))$

5. 上述转移方程的时间复杂度 $O(n^3)$，考虑在最优解中，$d$ 从小到大排序后**依次划分的段的长度一定是单调不增的**，则 $k$ 的取值范围缩减到
$[i-i/j,i)$ 之间，总转移时间复杂度 $ O(n^2(\frac{1}{1}+\frac{1}{2}+\dots+\frac{1}{n-1}+\frac{1}{n}))=O(n^2 \log n)$.

------------
### Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define inf 0x3f3f3f3f
#define mkp make_pair
const int N=5010;
const int M=51000;
int n,b,s,m,x[M],y[M],z[M];
int d[N],sum[N];
int dp[N][N]; // dp[i][j] 表示前 i 个点，分成 j 段的最小代价 
struct EDGE {
	int v,w,lt;
}E[M];
int head[N],tot;
void add(int u,int v,int w) {
	E[++tot].v=v;
	E[tot].w=w;
	E[tot].lt=head[u];
	head[u]=tot;
}
priority_queue<pair<int,int> > q;
int dis[N],vis[N];
void dij(int st) {
	for(int i=0; i<=n; i++) dis[i]=inf,vis[i]=0;
	dis[st]=0;
	q.push(mkp(0,st));
	while(!q.empty()) {
		int x=q.top().second; q.pop();
		if(vis[x]) continue;
		vis[x]=1;
		for(int i=head[x]; i; i=E[i].lt) {
			int y=E[i].v,z=E[i].w;
			if(dis[y]>dis[x]+z) {
				dis[y]=dis[x]+z;
				q.push(mkp(-dis[y],y));
			}
		} 
	} 
	for(int i=1; i<=b; i++) 
	    d[i]+=dis[i];
} 
signed main() {
    freopen("assignment.in","r",stdin);
    freopen("assignment.out","w",stdout);
    scanf("%lld%lld%lld%lld",&n,&b,&s,&m);
    for(int i=1; i<=m; i++) {
    	scanf("%lld%lld%lld",&x[i],&y[i],&z[i]);
    	add(x[i],y[i],z[i]);
	}
	dij(b+1);
	memset(head,0,sizeof(head)); 
	tot=0;
	for(int i=1; i<=m; i++) add(y[i],x[i],z[i]);  
	dij(b+1); 
	sort(d+1,d+b+1);
	for(int i=1; i<=b; i++) sum[i]=sum[i-1]+d[i];
	memset(dp,inf,sizeof(dp));
	dp[0][0]=0;
	for(int i=1; i<=b; i++) 
	    for(int j=1; j<=i; j++)
            for(int k=i-i/j; k<=i-1; k++) {
			    dp[i][j]=min(dp[i][j],dp[k][j-1]+(sum[i]-sum[k])*(i-k-1));
			}
	printf("%lld",dp[b][s]);
	return 0;
}
```
