放到 trie 上考虑。

考虑你肯定是按某种顺序遍历完 trie 上所有字符串，有一个显然结论是，如果你遍历了某个子树中的一个串，那你肯定不会在遍历完跳出这个子树。

于是设 $f_u, g_u$ 表示做完 trie 上 $u$ 子树，回到/不回到 $u$ 的最小代价，转移是自然的。

做完 DP 之后每次找最小决策随便构造一下就行了。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e6 + 5;

// f[u]: 做完 trie 上 u 子树，回到 u 的最小代价
// g[u]: 做完 trie 上 u 子树，不回到 u 的最小代价
// 答案是 g[0]?

int n, ch[N][27], tag[N], idx, f[N], g[N], dep[N], rs[N];
string s[N], res;
char fc[N];
vector<int> sons[N];

void insert(string &st)
{
	int p = 0;
	for(auto &c : st)
	{
		int o = c - 'a';
		if(!ch[p][o])
		{
			ch[p][o] = ++idx, sons[p].push_back(idx);
			fc[idx] = c;
			dep[idx] = dep[p] + 1;
		}
		p = ch[p][o];
	}
	if(tag[p]) exit(1);
	tag[p] = 1;
	return;
}

void dfs(int u)
{
	if(sons[u].empty())
	{
		if(!tag[u]) exit(2);
		f[u] = 2, g[u] = 1;
		return;
	}
	f[u] = g[u] = 0;
	for(auto v : sons[u])
	{
		dfs(v);	
		// 要么处理完 v 子树后回到 v，直接 B 回来；要么处理完 v 子树后不回到 v，从根开始直接加
		f[u] += min(f[v] + 2, g[v] + dep[u] + 1);
	}
	g[u] = 1e9;
	
	int cs = 1e9, id = 0;
	
	for(auto v : sons[u])
		if(cs > (g[v] + 1) - min(f[v] + 2, g[v] + dep[u] + 1))
			cs = (g[v] + 1) - min(f[v] + 2, g[v] + dep[u] + 1), id = v;
	
	int vv = id, cg = 0;
	for(auto v : sons[u])
	{
		if(v == vv) continue;
		cg += min(f[v] + 2, g[v] + dep[u] + 1);
	}
	cg += g[vv] + 1;
	if(g[u] > cg) rs[u] = vv, g[u] = cg;
	if(tag[u])
	{
		f[u] += 2; // 需要 ET 来锁定这个 u
		g[u] += 2;
	}
	return;
}
char stk[N];
int top;

void dfs2(int u, bool flag)
{
	if(sons[u].empty() && flag)
	{
		cout << "E";
		return;
	}
	if(tag[u]) cout << "ET";
	if(!flag)
	{
		for(auto v : sons[u])
		{
			if(f[v] + 2 <= g[v] + dep[u] + 1)
			{
				cout << fc[v];
				stk[++top] = fc[v];
				dfs2(v, 0);
				top--;
				cout << "B";
			}
			else
			{
				cout << fc[v];
				stk[++top] = fc[v];
				dfs2(v, 1);
				top--;
				for(int i = 1; i <= top; i++) cout << stk[i];
			}
		}
	}
	else
	{
		for(auto v : sons[u])
		{
			if(v != rs[u])
			{
				if(f[v] + 2 <= g[v] + dep[u] + 1)
				{
					cout << fc[v];
					stk[++top] = fc[v];
					dfs2(v, 0);
					top--;
					cout << "B";
				}
				else
				{
					cout << fc[v];
					stk[++top] = fc[v];
					dfs2(v, 1);
					top--;
					for(int i = 1; i <= top; i++) cout << stk[i];
				}
			}
		}
		cout << fc[rs[u]];
		stk[++top] = fc[rs[u]];
		dfs2(rs[u], 1);
		top--;
	}
	return;
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// freopen("night.in", "r", stdin);
	// freopen("night.out", "w", stdout);
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> s[i], insert(s[i]);
	dfs(0);
	cout << g[0] << '\n';
	dfs2(0, 1);
	return 0;
}
```
