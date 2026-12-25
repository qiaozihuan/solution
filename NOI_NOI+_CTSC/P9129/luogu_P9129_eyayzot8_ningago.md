简单容斥 $[A,B]=[1,B]/[1,A)$。

数位 DP 的关键点在于对是否抵上限的判定，以决策当前可以填哪些数。

容易发现 $Q$ 是假的，只需要对每个 $l,r$ 预处理答案即可。

如果考虑固定 $l$，向右增量 $r$，那么需要钦定堆顶与堆底的分界点，然后从中间两边填数，那么是不方便确定是否抵上限的。（可能可以做，因为我太笨了 QAQ）。

于是考虑倒着做，即固定 $r$，向左增量 $l$，那么此时需要钦定总共取的个数。每次增量即为在左侧或右侧填数。考虑这样的 dp 设计：

$dp_{l,r,0/1,0/1}$ 表示当前左指针在第 $l$ 位，右指针在第 $r$ 位，左侧是否在右侧抵上限（取 $1$）时会不合法，右侧是否抵上限。

其中“指针在第 $i$ 位”表示还未填第 $i$ 位。

不难对每个状态 $O(1)$ 转移。

最终答案状态即为 $dp_{i+1,i,p,q}(p\land q\ne true)$。

复杂度 $O(n^2 \log^2 B)$。

```cpp
#include <cstdio>
#include <cstring>
#include <cmath>
#include <ctype.h>
#include <algorithm>
#include <vector>

char ST;

#define ll long long
//#define inf 0x3f3f3f3f
#define int long long
#define inf 0x3f3f3f3f3f3f3f3f

#define debug(...) fprintf(stderr, __VA_ARGS__)
#define gline debug("now is #%d\n", __LINE__)
#define pii std::pair <int, int>
#define mkp std::make_pair
#define fi first
#define se second

int read()
{
	int x = 0, f = 1;
	char c = getchar();
	for(; !isdigit(c); c = getchar()) if(c == '-') f = -1;
	for(;  isdigit(c); c = getchar()) x = (x << 3) + (x << 1) + (c ^ 48);
	return x * f;
}

void ckmax(int &x, int y) { x = x > y ? x : y; }
void ckmin(int &x, int y) { x = x < y ? x : y; }

//#define mod 998244353
#define mod 1000000007
void plus_(int &x, int y) { x = x + y >= mod ? x + y - mod : x + y; }
void mul_(int &x, int y) { x = 1ll * x * y % mod; }
int ksm(int a, int b)
{
	int res = 1;
	for(; b; b >>= 1, mul_(a, a)) if(b & 1) mul_(res, a);
	return res;
}

#define N 310
#define M 50010

int n, m, L, R;
int a[N];
int l_[M], r_[M], ans[M];
int dp[2][22][22][2][2];
std::vector <int> vecl[N];
std::vector <int> vecr[N];
int b[N][N];
int w[20];

void solve(int B, int op)
{
	for(int i = 1; i <= 18; i++, B /= 10)
		w[i] = B % 10;
	for(int i = 1; i <= n; i++)
		for(int j = 1; j <= n; j++)
			b[i][j] = 0;
	for(int r = n; r; r--)
	{
		for(int i = 1; i <= 19; i++)
			for(int j = 0; j <= 18; j++)
				for(int p = 0; p < 2; p++)
					for(int q = 0; q < 2; q++)
						dp[0][i][j][p][q] = 0;
		int suf = 1;
		for(int i = 18; ~i; i--)
		{
			dp[0][1][i][0][suf] = 1;
			if(w[i]) suf = 0;
		}
		int now = 0;
		for(int l = r; l; l--)
		{
			now ^= 1;
			for(int i = 1; i <= 19; i++)
				for(int j = 0; j <= 18; j++)
					for(int p = 0; p < 2; p++)
						for(int q = 0; q < 2; q++)
							dp[now][i][j][p][q] = 0;
			for(int i = 1; i <= 19; i++)
			{
				for(int j = i - 1; j <= 18; j++)
				{
					for(int p = 0; p < 2; p++)
					{
						for(int q = 0; q < 2; q++)
						{
							if(!dp[now ^ 1][i][j][p][q]) continue;
							plus_(dp[now][i][j][p][q], dp[now ^ 1][i][j][p][q]);
							if(i > j)
								continue;
							int p_;
							if(a[l] < w[i])      p_ = 0;
							else if(a[l] > w[i]) p_ = 1;
							else p_ = p;
							int q_ = q & (a[l] == w[j]);
							if(!q || a[l] <= w[j])
							{
								plus_(dp[now][i][j - 1][p][q_], dp[now ^ 1][i][j][p][q]);
							}
							plus_(dp[now][i + 1][j][p_][q], dp[now ^ 1][i][j][p][q]);
						}
					}
				}
			}
			for(int i = 1; i <= 19; i++)
			{
				plus_(b[l][r], dp[now][i][i - 1][0][0]);
				plus_(b[l][r], dp[now][i][i - 1][0][1]);
				plus_(b[l][r], dp[now][i][i - 1][1][0]);
			}
		}
	}
	for(int i = 1; i <= m; i++)
		plus_(ans[i], 1ll * op * b[l_[i]][r_[i]] % mod);
}

char ED;
signed main()
{
	n = read(), L = read(), R = read();
	for(int i = 1; i <= n; i++) a[i] = read();
	m = read();
	for(int i = 1; i <= m; i++) 
		l_[i] = read(), r_[i] = read();
	solve(R, 1);
	if(L - 1)
		solve(L - 1, mod - 1); 
	for(int i = 1; i <= m; i++) printf("%lld\n", ans[i]);
	return 0;
}
```
