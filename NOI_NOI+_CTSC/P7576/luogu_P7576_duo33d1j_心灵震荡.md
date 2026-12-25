大部分题解第一句话都是注意到操作次数是 $\sum_i \max(0, c_i - c_{i+1})$，但是笔者太菜了不会这个，所以我们需要一个更适合不带脑子的宝宝的做法。

首先，区间 $[i, j]$ 整体 $+1$ 可以转化成在前缀和数组上选两个位置 $i \le j$，并将 $s_i$ 增加 $1$，将 $s_{j+1}$ 减少 $1$。以下我们把它们称为“+”和“-”。

考虑一个 naive 的想法，$f_{i, j, k}$ 表示考虑到位置 $i$，当前放了 $j$ 个“+”和 $k$ 个“-”的权值和，转移的时候枚举这个位置放的“+”“-”数量。想法很自然，但是写出来之后我们会发现答案不对。原因是，这样刻画会丢失一些信息，导致我们可能放了不同数量的“+”“-”，但是得到了相同的序列。这样的答案会被重复统计。

这种情况只可能是，在某个位置 $i-1$ 放置了“-”，又在 $i$ 位置放置了“+”。于是我们给状态额外加一维，记录当前位有没有放“-”即可。转移如下：

$$
\begin{aligned}
&f_{i, j+s, k+l, [s > 0]} \gets f_{i - 1, j, k, 0} \cdot (a_i + j + l - k), \\
&f_{i, j+s, k+l, [s > 0]} \gets [l = 0] f_{i - 1, j, k, 1} \cdot (a_i + j + l - k).
\end{aligned}
$$

可以做到 $O(qn\cdot t^2)$，其中 $t$ 为状态数，等于 $20$。

由于状态数很少，不难想到线段树维护矩阵优化 DP。我们发现 $(0, 0, 1), (1, 0, 1), (2, 0, 1), (3, 0, 1)$ 的值无论何时都是 $0$，没有用，于是状态数被缩减到了 $16$。

直接塞进线段树，时间复杂度 $O((n+q \log n) \cdot t^3)$，精细实现可以在 C++98 下通过。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 5, mod = 10007;

int n, q, t, l, r, a[N], f[N][4][4][2], inv[N], sr[N];

inline int ksm(int x, int y)
{
	int res = 1;
	while(y)
	{
		if(y & 1) res = res * x % mod;
		y >>= 1, x = x * x % mod;
	}
	return res;
}

inline void cadd(int &x, int y)
{
	x = (x + y) % mod;
}

int ids[4][4][2];

struct matrix
{
	int a[16][16];
	
	void init()
	{
		memset(a, 0, sizeof a);
		return;
	}
	
	matrix operator * (const matrix &mt) const
	{
		matrix res; res.init();
		for(int i = 0; i < 16; i++)
		for(int j = 0; j < 16; j++)
		{
			res.a[i][j] += a[i][0] * mt.a[0][j];
			res.a[i][j] += a[i][1] * mt.a[1][j];
			res.a[i][j] += a[i][2] * mt.a[2][j];
			res.a[i][j] += a[i][3] * mt.a[3][j];
			res.a[i][j] += a[i][4] * mt.a[4][j];
			res.a[i][j] += a[i][5] * mt.a[5][j];
			res.a[i][j] += a[i][6] * mt.a[6][j];
			res.a[i][j] += a[i][7] * mt.a[7][j];
			res.a[i][j] += a[i][8] * mt.a[8][j];
			res.a[i][j] += a[i][9] * mt.a[9][j];
			res.a[i][j] += a[i][10] * mt.a[10][j];
			res.a[i][j] += a[i][11] * mt.a[11][j];
			res.a[i][j] += a[i][12] * mt.a[12][j];
			res.a[i][j] += a[i][13] * mt.a[13][j];
			res.a[i][j] += a[i][14] * mt.a[14][j];
			res.a[i][j] += a[i][15] * mt.a[15][j];	
		}
		for(int i = 0; i < 16; i++)
		for(int j = 0; j < 16; j++)
			res.a[i][j] %= mod;
		return res;
	}
} trs[N];

matrix res, bs;

matrix ms[N << 2];
int L[N << 2], R[N << 2];

void build(int l, int r, int x)
{
	L[x] = l, R[x] = r;
	if(l == r) return (void) (ms[x] = trs[l]);
	int mid = (l + r) >> 1;
	build(l, mid, x << 1);
	build(mid + 1, r, x << 1 | 1);
	ms[x] = ms[x << 1] * ms[x << 1 | 1];
	return;
}

void query(int l, int r, int x)
{
	if(l <= L[x] && R[x] <= r)
		return (void) ((L[x] == l ? res = ms[x] : res = res * ms[x]));
	int mid = (L[x] + R[x]) >> 1;
	if(l <= mid) query(l, r, x << 1);
	if(mid < r) query(l, r, x << 1 | 1);
	return;
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	memset(ids, -1, sizeof ids);
	ids[0][0][0] = 1, ids[1][0][0] = 2, ids[1][1][0] = 3, ids[2][0][0] = 4, ids[2][1][0] = 5;
	ids[1][1][1] = 6, ids[2][1][1] = 7, ids[2][2][0] = 8, ids[2][2][1] = 0;
	
	ids[3][0][0] = 10, ids[3][1][0] = 11, ids[3][2][0] = 12, ids[3][3][0] = 13;
	ids[3][1][1] = 14, ids[3][2][1] = 15, ids[3][3][1] = 9;

	bs.init(); 
	
	cin >> n >> q >> t;
	sr[0] = 1;
	for(int i = 1; i <= n; i++)
		cin >> a[i], inv[i] = ksm(a[i], mod - 2), sr[i] = sr[i - 1] * a[i] % mod;
	for(int i = 1; i <= n; i++)
	{
		trs[i].init();
		for(int j = 0; j <= t; j++)
		for(int k = 0; k <= j; k++)
		{
			for(int l = 0; l + j <= t; l++)
			for(int s = 0; s + k <= l + j; s++)
			{
				if(ids[j][k][0] == -1 || ids[j + l][k + s][s > 0] == -1);
				else cadd(trs[i].a[ids[j][k][0]][ids[j + l][k + s][s > 0]], inv[i] * (a[i] + j + l - k) % mod);
				
				if(ids[j][k][1] == -1 || ids[j + l][k + s][s > 0] == -1);
				else if(l == 0) cadd(trs[i].a[ids[j][k][1]][ids[j + l][k + s][s > 0]], inv[i] * (a[i] + j + l - k) % mod);
			}
		}
	}
	build(1, n, 1);
	for(int i = 1; i <= q; i++)
	{
		cin >> l >> r;
		res.init(); query(l, r, 1);
		bs.a[0][ids[0][0][0]] = sr[r] * ksm(sr[l - 1], mod - 2) % mod;
		res = bs * res;
		int ans = 0;
		for(int j = 0; j <= t; j++)
			cadd(ans, res.a[0][ids[j][j][0]] + (j > 0) * res.a[0][ids[j][j][1]]);
		cout << ans << '\n';
	}	
	return 0;
}
```
