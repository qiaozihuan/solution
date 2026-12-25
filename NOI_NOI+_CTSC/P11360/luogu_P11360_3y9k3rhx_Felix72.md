趣味题目，值得一做。

可以建出生成树，并作树上差分以区间标记（标记不可能是割边的边）。但是这样需要多次读取输入。

我们灵机一动，把树上标记换成异或哈希，这样到 $\operatorname{LCA}$ 时标记自己就会清除，也就不用存输入了。

```cpp
/* Good Game, Well Play. */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 100010;
mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());
int n, m; vector < int > tr[N];
unsigned long long f[N];
struct DSU
{
	int prt[N], siz[N];
	inline void init(int n) {for(int i = 1; i <= n; ++i) prt[i] = i, siz[i] = 1;}
	inline int find(int x) {return ((prt[x] == x) ? x : (prt[x] = find(prt[x])));}
	inline void merge(int x, int y)
	{
		x = find(x), y = find(y);
		if(x != y)
		{
			if(siz[x] > siz[y]) swap(x, y);
			prt[x] = y, siz[y] += siz[x];
		}
	}
}; DSU dsu;
bitset < N > vis;
inline void work(int now, int prt)
{
	vis[now] = true;
	for(int to : tr[now])
	{
		if(to == prt) continue;
		work(to, now); f[now] ^= f[to];
	}
	if(!f[now] && prt) cout << now << " " << prt << '\n';
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m; dsu.init(n);
	for(int i = 1; i <= m; ++i)
	{
		int x, y; cin >> x >> y;
		if(dsu.find(x) != dsu.find(y))
		{
			tr[x].push_back(y);
			tr[y].push_back(x);
			dsu.merge(x, y);
		}
		else
		{
			unsigned long long w = rnd();
			f[x] ^= w; f[y] ^= w;
		}
	}
	for(int i = 1; i <= n; ++i) if(!vis[i]) work(i, 0);
	return 0;
}
/*

*/
```
