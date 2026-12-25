一篇拓扑的题解。

观察题目性质。首先假设我们有一条路径的一段没有到叶子的话，肯定可以**调整**成叶子。这些叶子一定互不相同，所以一共要选出 $2x$ 个叶子。

然后假设我们有 $y$ 个叶子。

当 $2x \ge y$ 的时候，显然此时每个叶子都会被选到。我们可以证明此时任何一个点都可以被覆盖。

证明：假设有一个点 $u$ 没有被覆盖。如果我们删去 $u$，那么剩下的联通块里面总有两条被覆盖的路径，他们在不同的联通块内部，并且将他们**适当的交换**，总可以覆盖到 $u$ 而且不会让其他点失去覆盖。

用张去年的上古老图：

![](https://cdn.luogu.com.cn/upload/image_hosting/zht3bho4.png)

再放一张今年的丑陋新图：

![](https://cdn.luogu.com.cn/upload/image_hosting/4u0ycxxt.png)

然后我们就要处理 $2x < y$ 的情况了。对于叶子，肯定可以覆盖到 $2x$ 个，并且**无论我们怎么选择都可以**覆盖到 $2x$ 个。如果我们把这些选定的叶子同时**向唯一的出边走一步**，那么问题就可以转化成把所有叶子都删去，且 $x$ 和原问题完全一样的子问题。

这不就是拓扑吗？所以问题就做完了。

乱写的代码：

```cpp
#include <cstdio>
#include <vector>
#include <queue>
using namespace std;

int n,m,dp[1000007],dg[1000007],ans;
int sz[1000007];
bool vi[1000007];
vector<int> g[1000007];
queue<int> q;
signed main(){
	scanf("%d%d",&n,&m);
	for(int i=1,u,v;i<n;i++){
		scanf("%d%d",&u,&v);
		g[u].push_back(v),g[v].push_back(u);
		dg[u]++,dg[v]++;
	}
	for(int i=1;i<=n;i++) if(dg[i]==1) sz[0]++,q.push(i);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=0;i<g[u].size();i++){
			int v=g[u][i];
			if(vi[v]) continue;
			dg[v]--;
			if(dg[v]==1){
				vi[v]=true;
				dp[v]=dp[u]+1;
				sz[dp[v]]++;
				q.push(v);
			}
		}
	}
	for(int i=0;i<=n;i++) ans+=min(sz[i],2*m);
	printf("%d\n",ans);
	return 0;
}
```

总结：一道不错的贪心题目。
