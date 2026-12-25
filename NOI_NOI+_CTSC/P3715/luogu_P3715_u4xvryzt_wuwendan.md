## 前言

upd：机友用我说的边长为 $3\times n$ 的做法通过了。。。

这题虽说要数据分治，被喷惨了，但是如果不想 TLE，还是需要一些技巧的，这题的矩阵构造就非常精妙，从原来的边长 $3\times n$ 优化到 $2\times n$。

## Problem

[P3715 [BJOI2017] 魔法咒语](https://www.luogu.com.cn/problem/P3715)

## Solution

首先不难想到用禁忌词汇构造 AC 自动机，我们不能访问末节点，以及**失配树上祖先有末节点**的节点。

不难想到 $L\times N^2$ 的转移，这里不多讲，非常套路。

发现复杂度高是因为 $L$ 实在太大了，但是发现所有 $L$ 大的点，基础词汇都很小，最长只有 $2$，即我们只需要记录 $f_{i-2},f_{i-1},f_{i}$，这里发现矩阵边长是 $3\times n$，大概是过不了的。

现在考虑构造边长为 $2\times n$ 的矩阵，我们只存 $f_i$ 和 $f_{i+1}$，将整个矩阵划分为四个角上 $n\times n$ 的矩阵。

左上角矩阵为空，左下角矩阵为单位矩阵，右上角矩阵为长度为 $2$ 的转移矩阵，右下角矩阵为长度为 $1$ 的转移矩阵。

这样我们发现，每次转移时，$f_i$ 变为了原来的 $f_{i+1}$，$f_{i+1}$ 变为了原来 $f_i$ 乘上长度为 $2$ 的转移加上原来 $f_{i+1}$ 乘上长度为 $1$ 的转移，符合我们的需要。

不得不说这个矩阵的构造真的很精妙，但是 $3\times n$ 边长的做法是不难想的。

## Code

```cpp
#include <bits/stdc++.h>
#define int unsigned long long
#define dd double
using namespace std;
template <typename T> inline void D(T &x)
{
	x = 0; bool f = 0; char ch = getchar();
	while('0' > ch || ch > '9') { if(ch == '-') f = !f; ch = getchar(); }
	while('0' <= ch && ch <= '9') { x = (x << 1) + (x << 3) + (ch ^ 48); ch = getchar(); }
	x = f ? -x : x; return;
}
template <typename T> inline void P(T x)
{
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) P(x / 10);
	putchar(x % 10 + '0'); return;
}
const int N = 110, mod = 1e9 + 7;
int n, m, len, ans;
char s[N][N], t[N];
int vis[N][30], cnt, fail[N], fa[N], lf[N];
int g[N][N][N], f[N * 2][N];
struct ACauto
{
	int num(char c) { return c - 'a' + 1; }
	void insert(string s)
	{
		int now = 0;
		for (int i = 0; i < s.size(); i ++)
		{
			int c = num(s[i]);
			if (!vis[now][c]) vis[now][c] = ++ cnt, fa[cnt] = now;
			now = vis[now][c];
		}
		lf[now] = 1;
	}
	void build()
	{
		queue<int> q;
		for (int i = 1; i <= 26; i ++)
			if (vis[0][i]) q.push(vis[0][i]);
		while (!q.empty())
		{
			int u = q.front();
			q.pop();
			for (int i = 1; i <= 26; i ++)
			{
				if (vis[u][i])
				{
					fail[vis[u][i]] = vis[fail[u]][i];
					q.push(vis[u][i]);
					lf[vis[u][i]] |= lf[vis[fail[u]][i]];
				}
				else
				{
					vis[u][i] = vis[fail[u]][i];
				}
			}
		}
	}
}I;
struct node
{
	int jz[205][205] = {};
};
node operator * (node x, node y)
{
	node res;
	for (register int i = 1; i <= 202; ++ i)
	{
		for (register int j = 1; j <= 202; ++ j)
		{
			for (register int k = 1; k <= 202; ++ k)
			{
				(res.jz[i][j] += x.jz[i][k] * y.jz[k][j]) %= mod;
			}
		}
	}
	return res;
}
node qpow(node x, int y)
{
	node res;
	for (int i = 1; i <= 202; i ++) res.jz[i][i] = 1;
	for (; y; x = x * x, y >>= 1) if (y & 1) res = res * x;
	return res;
}
void solve()
{
	cin >> n >> m >> len;
	for (int i = 1; i <= n; i ++) cin >> s[i] + 1;
	for (int i = 1; i <= m; i ++){ cin >> t + 1; I.insert(t + 1); }
	I.build();
	for (int i = 1; i <= n; i ++)
	{
		for (int u = 0; u <= cnt; u ++)
		{
			int now = u, flag = 0;
			if (lf[now]) flag = 1;
			for (int j = 1; j <= strlen(s[i] + 1); j ++)
			{
				int c = I.num(s[i][j]);
				now = vis[now][c];
				if (lf[now]) flag = 1;
			}
			if (!flag) g[u][now][strlen(s[i] + 1)] ++;
		}
	}
	if (len <= 100)
	{
		f[0][0] = 1;
		for (int i = 0; i < len; i ++)
		{
			for (int u = 0; u <= cnt; u ++)
			{
				for (int v = 0; v <= cnt; v ++)
				{
					for (int p = 1; p <= 100; p ++)
					{
						(f[i + p][v] += f[i][u] * g[u][v][p]) %= mod;
					}
				}
			}
		}
		int ans = 0;
		for (int i = 0; i <= cnt; i ++)
			if (!lf[i]) (ans += f[len][i]) %= mod;
		cout << ans << '\n';
		return;
	}
	node bs, zy, res;
	for (int i = 1; i <= cnt; i ++) zy.jz[i + 101][i] = 1;
	for (int u = 0; u <= cnt; u ++)
	{
		for (int v = 0; v <= cnt; v ++)
		{
			zy.jz[u + 1][v + 1 + 101] = g[u][v][2];
			zy.jz[u + 1 + 101][v + 1 + 101] = g[u][v][1];
		}
	}
	bs.jz[1][102] = 1;
	res = bs * qpow(zy, len);
	for (int i = 102; i <= 102 + cnt; i ++)
	{
		ans += res.jz[1][i];
		ans %= mod;
	}
	cout << ans << '\n';
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	//freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	int T; T = 1;
	while (T --) solve();
	return 0;
}
```
