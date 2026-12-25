博弈论。

对于这种删点的题目，即走过一个点后该点不可再次经过，都可以这样考虑：如果这张图存在一个完美匹配，则后手必胜，否则先手必胜。

如果存在完美匹配，则无论先手选择哪个点，后手都可以选择该点的匹配点，这样最后的路径一定是一条交错边组成的路径，先手最后一定会无点可选；如果不存在完美匹配，找出这张图的最大匹配，先手可以选择一个未匹配的点为起点，这样后手一定会选择一个匹配上的点，这时候先手就可以去选择该点的匹配点，走一条交错边组成的路径。而且，这条路径上一定不会再有未匹配的点，否则就存在增广路，与最大匹配相矛盾。

至于树上的匹配，我们考虑贪心。如果点 $u$ 的子树内有未匹配的点，则点 $u$ 优先去匹配子树内的点；否则就上传，去匹配父节点。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+100;

int read() {
	int x = 0; char ch = getchar();
	while(ch<'0' || ch>'9') ch = getchar();
	while(ch>='0'&&ch<='9') x = x*10+(ch-48), ch = getchar();
	return x;
}
int head[N], tot;
struct node {
	int nxt, to;
} edge[N<<1];

void add(int u, int v) {
	edge[++tot].nxt = head[u];
	edge[tot].to = v;
	head[u] = tot;
}

int f[N];
void dfs(int u, int fath) {
	f[u] = 1;
	int sum = 0;
	for(int i = head[u]; i; i = edge[i].nxt) {
		int v = edge[i].to;
		if(v == fath) continue;
		dfs(v, u);
		if(f[u] && f[v]) {
			--f[u], --f[v];
		}
		sum+=f[v];
	}
	f[u]+=sum;
}

int n;

int main() {
	n = read();
	for(int i = 1; i<n; ++i) {
		int u = read(), v = read();
		add(u, v);
		add(v, u);
	}
	dfs(1, 0);
	if(f[1]) puts("Alice");
	else puts("Bob");
	return 0;
}
```
