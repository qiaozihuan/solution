前宣：欢迎加入粉丝群 142359892 （不要加好友）。


前情提要：在网上找了很久之后并没有发现一个完整的、从头到尾都包含的网络流算法。所以这一篇文章，我集思广益，把所有的知识融入，再加入自己的理解，使得读完这篇文章之后你就可以速通网络流（一）最大流的全部内容。

oiwiki 上描述的过于形式化，~~我觉得是个人都看不懂~~，所以我用浅显易懂的话来讲述一下。

---

正文开始。

### 什么是网络流？

它其实是基于有向图的一种算法。

它与有向图不同的是每个点的含义和边权。

我们定义，对于一种名为网络的特殊的有向图存在：

- 源点 $s$ 和汇点 $t$（$s\neq t$）。
- $u\rightarrow v$ 的流量 $f(u,v)$。
- $u\rightarrow v$ 的容量 $c(u,v)$。

我们把拥有以上的性质的有向图称为**网络**。

我们可以感性理解，认为一条边的流量和容量就是这条边的两种边权。

### 最大流

这是我们这篇文章讲的内容。

我们把这张图想象成一张水网，我们从 $s$ 注入水，在 $t$ 流出，每条边就是一个管道，显然通过每一个管道的最大水量是固定的，这就是 $c$。

而对于流经节点 $u$，我们就认为这些水流汇聚在了 $u$，还要继续流下去（$u\neq t$）。

显然，如果从 $u$ 流出去的水量超过了所有水管的容量之和，那么这就是不合法的。

所以从 $t$ 流入的量一定是有上限的，这个上限就是**最大流**。

对于以下这张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/zttudwiu.png)

显然，我们如果在 $S$ 注入 $2$ 的流量，那么我们可以占满 $B\rightarrow T$ 的管道。同理，$S\rightarrow A\rightarrow T$ 最多可以承受 $3$ 的流量，而 $A\rightarrow B$ 在这种讨论下无法承受流量，故最大流为 $5$。

流函数有三大性质：

- 容量限制：每条边的流量总不可能大于该边的容量的（不然水管就爆了）

- 斜对称：正向边的流量 $=$ 反向边的流量（反向边后面会具体讲）

- 流量守恒：正向的所有流量和 $=$ 反向的所有流量和（就是总量始终不变）

由这几个性质，我们可以确定：一张网络的最大流是**唯一且固定的**。

### Dinic 算法求最大流

为什么不讲 EK 算法？

因为 Dinic 更常用，就像 Kruskal 严格优于 Prim 一样。

要学习 Dinic 算法，我们先要了解一些东西，它们环环相扣：

- 剩余容量：对于一条 $u\rightarrow v$ 的边，我们定义它的剩余容量是 $c(u,v)-f(u,v)$（也就是这条水管还能通多少水量的水）。
- 残量网络：在任意时刻，网络中所有节点以及剩余容量大于 $0$ 的边构成的子图被称为残量网络。
- 增广路：我们定义一条从 $S$ 到 $T$ 的路径为增广路，当且仅当其上面所有边的剩余容量都大于 $0$。
- 反向边：
  
  这个是网络流的一个重点。

  当你在执行算法的时候，将水流从 $u$ 流向 $v$，那么你会将 $f(u,v)$ 的值更新（减去水流量），那么当我们枚举其他边的时候，怎么还原这个操作呢？

  我们可以对一条路径建立反向边。

  我们定义对于 $u\rightarrow v$，它的反向边 $u\leftarrow v$ 的 $f$ 值初始为 $0$，表示可以返回的流量为 $0$。

  而我们每次减少了 $f(u,v)$ 时，我们也要相应的增加 $f(v,u)$，满足 $\Delta f(u,v)=\Delta f(v,u)$。

  因为可能一条边可以被包含于多条增广路径，所以为了寻找所有的增广路径，我们就要让这一条边有多次被选择的机会。也就是建立反向边进行回溯。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/ecy3here.png)

  （图片与两句话摘自[博客](https://www.cnblogs.com/Eleven-Qian-Shan/p/13274900.html)）

  对于上面的图，我们在减少当前遍历的蓝边的时候，更新红遍以便回溯。

  我们每次遍历这张图的时候，一定是有一定顺序的遍历，这个遍历的顺序我在底下会讲。我们现在只考虑，当满足这个顺序的遍历存在时，反向边能起到什么作用。

  显然在这个顺序里，不仅有正向边，也有反向边。当我们再次经过这条边的时候，我们就可以通过反向边来判断当前这条边剩余的容量。

  如果这条边的剩余容量不是这条边的 $c$ 值也没关系，反向边的流量一定是足够的。因为这是从正向边的最大流量更新过来的。

  光说不行，得上图（以下图片摘自[博客](https://blog.csdn.net/qq_43333395/article/details/103283576)）。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/4u39cpnx.png)

  这是原始图。我们假设当前遍历的增广路是 $A\rightarrow B\rightarrow C\rightarrow D$。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/m6wkpb0v.png)

  这时候最大流计算出来是 $1$，更新如上图。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/pk5ro26i.png)

  于是我们在遍历的同时，建立反向边。\
  我们再次跑增广路得到了 $A\rightarrow C\rightarrow B\rightarrow D$，最大流为 $1$。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/th9ik19d.png)

  此时图变成这样，答案为 $1+1=2$。

  于是你要问了，为什么答案求和，不取 $\max$？

  因为**同一条边的反向边和正向边不会同时出现在同一轮 bfs 的可行路径中**，而且它们的作用是转移流量而不是创造流量。

