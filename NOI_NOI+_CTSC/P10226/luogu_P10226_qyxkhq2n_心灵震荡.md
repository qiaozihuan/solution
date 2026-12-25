为了方便，以下称餐厅为“红色点”，甜品店为“绿色点”。

我们认为一条边 $u \to v$ 的“子树”指以 $v$ 为根的子树。

首先答案比较好想。考虑把贡献拆到每条边上，计算它会被经过几次。我们可以发现对每条边 $i$ 而言，记这条边下面的子树内红点和绿点的数量差为 $x_i$，它被经过的次数至少是 $2x_i$。

当然我们还有另一个下界，对于一条子树内没有任何红点或绿点的边，它一定不会被经过；否则，它至少被经过了两次（因为最终要回到 $1$）。

这两个限制拼起来其实就得到了完整的下界，即 $\max(2x_i, 2)$。正确性证明见下。

取这个下界，就是要求每个子树内的红点和绿点要交替连成 $\max(x_i, 1)$ 条合法的链，每条链再去和子树外的点匹配。如果我们能构造一个满足这个限制的方案，就可以证明上面的结论成立。

我们可以从下向上合并信息，过程中维护子树内的若干条链。

- 如果子树内红点与绿点数量相同，此时 $x_i = 0$。我们维护一条形如 `RGRG...RG` 的链即可。这条链的具体形态取决于合并时各个子树内链的形态，显然这一步无论怎么合并，都不会影响答案。
- 如果子树内红点数量超过绿点，维护若干条形如 `RGRG...RGR` 的链。
- 如果子树内绿点数量超过红点，维护若干条形如 `GRGR...GRG` 的链。

这样构造一定可以满足下界的限制，于是原问题得证。

按照上述方法求解并构造方案即可。维护链的合并可以使用 dsu on tree。注意合并链的时候要保证合法，也就是红绿交替，所以方向不要搞错了。

