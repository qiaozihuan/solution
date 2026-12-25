[题目传送门](https://www.luogu.com.cn/problem/P13648)
## 思路
~~陈年老题。~~

题意简化：
> 给定一张有 $N$ 个点的有向无环图，求使得所有点集（大小为 $K$）都至少存在一对点连通。求 $K_{\min}$。

先来一遍传递闭包。不会的点这里 [link](https://www.luogu.com.cn/problem/B3611)。

问题变成了最大独立集的最小链覆盖问题。事实上，只要跑一遍二分图匹配就行。

时间复杂度 $O(N^3)$。

看到题解区有用 bitset 优化的。但是注意到本题 $1\le N \le 500$，所以完全没必要。
## 代码
::::info[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=505;
int n,x[N],y[N],s[N],dis[N][N],ans,res[N];
bool vis[N];
int solve(int u){
	for(int v=1;v<=n;v++)
		if(dis[u][v]&&!vis[v]){
			vis[v]=1;
			if(!res[v]||solve(res[v])){res[v]=u;return 1;}
		} 
	return 0;
}
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++) scanf("%lld%lld%lld",x+i,y+i,s+i);
	for(int i=1;i<=n;i++) 
		for(int j=1;j<=n;j++)
			if(max(abs(x[i]-x[j]),abs(y[i]-y[j]))<=max(s[i],s[j])&&y[i]<y[j]) dis[i][j]=1;
	for(int k=1;k<=n;k++)
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)
				dis[i][j]|=dis[i][k]&dis[k][j];
	for(int i=1;i<=n;i++) memset(vis,0,sizeof(vis)),ans+=solve(i);
	if(ans==0) ans=-1;
	else ans=n-ans+1;
	printf("%lld",ans);
	return 0;
}
```
::::
撒花！
