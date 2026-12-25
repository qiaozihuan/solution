# 算法介绍

如题所示，这是有源汇上下界最大流的板子题，主要的就是三个关键词，**有源汇**，**上下界**，**最大流**。与普通最大流不同，我们会对每条边的流量进行一个下界的限定。

下文我们对一条边信息的定义为 $(u,v,L,R)$，表示从 $u$ 到 $v$ 的边，流量范围是 $[L,R]$。

## 无源汇上下界可行流

假设现在给定的是一个没有源汇点的图，我们只要找到一个可行的流量方案即可。无源汇网络图的特点就是每个点**流出流量**和**流入流量**相同。

我们先让每条边都流经 $L$ 的流量，也就是先将下界流满。但是这会导致有些点流入的流量比较少，不够流出。也会有一些点流入的比较多，会有多余的流量。对于边来说，已经流经了 $L$，那么剩下最多流 $R - L$。

此时我们就是要分配剩下的流量来平衡每个点的流入和流出。于是我们建立超级源点 $S$ 和超级汇点 $T$。设 $G_i$ 表示流入流量减去流出流量。也就是如果 $G_i > 0$，说明流出的比较少，反之流入的比较少。

如果 $G_i > 0$，我们就从 $S$ 连向 $i$，容量为 $G_i$。如果 $G_i < 0$，我们就 $i$ 连向 $T$，容量为 $-G_i$。而原图中的边，我们就连容量为 $R-L$ 的边。然后跑一遍最大流，如果连向源汇点的边没有流满，那就说明无解。否则，每条边的流量就是 $L$ 加上最大流中流经的流量。

## 有源汇上下界可行流

现在多了源汇点，那么对于源汇点就不满足**流入等于流出**。但是我们可以从汇点连一条到源点的边，容量范围是 $[0,+\infty]$，也就是通过这条边来平衡流量。此时再跑无源汇上下界可行流即可。

## 有源汇上下界最大流

上面我们求的都是可行流，那怎么求最大流呢？我们先找到一个可行流，然后在残量网络上跑一遍最大流即可。

# 正确性证明

主要还是在于无源汇可行流的地方。我们建立超级源汇点的正确性在于利用源汇点来表示在原图中流入和流出的流量关系。比如流入的总量是 $15$，流出了 $10$，那么说明我们多流了 $5$ 进来，而体现在建模后的图就是源点提供了 $5$ 的流量。但是如果源点流给他 $5$ 的话会无解，那么这条边就没有流满，说明在原图中是无解的。

实际上我们在判断的时候我们可以直接比较最大流和与原点相连的所有边的容量之和，如果不同就无解。

# 代码实现

实现起来没有什么难度，最大流都是板子，我用的是 dinic。

```cpp
const int INF = 1e18;
struct Edge{int v, w, nxt;};
namespace MCMF{
	int n, hd[N], en = 1, dis[N], now[N];
	Edge e[M << 1];
	il void add_edge(int u, int v, int w){
		e[++en] = Edge{v, w, hd[u]}, hd[u] = en;
		e[++en] = Edge{u, 0, hd[v]}, hd[v] = en;
		n = max(n, max(u, v));
	}
	il bool bfs(int s, int t){
		for (int i = 1; i <= n; i++) dis[i] = INF;
		queue <int> q;
		q.push(s), dis[s] = 0, now[s] = hd[s];
		while (!q.empty()){
			int u = q.front();q.pop();
			for (int i = hd[u]; i; i = e[i].nxt){
				int v = e[i].v, w = e[i].w;
				if (w > 0 && dis[v] == INF){
					q.push(v), dis[v] = dis[u] + 1, now[v] = hd[v];
					if (v == t) return 1;
				}
			}
		}
		return 0;
	}
	int dfs(int u, int t, int sum){
		if (u == t) return sum;
		int ans = 0;
		for (int i = now[u]; i && sum; i = e[i].nxt){
			int v = e[i].v, w = e[i].w;
			now[u] = i;
			if (w > 0 && dis[v] == dis[u] + 1){
				int k = dfs(v, t, min(sum, w));
				if (!k) dis[v] = INF;
				e[i].w -= k, e[i ^ 1].w += k, ans += k, sum -= k;
			}
		}
		return ans;
	}
	il int dinic(int s, int t){
		int ans = 0;
		while (bfs(s, t)) ans += dfs(s, t, INF);
		return ans;
	}
	// 上面是最大流板子
	int G[N];
	il void add(int u, int v, int l, int r){G[v] += l, G[u] -= l, add_edge(u, v, r - l);}
	il int solve(int s0, int t0){// 不要弄混了题目的源汇点和超级源汇点
		add_edge(t0, s0, INF);
		int s = ++n, t = ++n, sum = 0;
		for (int i = 1; i <= n - 2; i++){
			if (G[i] < 0) add_edge(i, t, -G[i]);
			else add_edge(s, i, G[i]), sum += G[i];
		}
		if (dinic(s, t) != sum) return -1;// 先判断是否有解
		return dinic(s0, t0);// 否则在残量网络上求最大流
	}
	
	il void clear(){
		for (int i = 1; i <= n; i++) hd[i] = G[i] = now[i] = 0;
		for (int i = 1; i <= en; i++) e[i] = Edge{0, 0, 0};
		n = 0, en = 1;
	}
}
```

# 本题题解

我们建图时，左边是每一天，右边是每一个少女。一个少女总共要至少 $G_i$ 张，所以向汇点连 $[G_i,+\infty]$ 的边。每一天至多 $D_i$ 张，所以源点连向它 $[0,D_i]$ 的边。中间每一天向对应的少女连 $[L,R]$ 的边。最后就是有源汇上下界最大流。