- 怎么建立这张图呢？

  我们使用分层图。

  分层图可以防止我们在 dfs 时绕一个很远的路径，同时保证在残量网络中 $s$ 到 $t$ 的最短路边数持续增加，直到不存在残量网络中 $s$ 到 $t$ 的通路。

  我们每次递进一层遍历，不在同层遍历，保证我们查询的是当前残量网络中增广路的最短路。

- 当前弧优化

  对于同一种残量网络下的图，显然我们持续遍历时靠前的一部分路径的剩余流量会减少成 $0$。如果我们每次遍历这些路径，时间复杂度会很大，所以我们对于每一张残量网络的图都更新 $to_i$ 表示 $i$ 节点后至少到哪个节点边权不为 $0$。

最后，我们就得到了终极代码：

```c++
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 210;
struct edge {
	int to;
	ll val;
	int id;
};
int n, m, s, t, to[N];
int u, v, w, dis[N];
ll ans;
vector<edge> e[N];
bool bfs() {//分层图 
	fill(dis + 1, dis + n + 1, 1e9);
	fill(to + 1, to + n + 1, 0);
	queue<int> q;
	q.push(s);
	dis[s] = 0;
	while (!q.empty()) {
		int f = q.front();
		q.pop();
		if (f == t) return true;
		for (auto v : e[f]) {
			if (v.val > 0 && dis[v.to] == 1e9) {
				dis[v.to] = dis[f] + 1;
				q.push(v.to);
			}
		}
	}
	return false;
}
ll dfs(int x, ll top) {
	if (x == t) return top;
	ll nxt, sum = 0;
	for (int i = to[x]; i < (int)e[x].size(); i++) {
		if (top == 0) break;
		to[x] = i;
		auto now = e[x][i];
		if (now.val > 0 && dis[now.to] == dis[x] + 1) {//进入下一层 
			nxt = dfs(now.to, min(top, now.val));
			if (nxt == 0) dis[now.to] = 1e9;
			e[x][i].val -= nxt;
			e[now.to][now.id].val += nxt;//反向边 
			sum += nxt;
			top -= nxt;
		}
	}
	return sum;
}
int main() {
	scanf("%d%d%d%d", &n, &m, &s, &t);
	for (int i = 1; i <= m; i++) {
		scanf("%d%d%d", &u, &v, &w);
		e[u].push_back(edge{v, w, (int)e[v].size()});
		e[v].push_back(edge{u, 0, (int)(e[u].size() - 1)});//反向边 
	}
	while (bfs()) ans += dfs(s, 1e18);//累加和 
	printf("%lld", ans);
	return 0;
}
```

可通过模板题：[P3376 【模板】网络最大流
](https://www.luogu.com.cn/problem/P3376)。





---

以上就是所有最大流的内容了，如果有哪里写错的或者不明白的，欢迎评论。

接下来几篇文章将陆续更新，请大家不要着急。
