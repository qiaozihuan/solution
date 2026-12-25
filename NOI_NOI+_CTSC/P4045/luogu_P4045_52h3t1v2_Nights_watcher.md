先进行动态规划。考虑 $dp_{i,j,k}$ 表示密码长度为 $i$ 出现过密码的状态为 $j$ 在自动机上节点为 $k$ 的情况密码的个数。转移就非常简单，从 $dp_{i-1,j,k}$ 转移到 $dp_{i,j|state_{nxt_{k,l}},nxt_{k,l}}$。记自动机上有 $tot$ 个节点，最终答案即为 $\sum_{i=0}^{tot}dp_{L,2^n-1,i}$。此时，我们可以得到一半的分数。

如果答案小于等于四十二，则需要进行方案输出。

先进行记忆化搜索，搜索出来每一个状态是否可以到达，用一个数组记录下来。

接下来再进行普通搜索，搜出所有方案即可。

代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 10007;
int n , m;
char c[30];
struct point
{
	int nxt[26] = {} , sp = 0 , state = 0;
}a;
vector <point> tr;
vector <long long> dp[30][1 << 10];
bool f[30][110][1 << 10] , vis[30][110][1 << 10];
string s[15];
void add (int i , const string & s)
{
	int now = 0;
	for (int i = 0;i < s.size ();i ++)
	{
		int x = s[i] - 'a';
		if (! tr[now].nxt[x])
		{
			tr.push_back (a);
			tr[now].nxt[x] = tr.size () - 1;
		}
		now = tr[now].nxt[x];
	}
	tr[now].state |= (1 << (i - 1));
}
queue <int> que;
void fail ()
{
	for (int i = 0;i < 26;i ++)
		if (tr[0].nxt[i]) que.push (tr[0].nxt[i]);
	while (! que.empty ())
	{
		int x = que.front ();
		que.pop ();
		for (int i = 0;i < 26;i ++)
			if (tr[x].nxt[i])
			{
				tr[tr[x].nxt[i]].sp = tr[tr[x].sp].nxt[i];
				tr[tr[x].nxt[i]].state |= tr[tr[tr[x].nxt[i]].sp].state;
				que.push (tr[x].nxt[i]);
			}
			else tr[x].nxt[i] = tr[tr[x].sp].nxt[i];
	}
}
void D ()
{
	dp[0][0][0] = 1;
	for (int i = 1;i <= m;i ++)
	{
		for (int j = 0;j < (1 << n);j ++)
			for (int k = 0;k < tr.size ();k ++) dp[i][j][k] = 0;
		for (int k = 0;k < tr.size ();k ++)
			for (int j = 0;j < (1 << n);j ++)
				for (int l = 0;l < 26;l ++)
					dp[i][j | tr[tr[k].nxt[l]].state][tr[k].nxt[l]] += dp[i - 1][j][k];
	}
}
bool sfd (int i , int j , int k)
{
	if (vis[i][j][k]) return f[i][j][k];
	vis[i][j][k] = 1;
	if (i == m)
	{
		if (k == (1 << n) - 1) f[i][j][k] = 1;
		return f[i][j][k];
	}
	for (int l = 0;l < 26;l ++) f[i][j][k] |= sfd (i + 1 , tr[j].nxt[l] , k | tr[tr[j].nxt[l]].state);
	return f[i][j][k];
}
void dfs (int i , int j , int k)
{
	if (i == m)
	{
		for (int l = 1;l <= i;l ++) cout << c[l];
		cout << "\n";
		return ;
	}
	for (int l = 0;l < 26;l ++)
		if (f[i + 1][tr[j].nxt[l]][(k | tr[tr[j].nxt[l]].state)])
		{
			c[i + 1] = l + 'a';
			dfs (i + 1 , tr[j].nxt[l] , (k | tr[tr[j].nxt[l]].state));
		}
}
signed main ()
{
	tr.push_back (a);
	cin >> m >> n;
	for (int i = 1;i <= n;i ++)
	{
		cin >> s[i];
		add (i , s[i]);
	}
	fail ();
	for (int j = 0;j <= m;j ++)
	for (int i = 0;i < (1 << n);i ++) dp[j][i].resize (tr.size ()) , dp[j][i].resize (tr.size ());
	D ();
	long long he = 0;
	for (int i = 0;i < tr.size ();i ++) he += dp[m][(1 << n) - 1][i];
	cout << he << "\n";
	if (he <= 42)
	{
		sfd (0 , 0 , 0);
		dfs (0 , 0 , 0);
	}
	return 0;
}
```
