结论：对一个竞赛图而言，将其每个点的入度从小到大排列后得到数组 $d_1, d_2, \cdots, d_n$，那么强连通分量个数就是

$$
\sum_{i = 1}^n \left[\sum_{j = 1}^i d_j = {i \choose 2}\right]
$$

证明考虑竞赛图缩点后一定得到这样的结构：

![](https://cdn.luogu.com.cn/upload/image_hosting/jri8ypxi.webp)

其中每个点对应原图的一个强连通分量。你发现事实上每两个强连通分量中的每个点对，都在原图中有一个从前向后的连边（不然就成环了）。

这样一来每个点的入度就是它所在的强连通分量，加上前面所有强连通分量的大小之和。你发现当且仅当在加进一个整块之后，前缀中的所有入边数量才变成 $i \choose 2$。因此结论得证。

由于上面的结构，不难发现答案就是强连通分量的个数。于是我们考虑维护。记 $val_i$ 表示入度第 $i$ 小的点，它的入度距离 $i\choose 2$ 还有多少。每次翻转一条边，对 $val$ 的影响都是区间加或者区间减，查询则相当于查区间最小值的数量（因为最小值肯定是 $0$）。

这显然可以线段树维护。做完了。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e6 + 5;

int n, m, d[N], D[N], u, v;
map<pair<int, int>, int> mp;

struct node
{
	int l, r, tag, mini, minc;
} tree[N << 2];

void pushup(int x)
{
	tree[x].mini = min(tree[x << 1].mini, tree[x << 1 | 1].mini);
	if(tree[x << 1].mini == tree[x << 1 | 1].mini) tree[x].minc = tree[x << 1].minc + tree[x << 1 | 1].minc;
	else if(tree[x << 1].mini < tree[x << 1 | 1].mini) tree[x].minc = tree[x << 1].minc;
	else tree[x].minc = tree[x << 1 | 1].minc;
	return;
}

void build(int l, int r, int x)
{
	tree[x] = {l, r, 0, (int) 1e9, 0};
	if(l == r) return (void) (tree[x].mini = 0, tree[x].minc = 1);
	int mid = (l + r) >> 1;
	build(l, mid, x << 1);
	build(mid + 1, r, x << 1 | 1);
	pushup(x);
	return;
}

void maketag(int x, int k)
{
	tree[x].tag += k;
	tree[x].mini += k;
	return;
}

void pushdown(int x)
{
	if(!tree[x].tag) return;
	maketag(x << 1, tree[x].tag);
	maketag(x << 1 | 1, tree[x].tag);
	tree[x].tag = 0;
}

void update(int l, int r, int k, int x)
{
	if(l > r) return;
	if(l <= tree[x].l && tree[x].r <= r)
		return (void) (maketag(x, k));
	int mid = (tree[x].l + tree[x].r) >> 1;
	pushdown(x);
	if(l <= mid) update(l, r, k, x << 1);
	if(mid < r) update(l, r, k, x << 1 | 1);
	pushup(x);
	return;
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; i++) d[i] = D[i] = i - 1;	
	build(1, n, 1);
	for(int i = 1; i <= m; i++)
	{
		cin >> u >> v;
		if(u > v) swap(u, v);
		mp[{u, v}] ^= 1;
		bool o = mp[{u, v}];		
		
		if(!o) swap(u, v);
		
		
		// (u -> v) 变为 (v -> u)
		int x = upper_bound(D + 1, D + n + 1, d[u]) - D - 1;
		d[u]++, D[x]++;
		int y = lower_bound(D + 1, D + n + 1, d[v]) - D;
		d[v]--, D[y]--;
		
		if(x < y) update(x, y - 1, 1, 1);
		else update(y, x - 1, -1, 1);
		cout << tree[1].minc << '\n';
	}	
	return 0;
}
```
