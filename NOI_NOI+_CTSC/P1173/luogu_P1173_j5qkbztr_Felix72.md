不错的题，难点在于实现和细节思路。这里来一个平面图做法。

#### 判断答案为 $0$

如果我们在原先点的基础上建图，则会有一些奇奇怪怪的东西要讨论，而且有几个连通块也不好讨论。我们不妨用蛐蛐连通块的边框作为边，像计算几何那样把这些闭合区域全部解析出来，那么知道区域数 $S_1$ 和蛐蛐连通块数量 $S_2$，就能轻而易举地知道有没有天然隔开的跳蚤了。$S_1$ 可以用平面图欧拉公式得到（我代码里使用 tarjan，是为了后续计算答案，本质仍然是这个公式），$S_2$ 可以用并查集得到（注意判断与边界联通的情况）。

#### 判断答案为 $-1$

如果答案不为零，而且跳蚤只有两个，那么无论如何也隔不开了。这个是容易判断的。

#### 判断答案为 $1$ 或 $2$

这里是重头戏，刚才建平面图的好处在这里体现出来。

枚举平面图上的一个顶点（不是原图中的一个蛐蛐，而是网格的交叉点），并枚举从它引申的一条边，如果这条边两侧都是跳蚤并且平面图中这条边的两个端点连通，说明肯定能通过放蛐蛐使得某些跳蚤不连通（不会出现只有这两个跳蚤的情况，刚刚判断过了）。

如果没有这种情况，在枚举一下有没有一只蛐蛐与原来的斜对角线（左上右下之类）上的蛐蛐隔开了一些跳蚤。这个也是容易枚举的。

边界上还有类似的两种情况，都不难写。

至此，我们通过平面图的方法做完了这个题。

代码放在这里，能通过本站和 UOJ 的数据，但是因为码量很大，也许无法保证严格的正确性，仅供参考。

