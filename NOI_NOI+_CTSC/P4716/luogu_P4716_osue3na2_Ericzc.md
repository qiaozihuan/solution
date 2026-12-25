在[博客](https://ericzcchat.github.io/2026/09/10/%E6%9C%B1%E5%88%98%E7%AE%97%E6%B3%95/#more)食用更佳

### 简介

朱刘算法主要解决最小树形图问题。

最小树形图：在一个带权有向图中，找到一个有向树，使得根能到达任何节点，求树的最小总权。

### 算法讲解

我这里先建反图，主要是我觉得好理解也好写（你也可以不用）。

朱刘算法的核心思想其实就是贪心，我们先选每个点的最小出边，这样总和显然最小。

但是会出现一个问题，那就是环。

考虑如何破环：我们可以将环缩成一个点，然后找这个点（环）的最小出边 $E_i={u,v,w}$，其中 $u$ 是环内的点，$v$ 是环外的点，$w$ 是边权，那我们就加入这条边，然后删掉原来 $u$ 的出边。

这样就完成了一次破环，由于我们每次都取最小边，所以这样破环一定是最优的。

但是破环之后用于破环的边可能会形成新的环，所以我们需要不断破环，直到没有环为止。

于是我们就得到了最基本的朱刘算法。

接下来给一个图示：

![](https://pic1.imgdb.cn/i/034MJXA2gjVcTVeBcUf3VG.png)

考虑一下复杂度：由于每次破环都会减少一个点，所以最多进行 $n$ 次破环。每次破环需要 $O(m)$ 的时间来查找最小出边和更新图，所以总的时间复杂度是 $O(nm)$。

### 优化

难道朱刘算法就只能做到 $O(nm)$ 吗？

我们发现复杂度瓶颈就在于每次破环，破环的时候我们需要遍历整个环去找到环的最小出边，这就产生了很多重复的枚举边的操作。

显然我们可以最开始就对于每个点的出边都用一个小根堆来维护，当形成环时，我们缩点只需合并环内所有点的堆即可，这样就避免了重复枚举边的操作。

可是，我们每次破环除了加边都伴随着一次删边，怎么办呢？

这就是这个优化最巧的地方了，我们可以采用反悔贪心，在这个点选择这条边为出边时，这个点的其他出边的权值就全部减区这条边的权值，这样在删边时所加权值就相当于已减所删边权值，避免了删边操作。

这样我们每个点只用一个可并堆维护未选出边即可。

关于复杂度：每次破环秩序合并环内所有堆，每个点只会被合并一次，故复杂度为 $O(n\log m)$。

### 代码实现

这道题我们一种经典的实现方法是加入所有边，然后一轮一轮破环

但是我更喜欢另一种写法：依次插入每个点的出边，若插入不形成环则退出，否则一直加边破环。如果加边加完了还有环那就是无解。

```cpp
#include<bits/stdc++.h>
#define int long long
#define PII pair<int, int>
#define X first
#define Y second

using namespace std;

int n, m, r;
vector<PII> g[20010];

struct HEAP
{
	struct node
	{
		int ls, rs;
		int dist, val;
		int lazy;
		int u, v;
	} h[20010];
	
	int Top[20010];
	
	void push_down(int u)
	{
		if(h[u].lazy)
		{
			h[u].val += h[u].lazy;
			if(h[u].ls) h[h[u].ls].lazy += h[u].lazy;
			if(h[u].rs) h[h[u].rs].lazy += h[u].lazy;
			h[u].lazy = 0;
		}
	}
	
	int merge(int l, int r)
	{
		push_down(l), push_down(r);
		if(!l || !r) return l + r;
		if(h[l].val > h[r].val) swap(l, r);
		h[l].rs = merge(r, h[l].rs);
		if(h[h[l].ls].dist < h[h[l].rs].dist) swap(h[l].ls, h[l].rs);
		h[l].dist = h[h[l].rs].dist + 1;
		return l;
	}
	
	int erase_top(int l)
	{
		if(Top[l] == 0) return 0;
		push_down(Top[l]);
		int res = Top[l];
		Top[l] = merge(h[Top[l]].ls, h[Top[l]].rs);
		return res;
	}
} H;

int fa[20010], fa1[20010];
int nxt[20010], len[20010];
int ans;

int find(int u)
{
	return (fa[u] == u ? u : fa[u] = find(fa[u]));
}

int find1(int u)
{
	return (fa1[u] == u ? u : fa1[u] = find1(fa1[u]));
}

void solve(int u)
{
	while(H.Top[u])
	{
		int t = H.erase_top(u);
		int fu = find(H.h[t].u), fv = find(H.h[t].v), w = H.h[t].val;
		if(fu == fv) continue;	//环内边 
		nxt[u] = fu;
		H.h[H.Top[u]].lazy -= w;
		H.push_down(H.Top[u]);
		ans += w;
		if(find1(fu) == u)		//有环
		{
			for(int i = fu;i != u;)
			{
				H.Top[u] = H.merge(H.Top[u], H.Top[i]);
				int t = i;
				i = find(nxt[i]);
				fa[t] = u;
			}
			continue;
		}
		fa1[u] = fu;
		return;
	}
	cout << "-1";
	exit(0);
}

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m >> r;
	for(int i = 1;i <= n;i ++) fa[i] = fa1[i] = i;
	for(int i = 1;i <= m;i ++)
	{
		int u, v, w;
		cin >> u >> v >> w;
		H.h[i].val = w;
		H.Top[v] = H.merge(H.Top[v], i);
		H.h[i].u = u;
		H.h[i].v = v;
		g[v].push_back({u, w});
	}
	for(int i = 1;i <= n;i ++)
	{
		if(i == r) continue;
		solve(i);
	}
	cout << ans;
	return 0;
}
```
