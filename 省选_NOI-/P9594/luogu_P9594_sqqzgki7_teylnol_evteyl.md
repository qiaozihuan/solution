## subtask0
暴力，枚举哪些线段保留，判断是否满足条件。时间复杂度 $O(2^mm^2)$。
## subtask4
主要是给一些看似正确实则错误的算法的部分分。

其中一种思路是：先把线段端点和种类离散化，把线段按左端点为第一关键字、右端点为第二关键字从小到大排序。

设 $f_i$ 表示排序选择的线段中，排序最后的节点的右端点在 $i$ 的最大价值，$g_i$ 表示排序最后的节点的颜色是 $i$ 的最大价值。

由于这里右端点单调不减，所以只考虑前 $i$ 条线段，选择第 $i$ 条线段的最大价值为 $\max_{i=0}^{l_i-1} \{f_i,g_{c_i}\}$，用这个值更新答案和 $f,g$ 数组。

时间复杂度 $O(m\log m)$。
## subtask1
离散化后将线段按左端点由小到大排序。

设 $f_{i,j}$ 表示选出线段中右端点最大线段右端点在 $i$ 种类是 $j$ 的最大价值。

对第 $i$ 条线段，前 $i$ 条线段、选择第 $i$ 条线段且它的右端点在选出的右端点中是最大的价值是 $\max\{\max_{j=0}^{l_i-1}\max_k\{f_{j,k}\},\max_{j=0}^{r_i}\{f_{j,c_i}\}\}$，用它更新 $f_{r_i,c_i}$ 的值。

同时对于右端点最大线段与第 $i$ 条线段种类相同、右端点大于 $r_i$ 的情况，可以加上第 $i$ 条线段且右端点最大的线段不变。

时间复杂度 $O(m^2)$。
## subtask2
开 $2$ 棵线段树维护 $f$ 数组进行上面过程。

时间复杂度 $O(m\log m)$。
## subtask5
对每个种类开一棵线段树，需要动态开点。

时间复杂度 $O(m\log m)$，空间复杂度 $O(m\log m)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 2e5 + 5;

int n, sx, sy, x[N], y[N];
vector<int> p[N]; 
struct line{
	int l, r, c, w;
	bool operator <(const line &p) const
	{
		return l < p.l;
	}
}a[N];
int rr, ff, res;
struct node{
	int ls, rs;
	int v, l;
}t[N << 7];
int root[N], pid;

void change(int &u, int d)
{
	if(!u) u = ++ pid;
	t[u].v += d, t[u].l += d;
}
void pushdown(int u)
{
	if(t[u].l)
	{
		change(t[u].ls, t[u].l);
		change(t[u].rs, t[u].l);
		t[u].l = 0;
	}
}
void insert(int &u, int x, int d, int l = 1, int r = sx)
{
	if(!u) u = ++ pid;
	if(l == r)
	{
		t[u].v = max(t[u].v, d);
		return ;
	}
	pushdown(u);
	int mid = l + r >> 1;
	if(x <= mid) insert(t[u].ls, x, d, l, mid);
	else insert(t[u].rs, x, d, mid + 1, r);
	t[u].v = max(t[t[u].ls].v, t[t[u].rs].v);
}
void add(int &u, int x, int d, int l = 1, int r = sx)
{
	if(!u) u = ++ pid;
	if(l == r)
	{
		t[u].v += d;
		return ;
	}
	int mid = l + r >> 1;
	pushdown(u);
	if(mid < x) add(t[u].rs, x, d, mid + 1, r);
	else add(t[u].ls, x, d, l, mid), change(t[u].rs, d);
	t[u].v = max(t[t[u].ls].v, t[t[u].rs].v);
}
int query(int u, int x, int l = 1, int r = sx)
{
	if(!u) return 0;
	if(l == r) return t[u].v;
	pushdown(u);
	int mid = l + r >> 1;
	if(mid >= x) return query(t[u].ls, x, l, mid);
	else return max(query(t[u].rs, x, mid + 1, r), t[t[u].ls].v);
}

int main()
{
	scanf("%d", &n);
	for(int i = 1; i <= n; i ++ )
	{
		scanf("%d%d%d%d", &a[i].l, &a[i].r, &a[i].c, &a[i].w);
		x[ ++ sx] = a[i].l;
		x[ ++ sx] = a[i].r;
		y[i] = a[i].c;
	}
	
	sort(x + 1, x + sx + 1);
	sx = unique(x + 1, x + sx + 1) - x - 1;
	sort(y + 1, y + n + 1);
	sy = unique(y + 1, y + n + 1) - y - 1;
	
	sort(a + 1, a + n + 1);
	for(int i = 1, j = 1; i <= n; i ++ )
	{
		int l = lower_bound(x + 1, x + sx + 1, a[i].l) - x;
		int r = lower_bound(x + 1, x + sx + 1, a[i].r) - x;
		int c = lower_bound(y + 1, y + sy + 1, a[i].c) - y;
		p[r].push_back(c);
		while(j < l)
		{
			for(auto k : p[j]) ff = max(ff, query(root[k], j));
			j ++ ;
		}
		rr = max(ff, query(root[c], r)) + a[i].w;
		insert(root[c], r, rr);
		if(r != sx) add(root[c], r + 1, a[i].w);
	}
	for(int i = 1; i <= sy; i ++ ) res = max(res, t[root[i]].v);
	
	printf("%d\n", res);
	return 0;
}
```
