模拟一下走的方式可以发现等价于在 $k$ 张图上同时走，那么先到达的点便可以选择原地横跳等其他未到达的点。

这就要求这 $k$ 个点路程的奇偶性相同。

考虑先处理出每个点离其所在的图的 $1$ 号点的奇偶最短路，设其分别为 $dis_{i,0/1}$。

对于一个 $G$ 上的节点 $(a_1, a_2, \cdots, a_k)$，其距离原点的距离即为

$$
\min( \max(dis_{a_i, 0}), \max(dis_{a_i, 1}))
$$

利用容斥将其转化为
$$
\max(dis_{a_i, 0}) + \max({dis_{a_i, 1}}) - \max(\max(dis_{a_i, 0}), \max({dis_{a_i, 1}}))
$$

考虑分别计算贡献，按值小到大枚举每个点作为最大值，方案数即为从剩余 $k-1$ 张图中每张图选一个已被加入的点，再将这个点加入。

## Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 1e5 + 7, M = 2e5 + 7, P = 1e9 + 7;
ll inv[N];
int K, n;
int root[N];
int hh, tt;
int dis[N][2];
vector<int>g[3][N];
int num[N];
struct Node{
	int u, w;
}q[N << 1];
struct Edge{
	struct edge{
		int to, pre;
	}e[M << 1];
	int head[N], tot;
	void add(int x, int y){
		e[++tot] = {y, head[x]};
		head[x] = tot;
	}
	void bfs(int op){
		hh = 1, tt = 0;
		q[++tt] = {root[op], 0};
		dis[root[op]][0] = 0;
		while(hh <= tt){
			int u = q[hh].u, w = q[hh].w;
			hh++;
			for(int i = head[u]; i; i = e[i].pre){
				int v = e[i].to;
				if(dis[v][w ^ 1] == -1){
					dis[v][w ^ 1] = dis[u][w] + 1;
					q[++tt] = {v, w ^ 1};
				}
			}
		}
		for(int i = root[op]; i < root[op + 1]; i++){
			if(dis[i][0] >= 0) g[0][dis[i][0]].push_back(op);
			if(dis[i][1] >= 0) g[1][dis[i][1]].push_back(op);
			if(min(dis[i][0], dis[i][1]) >= 0) g[2][max(dis[i][0], dis[i][1])].push_back(op);
		}
	}
}E;
void init(){
	inv[1] = 1;
	for(int i = 2; i <= N - 7; i++){
		inv[i] = 1ll * (P - (P / i)) * inv[P % i] % P;
	}
}
ll solve(vector<int>*v){
	int cnt = K;
	ll sum = 0, tmp = 1;
	memset(num, 0, sizeof(num));
	for(int i = 0; i <= n; i++){
		for(int u : v[i]){
			if(num[u]) tmp = tmp * inv[num[u]] % P;
			else cnt--;
			if(!cnt) sum = (sum + tmp * i % P) % P;
			tmp = tmp * (++num[u]) % P;
		}
	}
	return sum;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	init();
	cin >> K;
	for(int i = 1; i <= K; i++){
		int n_, m_;
		cin >> n_ >> m_;
		root[i] = n + 1;
		for(int j = 1; j <= m_; j++){
			int x, y;
			cin >> x >> y;
			E.add(n + x, n + y);
			E.add(n + y, n + x);
		}
		n += n_;
	}
	root[K + 1] = n + 1;
	memset(dis, -1, sizeof(dis));
	for(int i = 1; i <= K; i++) E.bfs(i);
	printf("%lld\n", (solve(g[0]) + solve(g[1]) - solve(g[2]) + P) % P);
	return 0;
}
```
