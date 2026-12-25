把无向边 $(u,v)$ 变成两条有向边 $u\to v$ 和 $v\to u$，之后，对每条边在新图上建立一个点，边 $u\to v$ 和边 $v\to w$ 在新图上的对应点有连边，当且仅当原图中不存在边 $(u,w)$。

这样，新图上的环和原图上满足「环上点的导出子图中不包含三元环」的环一一对应，因为原图中的三元环 $u\to v\to w\to u$ 的三条边在新图上对应的点之间都没有连边。

只需要找到新图上不包含其他环的一个环，因为它在原图上也不包含三元环，所以它一定合法。找不到则无解。

如何找这个环：按 dfs 的顺序考虑新图上每个点 $u$，如果 $u$ 的出边有返祖边，只需找到这些返祖边连向的祖先中深度最深的祖先 $v$，那么环 $v\to\cdots\to u\to v$ 在新图上一定不包含其他环（如果它包含其他环，那么这个环已经被 $u$ 的某个祖先找到）。注意应该先找 $u$ 的返祖边，再遍历 $u$ 的子树。

时间复杂度为 $\mathcal O(nm)$。

注意在洛谷上提交时不能输出换行，否则 `spj` 会输出 `wrong output format Unexpected end of file - int32 expected`。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e3 + 8, M = 1e5 + 8;
int head[N], nxt[M * 2], ver[M * 2], tot = 1;
bool g[N][N];
vector<int> edge[M * 2];
int dep[M * 2], fat[M * 2];
bool ins[M * 2];

void add(int u, int v)
{ nxt[++tot] = head[u], ver[tot] = v, head[u] = tot; }

void dfs(int u, int fa)
{
	dep[u] = dep[fa] + 1;
	fat[u] = fa;
	ins[u] = true;
	int w = 0;
	for(int v : edge[u])
		if(v != fa && ins[v] && dep[v] > dep[w])
			w = v;
	if(w)
	{
		for(int v = u; ; v = fat[v])
		{
			printf("%d ", ver[v]);
			if(v == w)
				break;
		}
		// puts("");
		exit(0);
	}
	for(int v : edge[u])
		if(!dep[v])
			dfs(v, u);
	ins[u] = false;
}

int main()
{
	int n, m;
	scanf("%d%d", &n, &m);
	for(int i = 1, u, v; i <= m; i++)
	{
		scanf("%d%d", &u, &v);
		g[u][v] = g[v][u] = true;
		add(u, v), add(v, u);
	}
	for(int v = 1; v <= n; v++)
	{
		for(int i = head[v]; i; i = nxt[i])
			for(int j = nxt[i]; j; j = nxt[j])
			{
				const int u = ver[i], w = ver[j];
				if(!g[u][w])
					edge[i ^ 1].push_back(j), edge[j ^ 1].push_back(i);
			}
	}
	for(int i = 2; i <= tot; i++)
		if(!dep[i])
			dfs(i, 0);
	puts("no");
	return 0;
}
```