```cpp
/*Good Game, Well Play.*/
#include <bits/stdc++.h>
using namespace std;

const int N = 100010;
typedef pair < int, int > PII;
int T, h, w, n;

map < PII, int > mps, mpv; int vsign;
struct Point {int x, y;} p[N * 4];
vector < int > lp, rp, up, dp;
struct edge {int to; long long val;};
vector < edge > con[N * 4];
inline void refresh(int x, int y)
{
	if(!mpv.count({x, y}))
	{
		mpv[{x, y}] = ++vsign;
		con[vsign].clear();
		p[vsign].x = x; p[vsign].y = y;
	}
}

int dx[10] = {0, 0, 0, -1, 1, -1, -1, 1, 1};
int dy[10] = {0, 1, -1, 0, 0, -1, 1, -1, 1};
struct grid {int x, y;} s[N];

struct DSU
{
	int prt[N], siz[N];
	inline void reset(int n)
	{for(int i = 1; i <= n; ++i) prt[i] = i, siz[i] = 1;}
	inline int find(int x)
	{
		if(prt[x] == x) return prt[x];
		prt[x] = find(prt[x]);
		return prt[x];
	}
	inline void merge(int x, int y)
	{
		int u = find(x), v = find(y);
		if(u != v)
		{
			if(siz[u] > siz[v]) swap(u, v);
			prt[u] = v, siz[v] += siz[u];
		}
	}
} dsu;

int dfn[N * 4], low[N * 4], sign, S, fa[N * 4];
map < PII, int > mpe; bool able;
inline int getid(int now) {return mpe[{now, con[now][0].to}];}
inline long long dist(int x, int y)
{return abs(p[x].x - p[y].x) + abs(p[x].y - p[y].y);}
inline void tarjan(int now, int prt)
{
	fa[now] = prt;
	dfn[now] = low[now] = ++sign;
	for(auto p : con[now])
	{
		int to = p.to;
		if(to == prt) continue;
		if(!dfn[to])
		{
			tarjan(to, now);
			low[now] = min(low[now], low[to]);
		}
		else
		{
			if(dfn[to] < dfn[now])
			{
				++S; long long C = 0;
				mpe[{now, to}] = mpe[{to, now}] = S;
				C += dist(now, to);
				int pos = now;
				while(pos != to)
				{
					mpe[{pos, fa[pos]}] = mpe[{fa[pos], pos}] = S;
					C += dist(fa[pos], pos); pos = fa[pos];
				}
				if(C > 6) able = true;
			}
			low[now] = min(low[now], dfn[to]);
		}
	}
}

inline bool check(int x, int y)
{
	if(min(x, y) < 1 || x > h || y > w) return true;
	if(mps.count({x, y})) return true;
	return false;
}

inline void sol()
{
	cin >> h >> w >> n;
	mps.clear(); mpv.clear(); vsign = 0;
	for(int i = 1; i <= n; ++i) cin >> s[i].x >> s[i].y, mps[{s[i].x, s[i].y}] = i;
	
	for(int i = 1; i <= n; ++i)
		for(int dx = 0; dx <= 1; ++dx)
			for(int dy = 0; dy <= 1; ++dy)
				refresh(s[i].x + dx, s[i].y + dy);
	refresh(1, 1); refresh(1, w + 1); refresh(h + 1, 1); refresh(h + 1, w + 1);
	lp.clear(); rp.clear(); up.clear(); dp.clear();
	for(int i = 1; i <= vsign; ++i)
	{
		int nx = p[i].x, ny = p[i].y;
		if(nx == 1) up.push_back(ny);
		if(nx == h + 1) dp.push_back(ny);
		if(ny == 1) lp.push_back(nx);
		if(ny == w + 1) rp.push_back(nx);
		if(nx != 1 && nx != h + 1)
		{
			if(ny < w + 1 && mpv.count({nx, ny + 1}) && mps.count({nx, ny}) + mps.count({nx - 1, ny}) == 1)
				con[i].push_back({mpv[{nx, ny + 1}], 1});
			if(1 < ny && mpv.count({nx, ny - 1}) && mps.count({nx, ny - 1}) + mps.count({nx - 1, ny - 1}) == 1)
				con[i].push_back({mpv[{nx, ny - 1}], 1});
		}
		if(ny != 1 && ny != w + 1)
		{
			if(nx < h + 1 && mpv.count({nx + 1, ny}) && mps.count({nx, ny}) + mps.count({nx, ny - 1}) == 1)
				con[i].push_back({mpv[{nx + 1, ny}], 1});
			if(1 < ny && mpv.count({nx - 1, ny}) && mps.count({nx - 1, ny}) + mps.count({nx - 1, ny - 1}) == 1)
				con[i].push_back({mpv[{nx - 1, ny}], 1});
		}
	}
	sort(up.begin(), up.end()); sort(dp.begin(), dp.end());
	sort(lp.begin(), lp.end()); sort(rp.begin(), rp.end());
	for(int i = 0; i < (int)up.size() - 1; ++i)
	{
		if(up[i + 1] - up[i] > 1 || !mps.count({1, up[i]}))
		{
			con[mpv[{1, up[i]}]].push_back({mpv[{1, up[i + 1]}], up[i + 1] - up[i]});
			con[mpv[{1, up[i + 1]}]].push_back({mpv[{1, up[i]}], up[i + 1] - up[i]});
		}
	}
	for(int i = 0; i < (int)dp.size() - 1; ++i)
	{
		if(dp[i + 1] - dp[i] > 1 || !mps.count({h, dp[i]}))
		{
			con[mpv[{h + 1, dp[i]}]].push_back({mpv[{h + 1, dp[i + 1]}], dp[i + 1] - dp[i]});
			con[mpv[{h + 1, dp[i + 1]}]].push_back({mpv[{h + 1, dp[i]}], dp[i + 1] - dp[i]});
		}
	}
	for(int i = 0; i < (int)lp.size() - 1; ++i)
	{
		if(lp[i + 1] - lp[i] > 1 || !mps.count({lp[i], 1}))
		{
			con[mpv[{lp[i], 1}]].push_back({mpv[{lp[i + 1], 1}], lp[i + 1] - lp[i]});
			con[mpv[{lp[i + 1], 1}]].push_back({mpv[{lp[i], 1}], lp[i + 1] - lp[i]});
		}
	}
	for(int i = 0; i < (int)rp.size() - 1; ++i)
	{
		if(rp[i + 1] - rp[i] > 1 || !mps.count({rp[i], w}))
		{
			con[mpv[{rp[i], w + 1}]].push_back({mpv[{rp[i + 1], w + 1}], rp[i + 1] - rp[i]});
			con[mpv[{rp[i + 1], w + 1}]].push_back({mpv[{rp[i], w + 1}], rp[i + 1] - rp[i]});
		}
	}
	
	dsu.reset(n + 1);
	for(int i = 1; i <= n; ++i)
	{
		for(int j = 1; j <= 4; ++j)
		{
			int tx = s[i].x + dx[j], ty = s[i].y + dy[j];
			if(tx == 0 || tx == h + 1 || ty == 0 || ty == w + 1)
				dsu.merge(i, n + 1);
			else if(mps.count({tx, ty})) dsu.merge(i, mps[{tx, ty}]);
		}
	}
	int connect = 0; S = 0;
	for(int i = 1; i <= n + 1; ++i) if(dsu.find(i) == i) ++connect;
	
	mpe.clear(); able = false;
	for(int i = 1; i <= vsign; ++i) dfn[i] = low[i] = 0; sign = 0;
	for(int i = 1; i <= vsign; ++i) if(!dfn[i]) tarjan(i, 0);
	if(S > connect) {cout << 0 << '\n'; return ;}
	
	if(!able) {cout << -1 << '\n'; return ;}
	if(h == 1 || w == 1) {cout << 1 << '\n'; return ;}
	
	int recid = 0; bool flag = false;
	for(int now = 1; now <= vsign; ++now)
	{
		for(auto id : con[now])
		{
			int to = id.to;
			if(p[now].x == p[to].x && (p[now].x == 1 || p[now].x == h + 1))
				recid = mpe[{now, to}];
			if(p[now].y == p[to].y && (p[now].y == 1 || p[now].y == w + 1))
				recid = mpe[{now, to}];
		}
	}
	flag = false;
	for(int now = 1; now <= vsign; ++now)
	{
		int nx = p[now].x, ny = p[now].y;
		for(int i = 1; i <= 4; ++i)
		{
			int tx = nx + dx[i], ty = ny + dy[i];
			if(min(tx, ty) <= 0 || tx > h + 1 || ty > w + 1) continue;
			if(nx == tx && (check(nx, min(ny, ty)) || check(nx - 1, min(ny, ty)))) continue;
			if(ny == ty && (check(min(nx, tx), ny) || check(min(nx, tx), ny - 1))) continue;
			
			
			if(tx == 1 || ty == 1 || tx == h + 1 || ty == w + 1)
			{
				if(getid(now) == recid)
				{
					flag = true;
				}
			}
			
			if(!mpv[{tx, ty}]) continue;
			if(getid(mpv[{nx, ny}]) == getid(mpv[{tx, ty}]))
			{
				flag = true;
			}
		}
		if(flag) break;
	}
	for(int now = 1; now <= n; ++now)
	{
		for(int wd = 1; wd <= 4; ++wd)
		{
			int tx = s[now].x + dx[wd], ty = s[now].y + dy[wd];
			if(mps.count({tx, ty})) continue;
			if(1 <= min(tx, ty) && tx <= h && ty <= w)
			{
				int sum = 0;
				for(int w = 1; w <= 4; ++w) sum += check(tx + dx[w], ty + dy[w]);
				if(sum == 3) flag = true; 
			}
		}
		
		bool ok = true;
		for(int dx = 0; dx <= 2; ++dx)
		{
			for(int dy = 0; dy <= 2; ++dy)
			{
				if(dx == 0 && dy == 0) continue;
				if(dx + dy != 4 && mps.count({s[now].x + dx, s[now].y + dy})) ok = false;
				if(dx + dy == 4 && !mps.count({s[now].x + dx, s[now].y + dy})) ok = false;
				if(!ok) break;
			}
			if(!ok) break;
		}
		if(ok)
		{
			if(getid(mpv[{s[now].x + 1, s[now].y + 1}]) == getid(mpv[{s[now].x + 2, s[now].y + 2}]))
				flag = true;
		}
		
		ok = true;
		for(int dx = 0; dx <= 2; ++dx)
		{
			for(int dy = -2; dy <= 0; ++dy)
			{
				if(dx == 0 && dy == 0) continue;
				if(dx == 2 && dy == -2 && !mps.count({s[now].x + dx, s[now].y + dy})) ok = false;
				if(!(dx == 2 && dy == -2) && mps.count({s[now].x + dx, s[now].y + dy})) ok = false;
				if(!ok) break;
			}
			if(!ok) break;
		}
		if(ok)
		{
			if(getid(mpv[{s[now].x + 1, s[now].y}]) == getid(mpv[{s[now].x + 2, s[now].y - 1}]))
				flag = true;
		}
	}
	if(flag) cout << 1 << '\n';
	else cout << 2 << '\n';
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while(T--) sol();
	return 0;
}
/*

*/
```
