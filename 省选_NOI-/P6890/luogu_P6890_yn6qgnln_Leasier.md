显然原图是一个内向基环树森林，考虑一个一个连通块地讨论。

下面忽略连通块中有 $1$ 的情况。这个是容易在下面讨论的基础上加上去的。

对于树上的部分，显然我们一开始会把 $1$ 连向所有叶子，然后删掉现在跟 $1$ 距离 $\leq k$ 的点，再对新的叶子做上述处理，直到所有非环上的点都被删空。实现时可以考虑每次 bfs 更新 dis 数组。

对于环上的部分，一个直观的想法是把 $1$ 连向某个跟 $1$ 距离仍 $> k$ 的点，然后从这个点出发类似地删边，再找到下一个需要加边的点，直到环上的点都被删空。

但直接枚举从哪里开始删的时间复杂度是 $O(len^2)$ 的，显然不能通过。

注意到连续的至多 $k$ 个需要加边的点中至少有一个可以作为合法的开头，于是我们从第一个开始枚举 $k$ 个需要加边的点，而上述模拟一次的时间复杂度为 $O(\frac{len}{k})$，于是一个环的总时间复杂度为 $O(len)$，可以接受。

综上，时间复杂度为 $O(n)$。

代码：
```cpp
#include <iostream>
#include <queue>
#include <cstdio>

using namespace std;

typedef struct {
	int nxt;
	int end;
} Edge;

int cnt = 0, tm = 0;
int to[500007], head[500007], dis[500007], vis[500007], loop[500007], fa[500007], son_cnt[500007], nxt[1000007];
Edge edge[500007];
queue<int> q;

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

inline void add_edge(int start, int end){
	cnt++;
	edge[cnt].nxt = head[start];
	head[start] = cnt;
	edge[cnt].end = end;
}

void dfs(int u, int father){
	fa[u] = father;
	for (int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		if (vis[x] != tm){
			son_cnt[u]++;
			dfs(x, u);
		}
	}
	if (son_cnt[u] == 0) q.push(u);
}

void mark(int u){
	vis[u] = tm;
	for (int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		if (fa[x] == u) mark(x);
	}
}

int main(){
	int n = read(), k = read(), ans = 0;
	for (int i = 1; i <= n; i++){
		int x = read(), y = read();
		to[x] = y;
		add_edge(y, x);
	}
	dis[1] = 0;
	for (int i = 2; i <= n; i++){
		dis[i] = 2e9;
	}
	for (int i = 1; i <= n; i++){
		if (vis[i] == 0){
			int u = i, cnt = 0, db;
			tm++;
			while (vis[u] != tm){
				vis[u] = tm;
				u = to[u];
			}
			tm++;
			while (vis[u] != tm){
				vis[u] = tm;
				loop[++cnt] = u;
				u = to[u];
			}
			db = cnt * 2;
			for (int j = 1; j <= cnt; j++){
				dfs(loop[j], 0);
			}
			while (!q.empty()){
				int cur = q.front();
				q.pop();
				for (int j = head[cur]; j != 0; j = edge[j].nxt){
					int x = edge[j].end;
					if (vis[x] != tm) dis[cur] = min(dis[cur], dis[x] + 1);
				}
				if (vis[cur] != tm){
					if (dis[cur] > k){
						dis[cur] = 1;
						ans++;
					}
					if (--son_cnt[to[cur]] == 0) q.push(to[cur]);
				}
			}
			for (int j = 1; j <= 2; j++){
				for (int x = 1; x <= cnt; x++){
					int t = x % cnt + 1;
					dis[loop[t]] = min(dis[loop[t]], dis[loop[x]] + 1);
				}
			}
			nxt[db + 1] = 0x7fffffff;
			for (int j = db; j >= 1; j--){
				nxt[j] = dis[loop[(j - 1) % cnt + 1]] > k ? j : nxt[j + 1];
			}
			if (nxt[1] != 0x7fffffff){
				int cur_ans = 0x7fffffff;
				for (int j = 1, x = 1; j <= cnt && x <= k; j++){
					if (dis[loop[j]] > k){
						int up2 = j + cnt - 1, val = 0;
						for (int y = j; y <= up2; ){
							if (nxt[y] > up2) break;
							y = nxt[y] + k;
							val++;
						}
						if (cur_ans > val) cur_ans = val;
						x++;
					}
				}
				ans += cur_ans;
			}
			tm++;
			for (int j = 1; j <= cnt; j++){
				mark(loop[j]);
			}
		}
	}
	cout << ans;
	return 0;
}
```
