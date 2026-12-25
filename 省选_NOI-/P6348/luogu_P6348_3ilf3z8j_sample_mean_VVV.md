一道练习线段树优化建图的好题，但是你连边不优化就会卡你空间，但优化了又瞬间空间充足。

看到题干，要求求 $P$ 号国家到所有国家的道路条数，我们想到把每条道路的权值设为 1，这样跑出来的最短路即是答案。但是题目的连边方式却很特殊，是两个区间的连边，而区间最大就是 $1\sim n$，所以如果暴力连边连一次就是 $O(n^2)$ 的，明眼人都知道这肯定是不行的，所以我们就要引出这一次的主角：**线段树优化建图。**

简单来讲就是当你遇到要一口气向一整个区间连边时，你可以在线段树上找到区间范围恰好只包含着部分或完全的这个区间的那几个线段树上的一个或**多个**（这个后面会提到）区间（长难句起手），而这些区间在线段树上又是一个个的点，所以我们可以将这些点代为连边，但是连完边我们还要让这些点能够连向区间上的点。所以我们让父亲分别向它的两个儿子连边，叶子节点向自己对应的点连边（就是它包含的区间范围内唯一的点），这就是入树。同理，有入树就有出树，入树是被连边的，出树就是向入树连边的。它是儿子向父亲连边，叶子节点被自己对应的点连边。这样我们就构建好了入树和出树，把边权设置好，把**数组范围**设置好，就可以跑最短路（这道题也可以不用跑），解决这道题了。  
一个（很丑的）演示图：
![](https://cdn.luogu.com.cn/upload/image_hosting/iw49gore.png)
我们可以看到，上面就是入树，下面就是出树，每个点的数字是它们的编号，这里我们用一个数组保存每个线段树上的点在线段树的编号（如 $u,u\times2,u\times2+1$，后两个点是第一个点的儿子）对应的在整个图（就像上图）的点的编号。当然你也可以保存每个编号的点在线段树上的儿子以及两棵线段树的根。  
我们看到图上的 29 号点，你可以无视这个点，把它当成 19 号点和 26 号点直接连向了 13 号点（其实是因为直接连不好看），但是它是后面要提到的优化。这就是一个连边的范例（$1\sim 4\to 4\sim 6$）。

然后由于是双向边，所以我们两个区间的出树都要连向对方的入树，我们可以在出树上查找恰好只包含一个区间的点，连向入树上恰好只包含另一个区间的点，这是这个方法的关键代码：
```
struct tree2
{
	int id[N * 5];
	void build(int u, int l, int r)
	{
		id[u] = ++tot;
		if (l == r) return add(id[u], l, 0);
		int mid = (l + r) >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
		add(id[u], id[u << 1], 0);
		add(id[u], id[u << 1 | 1], 0);
	}
	void modify(int u, int x, int l, int r, int ls, int rs)
	{
		if (ls <= l && r <= rs)
			return add(x, id[u], 1);
		int mid = (l + r) >> 1;
		if (ls <= mid) modify(u << 1, x, l, mid, ls, rs);
		if (rs >= mid + 1) modify(u << 1 | 1, x, mid + 1, r, ls, rs);
	}
} t2;
struct tree1
{
	int id[N * 5];
	void build(int u, int l, int r)
	{
		id[u] = ++tot;
		if (l == r) return add(l, id[u],  0);
		int mid = (l + r) >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
		add(id[u << 1], id[u],  0);
		add(id[u << 1 | 1], id[u],  0);
	}
	void modify(int u, int l, int r, int ls, int rs, int x, int y)
	{
		if (ls <= l && r <= rs)
			return t2.modify(1, id[u], 1, n, x, y);
		int mid = (l + r) >> 1;
		if (ls <= mid) modify(u << 1, l, mid, ls, rs, x, y);
		if (rs >= mid + 1) modify(u << 1 | 1, mid + 1, r, ls, rs, x, y);
	}
} t1;
```
你可以用这个方法获得 [68 分的“好”成绩](https://www.luogu.com.cn/record/218521752)，然后你可能会去疯狂地卡常，然后白白多 WA 了 10 次。  
下载了最后一个数据点后，经过测试我们发现，这个方法的连边量达到了惊人的 41787559 条边！如果不减少连边量，我们肯定无法拿到剩下 32 分，即使只剩一个点。

我们开始思考为什么会连如此多的边，就像下图：
![](https://cdn.luogu.com.cn/upload/image_hosting/czz5xm0o.png)
其实这个的点并不算多，但可以看出问题所在。当我们选择 $11\sim 26$ 这个区间时，我们实际上有 11,9,16,5,22,26 这 6 个点要连边，如果另一个区间也有这么多点，那么我们一共要连 36 条边！而且这一个不算多，但是我们有 $10^5$ 次连边，就会导致连出了极多的边。那我们该怎么办，就像上上张图一样，我们创一个新点连接入树和出树的点，然后设出树连它或者它连入树的边的边权设为 1（也可以都设，但记得除以 2），这样我们并不会产生过多的新点，经过测试，最后一个样例点的编号最大也只有 2699998。而边数却锐减到只剩 8626022 条，足以通过此题。

最后给出马蜂丑陋的代码：
```
//Just Sayori
#pragma GCC diagnostic ignored "-Wnarrowing"
#pragma GCC diagnostic ignored "-Wsign-compare"
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <queue>
#define ll long long
#define rnt register int
#define gr getchar
#define pr putchar
#define N 1000005
#define M 1000000007
using namespace std;
inline ll read()
{
	ll x = 0, f = 1;
	char ch = gr();
	while (ch < '0' || ch > '9') ch == '-' ? f = -1, ch = gr() : ch = gr();
	while (ch >= '0' && ch <= '9') x = (x << 3) + (x << 1) + (ch ^ 48), ch = gr();
	return x * f;
}
inline void write(ll x)
{
	static int top = 0, sta[39];
	if (x < 0) pr('-'), x = -x;
	do sta[++top] = x % 10, x /= 10;
	while (x);
	while (top) pr(sta[top--] ^ 48);
}

struct edge
{
	int v, next;
	bool w;
} e[10000000];
int head[N * 6], cnt;
inline void add(int u, int v, bool w)
{
	e[++cnt] = {v, head[u], w}, head[u] = cnt;
}
int n, m, s, a, b, c, d, tot;
int dis[N * 6];
bool vis[N * 6];
struct tree2
{
	int id[1048574];
	void build(int u, int l, int r)
	{
		id[u] = ++tot;
		if (l == r) return add(id[u], l, 0);
		int mid = (l + r) >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
		add(id[u], id[u << 1], 0);
		add(id[u], id[u << 1 | 1], 0);
	}
	void modify(int u, int x, int l, int r, int ls, int rs)
	{
		if (ls <= l && r <= rs)
			return add(x, id[u], 1);
		int mid = (l + r) >> 1;
		if (ls <= mid) modify(u << 1, x, l, mid, ls, rs);
		if (rs >= mid + 1) modify(u << 1 | 1, x, mid + 1, r, ls, rs);
	}
} t2;
struct tree1
{
	int id[1048574];
	void build(int u, int l, int r)
	{
		id[u] = ++tot;
		if (l == r) return add(l, id[u],  0);
		int mid = (l + r) >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
		add(id[u << 1], id[u],  0);
		add(id[u << 1 | 1], id[u],  0);
	}
	void modify(int u, int x, int l, int r, int ls, int rs)
	{
		if (ls <= l && r <= rs)
			return add(id[u], x, 0);
		int mid = (l + r) >> 1;
		if (ls <= mid) modify(u << 1, x, l, mid, ls, rs);
		if (rs >= mid + 1) modify(u << 1 | 1, x, mid + 1, r, ls, rs);
	}
} t1;
void dijkstra(int s)
{
	for (rnt i = 1; i <= tot; i++) dis[i] = M;
	priority_queue<pair<int, int >> q;
	dis[s] = 0;
	q.push(make_pair(dis[s], s));
	while (!q.empty())
	{
		int u = q.top().second;
		q.pop();
		for (rnt i = head[u]; i; i = e[i].next)
		{
			int v = e[i].v;
			if (dis[v]>dis[u] + e[i].w)
				dis[v] = dis[u] + e[i].w, vis[v] ? void() : q.push(make_pair(-dis[v], v));
		}
	}
}
int main()
{
	n = read(), m = read(), s = read(), tot = n;
	t1.build(1, 1, n), t2.build(1, 1, n);
	for (rnt i = 1; i <= m; i++)
	{
		a = read(), b = read(), c = read(), d = read();
		tot++;
		t1.modify(1, tot, 1, n, a, b);
		t2.modify(1, tot, 1, n, c, d);
		tot++;
		t1.modify(1, tot, 1, n, c, d);
		t2.modify(1, tot, 1, n, a, b);
	}
	dijkstra(s);
	for (rnt i = 1; i <= n; i++)
		write(dis[i]), pr(10);
	return 0;
}
```
### 感谢您的观看！
