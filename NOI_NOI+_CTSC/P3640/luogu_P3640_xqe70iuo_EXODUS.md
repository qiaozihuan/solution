# Part 1：前言

由于本题洛谷的 spj 的正确性未知，所以截止此题解发布之日，此份代码只能在洛谷上获得 93 分，但在 uoj 上可以通过。如果你发现了我 Sub2 的正确性问题，请通过洛谷私信或其他方式告诉我我的问题；关于 spj 的问题，可以看我在讨论区的帖子。感激不尽/kt。

# Part 2：正文

那就一个 Subtask 一个 Subtask 的做吧。

## Subtask 1

让我们卡掉 Floyd，放过 Dijkstra，数字个数限制 $107$。

这个比较简单，Floyd 的复杂度是固定 $O(n^3)$ 的，因此考虑直接把 $n$ 拉满。构造一个由 $n$ 个孤立点构成的图，令 $n\ge 100$，然后随便做一次询问。这样的话数字个数是 $n+4$ 个。在我的构造中 $n=103$。

## Subtask 2

让我们卡掉 Bellman-Ford，放过 Floyd。数字个数限制 $2222$。

放过 Floyd 是简单的，我们只需要限制点数 $n\leq 100$ 即可。问题在于如何卡掉 Bellman-Ford。观察这个 Bellman-Ford 的增广过程，容易发现其复杂度是 $O(qkm)$ 的，其中 $k$ 为增广轮数，$m$ 为边数。然后我们试图把 $k$ 卡满。注意到 $k$ 的上界是 $n$，我们发现只需要让每一轮只有一个点被增广即可，注意到造一条长链即可。但是我们还需要把边数拉大，因此叠上重边即可。分析一下，我们的数字个数是 $2m+n+2q+2$ 的，那么我们的 $m$ 大概取到 $1000$ 上下，刚好卡掉 Bellman-Ford。

实际实现上取了 $n=100$，然后每个点向前连边成一条长链，并叠上重边。点的度数在 $[10,11]$ 中等概率随机。 

## Subtask 3

让我们卡掉 Floyd，放过 Bellman-Ford。数字个数限制 $105$。

和第一个包一样，唯一区别是少给了两个数。因此把 Subtask 1 中的构造的 $n$ 调成 $101$ 即可。

## Subtask 4

让我们卡掉 Dijkstra，放过 Floyd。数字个数限制 $157$。

最有难度的一集。

在正权图上显然不好卡，因此考虑负权边会对 Dijkstra 造成怎样的影响。考虑如果存在三个点 $u,v,w$，满足 $u$ 向 $v$ 连边权较大的正权边，$v$ 向 $w$ 连边权绝对值更大的负权边，$u$ 向 $w$ 连边权较小的正权边，则按照 Dijkstra 的贪心策略，当前增广到 $u$，会先增广经过 $w$ 的最短路，再增广 $v$。此时 $w$ 最短路改变，所以 $w$ 将会被重新增广。如果多套几个这种结构，则增广次数变为指数级。具体而言，我们设计这样的结构。

