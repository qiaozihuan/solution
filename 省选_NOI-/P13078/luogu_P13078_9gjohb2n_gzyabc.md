[原题戳这里](https://www.luogu.com.cn/problem/P13078)

作为个人第一道自己想出做法的紫题，写篇题解纪念一下

题目要求，对于一张图，给边赋权值，使得给定的边构成一棵最小生成树，并要求赋值字典序最小

容易发现，本题主要难点来自于字典序最小，不然直接对给定的边赋最小值就解决了

因为要求字典序最小我们可以采用贪心的思想，让编号小的边赋值尽可能小

具体而言我们可以按编号依次枚举每一条边，如果这条边是要求的树边，则直接给它赋值

如果这条边不是要求的树边，那该怎么做呢

根据求最小生成树的Kruskal算法，一条边不在最小生成树内，当且仅当将边按边权排序时，枚举到这条边时它所连的两个点已经在同一个连通块内了

所以，在枚举到一个非树边时，可以先强制把树上这两个点的最短路径上未被赋值的边按编号大小赋值，最后再给该边赋值，至此，一个 $O(n^2)$ 的做法出来了

考虑如何优化，我们发现多与的计算主要发生在树上搜索两个点最短路径时有很多已被赋值的边被多次重复搜到

这里我们注意到，每一次对树边赋值，相当与将两个连通块合并，可以用并查集维护，而树上最短路径又与lca有关，所以搬上lca模板

这样，我们可以从两端点出发，每次寻找其同一连通块祖先（并查集全部往祖先处合并，这样比较方便），然后将祖先与其父节点相连的边存入优先队列，接着再跳到祖先的父节点（祖先不为根节点时，祖先一定不与父节点在同一连通块，不然父节点就是祖先了），直到与lca位于同一连通块为止

最后我们再把边从优先队列中取出依次赋值，并将这些边所连的连通块的祖先全部与lca的祖先合并，当然不要忘记回去给非树边赋值（~~不然你这一通操作是为了什么~~），时间复杂度 $O(n\ logn)$

贴上代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 3e5 + 5;
using pr = pair<int, int>;//to, id
int n, m, f[N][19], cnt, pre[N], dep[N], ft[N];
struct ed {
	int u, v, w;
}a[N];
priority_queue<int, vector<int>, greater<int> > q;
bool b[N], vis[N];
vector<pr> g[N];
int query(int x) {//并查集 
	return x == ft[x] ? x : ft[x] = query(ft[x]);
}
void dfs(int u, int fa) { 
	f[u][0] = fa; dep[u] = dep[fa] + 1;
	for(pr e : g[u]) {
		int to = e.first, id = e.second;
		if(to == fa) continue;
		pre[to] = id;//记录每个点与其父节点相连的边 
		dfs(to, u);
	}
}
int lca(int x, int y) {//lca模板 
	if(x == y) return x;
	if(dep[x] < dep[y]) swap(x, y);
	int dlt = dep[x] - dep[y];
	for(int j = 18;j >= 0;j--) {
		if((dlt >> j) & 1) x = f[x][j];
	}
	if(x == y) return x;
	for(int j = 18;j >= 0;j--) {
		if(f[x][j] != f[y][j]) {
			x = f[x][j]; y = f[y][j];
		}
	}
	return f[x][0];
}
int main() {
	scanf("%d%d", &n, &m);
	for(int i = 1;i <= m;i++) {
		scanf("%d%d", &a[i].u, &a[i].v);
	}
	for(int i = 1;i < n;i++) {
		int r; scanf("%d", &r);
		b[r] = true;
		g[a[r].u].push_back({a[r].v, r});
		g[a[r].v].push_back({a[r].u, r});
	}
	dfs(1, 0);
	for(int j = 1;j < 18;j++) {
		for(int i = 1;i <= n;i++) {
			f[i][j] = f[f[i][j - 1]][j - 1];
		} 
	}
	for(int i = 1;i <= n;i++) ft[i] = i;
	for(int i = 1;i <= m;i++) {//按编号枚举每条边 
		if(vis[i]) continue;
		if(b[i]) {//如果是树边 
			vis[i] = true; a[i].w = ++cnt;//赋值，标记 
			int q1 = query(a[i].u), q2 = query(a[i].v);
			if(dep[a[i].u] > dep[a[i].v] && q1 != q2) ft[q1] = q2;//合并连通块 
			else ft[q2] = q1;
		} else {//不是树边 
			int u = query(a[i].u), v = query(a[i].v);
			int lc = lca(u, v);
			int qx = query(lc);
			while(1) {
				if(u == qx) break;//如果与lca处于同一连通块，退出循环 
				else q.push(pre[u]);
				u = query(f[u][0]);//找父节点祖先 
			}
			while(1) {
				if(v == qx) break;
				else q.push(pre[v]);
				v = query(f[v][0]);
			}
			while(!q.empty()) {
				int c = q.top(); q.pop();
				a[c].w = ++cnt; vis[c] = true;//赋值，标记 
				int q1 = query(a[c].u), q2 = query(a[c].v);
				if(q1 != qx) ft[q1] = qx;//合并连通块 
				if(q2 != qx) ft[q2] = qx;
			}
			a[i].w = ++cnt;
		}
	}
	for(int i = 1;i <= m;i++) {
		printf("%d ", a[i].w);
	}
	return 0;
}
```
