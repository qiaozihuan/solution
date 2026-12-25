这题怎么说呢，虽然是紫题，但是也~太水了~。

## 题目分析

题目要求我们给这些人分成两组，然后两组的人数差要最小。由于是两组，容易想到二分图。但是我们只有允许的关系，并且允许和分组没有直接联系，所以我们只能考虑其它建图方法。

注意到，每个人直接都有不允许的关系，之间有不允许的人不能进入同一组。这不就是标准的二分图吗？我们可以记录哪些人之间有给的边，然后 $O(n^2)$ 建图，接着对于每个连通分量跑二分图染色。

跑完二分图染色后，我们可以得到每个连通分量不同颜色之差为多少，而我们要让两组的差尽可能小，这很明显是一个标准的 01 背包，我们再跑一次 $O(n^2)$ 的 01 背包即可。

至于无解？显然是无法进行二分图染色，这在 dfs 的时候顺手判一下就好了！

~然后，你就切掉这道水题了。~

::::info[CODE]
~~~cpp
//时间复杂度O(n^2)
#include<bits/stdc++.h>
using namespace std;
const int N=2010;
static bool ma[N][N];
struct graph {
	vector<int>adj[N];
	int many[N],color[N],cnt=0;
	void add_edge(int u,int v) {
		adj[u].push_back(v);
		adj[v].push_back(u);
	}
	bool dfs(int u) {//二分图染色
		for(int v:adj[u]) {
			if(color[v]==color[u])return 0;
			if(color[v]==0) {
				color[v]=-color[u];
				many[cnt]+=color[v];
				if(!dfs(v))return 0;
			}
		}
		return 1;
	}
}g;
int dp[2][N*2];
int main() {
	int n;
	cin>>n;
	for(int i=1;i<=n;i++) {
		int t;
		while(1) {
			cin>>t;
			if(t==0)break;
			ma[i][t]=1;
		}
	}
	for(int i=1;i<=n;i++)
	for(int j=i+1;j<=n;j++)
	if(!ma[i][j]||!ma[j][i]) {
		g.add_edge(i,j);
	}
	memset(g.color,0,sizeof(g.color));
	for(int i=1;i<=n;i++)
	if(g.color[i]==0) {
		g.cnt++;
		g.color[i]=1;
		g.many[g.cnt]=1;
		if(!g.dfs(i)) {
			cout<<"No solution\n";
			return 0;
		}
	}
	dp[0][n]=1;
	for(int i=1;i<=g.cnt;i++) {//进行01背包，可行打上1，不可行打上0，滚动数组优化内存
		for(int j=0;j<=n*2;j++) {
			if(j+g.many[i]<=n*2&&j+g.many[i]>=0&&dp[0][j+g.many[i]]!=0)dp[1][j]=1;
			if(j-g.many[i]<=n*2&&j-g.many[i]>=0&&dp[0][j-g.many[i]]!=0)dp[1][j]=1;
		}
		for(int j=0;j<=n*2;j++) {
			dp[0][j]=dp[1][j];
			dp[1][j]=0;
		}
	}
	int d;
	for(int i=0;i<=n;i++) {
		if(dp[0][i+n]==1) {
			d=i;
			break;
		}
		else if(dp[0][n-i]==1) {
			d=i;
			break;
		}
	}
	cout<<(n-d)/2<<' '<<(n+d)/2<<'\n';
	return 0;
}
~~~
::::
