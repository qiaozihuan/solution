通过阅读特殊性质，考虑如何在不移动点的情况下确定一个偶数个 $1$ 的排布方式对应的最小 $r$ 值。

不难发现，一个节点与父亲的连边对 $r$ 产生贡献，当且仅当该节点为根的子树内有奇数个 $1$。该结论读者自证不难。

因此，我们只需要使用某种手段知道一个子树内部 $1$ 的数量的奇偶性，即可得知其与父亲的连边对答案的贡献。

对于奇数个 $1$ 的情况，只需要任意消除一个 $1$ 即可。

移动一个 $1$ 等价于删去一个原本存在的 $1$ 并加入一个原本不存在的 $1$。因此，偶数情况下的修改可被改写为上述格式，奇数情况下的修改可被改写为删去两个 $1$ 并加上一个 $1$。

由此，设 $d_{x,0/1/2,0/1}$ 表示在子树 $x$ 内部删去 $0/1/2$ 个 $1$ 并加入 $0/1$ 个 $1$ 的最小答案。转移方式类似于背包问题。

若使得根为 $1$，则对于偶数情况，答案为 $\min(d_{1,0,0},d_{1,1,1})$；对于奇数情况，答案为 $\min(d_{1,1,0},d_{1,2,1})$。

时间复杂度 $O(n)$，但常数极大。

```c++
#include <cstring>
#include <iostream>
#include <utility>
#include <vector>
using namespace std;
const int N = 1e6 + 10;
int n, c[N], sz[N], f[N];
using ll = long long;
ll dp[N][3][2], v[N];
using pii = pair<int, int>;
vector<pii> road[N];
const ll linf = 1e18;
void dfs1(int x)
{
	for (int i = 0; i < 3; i++)
		for (int j = 0; j < 2; j++)
			dp[x][i][j] = linf;
	dp[x][0][0] = 0;
	sz[x] = c[x];
	for (auto &[i, tv] : road[x])
	{
		if (i == f[x])
			continue;
		f[i] = x, v[i] = tv;
		dfs1(i);
		sz[x] += sz[i];
	}
}
void dfs2(int x)
{
	for (auto &[i, v] : road[x])
	{
		if (i == f[x])
			continue;
		dfs2(i);
		for (int rg1 = 2; ~rg1; rg1--)
		{
			for (int rg2 = 1; ~rg2; rg2--)
			{
				dp[x][rg1][rg2] += dp[i][0][0];
				if (dp[x][rg1][rg2] > linf)
					dp[x][rg1][rg2] = linf;
				for (int rg3 = rg1; ~rg3; rg3--)
				{
					for (int rg4 = rg2; ~rg4; rg4--)
					{
						dp[x][rg1][rg2] = min(dp[x][rg1][rg2], dp[x][rg1 - rg3][rg2 - rg4] + dp[i][rg3][rg4]);
					}
				}
			}
		}
	}
	for (int i = 2; ~i; i--)
	{
		for (int j = 1; ~j; j--)
		{
			if ((sz[x] ^ (i + j)) & 1)
				dp[x][i][j] += v[x];
			if (i and c[x])
				dp[x][i][j] = min(dp[x][i][j], dp[x][i - 1][j] + v[x] * ((sz[x] ^ (i + j)) & 1));
			if (j and !c[x])
				dp[x][i][j] = min(dp[x][i][j], dp[x][i][j - 1] + v[x] * ((sz[x] ^ (i + j)) & 1));
		}
	}
}
int main()
{
	freopen("match.in", "r", stdin);
	freopen("match.out", "w", stdout);
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(0);
	cin >> n;
	for (int i = 1; i <= n; i++)
		cin >> c[i];
	for (int i = 1, x, y, z; i < n; i++)
	{
		cin >> x >> y >> z;
		road[x].emplace_back(y, z);
		road[y].emplace_back(x, z);
	}
	dfs1(1);
	dfs2(1);
	if (sz[1] & 1 ^ 1)
		cout << min(dp[1][0][0], dp[1][1][1]) << '\n';
	else
		cout << min(dp[1][1][0], dp[1][2][1]) << '\n';
}
```
