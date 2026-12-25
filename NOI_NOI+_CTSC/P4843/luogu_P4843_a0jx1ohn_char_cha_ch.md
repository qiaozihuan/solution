## 基础建图

题目描述 : 给出一个DAG，每次你要选择多条路径，使得每条边至少出现一次，求最少的路径数量。

看到至少，想到上下界网络流，于是建边就出来了：

- $(s,u,0,\infty)$ 代表的是 $u$ 是路径的起点。

- $(u,t,0, \infty)$ 代表的是 $u$ 是路径的终点。

- $(u,v,1, \infty)$ 代表的是每一条边只经过一次。

大部分人都是去套了一遍板子，但实际上不用，因为我们可以手动地找一组可行流。

## 手动可行流

首先先把上下界图改造为汇源网络流图：

- $(s,u,\infty)$

- $(u,t,\infty)$

- $(u,v,\infty - 1)$

- $(s',v,1)$

- $(u,t',1)$

- $(t,s,\infty)$

这时候发现我们能很容易手动流出一个最大流，因为有一个明显的增广路：$s',v,t,s,u,t'$ 。

然后我们手动地把这个图流一下，删去附加边，图就变成了：

- $(s,u,\infty - out_u)$

- $(u,s,out_u)$

- $(u,t,\infty - in_v)$

- $(t,u,in_u)$

- $(u,v,\infty)$

我们再根据这个图去跑一遍最大流。因为源汇上下界网络流的最小流等于可行流减去 $t-s$ 的最大流，所以我们就把边数减去这个图的最大流就是答案了。

code:

``` cpp

#include<cstdio>
#include<algorithm>
#include<queue>
using namespace std;

const int N = 1009, inf = 1e9;

struct node
{
	int v, w, nxt;
}e[N * 1000];

int head[N], cnt = 1, now[N], dep[N], ss, tt, s, t, n;

void add(int u, int v, int w)
{
	e[++ cnt] = {v, w, head[u]}, head[u] = cnt;
}

void ADD(int u, int v, int w, int p = 0)
{
	add(u, v, w), add(v, u, p); 
}

bool bfs()
{
	for (int i = 0;i <= 2 * n + 1;++ i)
		now[i] = head[i], dep[i] = 0;
	queue < int > q;
	q.push(t);
	dep[t] = 1;
	while (!q.empty())
	{
		int u = q.front();
		q.pop();
		for (int i = head[u], v;i;i = e[i].nxt)
		{
			v = e[i].v;
			if (e[i ^ 1].w && !dep[v])
				dep[v] = dep[u] + 1, q.push(v);
		}
	}
	return dep[s];
}

int dfs(int u, int flow)
{
	if (u == t)
		return flow;
	int lim = flow;
	for (int i = now[u], v, w, k;i && flow;i = e[i].nxt)
	{
		now[u] = i, v = e[i].v, w = e[i].w;
		if (w && dep[u] == dep[v] + 1)
			k = dfs(v, min(flow, w)), flow -= k, e[i].w -= k, e[i ^ 1].w += k;
	}
	return lim - flow;
}

int in[N];

int main()
{
	scanf("%d", &n);
	ss = 0, tt = n + 1;
	t = ss, s = tt;
	int ans = 0;
	for (int i = 1, l, x;i <= n;++ i)
	{
		scanf("%d", &l);
		ans += l;
		ADD(ss, i, inf - l, l);
		while (l --)
			scanf("%d", &x), ADD(i, x, inf - 1), ++ in[x];
	}
	for (int i = 1;i <= n;++ i)
		ADD(i, tt, inf - in[i], in[i]);
	while (bfs())
		ans -= dfs(s, 1e9);
	printf("%d\n", ans);
	
	return 0;
}

```

## 总结

这道题主要的精髓：

- 至少想到上下界，求最少想到上下界最小流

- 发现图比较特殊就手动找可行流
