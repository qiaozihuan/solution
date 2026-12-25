解这道题的关键在于注意到题目给出的条件意味着什么。

如果不管某些性质直接做这道题的话，那这就是形如 [	[AGC037D] Sorting a Grid](https://www.luogu.com.cn/problem/AT_agc037_d) 的问题，多半要用到网络流模型，是很难做到较低的复杂度的。

于是考虑题目给出的两个不同于一般题目的性质：

- $S = 2^k$；
- 所有此类问题均存在解法。

那么出题人或许是在提示我们分治。揣摩一下，如果先把所有元素尽量均匀地分到两边，再对这两边继续递归地分下去，那么确实可以归纳证明，每个部分中的同种元素个数极差 $\leq 1$。那么分析如何尽量均匀地分配即可。

我们进一步发现，存在 $S = 2$ 的部分分，而上面这个问题是严格弱于这档部分分的（这是因为两个问题都形如把若干行，每行 $x$ 个元素均分到两边，显然 $x$ 越小越难做）。于是我们转而考虑 $S = 2$ 的部分分。

这档部分分给出若干二元组，要求两个元素必须一左一右地分配。这是 p2p 限制，考虑图论建模，其图论意义就是给无向边定向，使得出入度数之间相差不超过 $1$。

这个问题并不难，提取若干条极长欧拉路径就可以了。当然，为了方便实现，也可以像其他题解说的那样加一个虚点，然后跑欧拉回路。

```cpp
/* Good Game, Well Play. */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 100010, SZ = 500010;
int n, m, k; vector < int > mp[N];

struct Table
{
	int state[N]; bool vis[N]; queue < int > q;
	inline void ref(int pos) {if(!vis[pos]) {vis[pos] = true, q.push(pos);}}
	inline void modify(int pos, int x) {ref(pos); state[pos] = x;}
	inline int query(int pos) {return state[pos];}
	inline void clear()
	{
		while(!q.empty())
		{
			vis[q.front()] = false;
			state[q.front()] = 0; q.pop();
		}
	}
}; Table tb;

namespace Solve
{
	struct Edge {int to, id;}; vector < Edge > tr[N];
	struct Posi {int x, y;}; Posi ps_mp[SZ];
	bool tag[SZ], vis[N]; int eid, deg[N];
	inline void find_path(int pos, int len)
	{
		vis[pos] = true;
		while(!tr[pos].empty())
		{
			Edge li = tr[pos].back(); tr[pos].pop_back();
			if(tag[li.id]) continue;
			tag[li.id] = true;
			find_path(li.to, len);
			if(ps_mp[li.id].x)
			{
				int x = ps_mp[li.id].x, y = ps_mp[li.id].y;
				mp[x][y] = li.to, mp[x][y + len] = pos;
			}
		}
	}
	inline void work(int l, int mid, int r)
	{
		int len = mid - l + 1; vector < int > rec; tb.clear();
		for(int i = 1; i <= n; ++i)
			for(int j = l; j <= r; ++j)
				if(!tb.query(mp[i][j]))
					tb.modify(mp[i][j], 1), rec.push_back(mp[i][j]);
		for(int x : rec) deg[x] = 0, tr[x].clear(), vis[x] = false;
		eid = 0;
		for(int i = 1; i <= n; ++i)
		{
			for(int j = l; j <= mid; ++j)
			{
				++eid; tag[eid] = false; ps_mp[eid] = {i, j};
				++deg[mp[i][j]], ++deg[mp[i][j + len]];
				tr[mp[i][j]].push_back({mp[i][j + len], eid});
				tr[mp[i][j + len]].push_back({mp[i][j], eid});
			}
		}
		for(int x : rec)
		{
			if(deg[x] % 2 == 1)
			{
				++eid; tag[eid] = false; ps_mp[eid] = {0, 0};
				++deg[x], ++deg[k + 1];
				tr[x].push_back({k + 1, eid});
				tr[k + 1].push_back({x, eid});
			}
		}
		for(int x : rec) if(!vis[x]) find_path(x, len);
	}
	inline void solve(int l, int r)
	{
		if(l == r) return ;
		int mid = (l + r) >> 1;
		work(l, mid, r);
		solve(l, mid), solve(mid + 1, r);
	}
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> k;
	for(int i = 1; i <= n; ++i)
	{
		mp[i].resize(m + 1);
		for(int j = 1; j <= m; ++j)
			cin >> mp[i][j];
	}
	Solve::solve(1, m);
	for(int i = 1; i <= n; ++i)
	{
		for(int j = 1; j <= m; ++j)
			cout << mp[i][j] << " ";
		cout << '\n';
	}
	return 0;
}
/*

*/
```
