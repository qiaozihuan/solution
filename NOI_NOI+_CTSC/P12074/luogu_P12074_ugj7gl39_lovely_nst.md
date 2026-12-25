# 题意

有长度为 $n$，初始均为 $0$ 的序列 $a$。

有 $m$ 次操作，每次给定一个整数 $x$。你要选择一个位置 $p$，执行：

$$
a_p\gets x-a_p
$$

问所有操作完成后 $\sum a_i$ 的最大值。

# 题解

考虑记录在每个位置 $i$ 上的操作序列。当加入一个 $x$ 到 $a_p$ 时，操作序列 $p$ 中的所有数取反，然后 $x$ 入列。最后所有操作序列中的数字和就是 $\sum a_i$。

由此可以得到每个 $x$ 对答案的贡献只能是 $x$ 或 $-x$，不妨给每个 $x$ 加个系数 $k_i\in\left\{-1,1\right\}$，那么有 $\sum a_i=\sum k_jx_j$。

由此还能够得到一个操作序列中正贡献的数一定不少于负贡献的，即对于任意操作序列 $S$，满足：

$$
\sum_{j\in S}\left[k_j=1\right]\ge\sum_{j\in S}[k_j=-1]\\
\sum_{j\in S} k_j\ge 0
$$

那么把所有操作序列合起来就必定也满足 $\sum k_j\ge 0$。

于是问题转化为了：

- 选择一个长度为 $m$ 的序列 $k$ 满足 $\forall 1\le j\le m,k_j\in\left\{1,-1\right\}$ 且 $\sum k_j\ge0$。
- 求 $\sum k_jx_j$ 的最大值。

容易想到 $O(n^2)$ 的 DP。设 $f_{i,j}$ 表示目前扫到第 $i$ 位，$\sum k=j$ 的最大答案。转移式：

$$
f_{i,j}=\max(f_{i-1,j-1}+x_i,f_{i-1,j+1}-x_i)\\
f_{0,0}=0
$$

由于初始化只有 $f_{0,0}$ 有值，因此：

- 当 $i$ 为偶数时只有 $j$ 为偶数时有值。
- 当 $i$ 为奇数时只有 $j$ 为奇数时有值。
- $0\le j\le i$。

把 DP 数组压缩，只有保留有值的，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/6guhcaqn.png)

~~一根根搬上去的>.<~~

得到新 DP 转移：

- 当 $i$ 为偶数时，$f_{i,j}=\max(f_{i-1,j-1}+x_i,f_{i-1,j}-x_i)$。
- 当 $i$ 为奇数时，$f_{i,j}=\max(f_{i-1,j}+x_i,f_{i-1,j+1}-x_i)$。
- $0\le j\le \lfloor \frac i2\rfloor$。

正片开始，考虑 Slope Trick。

首先证明凸性，若 $f_{i-1}(x)$ 是下凸的，无论奇偶，$f_i(x)$ 就是两个全等的凸壳位移后取 $\max$，这一定还是凸壳。$f_0(x)$ 就是一个点，也是凸的。

那如何取 $\max$ 呢？有一个很重要的性质：两个全等的凸壳进行平移，最终最多只会有 $1$ 个交点（画图可得），因此可以在平衡树上二分找到交点，交点的两侧就一定是对应两个凸壳，割开后再合并即可，可以证明点横坐标不交。

# 注意事项

$j<0$ 或 $j>\lfloor \frac i2\rfloor$ 时不存在 $f_{i,j}$，范围点需要删除并特殊处理。

