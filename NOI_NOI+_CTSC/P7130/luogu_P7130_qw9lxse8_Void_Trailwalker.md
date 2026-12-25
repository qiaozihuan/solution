题面就是要求选出一些点，满足每个子树中被选的点不能超过一半（向下取整），最大化点权之和。  
首先我们考虑如果已经知道了某个节点（称为 $u$）的子树除它以外的最优选择方案，怎么推出包含这个节点的方案。  
我们发现选择一个节点的代价都是一样的，只会使得它所有的祖先节点能选的点的个数减一，而不会影响到其它子树。  
也就是说，如果我们当前子树少选一个，并不会导致其它子树可以多选一个，那么我们肯定要选满才能到达最优。  
所以直接用优先队列维护即可，合并的话直接用启发式合并即可。  
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
priority_queue<int,vector<int>,greater<int> > p[500005];
int n , w[500005] , siz[500005] , ans[500005];
vector<int> vec[500005];
void merge(int u , int v){
	if(p[u].size()<p[v].size())swap(p[u],p[v]);
	while(!p[v].empty())p[u].push(p[v].top()) , p[v].pop();
	ans[u] += ans[v];
}
void dfs(int u , int fa){
	siz[u] = 1;
	for(int v:vec[u]){
		if(v==fa)continue;
		dfs(v,u) , siz[u] += siz[v];
		merge(u,v);
	}
	p[u].push(w[u]) , ans[u] += w[u];
	while(p[u].size()>siz[u]/2)ans[u] -= p[u].top() , p[u].pop();
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	for(int i=1;i<=n;i++)cin >> w[i];
	for(int i=1;i<n;i++){
		int u , v;cin >> u >> v;
		vec[u].push_back(v) , vec[v].push_back(u);
	}
	dfs(1,0);
	cout << ans[1];
	return 0;
}
```
