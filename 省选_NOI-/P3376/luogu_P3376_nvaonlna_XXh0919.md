一个月没碰你谷，咕值都掉光了，写篇题解涨涨咕。

# 网络最大流

## 0. 前置芝士

### 网络流图

在一个没有自环的有向图 $G(V, E)$ 中：

- 有一个唯一的源点 $S$ （出发点）；

- 有一个唯一的汇点 $T$ （结束点）。

图中的每一条边都一个非负的权值，这个权值叫做容量 $c(u,v)$。满足上述条件的图 $G$ 称为**网络流图**，记为 $G(V,E,c)$。

可以把网络流图想象成，如果把每条边都看成一个管道，可以看成是水从源点 $S$ 出发经过这些管道，最终流向汇点 $T$，而每条管道有最大的容量。

### 容量网络和残量网络

**容量网络**是一个有向图，图的边 $(u,v)$ 是非负的权 $c(u,v)$，被称为容量。图中有一个被称为源的节点和一个被称为汇的节点。

实际通过每条边的流量被称为 $f(u,v)$。

**残量网络**是一个结构和容量网络相同的有向图，只不过边的权值为 $c(u,v)-f(u,v)$。

网络流图有三个重要的性质：
1. 流量不能超过容量，即 $f(u,v)\le c(u,v)$。
2. 图中任意两点的流量必须满足 $f(u,v)=-f(v,u)$。
3. 每个点的流入量等于流出量。

有了这些铺垫，那么就该进入正题了。

## 1. 最大流

我们将有最大流量的网络流称为最大流（顾名思义），并且最大流可能不止一个。

那么我们如何来求最大流呢？

首先容易想到的是贪心。每次贪心，我们都找到一条 $S$ 到 $T$ 的只经过 $f(e)<c(e)$ 的路径（$e$ 为路径上的任意一条边），并沿着该路径尽可能的增加 $c(e)$，直到没有这样的路径。

但很遗憾，这样做是错误的。

例如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/f55dkw5i.png)

用贪心的策略，我们会得到答案为 $10$ 的流，可是像下图这样做答案为 $11$。

![](https://cdn.luogu.com.cn/upload/image_hosting/az23ksaq.png)

此时我们需要普及一个新概念：增广路。如果我们在容量网络的残量网络上，找出一条从 $S$ 到 $T$ 的路径，并且路径上边权最小的那条边权值为正，那么我们就说找到了一条增广路。显然，可以让一股流沿着增广路径从 $S$ 流到 $T$，使网络的流量增大。

### Ford-Fulkerson 算法（FF 算法）

FF 算法的基本思想就是 **DFS** 寻找增广路径。

该算法在每次增广时先在残量网络上找到一条增广路，然后将这条路上每条边的边权减去增广路上边权最小的边的边权，再在该边的**反向边**上加上这个权值。

为什么要进行反向边的操作呢？

实际上，这是为了可以撤销这一次的增广路径，因为网络流并不能通过贪心解决（上面有图为证），所以这次的增广不一定是全局最优的。

FF 算法就是不断增广，直到没有增广路为止。可以证明，没有增广路的时候就找到了最大流，算法最坏是 $O(|E|\max f)$，$f$ 是最大流大小。（算法过程请自行模拟）

但显然这个算法有一个缺陷。例如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/2duojz6s.png)

当 $N=10^9$ 时，容易看出这张网络流图的最大流是 $f=2\times10^9$，而 FF 算法的最坏复杂度是 $O(|E|\max f)$，一放进去直接爆炸。

所以智慧的人类又发明了一种新算法。

### Edmonds-Karp 算法（EK 算法）
这个算法算是比较常用的。EK 算法是基于 FF 算法的方法，不断用 **BFS** 寻找增广路，直至网络上不存在增广路为止。

注意：在用邻接表存图的时候，一定、一定要“成对存储”，即：把网络的每条有向边及其反向边存在邻接表相邻下标位置上，也就是 $\{0,1\},\{2,3\}...$ 这样存。因为我们是通过异或来得到反向边的，只有这样才能满足两条边之间的关系，否则程序就会出错。

那么模板题用 EK 算法解决就是这样的：

```cpp
#include <bits/stdc++.h>
#define pi pair<int,int>
using namespace std;
const int N = 1e5 + 15, inf = 1e9;

int n, m, s, t;
int head[N], to[N],  nxt[N], idx;
long long val[N];
bool vis[N];
long long incf[N];//记录源点到该点的最大流量
int pre[N], mf;


void add (int u, int v, int w) {
	to[idx] = v;
	val[idx] = w;
	nxt[idx] = head[u];
	head[u] = idx ++;
}

bool bfs () {
	memset (vis, 0, sizeof vis);
	queue <int> q;
	q.push (s);
	vis[s] = 1;
	incf[s] = inf;//增广路上各边最小剩余容量
	while (!q.empty()) {
		int u = q.front();
		q.pop ();
		for (int i = head[u]; i != -1; i = nxt[i]) {
			if (val[i]) {
				int v = to[i];
				if (vis[v]) continue;
				vis[v] = 1;
				incf[v] = min (val[i], incf[u]);
				pre[v] = i;//记录 v 点的前面一条边的编号，便于下面找增广路
				q.push (v);
				if (v == t) return 1;//能够流到汇点
			}
		}
	}
	return 0;
}

void EK () {
	while (bfs ()) {
		int u = t;
		while (u != s) {//更新增广路
			int i = pre[u];
			val[i] -= incf[t];
			val[i ^ 1] += incf[t];//如上文所言
			u = to[i ^ 1];
		}
		mf += incf[t];//更新最大流
	}
}

int main() {
	memset (head, -1, sizeof head);
	scanf("%d%d%d%d", &n, &m, &s, &t);
	for (int i = 1; i <= m; ++ i) {
		int u, v;
		long long w;
		scanf ("%d%d%lld", &u, &v, &w);
		add (u, v, w);//初始时正向边容量为边权
		add (v, u, 0);//初始时反向边容量为 0
	}
	EK ();
	printf ("%lld\n", mf);
	return 0;
}
```
对于 EK 算法，每次沿着一条最短（边数最少）的增广路进行增广，可以证明 EK 算法的时间复杂度与边的容量无关，且增广路的条数不超过 $\frac{m(n+2)}{2}$ 条。EK 算法的理论时间复杂度为 $O(nm^2)$，但一般远达不到这么高。