具体见代码。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3e5 + 5 , inf = 1e12 + 7;
int n , m , a[N] , f[N];
mt19937 rd (time (0));
struct Treap
{
	struct Node
	{
		int l , r , v , x , w , sz , tag , tag2;
	} tr[N];
	int cc = 0;
	int get_new (int v , int x)
	{
		tr[++ cc] = {0 , 0 , v , x , rd () , 1 , 0 , 0};
		return cc;
	}
	void push_down (int p)
	{
		if (tr[p].tag)
		{
			tr[tr[p].l].v += tr[p].tag;
			tr[tr[p].r].v += tr[p].tag;
			tr[tr[p].l].tag += tr[p].tag;
			tr[tr[p].r].tag += tr[p].tag;
			tr[p].tag = 0;
		}
		if (tr[p].tag2)
		{
			tr[tr[p].l].x += tr[p].tag2;
			tr[tr[p].r].x += tr[p].tag2;
			tr[tr[p].l].tag2 += tr[p].tag2;
			tr[tr[p].r].tag2 += tr[p].tag2;
			tr[p].tag2 = 0;
		}
	}
	void spl (int p , int x , int &l , int &r)
	{
		if (!p)
		{
			l = r = 0;
			return ;
		}
		push_down (p);
		if (tr[p].v <= x)
		{
			l = p;
			spl (tr[p].r , x , tr[p].r , r);
		}
		else
		{
			r = p;
			spl (tr[p].l , x , l , tr[p].l);
		}
		tr[p].sz = tr[tr[p].l].sz + tr[tr[p].r].sz + 1;
	}
	int mrg (int l , int r)
	{
		if (!l || !r)
			return l | r;
		if (tr[l].w <= tr[r].w)
		{
			push_down (l);
			tr[l].r = mrg (tr[l].r , r);
			tr[l].sz = tr[tr[l].l].sz + tr[tr[l].r].sz + 1;
			return l;
		}
		else
		{
			push_down (r);
			tr[r].l = mrg (l , tr[r].l);
			tr[r].sz = tr[tr[r].l].sz + tr[tr[r].r].sz + 1;
			return r;
		}
	}
	void ins (int x , int v , int &rt)
	{
		int rl , rr;
		spl (rt , x , rl , rr);
		rt = mrg (mrg (rl , get_new (x , v)) , rr);
	}
	int get (int p , int x)
	{
		x ++;
		while (p)
		{
			push_down (p);
			int w = tr[tr[p].l].sz + 1;
			if (w == x) return tr[p].x;
			else if (x > w) p = tr[p].r , x -= w;
			else p = tr[p].l;
		}
		return -1;
	}
	void addw (int rt , int x){tr[rt].tag2 += x , tr[rt].x += x;}
	void add (int rt , int x){tr[rt].tag += x , tr[rt].v += x;}
} tr;
int rt;
signed main ()
{
	ios::sync_with_stdio (0) , cin.tie (0) , cout.tie (0);
	int T;
	cin >> T;
	while (T --)
	{
		cin >> n >> m;
		for (int i = 1;i <= m;i ++)
			cin >> a[m - i + 1];
		tr.cc = 0;
		rt = 0;
		tr.ins (0 , 0 , rt);
		int s[2] = {n / 2 , n / 2 - !(n & 1)};
		for (int i = 0;i < m;i ++)
		{
			int sz = min (i / 2 , s[i & 1]) , x = a[i + 1];
			if (i & 1)
			{
				int l = 1 , r = sz , mid = 0;
				while (l < r)
				{
					mid = l + r + 1 >> 1;
					if (tr.get (rt , mid) - x >= tr.get (rt , mid - 1) + x) l = mid;
					else r = mid - 1;
				}
				if (r > 0 && tr.get (rt , r) - x < tr.get (rt , r - 1) + x) r --;
				int nsz = min ((i + 1) / 2 , s[!(i & 1)]);
				int L , R , rub;
				tr.spl (rt , r , L , R);
				if (r >= 0) tr.ins (r , tr.get (L , r) , R);
				tr.add (R , 1);
				tr.spl (R , nsz , R , rub);
				tr.addw (R , x);
				tr.addw (L , -x);
				rt = tr.mrg (L , R);
			}
			else
			{
				int l = 0 , r = sz - 1 , mid = 0;
				while (l < r)
				{
					mid = l + r + 1 >> 1;
					if (tr.get (rt , mid + 1) - x >= tr.get (rt , mid) + x) l = mid;
					else r = mid - 1;
				}
				if (r >= 0 && tr.get (rt , r + 1) - x < tr.get (rt , r) + x) r --;
				int nsz = min ((i + 1) / 2 , s[!(i & 1)]);
				int L , R , rub;
				tr.spl (rt , r , L , R);
				if (r >= 0) tr.ins (r + 1 , tr.get (R , 0) , L);
				tr.spl (L , 0 , rub , L);
				tr.add (L , -1);
				tr.addw (L , -x);
				tr.spl (R , nsz , R , rub);
				tr.addw (R , x);
				rt = tr.mrg (L , R);
			}
		}
		int ans = -inf , sz = min (m / 2 + 1 , s[m & 1]);
		for (int i = 0;i <= sz;i ++) ans = max(ans , tr.get (rt , i));
		cout << ans << '\n';
	}
	return 0;
}
```
:::
