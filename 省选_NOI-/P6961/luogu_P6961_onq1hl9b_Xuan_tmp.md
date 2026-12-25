**题目中的边是双向边。**

发现主要难处理的就是如何确定前 $k$ 大的边。直接枚举肯定不现实，因此我们考虑临界的边，也就是选择哪一条边的权值作为第 $k$ 大的权值。鉴于 $m$ 最大只有 $3000$，枚举边权是可做的。

接下来我们考虑如何确定最优方案。我们发现确定了第 $k$ 大边的权值 $W$ 之后，对于所有权值小于等于 $W$ 的边，边权 $w$ 都变为 $w'=0$。而对于权值大于 $W$ 的边，其边权可以拆分成 $w=w'+W$ 的形式。

将所有 $w'$ 拿出来跑最短路，得到的值再加上 $k\times W$，结果肯定大于等于最优解答案。下面来证明这件事：
- 当选定的边在最短路上时：
  - 若 $W$ 恰好是第 $k$ 大，则显然成立。
  - 若 $W$ 是第 $k'\ (k'>k)$ 大，则取这条最短路第 $k$ 大的边作为我们钦定的第 $k$ 大边，仍然将这条路径作为最短路，那么得到的结果比我们跑出来的结果少了第 $k+1,\dots,k'-1$ 大的边权，显然更优。
  - 若 $W$ 是第 $k'\ (k'<k)$ 大，仍然取这条最短路第 $k$ 大的边作为我们钦定的第 $k$ 大边，还是将这条路径作为最短路，那么得到的结果中第 $k'+1,\dots,k$ 大的边权是小于 $W$ 的，而我们在统计答案时以 $W$ 计算，结果肯定偏大，所以有更优方案。
- 当选定的边不在最短路上时，设路径上第 $k$ 大边权为 $w$：
  - 若 $W>w$，则肯定有边的权值小于 $W$，而我们计算时算作 $W$，结果肯定偏大，所以有更优方案。
  - 若 $W\le w$，则该路径上前 $k$ 大边的边权一定全都计算在答案里，我们得到的结果肯定不小于最优解。

然后要注意判断边数本身就不够 $k$ 的情况，直接把原图的最短路跑一遍就好了

### code
```
#include<bits/stdc++.h>
using namespace std;
#define int long long//偷懒qwq
int n,m,k,ans=1e17;//答案初始设为无穷大
int dis[3005];
bool vis[3005];
struct edge{
	int v,w;
	edge(){}
	edge(int v,int w):v(v),w(w){}
	bool operator < (const edge & B) const {
		return w>B.w;
	}
};
priority_queue<edge>q;
vector<edge>G[3005];
void dij(int x){
	memset(dis,0x3f,sizeof(dis));
	memset(vis,0,sizeof(vis));
	dis[1]=0;
	q.push(edge(1,0));
	while(q.size()){
		int u=q.top().v;q.pop();
		if(vis[u]) continue;
		vis[u]=1;
		for(int i=0;i<G[u].size();i++){
			int v=G[u][i].v,w=max(0ll,G[u][i].w-x);//这里注意不要把边变成负权，不然Dij就跑错了
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				q.push(edge(v,dis[v]));
			}
		}
	}
	ans=min(ans,dis[n]+k*x);//统计答案
}
vector<int>val;
signed main(){
	cin>>n>>m>>k;
	val.push_back(0);//这是原图最短路
	for(int i=1;i<=m;i++){
		int u,v,w;cin>>u>>v>>w;
		G[u].push_back(edge(v,w));
		G[v].push_back(edge(u,w));
		val.push_back(w);
	}
	for(int i=0;i<val.size();i++)dij(val[i]);//直接枚举边权即可
	cout<<ans<<endl;
	return 0;
}
```
