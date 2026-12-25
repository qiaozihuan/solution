好困难啊，既然没有这样猎奇的题解，请允许我补上这一点缺憾，展示一下人类的奇巧淫技 吧。

**这是一篇时间复杂度为 $\mathcal{O}(n^2\log n)$ 的题解。**

### 解题思路
这个题属于一个序列划分问题。一个显然的事情，可能改变状态的点一定是 $t_i+j\times T$ 的形式的，否则就会导致中间的时间段空着，不优。那么我们就有了 $n^2$ 个点，我们可以考虑对于这 $n^2$ 个点去 dp。每次暴力枚举上一个断点，可以做到 $n^4/n^5$ 级别的复杂度。

发现一下，对于一个长度大于 $T$ 的段，显然下一个断点会选在一个 $t_i+T$ 的位置，原因是既然长度大于 $T$，就说明这一段是为了等一辆车走完。长度为 $T$ 的情况肯定是把发车时间小于等于这一段开始时间的车全都发掉。

那么有了这个之后，我们可以考虑设 $f_{i,j,0/1}$ 表示当前在 $t_i+j\times T$ 这个时间节点，在该时刻初，火车的方向为向左/右。容易通过前缀和的手法 $\mathcal{O}(1)$ 地计算一段的贡献，那么我们的转移**关系**就是：

1. $f_{j,k,1}\to f_{i,1,0},f_{j,k,0}\to f_{i,1,1}$。

2. $f_{i,j-1,1}\to f_{i,j,0},f_{i,j-1,0}\to f_{i,j,1}(j>1)$。

发现第二种转移不是瓶颈，考虑优化转移 1。把式子写出来，发现这是一个一次函数求最值状物，于是上两颗李超树。

### 实现细节

你发现你需要对 $n^2$ 个关键点离散化，但是考虑到算法本身复杂度就不够优秀，这里可以对于每一个点双指针预处理出第一个大于其的 $t_i$。

具体地，我们令 $c_{i,0/1},s_{i,0/1}$ 分别表示 $t_i$ 之前的向左/右的个数与和，然后一段时间 $(l,r]$ 的向左/右的车等到时刻 $x$ 发车造成的延误就是 $x\times (c_{r',0/1}-c_{l',0/1})-(s_{r',0/1}-s_{l',0/1})$，其中 $l',r'$ 分别为第一个大于 $l,r$ 的 $t_i$ 的 $i$。

观察到对于一个 $f_{i,1,0/1}$，发的车的发车时间均为 $t_i+T$，所以就变成了一次函数的形式，李超树维护即可。

另外，你注意到你会查询位置 $t_i+T$ 的最小值，所以你并不需要维护所有位置的最小值，也不需要动态开点，时空复杂度 $\mathcal{O}(n^2+n^2\log V)-\mathcal{O}(n^2+n\log V)\to \mathcal{O}(n^2+n^2\log n)-\mathcal{O}(n^2+n)$。

### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
#define filetestin
#define filetestout
const int N = 5005;
const i64 inf = 1e18;
int _ = 1, n; // 由于题面中的 T，此处测试点数量被迫变成了 _。同时，保证下面的英文注释并非出自 gen AI 之手。
i64 T, tt[N];
char op;
struct node{i64 val;bool op;}t[N];
int c[N][2];
i64 s[N][2];
i64 f[N][N][2];

int pos[N][N];

i64 cost (int op, int l, int r, i64 x)
	{return 1ll * x * (c[r][op] - c[l][op]) - (s[r][op] - s[l][op]);}

struct Line{int k;i64 b;};
#define ls (x << 1)
#define rs (x << 1 | 1)
#define mid ((l + r) >> 1)
struct LiChao_Tree
{
	i64 val (Line l, int pos)
		{return 1ll * (tt[pos] + T) * l.k + l.b;}
	Line mnp[N << 2];
	void update (int x, int l, int r, Line v)
	{
		Line &mn = mnp[x];
		if (val (mn, l) <= val (v, l) && val (mn, r) <= val (v, r))
			return;
		if (val (mn, mid) > val (v, mid))
			std::swap (mn, v);
		if (val (mn, l) > val (v, l))
			update (ls, l, mid, v);
		if (val (mn, r) > val (v, r))
			update (rs, mid + 1, r, v);
	}
	i64 query (int x, int l, int r, int pos)
	{
		if (l == r)
			return val (mnp[x], l);
		return std::min (val (mnp[x], pos), (pos <= mid ? query (ls, l, mid, pos) : query (rs, mid + 1, r, pos)));
	}
}tr[2];

int cur[N];
void prework ()
{
}
void solve ()
{
	std::cin >> n >> T;
	for (int i = 1; i <= n; ++ i)
		std::cin >> op >> t[i].val,
		t[i].op = (op != 'A'),
		tt[i] = t[i].val;
	std::sort (tt + 1, tt + n + 1);
	std::sort (t + 1, t + n + 1, [](node a, node b){return a.val < b.val;});
	for (int i = 1; i <= n; ++ i)
	{
		for (int op = 0; op < 2; ++ op)
			c[i][op] = c[i - 1][op] + (t[i].op == op),
			s[i][op] = s[i - 1][op] + (t[i].op == op) * tt[i];
		int p = 0;
		for (int j = 0; j <= n + 1; ++ j)
		{
			while (p <= n && tt[p] <= tt[i] + 1ll * j * T)
				++ p;
			pos[i][j] = p - 1;
		}
	}
	if (! c[n][0] || ! c[n][1])
		return std::cout << "0\n", void ();
	i64 res = inf;
	for (int i = 1; i <= n; ++ i)
	{
		for (int j = 1; j < i; ++ j)
			while (tt[j] + 1ll * (cur[j] + 1) * T < tt[i] && cur[j] <= n)
			{
				for (int op = 0; op < 2; ++ op)
					tr[op].update (1, 1, n, {- c[pos[j][cur[j]]][op], s[pos[j][cur[j]]][op] + f[j][cur[j] + 1][op ^ 1]});
				++ cur[j];
			}
		// Notice that if the length of segment is bigger than T, its form is t_i + T, so we don't need to enumerate j.
		for (int op = 0; op < 2; ++ op)
			f[i][1][op] = tr[op].query (1, 1, n, i) + cost (op, 0, pos[i][1], tt[i] + T);
		for (int j = 2; j <= n + 1; ++ j) // The form of t_i + j * T
			for (int op = 0; op < 2; ++ op)
				f[i][j][op] = f[i][j - 1][op ^ 1] + cost (op, pos[i][j - 2], pos[i][j], tt[i] + 1ll * j * T);
		for (int j = 1; j <= n + 1; ++ j)
			for (int op = 0; op < 2; ++ op)
				if (c[pos[i][j - 1]][op ^ 1] == c[n][op ^ 1])
					res = std::min (res, f[i][j][op]);
	}
	std::cout << res << '\n';
}
void clear ()
{
}
signed main ()
{
	std::ios::sync_with_stdio (0);
	std::cin.tie (0);
#ifdef filetestin
	freopen ("traffic.in", "r", stdin);
#endif
#ifdef filetestout
	freopen ("traffic.out", "w", stdout);
#endif
#ifdef PREWORK
	prework ();
#endif
#ifdef tests
	std::cin >> _;
#endif
	while (_ --)
		solve (),
		clear ();
	return 0;
}
```
