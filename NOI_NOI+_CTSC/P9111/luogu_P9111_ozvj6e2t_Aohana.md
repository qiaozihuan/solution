# Sol

## 题目大意

我给你一个 $n$ 个节点的树，每个点权值 $d_i$，要求你按某种顺序销毁树上的节点。

销毁某个点 $x$ 后，所有和它相连且没被销毁的点的权值会累加上 $d_x$。

并且，此时你可以获得 $d_x$ 的收益。

要求你确定一种顺序，使得收益最大化。

## 技巧：提前钦定

我们考虑把树定向，若一个点定向后能到达 $k_i$ 个点，则它带来的收益是 $d_i \times k_i$。

这种树上问题，一般会使用树形 DP 求解，但是树形 DP 只能考虑子树内的情况。

而这道题目涉及到了整棵树，所以我们就需要**提前钦定当前点能到全树的几个点。**

## 状态设计

设 $f_{i, j, k}$ 表示 $i$ 子树内节点全部完成定向，$i$ 能到子树内的 $j$ 个点，全树的 $k$ 个点的最大收益。

## 状态计算

转移时逐个子树合并，讨论 $u$ 和 $v$ 之间的方向即可。

详细可见代码，毕竟，有了状态设计后状态计算就是自然而然的过程了。

```
#include <cstring>
#include <iostream>
#include <algorithm>

using namespace std;

typedef long long LL;

const int N = 410, M = 810;
const LL INF = 0x3f3f3f3f3f3f3f3f;

int n;
int a[N];
int h[N], e[M], ne[M], idx;
int sz[N];
LL f[N][N][N], tmp[N][N];

void add(int a, int b)
{
	e[idx] = b, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs(int u, int fa)
{
	sz[u] = 1;
	for (int i = 1; i <= n; i ++ ) f[u][1][i] = (LL)i * a[u];
	
	for (int i = h[u]; ~i; i = ne[i])
	{
		int son = e[i];
		if (son == fa) continue;
		dfs(son, u);

    // 下面这部分就是状态计算了
		memset(tmp, -0x3f, sizeof tmp);
		for (int j = 1; j <= sz[u]; j ++ )
			for (int a = 1; a <= sz[son]; a ++ )
				for (int k = j; k <= n; k ++ )
				{
					if (a + k <= n)
						tmp[j][k] = max(tmp[j][k], f[u][j][k] + f[son][a][a + k]);
					tmp[j + a][k] = max(tmp[j + a][k], f[u][j][k] + f[son][a][a]);
				}
		memcpy(f[u], tmp, sizeof f[u]);
		
		sz[u] += sz[son];
	}
}

int main()
{
	scanf("%d", &n);
	for (int i = 1; i <= n; i ++ ) scanf("%d", &a[i]) ;
	
	memset(h, -1, sizeof h);
	for (int i = 2; i <= n; i ++ )
	{
		int x;
		scanf("%d", &x);
		add(x, i), add(i, x);
	}
	
	memset(f, -0x3f, sizeof f);
	dfs(1, -1);
	
	LL res = -INF;
	for (int i = 1; i <= n; i ++ ) res = max(res, f[1][i][i]);
	printf("%lld\n", res);
	
	return 0;
}
```
