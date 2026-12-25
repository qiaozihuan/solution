### 解题思路
考虑直接按照询问的关系建树，然后把所有字符串插进 AC 自动机。走过一条边如果是询问，就把这个串在 AC 自动机上转移，算一下标记数之和。否则就把这个字符串对应的状态在 fail 树上子树加 1，回溯的时候子树减 1 即可。

### 具体实现
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 5;
int T = 1, n, op, hoc, son[N][26], fail[N], num, idx, dfn[N], siz[N], ans[N], ed[N], c1, c2, c[N];
string s;
vector <int> e[N];
#define pb push_back
struct node{int v, id, op;string s;};
vector <node> ee[N];
void add (int x, int d)
{
	while (x <= idx)
		c[x] += d,
		x += (x & -x);
}
int sum (int x)
{
	int s = 0;
	while (x)
		s += c[x],
		x -= (x & -x);
	return s;
}
void Insert (string s, int i)
{
	int p = 0;
	for (char c : s)
	{
		int &v = son[p][c - 'a'];
		if (! v)
			v = ++ num;
		p = v;
	}
	ed[i] = p;
}
void build ()
{
	queue <int> q;
	for (int i = 0; i < 26; ++ i)
		if (son[0][i])
			e[0].pb (son[0][i]),
			q.push (son[0][i]);
	while (q.size ())
	{
		int u = q.front ();
		q.pop ();
		for (int i = 0; i < 26; ++ i)
		{
			int &v = son[u][i];
			if (v)
				fail[v] = son[fail[u]][i],
				e[fail[v]].pb (v),
				q.push (v);
			else
				v = son[fail[u]][i];
		}
	}
}
void dfs (int u)
{
	dfn[u] = ++ idx;
	siz[u] = 1;
	for (int v : e[u])
		dfs (v),
		siz[u] += siz[v];
}
void calc (int u)
{
	for (node p : ee[u])
	{
		int v = p.v;
		if (p.op == 1)
		{
			add (dfn[ed[p.id]], 1);
			add (dfn[ed[p.id]] + siz[ed[p.id]], -1);
			calc (v);
			add (dfn[ed[p.id]], -1);
			add (dfn[ed[p.id]] + siz[ed[p.id]], 1);
		}
		else
		{
			int k = 0;
			for (char c : p.s)
				k = son[k][c - 'a'],
				ans[p.id] += sum (dfn[k]);
			calc (v);
		}
	}
}
void solve ()
{
	cin >> n;
	for (int i = 1; i <= n; ++ i)
	{
		cin >> op >> hoc >> s;
		if (op == 1)
			Insert (s, ++ c1),
			ee[hoc].pb ({i, c1, 1, s});
		else
			ee[hoc].pb ({i, ++ c2, 2, s});
	}
	build ();
	dfs (0);
	calc (0);
	for (int i = 1; i <= c2; ++ i)
		cout << ans[i] << '\n';
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0);
	while (T --)
		solve ();
	return 0;
}
```
