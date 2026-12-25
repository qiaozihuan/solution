# P10834 [COTS 2023] 题 Zadatak
[R190281008 记录详情](https://www.luogu.com.cn/record/190281008)

## Solution
**算法：线段树合并**

我们可以将一个正方形拆成若干个小正方形，我们发现：
1. 每一次合并满足结合律和交换律。

1. 整个操作过程中的代价与操作顺序无关。显然白色块对答案无影响，不用考虑，我们只要考虑黑色块，而黑色块相互等价，以任意顺序操合并，答案总是不变的。

根据以上性质，我们便可以考虑使用线段树合并。
不会的详见[线段树合并 - OI Wiki](https://oi-wiki.org/ds/seg/#线段树合并 )。

有 $n$ 个正方形，有 $n−1$ 次合并，提示我们建立一颗树。

每一次合并，我们将合并得到的正方形 $n+i$，向被合并的两点 $u$ 和 $v$ 各连一条边。这样子我们可以得到一棵二叉树。

合并后，第 $x_i$ 和第 $y_i$ 个正方形不再存在，又因为进行了 $n-1$ 次的合并，不难发现这颗二叉树有且仅有一个根，每一个非叶子节点有且仅有两个儿子节点。

又注意到 $2\mid a_i$，所以 $a_i$ 的边长为偶数，提示我们可以将正方形分成左上，右上，右下，左下四个部分，我们只需要考虑其中的一个部分，最终结果乘 $4$ 即可。

我们用第 $i$ 个叶子节点表示矩形左上角 $(0,0)$ 到 $(i,i)$ 的面积，我们用 $area_i$ 维护，使用区间合并，将右侧区间全部合并到左侧区间，发现左侧区间可能消去一块面积，也可能补上一块面积，而情况取决于左右两侧区间覆盖了奇数次，还是偶数次，我们用 $cnt_i$ 维护这个信息即可。

### 优化
当你做完后，开心地提交后，发现错了，为什么呢？由于合并后，第 $x_i$ 和第 $y_i$ 个正方形不再存在，所以会占用很多额外的空间，怎么优化呢？

1. 由于数据范围比较小，$1\le N\le 10^5$，$2\le a_i\le 10^6$，我们便可以大胆地开大数组。

2. 或者是将删去的节点保存到 $havedelete_i$ 数组中，重复使用。

我采取的是第一种方式优化，具体实现见代码。

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define INF 1e18

ll read()
{
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9')
	{
		if(c == '-')
		{
			f = -1;
		}
		c = getchar();
	}
	while(c >= '0' && c <= '9')
	{
		x = (x << 1) + (x << 3) + c - '0';
		c = getchar();
	}
	return x * f;
}

const ll N = 2e6, M = 1e6;

vector<ll> g[2 * N + 5];//存图
ll tot;//动态开点
ll a[2 * N + 5];//每个正方形的边长
ll in[2 * N + 5];//每个节点的入度，为了求出根节点，因为根节点没有入度
ll rt[2 * N + 5], ls[2 * N + 5], rs[2 * N + 5];//rt分别表示节点编号，ls左儿子编号，rs右儿子编号，
ll cnt[2 * N + 5], area[2 * N + 5];//cnt分别表示被覆盖了多少次，面积是多少。
ll ans[2 * N + 5];//ans分别表示答案。

void pushup(ll u)
{
	cnt[u] = cnt[ls[u]] ^ cnt[rs[u]];
	if(cnt[rs[u]] == 1)
	{
		area[u] = area[rs[u]] - area[ls[u]];
	}
	else
	{
		area[u] = area[rs[u]] + area[ls[u]];
	}
}

ll add(ll id, ll len, ll l, ll r)
{
	if(!id)
	{
		id = ++tot;//动态开点
	}
	if(l == r)
	{
		cnt[id] ^= 1;//求被覆盖了多少次
		area[id] = cnt[id] * l * l;//求新的面积
		return id;
	}
	ll mid = (l + r) >> 1;
	if(len <= mid)
	{
		ls[id] = add(ls[id], len, l, mid);//递归左节点
	}
	if(len >= mid + 1)
	{
		rs[id] = add(rs[id], len, mid + 1, r);//递归右节点
	}
	pushup(id);
	return id;
}

ll merge(ll a, ll b, ll l, ll r)//合并的模板，不会详见https://oi-wiki.org/ds/seg/#线段树合并
{
	if(!a)
	{
		return b;
	}
	if(!b)
	{
		return a;
	}
	if(l == r)
	{
		cnt[a] ^= cnt[b];//判断左右区间合并后被覆盖了多少次
		area[a] = cnt[a] * l * l;//求新的面积
		return a;
	}
	ll mid = (l + r) >> 1;
	ls[a] = merge(ls[a], ls[b], l, mid);
	rs[a] = merge(rs[a], rs[b], mid + 1, r);
	pushup(a);
	return a;
}

void solve(ll u)
{
	if(g[u].empty())//如果是叶子节点
	{
		rt[u] = add(rt[u], a[u], 1, M);//初始化
		return ;
	}
	ll lson = g[u][0], rson = g[u][1];//因为每一个非叶子节点有且仅有两个儿子节点
	solve(lson);
	solve(rson);//先递归，从叶子节点往上求答案
	ll area_lson = area[rt[lson]];//求左侧区间的面积
	ll area_rson = area[rt[rson]];//求右侧区间的面积
	rt[u] = merge(rt[lson], rt[rson], 1, M);// 将左右区间合并到父亲节点
	ll area_rt = area[rt[u]];//求左右侧区间合并后的面积
	ans[u] = (area_lson + area_rson - area_rt) / 2;//使用容斥原理求答案
}

int main()
{
	ll n = read();
	for(ll i = 1; i <= n; i++)
	{
		a[i] = read();
		a[i] /= 2;
	}
	for(ll i = 1; i < n; i++)
	{
		ll u = read(), v = read();
		g[n + i].push_back(u);
		g[n + i].push_back(v);
		in[u]++, in[v]++;
	}
	//求出根节点
	ll root = -1;
	for(ll i = 1; i < n * 2; i++)
	{
		if(in[i] == 0)
		{
			root = i;
			break;
		}
	}
	solve(root);// 从根节点往下求答案
	for(ll i = n + 1; i < n * 2; i++)
	{
		printf("%lld\n", ans[i] * 4);//最终结果要乘4
	}
	return 0;
}

```
