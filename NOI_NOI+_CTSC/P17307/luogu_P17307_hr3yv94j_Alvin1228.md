### 题意

给定一棵树，每个结点有颜色黑或白，每次最多走过 $k$ 条边，求从 1 出发到达每个结点经过的最少黑点。

### 思路

模拟赛的 T4。考场上没考虑清楚把链上的思路直接代到了树里。不过居然得了 65。赛后参考完题解区来补一发。

不算是具体什么算法。对于一个点，如果直接走会遇到黑点，我们可以考虑让它先去最近的白点绕一下，看看能不能增加可用的步数。

总结一下，先 BFS 预处理出每个点到最近的白点的距离，然后 DFS 统计答案。DFS 时，每个点记录两个信息 $Step$ 和 $Cnt$，分别表示当前点的可用步数和经过的黑点数量。如果发现剩余的步数够走到最近的白点，就走过去再回来，$Step = \max\{Step, k - Dis_u\}$。如果只是 $Step = 0$，重置 $Step$ 为 $k$。如果 $Step = 0$ 而且当前点是黑的，
意味着必须在这里停下，重置 $Step$ 的同时还要更新 $Cnt$。时间复杂度线性。

### 代码

```cpp
#include <iostream>
#include <queue>
#include <vector>
#include <string>
using namespace std;

const int N = 500005, Inf=2e9;
int Dis[N], Ans[N];
vector<int> G[N];

void Bfs(int n, const string& Str) {
	queue<int> Q;
	
	for(int i=1;i<=n;i++)	Dis[i]=Inf;
	
	for(int i=1;i<=n;i++)
		if(Str[i]=='1')	Dis[i]=0, Q.push(i);
	
	while(!Q.empty()) {
		int u=Q.front();Q.pop();
		for(int v:G[u])
			if(Dis[v]==Inf)	Dis[v]=Dis[u]+1, Q.push(v);
	}
	
	return ;
}

void Dfs(int u, int f, int Step, int Cnt, int k, const string& Str) {
	if(Step>=Dis[u])	Step=max(Step, k-Dis[u]);
	
	Ans[u]=Cnt+(Str[u]=='0');
	if(Str[u]=='0' && !Step)	Cnt++;
	if(Step==0)	Step=k;
	
	for(int v:G[u])	if(v!=f)	Dfs(v, u, Step-1, Cnt, k, Str);
	return ;
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	int T;	cin>>T;
	
	while(T--) {
		string Str;
		int n, k;	cin>>n>>k>>Str, Str=' '+Str;
		
		for(int i=1;i<=n;i++)	G[i].clear();
		
		for(int i=1, u, v;i<n;i++)
			cin>>u>>v, G[u].push_back(v), G[v].push_back(u);
		
		Bfs(n, Str);
		Dfs(1, 0, k, 0, k, Str);
		
		for(int i=2;i<=n;i++)	cout<<Ans[i]<<' ';
		cout<<endl;
	}
	return 0;
}
```
