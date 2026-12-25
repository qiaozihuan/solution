[原题](https://www.luogu.com.cn/problem/P11352)

有 $m$ 个时刻，每时刻给出两个物体的大小关系，题目就是在问最少第几时刻能唯一确定第 $i$ 个物体的排名。

对于 $x$ 轻于 $y$，由 $x$ 向 $y$ 连一条边。先随便跑出一种拓扑序，对于某个节点 $u$，其在 $t$ 时刻拓扑序能被唯一确定的条件是：所有拓扑序大于它的节点，在 $t$ 时刻都有由拓扑序大于 $u$ 的拓扑序的点连出的入边，且所有拓扑序小于它的节点，在 $t$ 时刻都有由拓扑序小于 $u$ 的拓扑序的点出边。

条件有点拗口，实际上就是要符合两种情况：在拓扑序比 $u$ 靠后的节点组成的子图中，$u$ 得是唯一无入度的点，不然无法确定它和另一个无入度点的相对大小。而且在拓扑序比 $u$ 靠前的节点组成的子图中，$u$ 得是唯一无出度的点，不然也无法确定它和另一个无出度点的相对大小。

那么对于第一种，按拓扑序从大到小加入点，维护目前所有被加入的点最小有入边时刻的最大值。对于第二种，按拓扑序从小到大加入点，维护目前所有被加入的点最小有出边时刻的最大值。可以用单调队列维护。

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
using namespace std;
const int N=8e5+10;
int n,m,x[N],y[N];
int deg[N],id[N],mn[N],ans[N];
vector<int>v[N];
vector<pair<int,int> >g[N],e[N];
void tuopu(){
	int tot=0;
	queue<int>q;
	for(int i=1;i<=n;i++) if(!deg[i]) q.push(i);
	while(!q.empty()){
		int u=q.front();
		id[u]=++tot,q.pop();
		for(int to:v[u]){
			deg[to]--;
			if(!deg[to]) q.push(to);
		}
	}
}
priority_queue<pair<int,int> >tmp;
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		scanf("%d%d",&x[i],&y[i]);
		v[x[i]].push_back(y[i]);
		deg[y[i]]++;
	}
	tuopu();
	for(int i=1;i<=m;i++){
		x[i]=id[x[i]],y[i]=id[y[i]];
		g[x[i]].push_back({y[i],i});
		g[y[i]].push_back({x[i],i});
	}
	memset(mn,0x3f,sizeof(mn));
	for(int i=n;i>=1;i--){
		for(pair<int,int>t:g[i]){
			if(t.fi<i) continue;//一条边得连接目前子图里的两个点 
			int w=t.se,u=x[w],v=y[w];
			if(w<mn[v]){
				mn[v]=w;
				tmp.push({mn[v],v});
			}
		}
		while(!tmp.empty()&&mn[tmp.top().se]!=tmp.top().fi) tmp.pop();
		//剔除已经改变了的mn 
		if(!tmp.empty()) ans[i]=tmp.top().fi;
		if(mn[i]==mn[0]) tmp.push({mn[i],i});
	}
	while(!tmp.empty()) tmp.pop();
	memset(mn,0x3f,sizeof(mn));
	for(int i=1;i<=n;i++){
		for(pair<int,int>t:g[i]){
			if(t.fi>i) continue;
			int w=t.se,u=x[w],v=y[w];
			if(w<mn[u]){
				mn[u]=w;
				tmp.push({mn[u],u});
			}
		}
		while(!tmp.empty()&&mn[tmp.top().se]!=tmp.top().fi) tmp.pop();
		if(!tmp.empty()) ans[i]=max(ans[i],tmp.top().fi);
		if(mn[i]==mn[0]) tmp.push({mn[i],i});
	}
	for(int i=1;i<=n;i++){
		if(ans[id[i]]<=m) printf("%d ",ans[id[i]]);
		else printf("-1 ");
	}
	return 0;
}
```
