[题目](https://www.luogu.com.cn/problem/P4843)

题解都是使用最小流、费用流，本篇题解介绍**只跑一遍最大流**的解法。加上快读容易拿到最优解。

---

记虚拟源点为 $s$，虚拟汇点为 $t$，$f(u,v)$ 表示边 $(u,v)$ 的覆盖次数，将其视为流量。

其中 $f(s,u)$ 表示以 $u$ 为起点的路径数量；$f(u,t)$ 表示以 $u$ 为终点的路径数量。

要求所有斜坡 $(u,v)$ 满足 $f(u,v) \ge 1$，最小化 $\sum f(s,u)$。

接下来是很妙的处理。

为处理下界，设计 $f'(u,v)= f(u,v) - 1$。

为满足流量平衡并最小化答案，设计 $f'(s,u)=\text{outdeg}(u)-f(s,u)$，$f'(u,t)=\text{indeg}(u) - f(u,t)$。考虑到最优方案一定有 $f(s,u) \le \text{outdeg}(u),f(u,t) \le \text{indeg}(u)$，可以保证最优方案的 $f' \ge 0$。

根据 $f$ 的流量平衡式子推出 $f'$ 的式子并使 $f'$ 的系数为正，根据斜对称性，发现 $f'$ 要将斜坡边取反。


建 $s$ 到 $u$ 的容量为 $\text{outdeg}(u)$ 的边，建 $u$ 到 $t$ 容量为 $\text{indeg}(u)$ 的边，对于斜坡 $(u,v)$ 建 $v$ 到 $u$ 容量为 $\inf$ 的边。


最终的答案就是所有点的出度和减去 $f'$ 的最大流。



```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf = 1e9;
int n, s, t, indeg[105], outdeg[105], d[105], cur[105], r[105][105];
queue <int> q;
bool bfs()
{
	memset(d, 0, sizeof(d));
	q.push(s), d[s] = 1;
	while(!q.empty())
	{
		int u = q.front(); q.pop();
		for(int v = 1; v <= n + 2; v ++ )
		{
			if(!d[v] and r[u][v] > 0)
				q.push(v), d[v] = d[u] + 1;
		}
	}
	return d[t] > 0; 
}

int dfs(int u, int sum)
{
	if(u == t or sum == 0) return sum;
	int flow = 0;
	for(int v = cur[u]; v <= n + 2; v ++ )
	{
		cur[u] = v;
		if(d[v] == d[u] + 1 and r[u][v] > 0)
		{
			int delta = dfs(v, min(r[u][v], sum));
			r[u][v] -= delta, r[v][u] += delta;
			flow += delta, sum -= delta;
		}
	}
	return flow;
}

int main()
{
	cin >> n;
	s = n + 1, t = n + 2;
	for(int u = 1; u <= n; u ++ )
	{
		int m; cin >> m;
		while(m -- )
		{
			int v; cin >> v;
			indeg[v] ++ , outdeg[u] ++ ;
			r[v][u] = inf;
		}
	}
	
	int ans = 0;
		
	for(int i = 1; i <= n; i ++ )
		r[s][i] = outdeg[i], r[i][t] = indeg[i], ans += outdeg[i];
		
	while(bfs())
	{
		for(int i = 1; i <= n + 2; i ++ ) cur[i] = 1;
		ans -= dfs(s, inf);
	}
	
	cout << ans;
	return 0;
}
```