![](https://cdn.luogu.com.cn/upload/image_hosting/kr5trng8.png)

其中 $v$ 为一较小值，$base_i$ 为一组远大于 $v$ 的值。设上图三角结构的个数为 $c$，则 Dijkstra 的复杂度就会上升为 $O(2^c)$。

实际中的实现和我的描述略有差异。我令 $base_0$ 为 $2^{19}$，且 $base_i=\dfrac{base_{i-1}}{2}$。我对于每一组三角结构，构造正权边为 $base_i$，负权边为 $-base_{i-1}$。计算一下数字个数，应为 $2q+n+3\times\dfrac{n-1}{2}+2$ 量级。实际中取了 $n=33,q=10$。

## Subtask 5

让我们卡掉 Bellman-Ford，放过 Dijkstra。数字个数限制 $1016$。

拿过来 Subtask 2 的 gen。发现数据范围缩水了，考虑删掉一些边。注意到此时我们没有点数限制，而在点边不同阶的情况下多加点是优于多加边的。因此考虑把点数直接拉满到 $300$。然后造出链结构，发现这样以后 Bellman-Ford 已经几乎跑满，因此拿剩下的数字叠上重边即可。

在实际实现中，我先造了 Subtask 2 中所述的链结构，然后以 $\dfrac{1}{7}$ 的几率在一条边上叠上重边。

## Subtask 6

让我们卡掉 Dijkstra，放过 Bellman-Ford。数字个数限制 $143$。

构造和 Subtask 4 相同。但是我们发现这个数据范围缩水了。因此我将 $n$ 在 $[31,37]$ 中扰动了一下，发现在 $n$ 取 $33$，$q$ 取 $6$ 的时候数字个数恰为 $143$ 且卡掉了 Bellman-Ford。因此直接在 Subtask 4 的 gen 的基础上令 $q=6$ 即可。

## Subtask 7

让我们卡掉 RecursiveBacktracking ，放过 Gamble1。数字个数限制 $3004$。

不妨先介绍一下对应的问题和程序。问题是图染色，Gamble1 和 Gamble2 分别对应了一个永远不会挂和永远会挂的程序，而 RecursiveBacktracking 是通过搜索的方法得到图染色方案。注意到在这两个 Subtask 里边限制的很紧，我们必须恰好有 $1501$ 条边。

我们先来考虑什么时候 RecursiveBacktracking 是跑满的， 显然的，对于一个固定的 $X$，$X$ 无解的时候跑的最满。因此我们考虑造一个 $n$ 阶完全图。那么其在第 $n-1$ 轮的时候复杂度为 $(n-1)!$。然后再随便造一些孤立点在其间两两连边解决边数的限制即可。

实际中我造了一个 $n=55$ 阶的完全图。

## Subtask 8

让我们卡掉 Gamble2，放过 RecursiveBacktracking 。数字个数限制 $3004$。

根据上一个的经验，我们考虑尽可能减小答案，并试图让每个点在最小解对应的搜索中第一次填上的数就是合法方案。一个简单的想法是构造答案为 $2$，一种的构造是一条链，但是点数超过上界。因此考虑构造答案为 $3$。我的构造是首先构造一条边，使得在搜索中边的两端点颜色分别为 $0$ 和 $1$，然后以这个边为一边，大量构造类似于 Subtask 4 中的三角结构，这样在搜索中这些点都将直接被染成颜色 $2$，故可以很快得出答案。 这样每一个点会带来两条边，所以点数变为了 $\dfrac{m-1}{2}+2$。可以通过。

# Part 3：代码

## Subtask 1

```cpp
void solve(){
	int n=103,q=1;
	printf("%d\n",n);
	for(int i=1;i<=n;i++)printf("0\n");
	printf("%d\n",q);
	printf("%d %d\n",1,2);
	return;
}
```

## Subtask 2

```cpp
void solve(){
	mt19937 g(0);
	int n=100,q=10;
	printf("%d\n0\n",n);
	for(int i=1;i<n;i++){
		int lim=0;
		printf("%d ",lim=(10+(g()&1)));
		printf("%d %d ",i-1,1);
		for(int i=2;i<=lim;i++)printf("%d %d ",i-1,1);
		printf("\n");
	}
	printf("%d\n",q);
	for(int i=1;i<=q;i++)printf("%d %d\n",n-1,0);
	
	return;
}
```

## Subtask 3

```cpp
void solve(){
	int n=101,q=1;
	printf("%d\n",n);
	for(int i=1;i<=n;i++)printf("0\n");
	printf("%d\n",q);
	printf("%d %d\n",0,n-1);
	return;
}
```

## Subtask 4

```cpp
void solve(){
	int n=33,q=10;
	vector<vector<pair<int,int>>>edge(n);
	for(int i=0;i<n/2;i++)edge[i].eb(i+1,0);
	int base=(1<<19);
	for(int i=n/2+1;i<n;i++){
		edge[i-n/2-1].eb(i,base>>1);
		edge[i].eb(i-n/2,-base);
		base>>=1;
	}
	printf("%d\n",n);
	for(int i=0;i<n;i++){
		printf("%d ",(int)edge[i].size());
		for(auto [v,w]:edge[i])printf("%d %d ",v,w);
		printf("\n");
	}
	printf("%d\n",q);
	for(int i=1;i<=q;i++)printf("%d %d\n",0,n/2);
	return;
}
```

## Subtask 5

```cpp
void solve(){
	mt19937 g(0);
	int n=300,q=10;
	printf("%d\n0\n",n);
	for(int i=1;i<n;i++){
		int lim=0;
		printf("%d ",lim=(1+(g()%7==0)));
		printf("%d %d ",i-1,1);
		for(int i=2;i<=lim;i++)printf("%d %d ",i-1,1);
		printf("\n");
	}
	printf("%d\n",q);
	for(int i=1;i<=q;i++)printf("%d %d\n",n-1,0);
	
	return;
}
```

## Subtask 6

```cpp
void solve(){
	int n=33,q=6;
	vector<vector<pair<int,int>>>edge(n);
	for(int i=0;i<n/2;i++)edge[i].eb(i+1,0);
	int base=(1<<19);
	for(int i=n/2+1;i<n;i++){
		edge[i-n/2-1].eb(i,base>>1);
		edge[i].eb(i-n/2,-base);
		// printf("%d %d %d\n",i-n/2-1,i,base-(i-n/2));
		// printf("%d %d %d\n",i,i-n/2,-base);
		base>>=1;
	}
	printf("%d\n",n);
	for(int i=0;i<n;i++){
		printf("%d ",(int)edge[i].size());
		for(auto [v,w]:edge[i])printf("%d %d ",v,w);
		printf("\n");
	}
	printf("%d\n",q);
	for(int i=1;i<=q;i++)printf("%d %d\n",0,n/2);
	return;
}
```

## Subtask 7

```cpp
void solve(){
	n=71;
	vector<pair<int,int>>edge;
	for(int i=0;i<55;i++){
		for(int j=i+1;j<55;j++){
			edge.eb(i,j);
		}
	}
	uniform_int_distribution<int>rng(55,n-1);
	mt19937 g(0);
	
	while(edge.size()<1501){
		int u=rng(g),v=rng(g);
		while(u==v||vis[u][v])u=rng(g),v=rng(g);
		edge.eb(u,v);vis[u][v]=vis[v][u]=1;
	}
	printf("%d %d\n",n,(int)edge.size());
	for(auto [u,v]:edge)printf("%d %d\n",u,v);
	return;
}
```

## Subtask 8

```cpp
void solve(){
	vector<pair<int,int>>edge;
	int n=2;edge.eb(0,1);
	while((int)edge.size()!=1501){
		edge.eb(0,n),edge.eb(1,n);
		n++;
	}
	printf("%d %d\n",n,(int)edge.size());
	for(auto [u,v]:edge)printf("%d %d\n",u,v);
	
	return;
}
```
