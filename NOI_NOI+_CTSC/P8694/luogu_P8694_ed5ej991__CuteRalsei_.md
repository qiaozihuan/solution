有一个事实：最小可重路径覆盖大小等于最小链覆盖。

具体的：



> 需要注意的是，这里对“链”的定义，不需要是 DAG 中连续的一条链，只需要前一个点能通过路径到达后一个点即可。你也可以理解为：一条连续的链，挖掉中间的一些点，形成的点集也算作“链”。
> 
> 另一个理解方式是：这里的“链划分”要求每个点不重不漏地属于一条链；但也可以理解为，链一定要是连续的，并且允许多条链重复经过同一个点，只需要保证每个点都被经过即可。（以这种角度去理解，可以称之为最小“可重链覆盖”。）
> 
> 这两种理解方式（即 (1) 最小链划分 和 (2) 最小可重链覆盖）是等价的，只不过前者的链可以跳过中间的点。
>
> ——[题解 P4298 【[CTSC2008]祭祀】](https://www.luogu.com.cn/article/05a58z7z)。

本题就是求最小人数，由于人走的是可重路径，所以求最小可重路径覆盖。也就是相邻的 $1$ 格子连边。

因此使用 floyd 求出传递闭包，重新建图即可。

复杂度：$O\left(\dfrac{nm}w+(nm)^{\frac 52}\right)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define fir(i, l, r) for(int i = l; i <= (int) r; i++)
#define fpr(i, r, l) for(int i = r; i >= (int) l; i--)
#define full(v) v.begin(), v.end()
#define endl '\n'
const int N = 810, M = 5e5 + 10;
int deg[N], top[N], lvl[N], cur[N], s, t;
array <int, 2> edg[M * 3];
array <int, 3> ed[M * 6];
bool bfs(){
	queue <int> q;
	q.push(s);
	fill(lvl + 1, lvl + t + 1, -1);
	lvl[s] = 0;
	while(q.size()){
		int u = q.front();
		q.pop();
		fir(e, deg[u - 1], deg[u] - 1){
			const auto [v, w, f] = ed[e];
			if(w && lvl[v] == -1){
				lvl[v] = lvl[u] + 1;
				q.push(v);
			}
		}
	}
	return lvl[t] != -1;
}
int dfs(int u, int cap){
	if(u == t) return cap;
	int flow = 0;
	fir(e, deg[u - 1] + cur[u], deg[u] - 1){
		cur[u] = e + 1 - deg[u - 1];
		auto & [v, w, f] = ed[e];
		if(w && lvl[v] == lvl[u] + 1){
			int use = dfs(v, min(cap, w));
			if(use){
				cap -= use;
				flow += use;
				w -= use;
				ed[deg[v - 1] + f][1] += use;
			}
			if(! cap) break ;
		}
	}
	return flow;
}
int dinic(){
	int flow = 0;
	while(bfs()) memset(cur, 0, sizeof(int) * t), flow += dfs(s, 1e9);
	return flow;
}
int fn[M], pre[N], nxt[N];//fn：哪一条边
bitset <N> vis[N], b[N];
#define id(i, j) (((i) - 1) * m + (j))
bitset <N> bbb;
signed main(){
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	int n, m, cnt = 0, eot = 0, popc = 0;
	cin >> n >> m;
	fir(i, 1, n){
		fir(j, 1, m){
			char bb;
			cin >> bb;
			b[i][j] = bb - '0';
			bbb[id(i, j)] = 1;
			if(! (bb - '0')) continue ;
			popc++;
		}
	}
	fir(i, 1, n){
		fir(j, 1, m){
			if(! b[i][j]) continue ;
			if(j < m && b[i][j + 1]) vis[id(i, j)][id(i, j + 1)] = 1;
			if(i < n && b[i + 1][j]) vis[id(i, j)][id(i + 1, j)] = 1;
		}
	}
	cnt = n * m;
	fir(k, 1, cnt){
		fir(i, 1, cnt) if(vis[i][k]) vis[i] |= vis[k]; 
	}
	fir(u, 1, cnt){
		if(! bbb[u]) continue ;
		fir(v, 1, cnt){
			if(! vis[u][v]) continue ;
			if(! bbb[v]) continue ;
			deg[u]++, deg[v + cnt]++;
			edg[++eot] = {u, v + cnt};
		}
	}
	s = cnt * 2 + 1, t = cnt * 2 + 2;
	fir(i, 1, cnt) edg[++eot] = {s, i}, deg[s]++, deg[i]++;
	fir(i, 1, cnt) edg[++eot] = {i + cnt, t}, deg[i + cnt]++, deg[t]++;
	fir(i, 1, t) deg[i] += deg[i - 1];
	fir(i, 1, eot){
		auto [u, v] = edg[i];
		ed[deg[u - 1] + top[u]++] = {v, 1, top[v]}; 
		ed[deg[v - 1] + top[v]++] = {u, 0, top[u] - 1}; 
	}
	int f = dinic();
	cout << popc - f << endl;
	return 0;
}

```
