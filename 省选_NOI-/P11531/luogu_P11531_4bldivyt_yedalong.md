## Solution

这道题和 [P1345 奶牛的电信](https://www.luogu.com.cn/problem/P1345)很像，最主要的关键就是如何将最小割由割的是边转化为割的是点。

有一种思想，叫做拆点。将分部拆成两个点，两点之间由一条边权为 $1$ 的边相连。那么我们建图时将 $u_i$ 和 $v_i$ 都与 $r_i$ 相连，相当于建立了一种关系，当我们割掉 $r_i$ 后，$u_i$ 和 $v_i$ 就无法通过 $r_i$ 相连，就相当于放了检查点。

那么关系的边权是多少呢？其实很容易想到，我们要建的是一种关系，而非实际意义上的一条边，因此将其设为极大值最好了，这样在跑最小割的过程就不会割掉它，影响结果了。

建边其实还有一些小细节，就是拆成的两个点一个用于建入边，一个用于建出边，负责建入边的点可以通过他们之间的边到达负责建出边的点上，毕竟我们建的图可是有向图啊，不然没让它连通那还叫关系吗？

## AC code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long 
struct node{
	int u,v,cap,flow;
};
int n,m,c,p[50005],u,v,w,deep[150005],flag[150005];
vector<node> edges;
vector<int> e[150005];
void add(int u,int v,int w){
	edges.push_back({u,v,w,0});
	edges.push_back({v,u,0,0});
	int tmp=edges.size();
	e[u].push_back(tmp-2);
	e[v].push_back(tmp-1);
}
bool bfs(){
	memset(deep,-1,sizeof(deep));
	deep[1]=0;
	queue<int> q;
	q.push(1);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(auto to:e[u]){
			int v=edges[to].v;
			if(deep[v]==-1&&edges[to].cap>edges[to].flow){
				deep[v]=deep[u]+1;
				q.push(v);
			}
		}
	}
	return deep[n]!=-1 ;
}
int dfs(int u,int mf){
	if(u==n) return mf;
	int len=e[u].size(),sum=0;
	for(int i = flag[u];i<len;i++){
		node edge=edges[e[u][i]];
		flag[u]=i;
		int v=edge.v;
		if(deep[u]==deep[v]-1&&edge.cap>edge.flow){
			int tmp=dfs(v,min(edge.cap-edge.flow,mf));
			sum+=tmp;
			mf-=tmp;
			edges[e[u][i]].flow+=tmp;
			edges[e[u][i]^1].flow-=tmp;
			if(!mf) break;
		}
	}
	if(!sum) deep[u]=-1;
	return sum;
}
void dinic(){
	int ans=0;
	while(bfs()){
		memset(flag,0,sizeof(flag));
		ans+=dfs(1,1e18);
	}
	cout<<ans;
}
void input(){
	cin>>n>>m>>c;
	for(int i = 1;i<=c;i++) cin>>p[i],add(i+n,i+n+c,1);
	for(int i = 1;i<=m;i++) cin>>u>>v>>w,add(u,w+n,1e9),add(w+n+c,v,1e9);
}
signed main(){
	input();
	dinic();
} 
```

所以题目给出的 $p_i$ 到底有什么用啊！