但是科学家们仍然觉得不满足，他们认为这个算法还可以优化。于是又一种新算法诞生了。

### Dinic 算法

科学家们的理由是：EK 算法每轮 BFS 可能会遍历整个残量网络，但每次只找出一条增广路。是否可以一次寻找多个增广路呢？

我们可以在每一次 BFS 时对图进行分层：只使用 $V_e>0$ 的边 $e$（$V$ 指边权），求出 $S$ 到每个点 $i$ 的最短距离 $dis_i$。然后用所有满足 $V_e>0$ 且 $dis_i+1=dis_j$ 的边 $e=(i,j)$ 尽可能多的进行增广，接着在这些边构成的最短路图上增广即可（图上任意一条从 $S$ 到 $T$ 的路径均为最短路）。不断分层增广，直到分层时 $S$ 不能到达 $T$，说明已经找到了最大流。（算法过程请自行模拟）

但是这样仍然不是最优的。~~（有完没完！）~~ 人们又发现，在 DFS 过程中，对于一条边 $e=(i,j)$，如果已经不存在一条 $j$ 到 $T$ 的路径，路径上的所有 $V$ 与 $V_e$ 的最小值大于 $0$，则这条边已经不能再用于增广了，就相当于这条路已经废了。想一想，如果一条弧（就是一条边）在 DFS 后流量达到了容量限制，那么这次增广就不可能再通过这条弧了，我们之后的 DFS 过程中，如果还有遇到这个节点在查找允许弧的时候，就不用再查找这条弧了。这样可以省去大部分时间。

由于我们都是按照边表的顺序存储边的。因此，可以存储下以 $u$ 开头的节点的当前弧 $cur_u$，之后遇到 $u$ 直接从 $cur_u$ 这条弧之后开始寻找，而不必再从 $head_u$ 开始了。

那么这个题用 Dinic 算法就是这样的：

```cpp
#include <bits/stdc++.h>
#define pi pair<int,int>
#define itn int
#define fro for
using namespace std;
typedef long long ll;
const ll N = 1e6 + 15, inf = 1e9;

int n, m, s, t;
int f[2025][2025], id[2025][2025], cnt;
int head[N], to[N], nxt[N], idx;
ll val[N];
int dep[N];
int cur[N];

void add (int u, int v, int w) {
	to[idx] = v;
	val[idx] = w;
	nxt[idx] = head[u];
	head[u] = idx ++;
}

bool bfs () {//分层
	memset (dep, 0, sizeof dep);
	queue <int> q;
	q.push(s);
	dep[s] = 1;//源点层数为 1
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (int i = head[u]; i != -1; i = nxt[i]) {
			int v = to[i];
			if (!dep[v] && val[i]) {//有剩余容量且没访问过
				dep[v] = dep[u] + 1;
				q.push(v);
				if (v == t) return 1;
			}
		}
	}
	return 0;
}

ll dfs (int u, ll mf) {//mf 指从 u 流出的流量
	if (u == t) return mf;
	ll sum = 0;//共流过的流量
	for (int i = cur[u]; i != -1; i = nxt[i]) {
		cur[u] = i;//当前弧优化
		int v = to[i];
		if (dep[v] == dep[u] + 1 && val[i]) {
			ll f = dfs (v, min (val[i], mf));
			val[i] -= f;
			val[i ^ 1] += f;
			mf -= f;
			sum += f;
			if (mf == 0) break;//余量优化：剩余流量没了就不用搜了
		}
	}
	if (sum == 0) dep[u] = 0;//残支优化：当一共流过的流量为 0 时，说明这个点已经不会有贡献了
	return sum;
}

ll Dinic () {
	ll flow = 0;
	while (bfs ()) {
		memcpy (cur, head, sizeof head);//将 cur 初始化为每个点的第一条出边
		flow += dfs (s, inf);
	}
	return flow;
}

int main() {
	memset (head, -1, sizeof head);
	scanf ("%d%d%d%d", &n, &m, &s, &t);
	fro (int i = 1; i <= m; ++ i) {
		itn u, v, w;
		scanf("%d%d%d", &u, &v, &w);
		add (u, v, w);
		add (v, u, 0);
	}
	printf ("%lld\n", Dinic ());
	return 0;
}
```
Dinic 算法的时间复杂度为 $O(n^2m)$，而实际应用中远远达不到这个上界，可以说是比较容易实现的效率很高的网络流算法之一。特别的，Dinic 算法求解二分图最大匹配的时间复杂度为 $O(m\sqrt n)$，实则表现更优秀。

但是 ~~（还来？）~~，人们觉得这还是慢了，于是又有了一个叫做最高标号预流推进算法（HLPP）的算法，详情见 [P4722 【模板】最大流 加强版 / 预流推进](https://www.luogu.com.cn/problem/P4722)，在此我就不细讲了。（毕竟码字真的是累啊）

码字不易，求个赞再走吧。
