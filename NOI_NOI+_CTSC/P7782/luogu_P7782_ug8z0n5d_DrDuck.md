**前置芝士：点分治**

大佬的 $O(n \log n)$ 方法太巨了蒟蒻想不到，这里分享一篇比较好想的 $O(n \log^2 n)$ 做法。

模板的点分治只能求树上是否存在距离为 $k$ 的点对，考虑对其进行扩展。

要求经过点 $u$ 且长度 $d\in [L,R]$ 的路径数量，只需求出经过点 $u$ 且长度 $d\in [1,R]$ 的路径数量再减去经过点 $u$ 且长度 $d\in [1,L-1]$ 的路径数量再作差即可。问题转化为求经过点 $u$ 且长度 $d\in [1,k]$ 的路径数量，$k$ 是某个给定的值。

类似点分治模板，设当前分治到的子树的根为 $p$，每次统计完一个子树中所有点到 $p$ 的距离后扔进一个树状数组里，查询的时候，设点 $p$ 深度为 $dep_p$，只需查询树状数组中 $\le L-1-dep_p$ 和 $\le R-dep_p$ 的元素个数并作差就能求出经过 $p$ 且长度 $d\in [L,R]$ 的路径数量。

不过这样有问题，因为路径上除了 $p$ 以外的点没有统计答案，它们也在路径上，别忘了统计它们的答案。因此每次在遍历子树求到 $p$ 的距离时就顺便把它们的答案查询了，然后把它们的答案汇总加和到父节点，一直到根节点。

不过这样对于一条路径而言，每次只帮半边路径统计了这条路径，还有半边路径没统计上，因此还要反着做一遍。不过这一边就不用把答案汇总加和返回给根节点了，否则会算重。

时间复杂度 $O(n \log^2 n)$，~~比较吃操作~~，略微卡常。

一个卡常小技巧：不用每次都清空树状数组，只需给所有元素打个时间戳，记录元素是否过期即可。

# CODE
~~马蜂较松散，轻喷。~~
```cpp
#include<bits/stdc++.h>
#define ll long long
#define void inline void
using namespace std;
const int maxn = 1e+6 + 6;
int n, L, R, rt, rtsz, totsz, dtot, tim;
int sz[maxn], dis[maxn], dep[maxn], dfn[maxn];
ll ans[maxn], a[maxn];
vector<int> v[maxn];
bool flag;
bitset<maxn> vis;
namespace miHoYo
{
	inline int read()
	{
		int x = 0;
		char c = getchar();
		while (c < '0' || c > '9')
		{
			c = getchar();
		}
		while (c >= '0' && c <= '9')
		{
			x = (x << 3) + (x << 1) + (c & 15);
			c = getchar();
		}
		return x;
	}
	void print(ll x)
	{
		if (x < 10)
		{
			putchar(x + '0');
		}
		else
		{
			print(x / 10);
			putchar(x % 10 + '0');
		}
	}
	void pt(ll x, char c)
	{
		print(x);
		putchar(c);
	}
}
using namespace miHoYo;
#define lowbit(x) (x & -x)
inline ll get(int x)
{
	return dfn[x] == tim ? a[x] : 0;//如果元素未过期则返回元素，否则返回0
}
void add(int x, int y)
{
	for (int i = x; i <= R; i += lowbit(i))
	{
		a[i] = get(i) + y;
		dfn[i] = tim;//给元素打上时间戳
	}
}
inline ll sum(int x)
{
	ll ret = 0;
	for (int i = x; i; i -= lowbit(i))
	{
		ret += get(i);
	}
	return ret;
}
inline ll query(int l, int r)
{
	return sum(r) - sum(l - 1);
}
void get_rt(int p, int fa)//找重心做根
{
	sz[p] = 1;
	int mxsz = 0;
	for (int i : v[p])
	{
		if (i != fa && !vis[i])
		{
			get_rt(i, p);
			sz[p] += sz[i];
			mxsz = max(mxsz, sz[i]);
		}
	}
	mxsz = max(mxsz, totsz - sz[p]);
	if (mxsz < rtsz)
	{
		rtsz = mxsz;
		rt = p;
	}
}
ll get_dis(int p, int fa)
{
	ll ret = 0;
	dis[++dtot] = dep[p];
	(R - dep[p] >= 1) && (ret += query(max(1, L - dep[p]), R - dep[p]));//算答案
	(dep[p] >= L && dep[p] <= R && flag) && (ret++);//别忘了加上从自身到根节点这条路径
	for (int i : v[p])
	{
		if (i != fa && !vis[i])
		{
			dep[i] = dep[p] + 1;
			ret += get_dis(i, p);
		}
	}
	ans[p] += ret;//累加答案
	return ret;//返回
}
void cal(int p)
{
	tim++;
	dep[p] = 0;
	flag = 1;
	for (int i : v[p])
	{
		if (!vis[i])
		{
			dep[i] = 1;
			dtot = 0;
			ans[p] += get_dis(i, p);
			for (int i = 1; i <= dtot; i++)//加入元素
			{
				add(dis[i], 1);
			}
		}
	}
	flag = 0;
	tim++;
	for (int popo = v[p].size() - 1; popo >= 0; popo--)//倒着做一遍
	{
		int i = v[p][popo];
		if (!vis[i])
		{
			dep[i] = 1;
			dtot = 0;
			get_dis(i, p);//这一遍不用给根节点累加答案了
			for (int i = 1; i <= dtot; i++)
			{
				add(dis[i], 1);
			}
		}
	}
}
void divide(int p)//点分治
{
	vis[p] = 1;
	cal(p);
	for (int i : v[p])
	{
		if (!vis[i])
		{
			rtsz = totsz = sz[i];
			get_rt(i, p);
			divide(rt);
		}
	}
}
signed main()
{
	n = read(), L = read(), R = read();
	for (int i = 2; i <= n; i++)
	{
		int x = read();
		v[x].push_back(i);
		v[i].push_back(x);
	}
	rtsz = totsz = n;
	get_rt(1, 0);
	divide(rt);
	for (int i = 1; i <= n; i++)
	{
		pt(ans[i], '\n');
	}
	return 0;
}
```
不知道会不会被后人 hack 呢。
