### 性质 A：只有边权为 $1$ 的边
“差的绝对值恰好为 $1$”即：

- 设当前点 $u$ 的度数为 $deg_u$。
- $\mathcal{P}$：取 $\frac{deg_u - 1}{2}$ 对出边，方向相反。
- $\mathcal{Q}$：取剩余的一条出边，方向任意。

我们将 $\mathcal{P}$ 视为经过 $u$ 的两条边；建虚拟点 $S$ 与每个 $u$ 相连，则我们也可以将 $\mathcal{Q}$ 视为经过 $u$ 的两条边：另一条是以 $S$ 为一个端点者。

接下来跑欧拉回路，按照走的顺序给回路上的边定向即可。时间复杂度为 $O(n + m)$。

需要注意的是，我们需要从 $S$ 和每个只含偶度点的连通块的任意点出发各跑若干次欧拉回路（见 [Hack](https://www.luogu.com.cn/discuss/778098)）。
### 无特殊性质
还是考虑一个点 $u$：

- 我们尽量将权相同的边内部配对。
- 若此时只剩一个 $1$，任意定向即可。
- 若此时 $1, 2$ 各剩一个，令其方向相反即可。

仿照性质 A 跑欧拉回路，dfs 时优先走与到此处的边同权者即可。时间复杂度为 $O(n + m)$。

代码：
```cpp
#include <vector>
#include <cstdio>
#include <cstdlib>

using namespace std;

typedef struct Edge_tag {
	int id;
	int end;
	Edge_tag(int id_, int end_){
		id = id_;
		end = end_;
	}
} Edge;

int deg[1000007], cur_edge[1000007][2], ans[4000007];
bool vis1[1000007], vis2[4000007];
vector<Edge> vec[1000007][2];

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

void dfs(int u, int op){
	int size = vec[u][op].size();
	vis1[u] = true;
	for (register int i = cur_edge[u][op]; i < size; i = cur_edge[u][op] + 1){
		int id = abs(vec[u][op][i].id);
		cur_edge[u][op] = i;
		if (!vis2[id]){
			vis2[id] = true;
			ans[id] = vec[u][op][i].id > 0 ? 0 : 1;
			dfs(vec[u][op][i].end, op);
		}
	}
	op ^= 1;
	size = vec[u][op].size();
	for (register int i = cur_edge[u][op]; i < size; i = cur_edge[u][op] + 1){
		int id = abs(vec[u][op][i].id);
		cur_edge[u][op] = i;
		if (!vis2[id]){
			vis2[id] = true;
			ans[id] = vec[u][op][i].id > 0 ? 0 : 1;
			dfs(vec[u][op][i].end, op);
		}
	}
}

int main(){
	int n = read(), m = read();
	for (register int i = 1; i <= m; i++){
		int u = read(), v = read(), w = read();
		w--;
		deg[u]++;
		deg[v]++;
		vec[u][w].push_back(Edge(i, v));
		vec[v][w].push_back(Edge(-i, u));
	}
	for (register int i = 1, j = m; i <= n; i++){
		if (deg[i] % 2 == 1){
			j++;
			vec[0][0].push_back(Edge(j, i));
			vec[i][0].push_back(Edge(-j, 0));
		}
	}
	dfs(0, 0);
	for (register int i = 1; i <= n; i++){
		if (!vis1[i]) dfs(i, 0);
	}
	for (register int i = 1; i <= m; i++){
		putchar(ans[i] + '0');
	}
	return 0;
}
```
