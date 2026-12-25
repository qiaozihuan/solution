转化。把每个 $2$ 操作转化为在序列末尾放一个 `(`，$3$ 操作转化为在序列末尾放一个 `)`，那么 $1$ 操作就是在序列末尾放 `()`。注意这三个操作都会在不合法的时候自动被跳过，即在序列末尾放括号需要一直满足**左括号数量不超过 $n$，且左括号数量不少于右括号数量**。

拆贡献，考虑对每个元素 $a_k$ 计算有多少合法操作序列使 $a_k$ 贡献到答案。考虑一个 $a_k$ 被贡献到答案当且仅当括号序列中的第 $k$ 个左括号被一个右括号匹配了（我们认为每个右括号都会匹配到它左侧第一个能匹配的左括号上）。

有两种可能：

- 第 $k$ 个左括号被某一个 $1$ 操作放进去；
- 第 $k$ 个左括号被某一个 $2$ 操作放进去，又在后面的 $3$ 操作被匹配了。

对于第一种情况，记 $f_{i, x, y}$ 表示前 $i$ 个操作有 $x$ 个放成功的 `(`，$y$ 个放成功的 `y`，直接转移是 $O(n^2m)$。

对一个 $a_k$ 而言，枚举它对应的 $1$ 操作在操作序列中的位置 $i$，那么 $1 \sim (i-1)$ 需要有 $(k-1)$ 个左括号，有 $f_{i-1, k-1, 0\sim (k-1)}$ 种方案。而后面的位置没有限制，随意即可，也就是后面所有操作的选择种数乘起来。

对于第二种情况，枚举 $i, j$ 表示第 $k$ 个左括号被第 $i$ 个 $2$ 操作放进去，被第 $j$ 个 $3$ 操作匹配。那么对 $[i+1, j-1]$ 的限制相当于：

- 至多能放 $(n-k)$ 个左括号；
- 左括号数量不少于右括号数量。
- **永远不能在两种括号数量相同的时候进行 $3$ 操作**（这样会匹配到 $i$）。

于是设 $g_{l, r, x, y}$ 表示符合上面的三个限制的，区间 $[l, r]$ 内有 $x$ 个放成功的左括号，$y$ 个放成功的右括号的方案数。每次需要枚举 $k$ 并处理这些东西，复杂度 $O(n^3m^2)$。

对一个 $a_k$ 而言，考虑 $[1, i-1]$ 中的限制依然是 $f_{i-1, k-1, 0\sim (k-1)}$，$[i+1, j-1]$ 中的限制下的方案数是 $\sum_x g_{i+1,j-1,x,x}$，而 $j$ 后面没有限制，仍然是随意即可。

这样直接做时间复杂度是五次方的，肯定过不去。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 45, mod = 998244353;

int n, m, a[N * 2], b[N * 2], ans, f[N * 2][N][N], g[N * 2][N * 2][N][N], suf[N * 2];
bool op[N * 2][4];

inline void cadd(int &x, int y)
{
	x = (x + y) % mod;
}

