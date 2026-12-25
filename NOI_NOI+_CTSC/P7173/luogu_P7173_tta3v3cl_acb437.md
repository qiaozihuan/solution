# 题解：[P7173 有负权的费用流](https://www.luogu.com.cn/problem/P7173)
## 题意
题意简明，但是在这里特别指出：对于在环中（完全不从源点出发，也不会到达汇点，只是在环里循环）的流，它们的流量由于并不是从源点到汇点，所以是 **不算在最大流里** 的，但是它们的费用是 **算进最小费用中** 的。

## 思路简析
个人的理解是，有负环导致的问题是 SPFA 会陷在负环中出不来导致无法进行后续网络流的求解。所以先使所有负权边流满，这样就不会进入负环中了（也许效果是第一遍求完可行流后，所有负环中都会有一个顶满上界的流在环里循环，使得从 $s$ 出发的流都无法进入循环）。但是提前设置某些边的流量可能会导致网络的流量不平衡，所以参照上下界网络流的处理方式，将流量不平衡的点通过虚拟源点和虚拟汇点进行调整。

设 $d_u$ 表示 $u$ 的 $\text{入流流量}-{出流流量}$，$S$ 和 $T$ 为虚拟源汇点，（与上下界网络流）同样地（下面的边的费用均为 $0$）：
  1. 从原图汇点 $s$ 向原图源点 $t$ 连一条流量上界为 $\inf$ 的边，转为无源汇的情况。
  2. 若 $d_u<0$，入流过少，通过连接 $u\rightarrow T$ 引导 $u$ 的入流增加。
  3. 若 $d_u>0$，出流过少，通过连接 $S\rightarrow u$ 引导 $u$ 的出流增加。

