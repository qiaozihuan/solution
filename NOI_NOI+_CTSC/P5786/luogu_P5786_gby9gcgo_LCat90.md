### $\text{Hints}$

> DAG 中选择一棵树，使得这棵树每个点的儿子（**没有孙子**）数的最大值最小。

首先二分这个值 $k$，转化为判断。

$n \le 50$？

### $\text{Sol}$

尝试用全新的角度看待问题：树的性质。

假设我们把 $i$ 为父亲，$j$ 为儿子的关系视作 $i\to j$ 的一条边。

+ 每个点的入度只为 $1$。

+ 每个点的出度至多为 $k$。

可以发现这就是一个充满多限制的选择题，容易想到转变为流问题。

按照套路进行拆点，$[1,n]$ 为出点，$[n+1,2n]$ 为入点。

然后按照常规建边。请自行思考建边方法。

建完边后跑一边最大流如果流量等于 $N$ 即满足。

--------

找到最小的最大值后，需要输出方案。

枚举当前要算的位置 $i$，然后从小到大枚举它的父亲 $j$。然后将所有连向 $i$ 的边去掉，只保留 $j\to i$。此时再跑一遍最大流，如果仍然满流则说明这条边合法，并且是字典序最小的。

找到一个过后就永久保留这条边，即不还原。以保证后面选择边是正确的。

----------------

分析复杂度：

最大流 $O(N^2M)=O(N^4)$。二分 $O(\log n)$。

枚举方案 $O(N^2)\times O(N^2M)=O(N^6)$。

但是最大流跑不满，因为流量不是很大。

--------------------

```cpp
#include <bits/stdc++.h> 
#define pb push_back
using namespace std;
const int N = 5e3 + 5, M = 5e3 + 5, inf = 1e9;
int n, S, T, d[N] = {}, ans[N];
int cnt = 1, head[N], nxt[M], To[M], fl[M], cost[M];
bool vis[M], fa[105][105], sb[N][N];
vector <int> G[N]; 
void add(int x, int y, int z) { 
	nxt[++cnt] = head[x], To[cnt] = y, fl[cnt] = z, head[x] = cnt;
	nxt[++cnt] = head[y], To[cnt] = x, fl[cnt] = 0, head[y] = cnt;
}
namespace Flow {
	int maxflow = 0, aug[N] = {}, fa[N] = {}, now[N]; 
	bool bfs() {
		memset(d, 0, sizeof d);
		memset(aug, 0, sizeof aug);
		memset(vis, 0, sizeof vis);
		queue <int> q;
		q.push(S);
		vis[S] = 1; aug[S] = inf, now[S] = head[S], d[S] = 1; 
		while(!q.empty()) {
			int p = q.front();
			q.pop();
			if(p == T) return 1;
			for(int i = head[p];i;i = nxt[i]) {
				int to = To[i], val = fl[i];
				if(val <= 0 or vis[to]) continue ;
				vis[to] = 1, fa[to] = i, aug[to] = min(aug[p], val);
				d[to] = d[p] + 1, now[to] = head[to];
				q.push(to);
			}
		}
		return 0;
	}
	int dinic(int x, int flow) {
		if(x == T) return flow;
		int rest = flow;
		for(int i = now[x];i and rest;i = nxt[i]) {
			now[x] = i; int to = To[i], val = fl[i];
			if(val > 0 and d[to] == d[x] + 1) {
				int c = dinic(to, min(val, rest));
				if(!c) d[to] = 0;
				fl[i] -= c;
				fl[i ^ 1] += c;
				rest -= c;
			} 
		}
		return flow - rest;
	}
	int Dinic() {
		int flow = 0; maxflow = 0;
		while(bfs()) while(flow = dinic(S, inf)) maxflow += flow;
		return maxflow;
	}
} ;
bool check(int x) {
	S = 0, T = 2 * n + 2;
	memset(head, -1, sizeof head);
	cnt = 1;  // 左边是出边 右边是入边 
	for(int i = 1;i <= n; ++i) add(S, i, x);
	for(int i = n + 1;i <= 2 * n; ++i) add(i, T, 1);
	for(int i = 1;i <= n; ++i) 
		for(int to = 1;to <= n; ++to) if(sb[to][i] and fa[to][i]) add(i, to + n, 1);
	add(S, 2 * n + 1, inf);
	for(int i = 1;i <= n; ++i) if(sb[i][n + 1] and fa[i][n + 1]) add(2 * n + 1, i + n, 1);
	int t = Flow :: Dinic(); 
	return t == n;	
}
signed main() {
	cin >> n;
	memset(fa, 1, sizeof fa);
	for(int i = 0;i <= n; ++i)
		for(int j = 1;j <= n; ++j) {
			char ch;
			cin >> ch;
			if(ch == 'N') continue ;
			if(i == 0) sb[j][n + 1] = 1; // 
			else sb[i][j] = 1;
		}	
	int l = 0, r = n;
	while(l < r) {
		int mid = l + r >> 1;
		if(check(mid)) r = mid;
		else l = mid + 1;
	} 
	for(int i = 1;i <= n; ++i) {
		bool f = 0;
		memset(fa[i], 0, sizeof fa[i]); 
		for(int to = 1;to <= n + 1; ++to) 
		if(sb[i][to]) {
			fa[i][to] = 1; // to 到 i 
			if(check(l)) {
				f = 1; 
				ans[i] = to; 
				break ;	
			}
			fa[i][to] = 0;
		} 
	}
	for(int i = 1;i <= n; ++i) cout << ans[i] - 1 << " "; 
	return 0;
}
```
