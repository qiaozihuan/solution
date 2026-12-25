# 题解报告

这道题本质上就是重建图，然后跑可重链最小路径点覆盖。

首先，因为只能向下和向右移动，故一定不存在环的情况，并且为有向图，也就是说这个是一个 DAG。

由于对于一个点而言，可以重复被踩，因此，新建图的最小路径点覆盖路径是可重复的。

那么考虑如何转换。

不难发现，对于一个重复点 $p$，我们可以将左侧右侧经过此点的点新建边，也就是对于 $x\rightarrow p \rightarrow y$ 的情况，我们直接连一条 $x\rightarrow y$ 的边，这样就可以把可重链的最小路径点问题转换为不可重链的最小路径点问题。

换句话说，我们可以先跑一遍传递闭包，然后重建图，然后再跑不可重链的最小路径点问题。

思路大致上就是这样，具体的看代码吧。

```cpp
#include<bits/stdc++.h>
using namespace std;

namespace yixing{
	int n,m,cnt,way,can[410][410];
	int link[410],vis[410],book[410];//book表示当前点是否符合要求。
	char graph[25][25];
	vector<int> mp[410];
	bool kuhn(int x,int tim){
		for (int t:mp[x]){
			if (vis[t]==tim)continue;
			vis[t]=tim;
			if (!link[t]||kuhn(link[t],tim)){
				link[t]=x;
				return 1;
			}
		}
		return 0;
	}
	inline void Main(){
		cin>>n>>m;
		for (int i=1;i<=n;i++)for (int j=1;j<=m;j++)cin>>graph[i][j];
		for (int i=1;i<=n;i++){
			for (int j=1;j<=m;j++){
				if (graph[i][j]=='0')continue;
				book[(i-1)*m+j]=1;
				if (graph[i+1][j]=='1')can[(i-1)*m+j][i*m+j]=1;
				if (graph[i][j+1]=='1')can[(i-1)*m+j][(i-1)*m+j+1]=1;
			}
		}
		for (int k=1;k<=n*m;k++)for (int i=1;i<=n*m;i++)for (int j=1;j<=n*m;j++)can[i][j]=max(min(can[i][k],can[k][j]),can[i][j]);
		for (int u=1;u<=n*m;u++)for (int v=1;v<=n*m;v++)if (can[u][v])mp[u].push_back(v+n*m);
		for (int i=1;i<=n*m;i++)if (book[i]){cnt++;if (kuhn(i,i))way++;}
		cout<<cnt-way;
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```