void solve()
{
	ans = 0;
	cin >> n >> m;
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i <= m; i++)
	{
		cin >> b[i];
		op[i][1] = (b[i] == 1 || b[i] == 3 || b[i] == 5 || b[i] == 7);
		op[i][2] = (b[i] == 2 || b[i] == 3 || b[i] == 6 || b[i] == 7);
		op[i][3] = (b[i] == 4 || b[i] == 5 || b[i] == 6 || b[i] == 7);
	}
	suf[m + 1] = 1;
	for(int i = m; i >= 1; i--)
		suf[i] = suf[i + 1] * __builtin_popcountll(b[i]) % mod;
	memset(f, 0, sizeof f);
	memset(g, 0, sizeof g);
	f[0][0][0] = 1;
	for(int i = 0; i < m; i++)
	for(int x = 0; x <= i && x <= n; x++)
	for(int y = 0; y <= x; y++)
	{
		if(!f[i][x][y]) continue;
		if(op[i + 1][1])
		{
			if(x + 1 <= n) cadd(f[i + 1][x + 1][y + 1], f[i][x][y]);
			else cadd(f[i + 1][x][y], f[i][x][y]);
		}
		if(op[i + 1][2])
		{
			if(x + 1 <= n) cadd(f[i + 1][x + 1][y], f[i][x][y]);
			else cadd(f[i + 1][x][y], f[i][x][y]);
		}
		if(op[i + 1][3])
		{
			if(x >= (y + 1)) cadd(f[i + 1][x][y + 1], f[i][x][y]);
			else cadd(f[i + 1][x][y], f[i][x][y]);
		} 
	}

	int ans1 = 0, ans2 = 0;
	for(int i = 1; i <= m; i++)
	{
		if(op[i][1]) 
		{	
			for(int k = 1; k <= n; k++)
			{
				int cr = 0;
				for(int j = 0; j <= k - 1; j++)
					cadd(cr, f[i - 1][k - 1][j]);
				cadd(ans1, a[k] * cr % mod * suf[i + 1] % mod);
				cadd(ans, a[k] * cr % mod * suf[i + 1] % mod);
			}
		}
		if(op[i][2])
		{
			for(int k = 1; k <= n; k++)
			{
				int cr = 0;
				for(int j = 0; j <= k - 1; j++)
					cadd(cr, f[i - 1][k - 1][j]);
				
				memset(g[i + 1], 0, sizeof g[i + 1]);
				g[i + 1][i][0][0] = 1;
				for(int j = i; j < m; j++)
				for(int x = 0; x <= j - i && x <= n - k; x++)
				for(int y = 0; y <= x; y++)
				{
					if(!g[i + 1][j][x][y]) continue;
					if(op[j + 1][1])
					{
						if(x + 1 <= n - k) cadd(g[i + 1][j + 1][x + 1][y + 1], g[i + 1][j][x][y]);
						else cadd(g[i + 1][j + 1][x][y], g[i + 1][j][x][y]);
					}
					if(op[j + 1][2])
					{
						if(x + 1 <= n - k) cadd(g[i + 1][j + 1][x + 1][y], g[i + 1][j][x][y]);
						else cadd(g[i + 1][j + 1][x][y], g[i + 1][j][x][y]);
					}
					if(op[j + 1][3])
					{
						if(x >= (y + 1)) cadd(g[i + 1][j + 1][x][y + 1], g[i + 1][j][x][y]);
					} 
				}				
				
				for(int j = i + 1; j <= m; j++)
				{
					if(op[j][3])
					{
						int cs = 0;
						for(int x = 0; x <= n - k; x++)
							cadd(cs, g[i + 1][j - 1][x][x]);
						cadd(ans2, a[k] * cr % mod * cs % mod * suf[j + 1] % mod);
						cadd(ans, a[k] * cr % mod * cs % mod * suf[j + 1] % mod);
					}
				}
			}
		}
	}	
	cout << ans << '\n';
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t, c; cin >> t >> c;
	while(t--) solve();
	return 0;
}
```

这个区间 DP 状物还是太劣了。

考虑把所有贡献放到一个大 DP 里统计。设 $g_{i, x, y, 0/1}$ 表示考虑了前 $i$ 个操作，放了 $x$ 个左括号，$y$ 个右括号，是否已经钦定过放了哪个左括号的贡献和。

有一个观察是，我们在钦定一个左括号之前只关心放了多少个左括号和右括号；而在钦定之后又只关心总的左括号数量，以及 $i$ 后面放的右括号会不会超过左括号。

当我们钦定一个位置是那个被统计的左括号时，就强制把 $y$ 变为 $x$，然后把 $x$ 增加 $1$。这样一来，下一个 $x=y$ 的地方就是匹配它的那个右括号，只需要不给 $g_{i, x, x, 1}$ 转移，并且在这样的地方统计贡献即可。

```cpp
g[0][0][0][0] = 1;
for(int i = 1; i <= m; i++)
{
	if(op[i][2])
	{
		// 1. 钦定这个位置是匹配的左括号
		for(int x = 0; x < n; x++)
		for(int y = 0; y <= x; y++)
		{
			// 这里是第 (x+1) 个左括号，即 k = x+1
			cadd(g[i][x + 1][x][1], g[i - 1][x][y][0] * a[x + 1] % mod);
		}
		
		// 2. 没有钦定
		for(int x = 0; x <= n; x++)
		for(int y = 0; y <= x; y++)
		for(int o = 0; o <= 1; o++)
		{
			if(x + 1 <= n) cadd(g[i][x + 1][y][o], g[i - 1][x][y][o]);
			else cadd(g[i][x][y][o], g[i - 1][x][y][o]);
		}
	}
	if(op[i][1])
	{
		for(int x = 0; x <= n; x++)
		for(int y = 0; y <= x; y++)
		for(int o = 0; o <= 1; o++)
		{
			if(x + 1 <= n) cadd(g[i][x + 1][y + 1][o], g[i - 1][x][y][o]);
			else cadd(g[i][x][y][o], g[i - 1][x][y][o]);
		}
	}
	if(op[i][3])
	{
		for(int x = 0; x <= n; x++)
		for(int o = 0; o <= 1; o++)
		for(int y = 0; y <= (o == 1 ? x - 1 : x); y++)
		{
			if(x == y + 1 && o == 1)
			{
				// 如果之前钦定过一个左括号，这里是右括号，且放完之后 x = y 了，那就统计答案
				cadd(ans, g[i - 1][x][y][o] * suf[i + 1] % mod);
			}
			else
			{
				if(x >= (y + 1)) cadd(g[i][x][y + 1][o], g[i - 1][x][y][o]);
				else cadd(g[i][x][y][o], g[i - 1][x][y][o]);
			}
		}
	}
}
```