时间复杂度 $O(n \log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 6e5 + 5;

int n, m, a[N], b[N], x, y, s[N], ans, siz[N], dfn[N], rk[N], idx, nxt[N], ga[N], gb[N];
vector<int> g[N];
pair<int, int> ss[N];
vector<pair<int, int> > s1[N], s2[N];
// s1: rg...rgr; s2: gr...grg; ss: rgrg...rg

void dfs1(int u, int fa)
{
	dfn[u] = ++idx, rk[idx] = u;
	for(auto v : g[u])
	{
		if(v == fa) continue;
		dfs1(v, u);
		siz[u] += siz[v];
	}
	return;
}

void dfs(int u, int fa)
{
	if(siz[u] == 0) return;
	for(auto v : g[u])
	{
		if(v == fa) continue;
		dfs(v, u);
		s[u] += s[v];
	}
	if(u != 1) ans += max(2ll, abs(s[u]) * 2);
	return;
}

inline bool check(int x)
{
	return (ss[x].first != 0);
}

pair<int, int> merge(pair<int, int> px, pair<int, int> py)
{
	// 1: rgrgr
	// 2: grgrg
	// 3: rgrgrg
	int st_x = (px.first <= m ? (px.second <= m ? 1 : 3) : (px.second > m ? 2 : 3));
	int st_y = (py.first <= m ? (py.second <= m ? 1 : 3) : (py.second > m ? 2 : 3));
	if(st_x == 3 && st_y == 3);
	else if(st_x == 3 || st_y == 3)
	{
		if(st_x == 3) swap(px, py), swap(st_x, st_y);
		if(st_x == 1) swap(px, py), swap(st_x, st_y);
	}
	else
	{
		if(st_y == 1) swap(px, py), swap(st_x, st_y);
	}
	nxt[px.second] = py.first;
	return (pair<int, int>) {px.first, py.second};
}

void debug(int u)
{
	cout << u << ' ' << (!s1[u].empty() ? 1 : (!s2[u].empty() ? 2 : (check(u) ? 3 : -1))) << ":\n";
	if(!s1[u].empty())
	{
		for(auto p : s1[u])
		{
			if(p.first == 0) cout << "err " << u << " conclude " << p.first << ',' << p.second << '\n', exit(0);
			for(int x = p.first; x != p.second; x = nxt[x]) cout << x << ',';
			cout << p.second << ' ';
		}
		cout << '\n';
	}
	else if(!s2[u].empty())
	{
		for(auto p : s2[u])
		{
			if(p.first == 0) cout << "err " << u << " conclude " << p.first << ',' << p.second << '\n', exit(0);
			for(int x = p.first; x != p.second; x = nxt[x]) cout << x << ',';
			cout << p.second << ' ';
		}
		cout << '\n';
	}
	else if(check(u))
	{
		for(int x = ss[u].first; x != ss[u].second; x = nxt[x]) cout << x << ',';
		cout << ss[u].second << ' ';
		cout << '\n';
	}
	return;
}

void dfs2(int u, int fa)
{
	if(ga[u] && gb[u]) ss[u] = {ga[u], gb[u] + m}, nxt[ga[u]] = gb[u] + m; 
	else if(ga[u]) s1[u].push_back({ga[u], ga[u]});
	else if(gb[u]) s2[u].push_back({gb[u] + m, gb[u] + m});
	
	if(n == 1 || g[u].size() == 1 && fa)
	{
//		debug(u);
		return;
	}
	int mx = s1[u].size() + s2[u].size() + check(u), mi = u;
	for(auto v : g[u])
	{
		if(v == fa) continue;
		dfs2(v, u);
		if(mx < s1[v].size() + s2[v].size() + check(v))
			mx = s1[v].size() + s2[v].size() + check(v), mi = v;
	}
	swap(s1[u], s1[mi]), swap(s2[u], s2[mi]), swap(ss[u], ss[mi]);
	for(auto v : g[u])
	{
		if(v == fa) continue;
		if(!s1[v].empty())
		{
			if(!s1[u].empty()) s1[u].insert(s1[u].end(), s1[v].begin(), s1[v].end()); // u rgrgr; v rgrgr
			else if(!s2[u].empty()) // u grgrg; v rgrgr
			{
				int szv = s1[v].size(), szu = s2[u].size();
				while(szv && szu)
				{
					szv--, szu--;
					pair<int, int> pu = s2[u].back(); s2[u].pop_back();
					pair<int, int> pv = s1[v].back(); s1[v].pop_back();
					pair<int, int> rtsu = merge(pu, pv);
					if(check(u)) ss[u] = merge(ss[u], rtsu);
					else ss[u] = rtsu;
				}
				if(!s1[v].empty())
				{
					s1[u].insert(s1[u].end(), s1[v].begin(), s1[v].end());
					if(check(u))
					{
						pair<int, int> pu = s1[u].back(); s1[u].pop_back();
						pair<int, int> tmp = merge(pu, ss[u]);
						ss[u] = {0, 0}, s1[u].push_back(tmp);
					}
				}
				else if(!s2[u].empty())
				{
					if(check(u))
					{
						pair<int, int> pu = s2[u].back(); s2[u].pop_back();
						pair<int, int> tmp = merge(pu, ss[u]);
						ss[u] = {0, 0}, s2[u].push_back(tmp);
					}
				}
			}
			else if(check(u)) // u rgrgrg; v rgrgr
			{
				pair<int, int> pv = s1[v].back(); s1[v].pop_back();
				pair<int, int> tmp = merge(ss[u], pv);
				ss[u] = {0, 0}, s1[u].push_back(tmp);
				s1[u].insert(s1[u].end(), s1[v].begin(), s1[v].end());
			}
		}
		else if(!s2[v].empty())
		{
			if(!s2[u].empty()) s2[u].insert(s2[u].end(), s2[v].begin(), s2[v].end()); // u grgrg; v grgrg
			else if(!s1[u].empty()) // u rgrgr; v grgrg
			{
				int szv = s2[v].size(), szu = s1[u].size();
				while(szv && szu)
				{
					szv--, szu--;
					pair<int, int> pu = s1[u].back(); s1[u].pop_back();
					pair<int, int> pv = s2[v].back(); s2[v].pop_back();
					
					pair<int, int> rtsu = merge(pu, pv);
					if(check(u)) ss[u] = merge(ss[u], rtsu);
					else ss[u] = rtsu;
				}
				if(!s2[v].empty())
				{
					s2[u].insert(s2[u].end(), s2[v].begin(), s2[v].end());
					if(check(u))
					{
						pair<int, int> pu = s2[u].back(); s2[u].pop_back();
						pair<int, int> tmp = merge(pu, ss[u]);
						ss[u] = {0, 0}, s2[u].push_back(tmp);
					}
				}
				else if(!s1[u].empty())
				{
					if(check(u))
					{
						pair<int, int> pu = s1[u].back(); s1[u].pop_back();
						pair<int, int> tmp = merge(pu, ss[u]);
						ss[u] = {0, 0}, s1[u].push_back(tmp);
					}
				}
			}
			else if(check(u)) // u rgrgrg; v grgrg
			{
				pair<int, int> pv = s2[v].back(); s2[v].pop_back();
				pair<int, int> tmp = merge(ss[u], pv);
				ss[u] = {0, 0}, s2[u].push_back(tmp);
				s2[u].insert(s2[u].end(), s2[v].begin(), s2[v].end());
			}
		}
		else if(check(v))
		{
			if(!s2[u].empty()) // u grgrg; v rgrgrg
			{
				pair<int, int> pu = s2[u].back(); s2[u].pop_back();
				pair<int, int> tmp = merge(ss[v], pu);
				s2[u].push_back(tmp);
			}
			else if(!s1[u].empty()) // u rgrgr; v rgrgrg
			{
				pair<int, int> pu = s1[u].back(); s1[u].pop_back();	
				pair<int, int> tmp = merge(ss[v], pu);
				s1[u].push_back(tmp);
			}
			else if(check(u)) ss[u] = merge(ss[u], ss[v]); // u rgrgrg; v rgrgrg
		}
	}
	
	if((!s1[u].empty()) + (!s2[u].empty()) + check(u) > 1)
		cout << "err " << u << '\n', exit(0);
//	debug(u);
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= m; i++)
		cin >> a[i], s[a[i]]++, siz[a[i]]++, ga[a[i]] = i;
	for(int i = 1; i <= m; i++)
		cin >> b[i], s[b[i]]--, siz[b[i]]++, gb[b[i]] = i;
	for(int i = 1; i < n; i++)
	{
		cin >> x >> y;
		g[x].push_back(y);
		g[y].push_back(x);	
	} 
	dfs1(1, 0);
	dfs(1, 0);
	cout << ans << '\n';
	dfs2(1, 0);
	for(int i = ss[1].first; i; i = nxt[i]) cout << (i <= m ? i : i - m) << ' ';
	return 0;
}
```
