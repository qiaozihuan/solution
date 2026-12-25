# Solution

如果你写过 CF1062F ，这道题就是送分题。

将问题略加转化：对于每个 $u$，求最小的 $t$ 使得保留所有出现时间 $\le t$ 的边，$\forall v \neq u$，存在 $u \to v$ 的路径或 $v \to u$ 的路径。

考虑求出一个拓扑序。显然我们要求当前点出队列时，队列里没有其他元素。剩下所有未入队列的点都可以由当前节点到达。

对于每个点，保留**所有未被遍历过的入边中出现时间最小的那一条**，显然不改变连通性。求这些边时间的最大值即可。

正反跑两遍上述流程，即可求得答案。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=200000+10;
int n,m,tot,rnk[MAXN],rev[MAXN],ans[MAXN],flg[MAXN],deg[MAXN];
multiset<int> zt,ot[MAXN];
vector<pair<int,int>> G[MAXN],g[MAXN];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,m) {
		int x,y;
		cin>>x>>y,G[x].push_back({y,i}),g[y].push_back({x,i});	
	}
	ffor(i,1,n) deg[i]=g[i].size();
	queue<int> qq;
	ffor(i,1,n) if(!deg[i]) qq.push(i);
	while(!qq.empty()) {
		int u=qq.front();
		qq.pop();
		rnk[u]=++tot,rev[tot]=u;
		for(auto pr:G[u]) {
			int u=pr.first;
			if(!(--deg[u])) qq.push(u);
		}
	}
	priority_queue<int> q;
	ffor(i,1,n) {
		for(auto pr:g[i]) ot[i].insert(pr.second);
		if(!ot[i].empty()) zt.insert(*ot[i].begin());	
	}
	int sze=0;
	ffor(i,1,n) deg[i]=g[i].size();
	ffor(i,1,n) if(!deg[i]) q.push(-rnk[i]),sze++;
	while(!q.empty()) {
		int u=rev[-q.top()];
		q.pop();
		sze--;
		if(!sze) {if(!zt.empty()) ans[u]=max(ans[u],*(--zt.end()));}
		else flg[u]=1;
		for(auto pr:G[u]) {
			int v=pr.first,w=pr.second,ori=*ot[v].begin();
			zt.erase(zt.find(ori)),ot[v].erase(ot[v].find(w));
			if(!ot[v].empty()) zt.insert(*ot[v].begin());
			if(!(--deg[v])) q.push(-rnk[v]),sze++;	
		}
	}
	zt.clear();
	ffor(i,1,n) {
		ot[i].clear();
		for(auto pr:G[i]) ot[i].insert(pr.second);
		if(!ot[i].empty()) zt.insert(*ot[i].begin());	
	}
	sze=0;
	ffor(i,1,n) deg[i]=G[i].size();
	ffor(i,1,n) if(!deg[i]) q.push(rnk[i]),sze++;
	while(!q.empty()) {
		int u=rev[q.top()];
		q.pop();
		sze--;
		if(!sze) {if(!zt.empty()) ans[u]=max(ans[u],*(--zt.end()));}
		else flg[u]=1;
		for(auto pr:g[u]) {
			int v=pr.first,w=pr.second,ori=*ot[v].begin();
			zt.erase(zt.find(ori)),ot[v].erase(ot[v].find(w));
			if(!ot[v].empty()) zt.insert(*ot[v].begin());
			if(!(--deg[v])) q.push(rnk[v]),sze++;	
		}
	}
	
	ffor(i,1,n) if(flg[i]) cout<<-1<<' '; else cout<<ans[i]<<' ';
	return 0;
}
```
