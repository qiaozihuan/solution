思考一条路径怎么计算，发现每种颜色能拆开考虑。那么对一种特定颜色怎样计算呢？我们把路径上遇到的钥匙和箱子依次看成括号，这贡献就是最大匹配数量。

如果能把每个钥匙的贡献也拆开，那么颜色独立、结点独立，扫描线就可以解决。我们略加思索后发现，要枚举一把钥匙和一个箱子，还要判断一条路径依次经过他们会不会产生贡献。

枚举是 $O(n)$ 级别的，我们试用 $O(\log n)$ 的复杂度做判断。首先思考充要条件，就是这把钥匙开的刚好是这个箱子。那么可以拆成两个条件：

- 这钥匙在走到箱子之前是没有被其他箱子用掉；
- 走到这箱子时钥匙恰好剩一把；

想想用栈做括号子序列匹配的过程，就能知道只要满足这两个条件，一条经过他们的路径必然产生贡献。

不难把这两个条件挂到各种神奇数据结构上维护（我这里用树状数组和 $O(1) \operatorname{LCA}$ 做），那么判断完有贡献的路径就能扫描线了。

```cpp
/* Good Game, Well Play. */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 500010;
int n, m; vector < int > key[N], box[N], tr[N];

struct BIT
{
	long long c[N];
	inline void add(int pos, long long num)
	{for(int i = pos; i <= n; i += lowbit(i)) c[i] += num;}
	inline void insert(int l, int r, long long num)
	{add(l, num), add(r + 1, -num);}
	inline long long query(int l, int r)
	{
		assert(l == r); long long res = 0;
		for(int i = l; i; i -= lowbit(i)) res += c[i]; return res;
	}
}; BIT bit;

int dfn[N], ps[N], sign, siz[N], fa[N][21]; int seq[N * 2][21], sn, dep[N], lft[N];
inline int LCA(int x, int y)
{
	if(lft[x] > lft[y]) swap(x, y);
	int k = log2(lft[y] - lft[x] + 1);
	if(dep[seq[lft[x]][k]] <= dep[seq[lft[y] - (1 << k) + 1][k]])
		return seq[lft[x]][k];
	else return seq[lft[y] - (1 << k) + 1][k];
}
inline void init(int now, int prt)
{
	seq[++sn][0] = now, dep[now] = dep[prt] + 1;
	dfn[now] = ++sign, ps[sign] = now; siz[now] = 1;
	fa[now][0] = prt;
	for(int i = 1; ; ++i)
	{
		if(fa[fa[now][i - 1]][i - 1]) fa[now][i] = fa[fa[now][i - 1]][i - 1];
		else break;
	}
	for(int to : tr[now])
	{
		if(to == prt) continue;
		init(to, now); seq[++sn][0] = now;
		siz[now] += siz[to];
	}
}
inline void init_LCA()
{
	for(int i = 1; (1 << i) <= sn; ++i)
	{
		for(int j = 1; j + (1 << i) - 1 <= sn; ++j)
		{
			if(dep[seq[j][i - 1]] <= dep[seq[j + (1 << (i - 1))][i - 1]])
				seq[j][i] = seq[j][i - 1];
			else seq[j][i] = seq[j + (1 << (i - 1))][i - 1];
		}
	}
	for(int i = sn; i >= 1; --i) lft[seq[i][0]] = i;
}

bool ban[N];
inline int get_dist(int x, int y)
{return dep[x] + dep[y] - 2 * dep[LCA(x, y)];}
inline int get_path(int x, int y)
{return bit.query(dfn[x], dfn[x]) + bit.query(dfn[y], dfn[y]) - bit.query(dfn[LCA(x, y)], dfn[LCA(x, y)]) - bit.query(dfn[fa[LCA(x, y)][0]], dfn[fa[LCA(x, y)][0]]);}
inline bool on_path(int x, int y, int p)
{return (get_dist(x, p) + get_dist(y, p) == get_dist(x, y));}
inline int jump(int x, int dist)
{
	while(dist)
	{
		int k = __lg(lowbit(dist));
		x = fa[x][k], dist -= lowbit(dist);
	}
	return x;
}
struct Line {int l, r, val;}; vector < Line > line[N];
struct Query {int pos, id;}; vector < Query > q[N]; int res[1000010];
inline void work(int lx, int rx, int ly, int ry)
{
//	cerr << lx << " " << rx << " " << ly << " " << ry << '\n';
	line[lx].push_back({ly, ry, 1});
	line[rx + 1].push_back({ly, ry, -1});
}

int main()
{
//	freopen("keys.in", "r", stdin);
//	freopen("keys.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; ++i)
	{
		int op, c; cin >> op >> c;
		if(op == 1) key[c].push_back(i);
		else box[c].push_back(i);
	}
	for(int i = 1, x, y; i < n; ++i)
	{
		cin >> x >> y;
		tr[x].push_back(y);
		tr[y].push_back(x);
	}
	init(1, 0), init_LCA();
	for(int i = 1, x, y; i <= m; ++i)
	{
		cin >> x >> y;
		q[dfn[x]].push_back({dfn[y], i});
	}
	for(int c = 1; c <= n; ++c)
	{
		for(int x : key[c]) bit.insert(dfn[x], dfn[x] + siz[x] - 1, 1);
		for(int x : box[c]) bit.insert(dfn[x], dfn[x] + siz[x] - 1, -1);
		for(int px : key[c])
		{
			for(int py : key[c])
			{
				if(px != py && get_path(px, py) <= 1) ban[py] = true;
				else ban[py] = false;
			}
			for(int py : box[c])
			{
				if(get_path(px, py) == 0)
				{
					bool flag = true;
					for(int chk : key[c])
						if(ban[chk] && on_path(px, py, chk))
							flag = false;
					if(!flag) continue;
//					cerr << "! " << px << " " << py << '\n';
					if(LCA(px, py) == px)
					{
						int p = jump(py, dep[py] - dep[px] - 1);
						if(1 < dfn[p]) work(1, dfn[p] - 1, dfn[py], dfn[py] + siz[py] - 1);
						if(dfn[p] + siz[p] <= n) work(dfn[p] + siz[p], n, dfn[py], dfn[py] + siz[py] - 1);
					}
					else if(LCA(px, py) == py)
					{
						int p = jump(px, dep[px] - dep[py] - 1);
						if(1 < dfn[p]) work(dfn[px], dfn[px] + siz[px] - 1, 1, dfn[p] - 1);
						if(dfn[p] + siz[p] <= n) work(dfn[px], dfn[px] + siz[px] - 1, dfn[p] + siz[p], n);
					}
					else work(dfn[px], dfn[px] + siz[px] - 1, dfn[py], dfn[py] + siz[py] - 1);
				}
			}
		}
		for(int x : key[c]) bit.insert(dfn[x], dfn[x] + siz[x] - 1, -1);
		for(int x : box[c]) bit.insert(dfn[x], dfn[x] + siz[x] - 1, 1);
	}
	for(int i = 1; i <= n; ++i)
	{
		for(Line li : line[i]) bit.insert(li.l, li.r, li.val);
		for(Query qy : q[i]) res[qy.id] = bit.query(qy.pos, qy.pos);
	}
	for(int i = 1; i <= m; ++i) cout << res[i] << '\n';
	return 0;
}
/*
5 5
1 1  2 1  2 1  1 1  2 1
1 2
2 3
3 4
4 5
1 2  1 3  1 4  1 5  5 1
*/
```
