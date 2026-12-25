[题目传送门](https://www.luogu.com.cn/problem/P7707)
## 思路
首先考虑线段树。对于每一个区间 $[l, r]$，我们维护一个 ```vector```。这个 ```vector``` 中存储了这个区间中所有出现的数 $h$，以及把 $h$ 作为阈值时（即所有取出的数 $x \le h$），在这个区间中取出的数所排成的序列的段数 $c$。为了方便下面合并，进一步维护最靠左的数的种类，和最靠右的数的种类。

那么实际上我们就需要合并两个节点中的 ```vector```。考虑一个类似归并排序的过程。先将所有的 ```vector``` 按照 $h$ 从小到大排序。以左区间为例，若左区间的数为 $h_1$，我们需要找到右区间中找到最大的 $h_2 \le h_1$，然后进行合并。这样将 $h$ 排序就派上了用场。如果当前指针是 $l, r$，接下来要处理 $l$，$r$ 还未被处理，就直接调出 $r - 1$ 的数据与 $l$ 合并。如果此时 $r = 0$，说明还没有办法进行合并，就直接按 $l$ 赋值即可。对于右区间的合并同理。

那么查询也可以遵循这样的逻辑，将一个区间 $[l, r]$ 拆分成若干个在线段树上的互不相交的区间，然后二分找出最大的 $\le h$ 的数的数据，然后将它们全部合并。

对于在末尾插入，我们可以考虑先预留足够的位置，当一个区间恰好被填满时进行一次 ```push_up```，然后就不再修改（因为这个区间不会再被修改）。

我们发现，```push_up``` 的时间复杂度是 $\mathcal{O}(len)$，其中 $len$ 是区间长度，而对于每一层，$\sum len = n$，所以 ```push_up``` 的总时间复杂度就为 $\mathcal{O}(n \log n)$。而每次查询时还需要二分，一个区间最多被分为 $\log n$ 个小区间，这些区间的合并是 $\mathcal{O}(1)$ 的，因为阈值固定了。所以这一部分的总时间复杂度为 $\mathcal{O}(m \log^2 n)$。综上，时间复杂度为 $\mathcal{O}(n \log n + m \log^2 n)$。

为什么这样不会爆空间呢？我们发现，线段树中的每一层最多只会有 $n$ 个不同的数，而一共只会有 $\log n$ 层，所以总共只会有 $\mathcal{O}(n \log n)$ 个状态数。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e6 + 5;

int n, m, k;
int h[N], t[N];

struct node
{
	int lc, rc, cnt, h;
	bool operator<(const node &x)const
	{
		return h < x.h;
	} 
};

node operator+(node x, node y)
{
	if (!y.cnt) return x;
	if (!x.cnt) return y;
	node res = {x.lc, y.rc, x.cnt + y.cnt - (x.rc == y.lc), max(x.h, y.h)};
	return res;
}

struct seg_tree
{
	vector<node> tr[4 * N];
	void push_up(int p)
	{
		int l = 0, r = 0;
		while (l < tr[p * 2].size() || r < tr[p * 2 + 1].size())
		{
			if (l < tr[p * 2].size() && (r == tr[p * 2 + 1].size() || tr[p * 2][l].h < tr[p * 2 + 1][r].h))
			{
				node tmp = (r > 0 ? tr[p * 2 + 1][r - 1] : (node){0, 0, 0, 0});
				tr[p].push_back(tr[p * 2][l] + tmp);
				l++;
			}
			else
			{
				node tmp = (l > 0 ? tr[p * 2][l - 1] : (node){0, 0, 0, 0});
				tr[p].push_back(tmp + tr[p * 2 + 1][r]);
				r++;
			}
		}
	}
	void modify(int p, int l, int r, int k, int h, int x)
	{
		if (l == r)
		{
			tr[p].push_back({x, x, 1, h});
			return;
		}
		int mid = (l + r) >> 1;
		if (k <= mid) modify(p * 2, l, mid, k, h, x);
		else modify(p * 2 + 1, mid + 1, r, k, h, x);
		if (k == r) push_up(p);
	}
	node query(int p, int l, int r, int ql, int qr, int h)
	{
		if (ql <= l && r <= qr)
		{
			if (!tr[p].size() || tr[p][0].h > h) return (node){0, 0, 0, 0};
			node tmp = {0, 0, 0, h}; 
			int pos = upper_bound(tr[p].begin(), tr[p].end(), tmp) - tr[p].begin() - 1;
			return tr[p][pos];
		}
		int mid = (l + r) >> 1;
		node res = {0, 0, 0, 0};
		if (ql <= mid) res = res + query(p * 2, l, mid, ql, qr, h);
		if (qr > mid) res = res + query(p * 2 + 1, mid + 1, r, ql, qr, h);
		return res;
	}
} ST;

int main()
{
	scanf("%d%d%d", &n, &m, &k);
	for (int i = 1; i <= n; i++)
		scanf("%d", &h[i]);
	for (int i = 1; i <= n; i++)
		scanf("%d", &t[i]);
	int len = n + m, cur = n;
	for (int i = 1; i <= n; i++)
		ST.modify(1, 1, len, i, h[i], t[i]);
	int lastans = 0;
	while (m--)
	{
		int op, l, r, x;
		scanf("%d%d%d", &op, &l, &r);
		l ^= k * lastans, r ^= k * lastans;
		if (op == 1)
		{
			scanf("%d", &x);
			x ^= k * lastans;
			int res = ST.query(1, 1, len, l, r, x).cnt;
			printf("%d\n", res);
			lastans = res;
		}
		else
		{
			ST.modify(1, 1, len, ++cur, l, r);
		}
	}
	return 0;
}
```
