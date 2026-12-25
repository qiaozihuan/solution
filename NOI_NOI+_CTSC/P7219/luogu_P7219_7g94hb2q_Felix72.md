题解区里现在主要有小清新的贪心做法、以及重工业的线段树合并做法。我做这个题时没那么聪明所以没想出贪心，觉得线段树合并的转移式子太繁琐也没有考虑，最后得到了一个介于两者之间的做法：树状数组优化 dp。

首先原图的性质启发我们建树并树上 dp，于是我们按题意模拟建树（具体细节可参考代码），把空格分为若干个整块区域，构成一个类似笛卡尔树一样的东西。为什么是类似呢？相同之处是按照数值从大到小构建，不同之处是一个点可能有三个以上的子节点。

建树之后，还要考虑每颗星星在哪个节点（也就是上文提到的整块区域）里。这个也不难，用 bfs 对树拓扑排序，边排序边用 set 维护即可。

做完准备工作，考虑每颗星星对它所在的子树内部有什么影响。思考的结果是如果选了一个星星，那么与之同列的子节点里不再能选任何星星。我们自然地想到维护对于每一列，禁选该列所有节点区域后子树内的最大值（这样的话，这个值加上星星的值就是子树内可能的答案了）。

这个值是能维护的。对于一个点的一个儿子，它给除了它之外的区间范围都贡献了一个值，这个值就是其子树内部最优解（原因：禁选其他列并不影响该子树，因此直接取最优方案）。那么如何求最优解呢？一种可能是取所有子树的最优方案，另一种是选一颗星星、再去查询去掉一列的最优方案。

区间加法，使用树状数组。码量主要在建树和找星星位置上，核心部分较短。

```cpp
#include <bits/stdc++.h>
#define lowbit(x) (x & (-x))
using namespace std;

const int N = 200010;
typedef pair < int, int > PII;
int n, m, a[N], st[N][21];
inline void init()
{
	for(int i = 1; i <= n; ++i) st[i][0] = i;
	for(int i = 1; (1 << i) <= n; ++i)
	{
		for(int j = 1; j + (1 << i) - 1 <= n; ++j)
		{
			if(a[st[j][i - 1]] >= a[st[j + (1 << (i - 1))][i - 1]])
				st[j][i] = st[j][i - 1];
			else st[j][i] = st[j + (1 << (i - 1))][i - 1];
		}
	}
}
inline int RMQ(int l, int r)
{
	if(l > r) return -1;
	int k = log2(r - l + 1);
	if(a[st[l][k]] >= a[st[r - (1 << k) + 1][k]]) return st[l][k];
	else return st[r - (1 << k) + 1][k];
}
int h[N], cnt, lx[N], rx[N], ly[N], ry[N], idx = 1;
struct edge {int to, next;} e[N * 2];
inline void add(int x, int y)
{e[++cnt].to = y, e[cnt].next = h[x], h[x] = cnt;}
inline void build(int now, int l, int r, int d, int u) //使用st表建树 
{
	lx[now] = l, rx[now] = r, ly[now] = d, ry[now] = u;
	int maxn = a[RMQ(l, r)];
	vector < int > con; int id = RMQ(l, r);
	while(a[id] == maxn)
	{
		con.push_back(id);
		id = RMQ(id + 1, r);
	}
	int sz = con.size();
	if(l < con[0])
	{
		++idx; add(now, idx);
		build(idx, l, con[0] - 1, a[RMQ(l, con[0] - 1)] + 1, maxn);
	}
	for(int i = 0; i < sz - 1; ++i)
	{
		if(con[i] + 1 < con[i + 1])
		{
			++idx; add(now, idx);
			build(idx, con[i] + 1, con[i + 1] - 1, a[RMQ(con[i] + 1, con[i + 1] - 1)] + 1, maxn);
		}
	}
	if(con[sz - 1] < r)
	{
		++idx; add(now, idx);
		build(idx, con[sz - 1] + 1, r, a[RMQ(con[sz - 1] + 1, r)] + 1, maxn);
	}
}
vector < int > hve[N];
struct node
{
	int id, lx, rx, ly, ry;
	bool operator < (const node &w) const {return lx < w.lx;}
};
multiset < node > ds;
struct star {int x, y; long long val;} s[N];
inline bool cmpy(star u, star v) {return u.y > v.y;}

struct BIT //区修单查 
{
	long long c[N];
	inline void add(int pos, long long num)
	{
		for(int i = pos; i <= n; i += lowbit(i))
			c[i] += num;
	}
	inline void insert(int l, int r, long long num)
	{if(l > r) return ; add(l, num); add(r + 1, -num);}
	inline long long query(int pos)
	{
		long long ans = 0;
		for(int i = pos; i; i -= lowbit(i)) ans += c[i];
		return ans;
	}
}; BIT T;

long long f[N], sum;
inline void treedp(int now) //求解部分 
{
	for(int i = h[now]; i; i = e[i].next)
	{
		int to = e[i].to;
		treedp(to);
	}
	for(int i = h[now]; i; i = e[i].next)
	{
		int to = e[i].to;
		if(lx[now] <= lx[to] - 1) T.insert(lx[now], lx[to] - 1, f[to]);
		if(rx[to] + 1 <= rx[now]) T.insert(rx[to] + 1, rx[now], f[to]);
		f[now] += f[to]; //不取自己的星星，直接取子树最优解 
	}
	for(int i = 0; i < hve[now].size(); ++i)
	{
		int id = hve[now][i];
		f[now] = max(f[now], T.query(s[id].x) + s[id].val); //取一颗星星，看看此时的最优方案 
	}
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; ++i) cin >> a[i];
	init();
	idx = 1;
	build(1, 1, n, a[RMQ(1, n)] + 1, n + 1);
	cin >> m;
	for(int i = 1; i <= m; ++i) cin >> s[i].x >> s[i].y >> s[i].val, sum += s[i].val;
	sort(s + 1, s + m + 1, cmpy);
	ds.insert({1, lx[1], rx[1], ly[1], ry[1]});
	for(int i = 1; i <= m; ++i) //拓扑排序，寻找星星位置 
	{
		while(true)
		{
			auto p = ds.upper_bound((node){0, s[i].x, 0, 0, 0});
			p = prev(p); node cur = *p;
			if(!(cur.ly <= s[i].y && s[i].y <= cur.ry))
			{
				ds.erase(p);
				for(int j = h[cur.id]; j; j = e[j].next)
				{
					int to = e[j].to;
					ds.insert({to, lx[to], rx[to], ly[to], ry[to]});
				}
				continue;
			}
			hve[cur.id].push_back(i);
			break;
		}
	}
	treedp(1);
	cout << sum - f[1] << '\n';
	return 0;
}
/*

*/
```
