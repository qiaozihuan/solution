把 `C` 看成 $1$，把 `T` 看成 $-1$. 问题即把最少的 $-1$ 变为 $0$，使得区间中所有前后缀和均 $\ge 0$.

考虑把一个 $a_i = -1$ 变成 $0$ 产生的代价。把前缀和画成折线图的形式，借助折线图考虑，发现产生的影响就是 $[i, r]$ 的后缀整体向上平移一个单位。

于是有：

- 前缀和非负相当于要求整条折线时刻非负；
- 后缀和非负相当于要求折线最后一个位置是全局最大值。

考虑先把折线调成非负的。从左往右扫，每当折线变成负数的时候就把当前位置的 $−1$（容易说明当前位置一定是 $-1$）删掉就好。这样做的目的是使被向上平移的位置尽可能少来减少下一部分的操作次数。

此时我们以最优策略得到了一条非负的新折线，只需要把新折线的最后一个位置调整成最大值。只需要求出当前折线上点纵坐标的最大值 $mx$ 和当前折线最后一个位置的值 $p$，在中间随便选 $mx−p$ 个 $−1$ 变成 $0$ 即可。

对于第一部分，显然操作次数是 $\max(0, -\min pre_i)$.

对于第二部分，仍然考虑折线图。对于一个位置 $j$，它前面被删去的 $-1$ 个数就是 $\min_{k < j} pre_k$. 则 $mx = \max_i \left\{ pre_i - \min(0, \min_{k < j} pre_k)\right\}$. 而 $p$ 是好求的，有 $p = \sum a_i + \max(0, -\min pre_i)$.

两部分加起来，$\max(0, -\min pre_i)$ 一加一减可以消掉，剩下 $mx - \sum a_i$. 考虑 $mx$ 就是最大子段和，所以我们只需要维护区间最大子段和与总和即可。

可以使用线段树维护。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5;

int n, q, a[N], l, r;
char s[N];

struct node
{
	int l, r, lm, rm, mx, sum;
} tree[N << 2];

node merge(node nl, node nr)
{
	node res;
	res.l = nl.l, res.r = nr.r;
	res.lm = max(nl.lm, nl.sum + nr.lm);
	res.rm = max(nr.rm, nr.sum + nl.rm);
	res.mx = max(max(nl.mx, nr.mx), nl.rm + nr.lm);
	res.sum = nl.sum + nr.sum;
	return res;
}

void build(int l, int r, int x)
{
	tree[x] = {l, r, 0, 0, 0, 0};
	if(l == r)
	{
		tree[x].sum = a[l];
		tree[x].lm = tree[x].rm = tree[x].mx = max(0, a[l]);
		return;
	}
	int mid = (l + r) >> 1;
	build(l, mid, x << 1);
	build(mid + 1, r, x << 1 | 1);
	tree[x] = merge(tree[x << 1], tree[x << 1 | 1]);
	return;
}

node query(int l, int r, int x)
{
	if(l <= tree[x].l && tree[x].r <= r) return tree[x];
	int mid = (tree[x].l + tree[x].r) >> 1;
	if(l <= mid && mid < r) return merge(query(l, r, x << 1), query(l, r, x << 1 | 1));
	else if(l <= mid) return query(l, r, x << 1);
	else return query(l, r, x << 1 | 1);
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> (s + 1) >> q;
	for(int i = 1; i <= n; i++)
		a[i] = (s[i] == 'C' ? 1 : -1);
	build(1, n, 1);
	for(int i = 1; i <= q; i++)
	{
		cin >> l >> r;
		auto aoao = query(l, r, 1);
		cout << aoao.mx - aoao.sum << '\n';
	}
	return 0;
}
```
