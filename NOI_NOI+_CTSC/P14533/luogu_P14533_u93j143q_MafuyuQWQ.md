## Problem

> 在 $M\times N$ 网格的 $(1,1)$ 处，统计 $F$ 个分形中松鼠跳跃的可见树总次数。松鼠从指定起点按规则跳跃：先向北跳给定的 $2$ 的幂次棵树，再沿两条 $\frac{P}{2}$ 对角线跳，接着形成四个 $\frac{P}{2}$ 分形，直至分形大小为 $1$。无遮挡则可见，重复跳跃同一棵可见树需多次计入。

## Solution

先把所有坐标减一，便于思考。  
首先的一个常见的东西就是，从 $(0,0)$ 向外看，横纵坐标互质的点是可以被看到的。  
这个很显然，不互质的话，存在一个顶点横纵坐标能整除当前点，且其与原点构成的矩形相似于当前点与原点构成的矩形。  
于是直接分治，同时判断每个点，因为多次可以重复计算，所以没那么多细节。  
分治的复杂度是 $O(P\log P)$，然后还要乘上判断是否互质的复杂度，算下来是要卡在 $10$ 的量级左右才行的。  
考虑预处理好 $20000$ 以内的数两两是否互质，判断的时候从 $50000$ 跳到 $20000$ 内也是比较快的。  
总复杂度为 $O(N^2+QP\log P)$。  
$N$ 为 $20000$。

## Code

```cpp
//#pragma GCC optimize("Ofast")
#include <bits/stdc++.h>
#define rep_(i, a, b) for (int i = a; i < b; i ++ )
#define rep(i, a, b) for (int i = a; i <= b; i ++ )
#define drep(i, a, b) for (int i = a; i >= b; i -- )
#define drep_(i, a, b) for (int i = a; i > b; i -- )
#define pb push_back
#define x first
#define y second
#define p pair
#define ii <int, int>
#define di <double, int>
#define si <string, int>
#define ci <char, int>
#define um unordered_map
#define pq priority_queue
#define gr greater
#define vc vector
#define re return
#define int long long
using namespace std;
mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());
typedef unsigned long long ull;
typedef double db;
const int N = 20010, M = 1000010;
const int mod1 = 1e9 + 7, mod2 = 998244353, mod = 1e9 + 7;
const long long inf = 1e18;
const int dx[] = {-1, 0, 1, 0, -1, -1, 1, 1}, dy[] = {0, 1, 0, -1, -1, 1, -1, 1};

int n, m, q;
bool gcdone[N][N];
int res;

#ifdef LOCAL
#define ofile(...) 42
#else
void ofile(string s)
{
  	freopen((s + ".in").c_str(), "r", stdin);
  	freopen((s + ".out").c_str(), "w", stdout);
}
#endif

inline int read()
{
	int s = 0, w = 1;
	char ch = getchar();
	while (ch < '0' || ch > '9')
	{
		if (ch == '-') w = -w;
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9')
	{
		s = s * 10 + ch - '0';
		ch = getchar();
	}
	return s * w;
}

bool calc(int x, int y)
{
	if (x < y) swap(x, y);
	while (y && (x >= N || y >= N))
	{
		int a = y, b = x % y;
		x = a, y = b;
	}
	if (!y) return x == 1;
	return gcdone[x][y];
}

void solve(int x, int y, int k, int dxx, int dyy)
{
	rep(i, 1, k)
	{
		x += dxx, y += dyy;
		res += calc(x, y);
	}
	if ((!dxx || !dyy) && k == 1) return;
	if (!dxx)
	{
		solve(x, y, k >> 1, -1, dyy);
		solve(x, y, k >> 1, 1, dyy);
	}
	else if (!dyy)
	{
		solve(x, y, k >> 1, dxx, -1);
		solve(x, y, k >> 1, dxx, 1);
	}
	else
	{
		solve(x, y, k, dxx, 0);
		solve(x, y, k, 0, dyy);
	} 
}

signed main()
{
//	ofile("squirrel");
  	ios_base::sync_with_stdio(false);
  	cin.tie(nullptr), cout.tie(nullptr);
	
	gcdone[1][0] = gcdone[1][1] = 1;
	rep_(i, 1, N) rep_(j, 0, i)
	{
		if (i - j > j)
			gcdone[i][j] = gcdone[i - j][j];
		else gcdone[i][j] = gcdone[j][i - j];
	}
	cin >> n >> m >> q;
	n -- , m -- ;
	while (q -- )
	{
		int a, b, k;
		cin >> a >> b >> k;
		a -- , b -- ;
		res += calc(a, b);
		solve(a, b, k, -1, 0);
	}
	
	cout << res << '\n';

	re 0;
}

```