然后求出 $S$ 到 $T$ 的最小费用可行流，费用全部加上这一步的答案，最大流加上这一步中 $t\rightarrow s$ 的边的流量，去掉附加边再跑一遍 $s$ 到 $t$ 的最小费用最大流，答案全部加上即可。
### 一些思考
下文中“可行流”指上下界网络流流程中第一次求 $S\rightarrow T$ 的最大流，“最大流”指第二次求 $s\rightarrow t$ 的最大流，最终答案的最大流则以 *最大流* 表示。
#### 1
与 [有源汇上下界网络流（模板）](https://www.luogu.com.cn/problem/P5192) 不同的是，第一次跑 $S$ 到 $T$ 的可行流时，本题不能直接算上可行流的流量，而是要单独取出 $t\rightarrow s$ 的边的流量。

我的分析是：模板题的一般建模中没有环的存在，唯一的环就是连接附加边 $t\rightarrow s$ 后产生的，所以第一次跑可行流时，所有的流量一定都会参与到 $s\rightarrow t$ 的流中，所以可以直接加上第一次跑可行流的答案，它的值和 $s\rightarrow t$ 的流量是一样的。但一旦出现了其它的环，这样做就是错的，因为第一遍跑可行流时可能有流量在环中循环，没有参与到 $s\rightarrow t$ 的流中。模板题的相当一部分题解是直接加上可行流的，我的写法也是这样，所以我在做这一题时因为这个问题调了很久。

#### 2
在因为上面的问题调代码的时候，又发现另一个问题：如果不清理附加边，并且不计算第一次跑可行流的答案（*最大流* 不算，费用是要算上的），只计算第二次跑最大流的答案，求出来的 *最大流* 是对的。经过测试，这一结论同样适用于模板题（这里说的附加边只包含 $t\rightarrow s$ 的边，其它和 $S$，$T$ 相连的附加边由于都是死路，都不会对答案造成影响，本来就可以不删）。

我的分析是：在绝大多数最大流 / 费用流的写法中，$t\rightarrow s$ 的附加边的正向边（即网络流建图中一条边的正向边和反向边中的正向边）视写法不同，因为不同的原因，并不会对求解造成影响，而这条边的反向边（同上，一条 $s\rightarrow t$ 的边）却会。

在求解最大流时，这条反向边一定会被流满，而它的流量上界恰好就是第一次求可行流时 $t\rightarrow s$ 的流量（由于是无源汇的含义下，这个值其实就是求可行流时 $s$ 到 $t$ 的流量之和），所以尽管求完可行流后，并没有加上可行流中 $s$ 到 $t$ 的流量，但跑最大流时，这个流量仍然通过上述方式被算到了 *最大流* 中，因此答案是对的。

**所以，在跑上下界网络流的第二遍求最大流时可以大胆地不去除附加边，只要确保第一遍求可行流时的流量不被算进 *最大流* 中即可**（如果你的写法允许的话。具体说来，大多数求网络最大流的 dinic 写法中，BFS 和 DFS 在碰到 $t$ 之后就会 `return`，肯定不会有影响；在最小费用最大流的 EK 写法和我用的这种看起来像是 dinic 改的写法中，SPFA 求最短路时不会走这条边权为 $0$ 的边）。

#### 3
注意本题只是提前设置负权边满流，而不是强制负权边满流，求最大流的过程中是可以退流的。这是和上下界网络流的区别，即本题的反向边的初始流量上界是原边的流量上界 $f$ 而不是上下界网络流的 $0$。
### 实现细节
如何提前设置负权边流满呢？一条边 $(u,v,w,c)$ 在网络流中流满的表现是流量上界变为 $0$，反向边的流量上界变为 $w$，所以在正确（即实际意义，流满了负权边的情况下）计算每个点的 $d$ 值和消耗的费用之后，直接连接 $(v,u,w,-c)$ 即可。当然你正常加边然后手动改边权也是可以的。
## 代码
```cpp
#include <cstdio>
#include <cstring>
#include <iostream>
#include <queue>
using namespace std;
const int N = 2e2 + 5, M = 2e4 + 5, INF = 1e9;
int n, m, s, t, s1, t1, s2, t2, ans1, ans2, d[N];

int idx = 1, h[N];
struct edge{int to, nxt, val, cst;}e[M << 1];
void addEdge(int u, int v, int w, int c)
{
	e[++idx] = (edge){v, h[u], w, c};
	h[u] = idx;
}
void addEdgeG(int u, int v, int w, int c){addEdge(u, v, w, c), addEdge(v, u, 0, -c);}

queue <int> q;
int dis[N], now[N];
bool vis[N], inQue[N];
bool SPFA()
{
	memset(dis, 0x3f, sizeof(dis));
	memset(vis, false, sizeof(vis));
	q.push(s), dis[s] = 0, now[s] = h[s], inQue[s] = true;
	while(!q.empty())
	{
		int u = q.front();
		q.pop(), inQue[u] = false;
		for(int i = h[u];i;i = e[i].nxt)
		{
			int v = e[i].to;
			if(!e[i].val || dis[v] <= dis[u] + e[i].cst)continue;
			dis[v] = dis[u] + e[i].cst, now[v] = h[v];
			if(!inQue[v])q.push(v), inQue[v] = true;
		}
	}
	return dis[t] ^ 0x3f3f3f3f;
}
int DFS(int u, int sum)
{
	if(u == t)return sum;
	int res = 0;vis[u] = true;
	for(int i = now[u];i && sum;i = e[i].nxt)
	{
		int v = e[i].to;
		if(vis[v] || !e[i].val || dis[v] != dis[u] + e[i].cst)continue;
		now[u] = i;int k = DFS(v, min(sum, e[i].val));
		e[i].val -= k, e[i ^ 1].val += k;
		sum -= k, res += k;
	}
	return res;
}
void dinic()
{
	while(SPFA())
	{
		int f = DFS(s, INF);
		ans1 += f, ans2 += f * dis[t];
	}
}

int main()
{
	scanf("%d%d%d%d", &n, &m, &s2, &t2), s1 = 0, t1 = n + 1;
	for(int i = 1, u, v, w, c;i <= m;i++)
	{
		scanf("%d%d%d%d", &u, &v, &w, &c);
		if(c >= 0)addEdgeG(u, v, w, c);
		else addEdgeG(v, u, w, -c), d[u] -= w, d[v] += w, ans2 += w * c;
	}
	for(int i = 1;i <= n;i++)
		if(d[i] > 0)addEdgeG(s1, i, d[i], 0);
		else if(d[i] < 0)addEdgeG(i, t1, -d[i], 0);
	addEdgeG(t2, s2, INF, 0), s = s1, t = t1, dinic();
	ans1 = 0, s = s2, t = t2, dinic();
	printf("%d %d\n", ans1, ans2);
	return 0;
}
```
