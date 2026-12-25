# P4662 [BalticOI 2008] 黑手党 题解

### 解析

一眼网络流。

考虑经典建图套路：因为本题里要割的是点，所以考虑把**一个点 $i$ 拆成两个点 $i$ 和 $i+n$**，中间**由一条边连接**，边权为 $c_i$。对于输入的点对，同样将其本身和拆出的点连边，然后跑最小割即可。

根据“最小割=最大流”，于是我们直接跑最大流即可。

最后对于每一条 $i\leftrightarrow i+n$ 的边，如果没有流量，证明其需要被割掉，于是输出这些 $i$ 即可。

### 代码

（含详细注释+坑点）

[网络流模板（含注释）](https://www.luogu.com.cn/article/7l496152)。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5,inf=2e9;
int n,m,s,t,c;
int u,v;
struct Edge{
	int to,nxt,value;
}edges[N];
int head[N],cnt=1;
int cur[N],dep[N];
bool vis[N];
void add(int u,int v,int w){ 
	edges[++cnt]={v,head[u],w};
	head[u]=cnt;
}
bool bfs(){
	memcpy(cur,head,sizeof cur);
	for(int i=1;i<=2*n;i++){ //注意这里要开到 2*n，因为一个点拆成了两个点 
		dep[i]=inf;
	}
	dep[s]=1;
	queue<int>Q;
	Q.push(s);
	while(!Q.empty()){
		int u=Q.front(); Q.pop();
		for(int i=head[u];i;i=edges[i].nxt){
			int v=edges[i].to;
			if(dep[v]>dep[u]+1&&edges[i].value){
				dep[v]=dep[u]+1; Q.push(v);
			}
		}
	}
return dep[t]!=inf;
}
int dfs(int u,int flow){
	if(u==t){
		return flow;
	}
	int used=0;
	for(int i=cur[u];i;i=edges[i].nxt){
		cur[u]=i;
		int v=edges[i].to;
		if(dep[v]==dep[u]+1&&edges[i].value){
			int rflow=dfs(v,min(edges[i].value,flow-used));
			if(rflow){
				used+=rflow;
				edges[i].value-=rflow;
				edges[i^1].value+=rflow;
				if(flow==used){
					return used;
				}
			}
		}
	}
return used;
}
void dinic(){
	while(bfs()){
		dfs(s,inf);
	}
}
void bl(int u){ //不要写成 dfs，上面的函数用过 dfs 了 
	vis[u]=1;
	for(int i=head[u];i;i=edges[i].nxt){
		int v=edges[i].to;
		if(vis[v]==0&&edges[i].value){ //如果残量网络中还有余流则继续遍历 
			bl(v);
		}
	}
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>s>>t;
	t+=n;
	for(int i=1;i<=n;i++){
		cin>>c;
		add(i,i+n,c);
		add(i+n,i,0);
	}
	while(m--){
		cin>>u>>v;
		add(u+n,v,inf);
		add(v,u+n,0);
		add(v+n,u,inf);
		add(u,v+n,0);
	}
	dinic();
	bl(s);
	for(int i=1;i<=n;i++){
		if(vis[i]^vis[i+n]){ //如果一边走过一边没有走过说明没有余流，需要割掉 
			cout<<i<<" ";
		}
	}
return 0;
}
```
