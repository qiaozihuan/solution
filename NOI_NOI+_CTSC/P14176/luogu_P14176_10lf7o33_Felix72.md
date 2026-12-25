以往我们做数据结构多半是把下标一维挂在数据结构上，这个题好就好在它需要的是把时间这一维挂在 $\text{DS}$ 上维护。

具体的说，我们不考虑时间戳是无法刻画行列之间的影响的。而用时间戳可以把红色的正方形刻画为“$k$ 行中最晚的白色修改时间戳早于 $k$ 列中最早的红色修改时间戳”，“$k$ 列中最晚的白色修改时间戳早于 $k$ 行中最早的红色修改时间戳”，以及“$2k$ 个行列中最晚的修改时间戳对应的颜色都是红色”三种。时间戳的大小关系可以直接决定矩形的个数，则我们大可以对时间戳开一个权值线段树，再在线处理每步修改，算出这步修改红色正方形的变化量。

权值线段树共 $4$ 种，分别对行和列维护全红或者有白色存在的时间戳的桶，需要单修区查。则线段树可以换为树状数组，代码难度很低。

```cpp
/* K_crane x N_cat */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 500010, INF = 1e9;
int n, k; long long res;

struct BIT
{
	int c[N];
	inline void add(int pos, int num)
	{
		for(int i = pos; i <= n + 1; i += lowbit(i))
			c[i] += num;
	}
	inline int ask(int pos)
	{
		int res = 0;
		for(int i = pos; i; i -= lowbit(i)) res += c[i];
		return res;
	}
	inline int query(int l, int r) {if(l > r) return 0; return ask(r) - ask(l - 1);}
}; BIT T[2][2];

int lst[2][N], col[2][N];
inline int calc(int type, int p)
{
	bool red = true; int tim[2] = {-1, INF};
	for(int i = p; i < p + k; ++i)
	{
		red &= col[type][i];
		if(!col[type][i]) tim[0] = max(tim[0], lst[type][i]);
		else tim[1] = min(tim[1], lst[type][i]);
	}
	int res = 0;
	if(red)
	{
		res += T[type ^ 1][1].query(1, n + 1);
		res += T[type ^ 1][0].query(1, tim[1] - 1);
	}
	else
	{
		res += T[type ^ 1][1].query(tim[0] + 1, n + 1);
	}
	return res;
}
inline void upd(int type, int p, int num)
{
	bool red = true; int tim[2] = {-1, INF};
	for(int i = p; i < p + k; ++i)
	{
		red &= col[type][i];
		if(!col[type][i]) tim[0] = max(tim[0], lst[type][i]);
		else tim[1] = min(tim[1], lst[type][i]);
	}
	if(red) T[type][1].add(tim[1], num);
	else T[type][0].add(tim[0], num);
}
inline void modify(int tim, int type, int ch, int p)
{
	int L = max(p - k + 1, 1), R = min(p, n - k + 1);
	for(int i = L; i <= R; ++i) res -= calc(type, i);
	for(int i = L; i <= R; ++i) upd(type, i, -1);
	lst[type][p] = tim; col[type][p] = ch;
	for(int i = L; i <= R; ++i) res += calc(type, i);
	for(int i = L; i <= R; ++i) upd(type, i, 1);
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> k;
	res = 1ll * (n - k + 1) * (n - k + 1);
	for(int i = 0; i <= 1; ++i)
		for(int j = 1; j <= n - k + 1; ++j)
			T[i][1].add(1, 1);
	for(int i = 0; i <= 1; ++i)
		for(int j = 1; j <= n; ++j)
			col[i][j] = 1, lst[i][j] = 1;
	for(int i = 2; i <= n + 1; ++i)
	{
		int ch, type, p; cin >> ch >> type >> p;
		modify(i, type, ch, p);
		cout << res << '\n';
	}
	return 0;
}
/*

*/
```
