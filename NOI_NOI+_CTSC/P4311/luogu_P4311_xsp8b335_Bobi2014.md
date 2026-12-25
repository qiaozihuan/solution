这是一道~~可癌的~~网络流题。

### 前置知识

- [网络流](https://oi.wiki/graph/flow/)

### 思路

先特判不合法的情况，再考虑源点向所有行建一条权值为可以不放士兵的数量（可以放士兵的减去题目要求要放的）的边，所有列则向汇点建一条权值为可以不放士兵的数量的边，每个可以放士兵的点表示当前行向当前列连一条权值为 $1$ 的边，表示每个位置最多删除一个士兵。

这样跑出的最大流就是最多可以删除几条边，然后用最多放士兵的点的数量减去最大流就是最少要放的边的数量了。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 210;
struct edge{
	int v,w,nxt;
} g[100005];
int n,m,k,s,t,dep[N],cur[N],st[N],cnt,l[N],c[N],cl[N],cc[N];
char mp[105][105];
bool bfs(){
	queue<int> q;
	memset(dep,-1,sizeof(dep));
	dep[s] = 0;
	q.push(s);
	while(q.empty() == false){
		int u = q.front();
		q.pop();
		if(u == t){
			return true;
		}
		for(int i = st[u];i != 0;i = g[i].nxt){
			int v = g[i].v,w = g[i].w;
			if(dep[v] == -1 and w > 0){
				dep[v] = dep[u] + 1;
				q.push(v);
			}
		}
	}
	return false;
}
int dfs(int u,int flow){
	if(u == t){
		return flow;
	}
	int sum = 0;
	for(int i = cur[u];i != 0;i = g[i].nxt){
		cur[u] = i;
		int v = g[i].v,w = g[i].w;
		if(dep[v] == dep[u] + 1 and w > 0){
			int f = dfs(v,min(flow,w));
			sum += f;
			flow -= f;
			g[i].w -= f;
			g[i ^ 1].w += f;
			if(flow == 0){
				break;
			}
		}
	}
	if(sum == 0){
		dep[u] = -1;
	}
	return sum;
}
int dinic(){
	int flow = 0;
	while(bfs() == true){
		memcpy(cur,st,sizeof(st));
		flow += dfs(s,1e9);
	}
	return flow;
}
void add(int u,int v,int w){
	g[++ cnt] = {v,w,st[u]};
	st[u] = cnt;
	g[++ cnt] = {u,0,st[v]};
	st[v] = cnt;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m >> k;
	cnt = 1;
	s = n + m + 1;
	t = s + 1;
	for(int i = 1;i <= n;i ++){
		cin >> l[i];
	}
	for(int i = 1;i <= m;i ++){
		cin >> c[i];
	}
	while(k --){
		int x,y;
		cin >> x >> y;
		if(mp[x][y] == 'X'){
			continue;
		}
		mp[x][y] = 'X';
		cl[x] ++;
		cc[y] ++;
	}
	for(int i = 1;i <= n;i ++){
		if(m - cl[i] < l[i]){
			cout << "JIONG!";
			return 0;
		}
	}
	for(int i = 1;i <= m;i ++){
		if(n - cc[i] < c[i]){
			cout << "JIONG!";
			return 0;
		}
	}
	for(int i = 1;i <= n;i ++){
		add(s,i,m - cl[i] - l[i]);
	}
	for(int i = 1;i <= m;i ++){
		add(n + i,t,n - cc[i] - c[i]);
	}
	int ans = 0;
	for(int i = 1;i <= n;i ++){
		for(int j = 1;j <= m;j ++){
			if(mp[i][j] == 'X'){
				continue;
			}
			ans ++;
			add(i,n + j,1);
		}
	}
	cout << ans - dinic();
	return 0;
}
```
