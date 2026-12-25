这是一道~~可癌的~~网络流题。

### 前置知识

- [最小割](https://oi.wiki/graph/flow/min-cut/)

### 思路

最大体验值等于总体验值减去最小浪费的体验值。

总体验值就是打分为正的电影的打分之和。

最小浪费的体验值可以用最小割求，因为可以让割完之后和原点在一起表示要看的，和汇点在一起的表示不看的。

我们考虑怎么建图，我们让源点连向打分为正的电影，权值为打分，打分为负的电影连向汇点，权值为打分的绝对值，然后对于每一个关系，直接从 $x$ 向 $y$ 连一条权值为 $d_{x,y}$ 的边。

割掉的边有以下情况：

- 是源点连向打分为正的电影的边，表示不看这部电影。
- 是打分为负的电影连向汇点的边，表示看这部电影。
- 是表示关系的边，表示舍去这个关系。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 110;
struct edge{
	int v,w,nxt;
} g[30005];
int n,m,s,t,dep[N],cur[N],st[N],cnt,ans;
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
	cin >> n >> m;
	cnt = 1;
    s = n + 1,t = s + 1;
    for(int i = 1;i <= n;i ++){
        int x;
        cin >> x;
        if(x > 0){
            add(s,i,x);
            ans += x;
        }else{
            add(i,t,-x);
        }
    }
	while(m --){
		int u,v,w;
		cin >> u >> v >> w;
		g[++ cnt] = {v,w,st[u]};
		st[u] = cnt;
		g[++ cnt] = {u,0,st[v]};
		st[v] = cnt;
	}
	cout << ans - dinic();
	return 0;
}
```
