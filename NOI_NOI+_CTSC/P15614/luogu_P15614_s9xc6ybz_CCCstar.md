题意：给定 $n$ 个点，每个点有点权 $a_i$ 和参数 $t_i$，第 $i$ 个点可以到达编号为 $i + 1, i + 2, \cdots, i + t_i$ 的点，到达城市 $i$ 时获得 $a_i$ 的收益，从 $i$ 到 $j$ 会消耗 $D \times \lfloor \frac{j - i }{K} \rfloor$ 的收益，求从 $1$ 出发能获得的最大收益。$n,K,D \le 10^5, |a_i| \le 10^5$。

先将 $\lfloor \frac{j - i }{K} \rfloor$  拆成 $\lfloor \frac{j}{K} \rfloor - \lfloor \frac{i}{K} \rfloor - [j \bmod K < i\bmod K]$。$O(n^2)$ 的暴力 dp 是显然的，即 $dp_i \gets \max_{j = i + 1}^{i + t_i} dp_j - \lfloor \frac{j}{K} \rfloor D + \lfloor \frac{i}{K} \rfloor D+ [j \bmod K < i\bmod K]D$考虑优化。令 $g_i \gets f_i -  \lfloor \frac{i}{K} \rfloor D$，转移式简化为 $dp_i \gets \max_{j = i + 1}^{i + t_i} g_j + \lfloor \frac{i}{K} \rfloor D + [j \bmod K < i\bmod K] D$，下文默认采用 0 下标。将 $n$ 个点分为若干个大小为 $K$ 的块。每次转移只能来自本块的后缀、若干整块和末尾散块的前缀。本块后缀的转移显然不需要 $+D$，直接维护块内的 $g_i$ 的单调栈即可转移，每次二分栈找满足 $j < i + t_i$ 的最大的 $g_j$。对于整块的转移，对 $i \in [0,k - 1]$ 维护两个单调栈 $prx_i, suf_i$，$prx_i$ 存所有已经遍历过的整块 $B$ 的 $\max_{j < i} g_{B,j}$，$suf_i$ 存所有已经遍历过的整块 $B$ 的 $\max_{j \ge i} g_{B,j}$。同样在这两个单调栈内二分即可。对于散块前缀的转移，将每个 $i$ 的查询挂在 $i + t_i$ 上。当求完 $i+t_i$ 所属的块后，对这个块的 $g$ 建立 ST 表，逐个访问每个节点并对挂在该点上的查询分类讨论查区间最值即可，即对 $i$ 上的 $j$ 节点的查询，设 $i$ 所属的块的左端点为 $L$，$dp_j \gets  \max((\max_{k = L}^{\min(i, L + j \bmod k - 1)} g_k) + D,  \max_{k = L + j \bmod k}^i g_k)$，复杂度 $O(n \log n)$。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef __int128 i128;
typedef complex<double> cplx;
typedef unordered_map < int, int > umpii;
typedef unordered_map < ll, ll > umpll;
typedef pair < int, int > pii;
typedef pair < ll, ll > pll;
typedef priority_queue < int, vector< int >, greater< int > > pqi;
typedef priority_queue < ll, vector< ll >, greater< ll > > pql;
#define mpr make_pair
#define FT first
#define SD second
#define isd isdigit
#define pb push_back
#define gcd __gcd
#define vc vector
#define lowbit(p) (p & (-p))
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define unmp unordered_map
#define int long long
const int inf = 0x3f3f3f3f;
const double eps = 1e-6;
const double pi = acos(-1);
void cpy(int *a, int *b, int n) {
    memcpy(a,b,sizeof(int)*(n));
}
void clr(int *a, int n) {
    memset(a,0,sizeof(int)*(n));
}
inline ll read(){
    char ch=getchar();
    ll x=0,f=1;
    while(ch>'9'||ch<'0'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
inline void print(ll num){
    if(num<0){putchar('-');num*=-1;}
    if(num>9) print(num/10);
    putchar(num%10+'0');
}
const int N = 1e5 + 5;
int n, k, b[N], l[N], r[N], tot, bl[N];
ll f[N], d, a[N], g[N], ans;
vc < int > R[N];
vc < int > stk1[N], stk2[N];
int st[N], top;
vc < ll > prx[N], suf[N]; //prx[i][j]第i个块，余数j 
int stmx[18][N];
void init(int l, int r) {
	int m = __lg(r - l + 1);
	for (int i = l; i <= r; i++)
		stmx[0][i] = g[i];
	for (int i = 1; i <= m; i++) 
		for (int j = l; j + (1 << i) - 1 <= r; j++)
			stmx[i][j] = max(stmx[i - 1][j], stmx[i - 1][j + (1 << (i - 1))]);
}
ll qry(int x, int y) {
	if (x > y)
		return -4e18;
	int m = __lg(y - x + 1);
	return max(stmx[m][x], stmx[m][y - (1 << m) + 1]);
}
signed main()
{
//    ios::sync_with_stdio(false);
//    cin.tie(0);
//    cout.tie(0);
	//freopen("ex_travel1.in", "r", stdin);
	n = read(), k = read(), d = read();
	for (int i = 0; i < n; i++)
		a[i] = read();
	tot = (n + k - 1) / k;
	for (int i = 1; i <= tot; i++) {
		l[i] = (i - 1) * k;
		r[i] = min(n - 1, i * k - 1);
		prx[i].resize(k, -4e18);
		suf[i].resize(k, -4e18);
		for (int j = l[i]; j <= r[i]; j++)
			bl[j] = i;
	}
	for (int i = 0; i < n - 1; i++) {
		b[i] = read();
		if (bl[i + b[i]] != bl[i])
			R[i + b[i]].pb(i);
	}
	for (int i = n - 1; i >= 0; i--)
		f[i] = -4e18;
	f[n - 1] = a[n - 1], g[n - 1] = f[n - 1] - (n - 1) / k * d;
	st[++top] = n - 1;
	suf[bl[n - 1]][(n - 1) % k] = g[n - 1];
	if (bl[n - 2] != bl[n - 1]) {
		ll mx = -4e18;
		top = 0;
		init(l[bl[n  - 1]], r[bl[n  - 1]]);
		for (int j = l[bl[n  - 1]]; j <= r[bl[n  - 1]]; j++) {
			prx[bl[j]][j % k] = mx;
			while (!stk1[j % k].empty() && prx[stk1[j % k].back()][j % k] <= prx[bl[j]][j % k])
				stk1[j % k].pop_back(); 
			stk1[j % k].pb(bl[j]);
			for (auto x : R[j])
				f[x] = max(f[x], a[x] + x / k * d + max(qry(l[bl[j]], min(l[bl[j]] + x % k - 1, j)) + d, (l[bl[j]] + x % k <= j ? qry(l[bl[j]] + x % k, j) : (ll)-4e18)));
			mx = max(mx, g[j]);
		}
	}
	for (int i = n - 2; i >= 0; i--) {
		int lx = 1, rx = top, mid, res = -1;
		while (lx <= rx) {
			mid = (lx + rx) >> 1;
			if (st[mid] <= i + b[i]) {
				res = st[mid];
				rx = mid - 1;
			} 
			else
				lx = mid + 1;
		}
		if (res != -1)
			f[i] = max(g[res] + a[i] + i / k * d, f[i]);
		if (bl[i] < tot && i + b[i] > r[bl[i] + 1]){
			if (top >= 1)
				f[i] = max(f[i], g[st[1]] + a[i]);
			if (!stk1[i % k].empty()) {
				int lx = 0, rx = stk1[i % k].size() - 1, mid, res = -1;
				int L = bl[i + b[i]] - 1;
				while (lx <= rx) {
					mid = (lx + rx) >> 1;
					if (stk1[i % k][mid] <= L) {
						res = stk1[i % k][mid];
						rx = mid - 1;
					}
					else
						lx = mid + 1;
				} 
				if (res != -1)
					f[i] = max(f[i], prx[res][i % k] + a[i] + d + i / k * d);
			}
			if (!stk2[i % k].empty()) {
				lx = 0, rx = stk2[i % k].size() - 1, mid, res = -1;
				int L = bl[i + b[i]] - 1;
				while (lx <= rx) {
					mid = (lx + rx) >> 1;
					if (stk2[i % k][mid] <= L) {
						res = stk2[i % k][mid];
						rx = mid - 1;
					}
					else
						lx = mid + 1;
				}
				if (res != -1)
					f[i] = max(f[i], suf[res][i % k] + a[i] + i / k * d);
			}
		}
		g[i] = f[i] - 1ll * i / k * d;
		while (top > 0 && g[st[top]] <= g[i])
			top--;
		st[++top] = i;
		suf[bl[i]][i % k] = g[st[1]];
		while (!stk2[i % k].empty() && suf[stk2[i % k].back()][i % k] <= suf[bl[i]][i % k])
			stk2[i % k].pop_back();
		stk2[i % k].pb(bl[i]);
		if (i == 0 || bl[i - 1] != bl[i]) {
			ll mx = -4e18;
			init(l[bl[i]], r[bl[i]]);
			for (int j = l[bl[i]]; j <= r[bl[i]]; j++) {
				prx[bl[j]][j % k] = mx;
				while (!stk1[j % k].empty() && prx[stk1[j % k].back()][j % k] <= prx[bl[j]][j % k])
					stk1[j % k].pop_back(); 
				stk1[j % k].pb(bl[j]);
				for (auto x : R[j])
					f[x] = max(f[x], a[x] + x / k * d + max(qry(l[bl[j]], min(l[bl[j]] + x % k - 1, j)) + d, (l[bl[j]] + x % k <= j ? qry(l[bl[j]] + x % k, j) : (ll)-4e18)));
				mx = max(mx, g[j]);
			}
			top = 0;
		}
	}
	ans = f[0];
	cout << ans << endl;
    return 0;
}
```
