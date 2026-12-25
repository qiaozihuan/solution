[AC 自动机](https://www.luogu.com.cn/problem/P5357)模板。

对禁用短语建立 AC 自动机，不包含子串可以转换成曲调匹配过程中不经过被标记的点（指自己或者 fail 链上有禁用短语）。

保留两端都没被标记的边，从 $0$ 开始走 $N$ 步，共有多少种方法。矩阵快速幂优化。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int M = 1e9+7;
int n, m, tot, sum, fail[105], tr[105][26];
bool vis[105];
string s;
vector<int> e[105];
struct matrix
{
	int g[105][105];
	matrix() { memset(g, 0, sizeof g); }
	void operator*=(const matrix& x)
	{
		matrix y;
		for(int i = 0; i <= tot; i++)
			for(int j = 0; j <= tot; j++)
				for(int k = 0; k <= tot; k++)
					y.g[i][j] = (y.g[i][j] + 1ll * g[i][k] * x.g[k][j]) % M;
		memcpy(g, y.g, sizeof g);
	}
} a, ans;
void ins()
{
	int p = 0;
	for(char c : s)
	{
		int& x = tr[p][c - 'a'];
		if(!x) x = ++tot;
		p = x;
	}
	vis[p] = 1;
}
void bfs()
{
	queue<int> q;
	for(int i = 0; i < 26; i++)
		if(tr[0][i]) q.push(tr[0][i]);
	while(!q.empty())
	{
		int u = q.front();
		q.pop();
		for(int i = 0; i < 26; i++)
			if(tr[u][i]) fail[tr[u][i]] = tr[fail[u]][i], q.push(tr[u][i]);
			else tr[u][i] = tr[fail[u]][i];
	}
}
void dfs(int u) { for(int v : e[u]) vis[v] |= vis[u], dfs(v); }
int main()
{
    cin >> n >> m;
    for(int i = 1, l; i <= m; i++)
    	cin >> l >> s, ins();
    bfs();
	for(int i = 1; i <= tot; i++)
		e[fail[i]].push_back(i);
	dfs(0), ans.g[0][0] = 1;
	for(int i = 0; i <= tot; i++)
		if(!vis[i])
			for(int j = 0; j < 26; j++)
				if(!vis[tr[i][j]]) a.g[i][tr[i][j]]++;
	while(n)
	{
		if(n & 1) ans *= a;
		a *= a, n >>= 1;
	}
	for(int i = 0; i <= tot; i++)
		sum = (sum + ans.g[0][i]) % M;
	cout << sum;
    return 0;
}
```
