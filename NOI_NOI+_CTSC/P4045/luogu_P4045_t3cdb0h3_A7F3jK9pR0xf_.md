### [题目传送门](https://www.luogu.com.cn/problem/P4045)

看到子串匹配，我们可以想到 ACAM。先建立所有子串的 ACAM，建出字典图。设 ACAM 上第 $j$ 个点添加字符 $c$ 后转移到的点为 $tr_{j,c}$，ACAM 上共有 $tot$ 个点。

考虑 DP：$f_{i,j,S}$ 表示当前填到第 $i$ 位，填到 ACAM 的第 $j$ 个节点，每个子串在当前串存在 / 不存在的状压集合为 $S$ 的字符串方案数。初始化显然是 $f_{0,0,0}=1$。

考虑转移。枚举 $j\in [0,tot]$ 和 $c\in[0,25]$，然后考虑 $(i-1,j)\to (i,tr_{j,c})$ 怎么转移：可以枚举状压集合 $S$，设走到 $tr_{j,c}$ 能获取的新的子串的状压集合为 $P_{tr_{j,c}}$，则有 $f_{i-1,j,S}\to f_{i,tr_{j,c},S\cup P_{tr_{j,c}}}$ 的转移。所有的 $P$ 可以在建立 ACAM 的时候预处理。

那么合法的子串数为 $\sum_{j=0}^{tot}f_{n,j,2^m-1}$。若其小于等于 $42$，可以考虑建出 DP 转移图的反图，然后对于每个有值的 $(j,2^m-1)$，从这里开始 dfs 遍历图即可。

时间复杂度为 $O(n2^mtot|\Sigma|)$，其中 $\Sigma$ 为字符集，可以通过。

注意 DP 要用滚动数组，不然可能 MLE。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
#define pb push_back
typedef long long ll;
const int N = 26, M = 101;
int tr[M][26], fail[M], cnt[M], tot;
ll f[2][M][(1 << 10)];
il void insert(string s, int i)
{
	int root = 0;
	for(auto c : s)
	{
		if(!tr[root][c - 'a']) tr[root][c - 'a'] = ++tot;
		root = tr[root][c - 'a'];
	}
	cnt[root] |= (1 << i);
}
queue<int> q;
il void ACAM()
{
	for(int i = 0;i < 26;++i)
		if(tr[0][i]) q.push(tr[0][i]);
	while(q.size())
	{
		int u = q.front();
		q.pop();
		cnt[u] |= cnt[fail[u]];
		for(int i = 0;i < 26;++i)
		{
			if(tr[u][i]) 
			{
				fail[tr[u][i]] = tr[fail[u]][i];
				q.push(tr[u][i]);
			}
			else tr[u][i] = tr[fail[u]][i];
		}	
	}	
} 
int n, m;
struct node
{
	short i, j, S, c;
};vector<node> g[N][M][(1 << 10)];
string ss[51];
int tt;
string s;
il void dfs(int i, int j, int S)
{
	if(i == 0)
	{
		reverse(s.begin(), s.end());
		ss[++tt] = s;
		reverse(s.begin(), s.end());
		return;
	}
	for(auto v : g[i][j][S])
	{
		s.pb((char)(v.c + 'a'));
		dfs(v.i, v.j, v.S);
		s.pop_back();
	}
}
int main()
{
	cin >> n >> m;
	for(int i = 0;i < m;++i)
	{
		string s;
		cin >> s;
		insert(s, i);
	}
	ACAM();
	f[0][0][0] = 1;
	for(int i = 1;i <= n;++i)
	{
		for(int j = 0;j <= tot;++j) 
			for(int S = 0;S < (1 << m);++S)
					f[i & 1][j][S] = 0;
		for(int j = 0;j <= tot;++j)
		{
			for(int S = 0;S < (1 << m);++S)
			{
				for(int c = 0;c < 26;++c)
				{
					f[i & 1][tr[j][c]][S | cnt[tr[j][c]]] += f[(i - 1) & 1][j][S];
					if(f[(i - 1) & 1][j][S]) g[i][tr[j][c]][S | cnt[tr[j][c]]].pb((node){i - 1, j, S, c});
				}
			}
		}
	}
	ll ans = 0;
	for(int j = 0;j <= tot;++j) ans += f[n & 1][j][(1 << m) - 1];
	cout << ans << "\n";
	if(ans <= 42)
	{
		for(int j = 0;j <= tot;++j)
			if(f[n & 1][j][(1 << m) - 1])
				dfs(n, j, (1 << m) - 1);
		sort(ss + 1, ss + 1 + ans);
		for(int i = 1;i <= ans;++i) cout << ss[i] << "\n";
	}
	return 0;
}
```
