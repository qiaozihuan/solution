写一篇自认为好理解的题解。  

考虑对原图提取一条最优的路径，其他的边可以随意删除。  
那么应该取哪一条路径呢？  
对每一条边赋边权为第一次修改的时间，没有被修改赋为无限大。  
那么一条路径的边权为每一条边的边权从小到大排序得到的序列。我们要取权值字典序最大的路径。  

考虑 Dijkstra 算法，从 1 节点开始拓展，每一次取最后一条边的边权最大的路径扩展，记录每个点从哪个点和边转移，找到 n 节点立即结束。  
为什么是对的。给出一种解释：    
最开始优先队列里只有一条空路径，此时优先队列里任何一个路径**去掉最后一条边后路径的权值**大于任何队列里的**路径权值**，而选**最后一条边权值最大的路径**来扩展既满足选择的路径权值最大，扩展后优先队列也仍然满足这个性质。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
template<class T>void Min(T &a,T b){(a>b)&&(a=b);}
template<class T>void Max(T &a,T b){(a<b)&&(a=b);}
const int N=5e5;
int n,m,q,t,he[N+5],qd[N+5],ti[N+5],fe[N+5],fu[N+5];
bool vis[N+5],use[N+5];
struct Edge{int v,id,ne;}e[N+5];
priority_queue<pii> qu;

int main(){
	ios::sync_with_stdio(0);
	cin>>n>>m>>q;
	for(int i=1,u,v;i<=m;++i){
		cin>>u>>v;
		e[i]={v,i,he[u]},he[u]=i;
	}
	for(int i=1;i<=q;++i){
		cin>>qd[i];
		if(ti[qd[i]]==0) ti[qd[i]]=i;
	}
	for(int i=1;i<=m;++i) if(ti[i]==0) ti[i]=q+1;
	qu.push({0,1});
	while(qu.size()){
		int u=qu.top().second;qu.pop();
		if(vis[u]) continue;
		vis[u]=1;
		if(u==n) break;
		for(int i=he[u],v;i;i=e[i].ne) if(!vis[v=e[i].v]){
			if(ti[e[i].id]>ti[fe[v]]){
				qu.push({ti[fe[v]=e[i].id],v}),fu[v]=u;
			}
		}
	}
	for(int u=n;u!=1;u=fu[u]) use[fe[u]]=1;
	for(int i=1;i<=q;++i){
		if(ti[qd[i]]==i&&!use[qd[i]]) cout<<"1\n";
		else cout<<"0\n";
	}
}
```
