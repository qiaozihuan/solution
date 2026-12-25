看好多题解都写的线段树，来补一篇~~通俗易懂的~~线段树详解。

### 题目大意

在一个 $n \times n$ 的棋盘上，每行每列都有且仅有一个点，每个点的西南方向均可被覆盖上颜色一（以下简称覆盖一），东北方向均可被覆盖上颜色二（简称为覆盖二）。

问有多少种取矩形的方法，使得矩形中的格子都被两种颜色覆盖。

### 题目分析

首先观察样例，样例下标是 $0 \sim n-1$，我比较习惯 $1 \sim n$，所以整体向右上移动一格，如下图：

![P4184-1](https://s21.ax1x.com/2024/03/22/pFh1rlt.jpg)

由于答案很大，常规思路是枚举右上顶点，然后计算左下顶点有多少种可选方案（反之亦然）。

由于所选矩形中的所有点都要被两种颜色覆盖，所以很明显右上顶点一定是覆盖一内的，而左下顶点一定是覆盖二内的，反之，若满足上述条件则所选矩形一定合法（简证如图）：

![P4184-2](https://s21.ax1x.com/2024/03/22/pFh1xpR.jpg)

对于本题的特殊条件：每行只有一个点，我们可以考虑枚举每个点，然后维护每一列有多少个可选的左下点（被覆盖二覆盖的）即为 $a_i$。

设枚举的右上顶点为 $B(x,y)$，则对答案的贡献为 $f_i = \sum\limits_{i=0}^{i<x}a_i$。于是我们对于每个“喷头”$A(x,y)$，枚举顶点在这一行上的情况 $\forall i \in [1,x]B(i,y)$，再计算答案。然后更新 $A$ 点右边的 $a_i$ 值。

由于是区间修改、区间查询，所以可以用线段树维护，时间复杂度为 $\mathcal O(n ^2 \log n)$。

但是 $n$ 是 $10 ^5$ 量级的，很明显过不去，我们考虑怎么优化，由于我们要枚举 $B$ 点计算每个点的 $f_i$ 导致时间很慢，所以我们不妨再引入一个新的变量 $g_i = \sum\limits_{j=i}^{j\le i}f_j$，于是对于每个点 $A(x,y)$，我们只需要计算 $g_x$ 即可。

于是问题来到了如何维护 $g$。

我们观察每个点对于 $g$ 的贡献：

![P4184-3](https://s21.ax1x.com/2024/03/23/pFhUlMd.jpg)

不难看出，每个点对于这个点右边的 $g$ 会有贡献，其贡献是一个首项为 $1$，公差为 $1$ 的等差数列。

问题就是维护这个多个等差数列的和并且支持区间查询。

这就是 [P1438 无聊的数列](https://www.luogu.com.cn/problem/P1438) 的标准做法。

这道题的题意就是对于区间 $l\sim r$，加上一个首项为 $k$，公差为 $d$ 的等差数列，最后求第 $p$ 项。

大体思路就是对于区间 $l\sim r$，先将他们都加上 $k-l\times d$，然后再加上 $id \times d$，$id$ 为该点编号，证明略。

所以我们只需要维护两个值，一个是区间加的值，另一个是这个数加上下标乘几，正常线段树区间修改即可。

对于本题，只需要将单点查询改为区间查询即可，但是由于是区间查询，不是每回都会递归到线段树上的叶子结点，所以为了确保查询时间复杂度需要标记下沉并且动态维护线段树上答案。

最后时间复杂度 $\mathcal O(n \log n)$。

ps：取模记得开 `long long`。

### code
```cpp
#include <iostream>
#include <cstdio>
#define int long long

using namespace std;

const int N = 1e5 + 5, MOD = 1e9 + 7;
int n, z[N], x, y, out, ls[N * 4], rs[N * 4], base[N * 4], add[N * 4], ans[N * 4], mx[N], mn[N];

void build(int p, int l, int r)
{
	base[p] = add[p] = 0;
	if(l == r)
		return ;
	int mid = (l + r) >> 1;
	build(ls[p] = p << 1, l, mid);
	build(rs[p] = ls[p] + 1, mid + 1, r);
}

int sum(int l, int r){return ((l + r) * (r - l + 1) / 2) % MOD;}
//等差数列求和

void push_down(int p, int l, int r)
{
	(base[ls[p]] += base[p]) %= MOD, (base[rs[p]] += base[p]) %= MOD;
	(add[ls[p]] += add[p]) %= MOD, (add[rs[p]] += add[p]) %= MOD;
	(ans[p] += (r - l + 1) * base[p] % MOD + sum(l, r) * add[p] % MOD) %= MOD;
	base[p] = add[p] = 0;
}

int query(int p, int l, int r, int ll, int rr)
{
	if(ll <= l && r <= rr)
		return (ans[p] + (r - l + 1) * base[p] % MOD + sum(l, r) * add[p] % MOD) % MOD;		//ans 是之前已经计算过的，base 和 add 是还没算的，记得加上
	push_down(p, l, r);
	int mid = (l + r) >> 1, res = 0;
	if(ll <= mid)	(res += query(ls[p], l, mid, ll, rr)) %= MOD;
	if(rr > mid)	(res += query(rs[p], mid + 1, r, ll, rr)) %= MOD;
	return res;
}

void update(int p, int l, int r, int ll, int rr, int k, int d)
{
	if(ll <= l && r <= rr)
	{
		(base[p] += k) %= MOD;
		(add[p] += d) %= MOD;
		push_down(p, l, r);
		return ;
	}
	push_down(p, l, r);
	int mid = (l + r) >> 1;
	if(ll <= mid)	update(ls[p], l, mid, ll, rr, k, d);
	if(rr > mid)	update(rs[p], mid + 1, r, ll, rr, k, d);
	ans[p] = ans[ls[p]] + ans[rs[p]];
	return ;
}//fhq-treap

signed main()
{
	scanf("%lld", &n);
	for(int i = 1;i <= n;i++)
	{
		scanf("%lld %lld", &x, &y);
		z[x+1] = y + 1;
	}
	build(1, 1, n);
	for(int i = n;i >= 1;i--)
		mx[i] = max(mx[i+1], z[i]);
	mn[0] = n + 1;
	for(int i = 1;i <= n;i++)
		mn[i] = min(mn[i-1], z[i]);
	for(int i = 1;i <= n;i++)
	{
		if(mx[i] > 1)			//注意线段树查询下标从 1 开始，防止越界
			(out += query(1, 1, n, 1, mx[i]-1)) %= MOD;
		update(1, 1, n, mn[i], n, 1 - mn[i], 1);
	}
	printf("%lld\n", out);
	return 0;
}
```
