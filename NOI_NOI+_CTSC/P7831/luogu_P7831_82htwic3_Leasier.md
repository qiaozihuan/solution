小清新妙妙题。

------------

首先可以拓扑排序删掉无法到达任何一个环的点，它们的答案显然显然为 $-1$。

接下来，一个简单的想法是：

- 设 $f_u$ 表示从 $u$ 出发无限走至少需要多少资产。
- 不难发现有 $f_u = \displaystyle\min_{u \to^{r, p} v} \max(f_v - p, r)$。
- 但问题在于我们很难精确地给出一些 $f_u$ 的初值，于是就没法直接像最短路一样转移了 /ng

虽然精确值很难给出，但我们可以**考虑某些 $f_u$ 的上界**，然后据此进行**调整**。

设图中 $r$ 最大的边为 $u \to^{r, p} v$，则 $f_u \leq r$，因为资产在行走过程中**单调不降**，于是我们可以凭借 $r$ 的初始资产走遍 $u$ 所在 SCC。

类似于差分约束，我们考虑拿 $f_u = r$ 去调整其他 $f_x$——直接从 $u$ 出发在反图上 SPFA 或 Dijkstra，但更新次数看上去似乎有点问题？

**注意到这条边此后就没用了——因为我们一定可以不经过 $u \to v$ 这条边使得其他 $f_x \leq r$。**

考虑删掉这条边，此后图上出现了一些不能到达环的点——此时我们可以拓扑排序给出它们对应的 $f$ 值，此时我们也可以删掉这些点。

接下来又变为了**每个点都可以到达环**的情况，于是我们继续找出一条没用过的边，重复上述过程，直到每条边都被用过即可。

时间复杂度为 $O(n + m \log m)$。

代码：
```cpp
#include <iostream>
#include <algorithm>
#include <queue>
#include <cstdio>

using namespace std;

typedef struct {
	int id;
	int nxt;
	int start;
	int end;
	int r;
	int p;
} Edge;

int cnt = 0;
int head[200007], deg[200007], ans[200007];
bool vis[200007];
Edge edge1[200007], edge2[200007];
queue<int> q;

bool operator <(const Edge a, const Edge b){
	return a.r > b.r;
}

inline int read(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

inline void add_edge(int id, int start, int end, int r, int p){
	cnt++;
	edge2[cnt].id = id;
	edge2[cnt].nxt = head[start];
	head[start] = cnt;
	edge2[cnt].end = end;
	edge2[cnt].r = r;
	edge2[cnt].p = p;
	deg[end]++;
}

int main(){
	int n = read(), m = read();
	for (int i = 1; i <= m; i++){
		edge1[i].id = i;
		edge1[i].start = read();
		edge1[i].end = read();
		edge1[i].r = read();
		edge1[i].p = read();
		add_edge(i, edge1[i].end, edge1[i].start, edge1[i].r, edge1[i].p);
	}
	for (int i = 1; i <= n; i++){
		ans[i] = 0x7fffffff;
		if (deg[i] == 0) q.push(i);
	}
	while (!q.empty()){
		int cur = q.front();
		q.pop();
		for (int i = head[cur]; i != 0; i = edge2[i].nxt){
			int x = edge2[i].end;
			vis[edge2[i].id] = true;
			if (--deg[x] == 0) q.push(x);
		}
	}
	sort(edge1 + 1, edge1 + m + 1);
	for (int i = 1; i <= m; i++){
		if (!vis[edge1[i].id]){
			int u = edge1[i].start;
			vis[edge1[i].id] = true;
			ans[u] = min(ans[u], edge1[i].r);
			if (--deg[u] == 0){
				q.push(u);
				while (!q.empty()){
					int cur = q.front();
					q.pop();
					for (int j = head[cur]; j != 0; j = edge2[j].nxt){
						if (vis[edge2[j].id]) continue;
						int x = edge2[j].end;
						vis[edge2[j].id] = true;
						ans[x] = min(ans[x], max(ans[cur] - edge2[j].p, edge2[j].r));
						if (--deg[x] == 0) q.push(x);
					}
				}
			}
		}
	}
	for (int i = 1; i <= n; i++){
		if (ans[i] == 0x7fffffff){
			cout << -1 << " ";
		} else {
			cout << ans[i] << " ";
		}
	}
	return 0;
}
```
