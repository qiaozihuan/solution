题意：给定一张有向图，一个人从 $s$ 出发，随机游走，目标终点为 $t$。当他到达 $u$ 是可以进行一次提示使它往你指定的一条出边走。每个提示都是一次性的。问最少需要多少次提示才能保证他一定能到达 $t$，或报告无法通过有限次提示完成目标。（$n \le 3 \times 10^3, m \le 3 \times 10^4$）。

容易想到图是 DAG 的做法。设 $dp_u$ 表示从 $u$ 出发需要的最小提示数。转移为 $dp_u \gets \min (\max_{u \to v} dp_v, \min_{u \to v} dp_v + 1)$。按倒叙拓扑序 dp 即可。图不为 DAG 时，可以按 $dp_u$ 的值分层进行转移。设无法到达 $t$ 的点的集合为 $S$。假设现在已经求出了所有 $dp_u \le w$ 的 dp  值，尝试推出那些 dp 值为 $w+1$ 的点，这些点 $u$ 显然满足有一条边 $u \to v$ 且 $dp_v \le w$。同时若一个点 $u$，所有出边 $(u,v)$ 都满足 $dp_v \le w + 1$，那 $dp_u = w + 1$。按这样推广复杂度不是很好。转换一下。不满足能通过为求出 dp 值的点 $v$ 到达 $S$ 中点的节点 $u$，$dp_u \le w + 1$。在反图上用 $S$ 中点跑一次多源 BFS 即可求出需要扩展的点。若有解，则至多进行 $n - 1$ 次提示。所以只需 $O(n)$ 次 BFS，故总复杂度 $O(n(n + m))$。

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
const int inf = 0x3f3f3f3f;
const double eps = 1e-6;
const double pi = acos(-1);
void cpy(int *a, int *b, int n) {
    memcpy(a,b,sizeof(int)*(n));
}
void clr(int *a, int n) {
    memset(a,0,sizeof(int)*(n));
}
inline int read(){
    char ch=getchar();
    int x=0,f=1;
    while(ch>'9'||ch<'0'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
inline void print(ll num){
    if(num<0){putchar('-');num*=-1;}
    if(num>9) print(num/10);
    putchar(num%10+'0');
}
const int N = 3e3 + 5;
vc < int > g[N], G[N];
int n, m, s, t, dp[N], in[N], out[N];
bool vis[N], tag[N];
void bfs1() {
	static queue < int > q;
	while (!q.empty())
		q.pop();
	q.push(t);
	tag[t] = 1;
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (auto v : G[u]) {
			if (tag[v])
				continue;
			tag[v] = 1;
			q.push(v);
		}
	}
}
void bfs2() {
	static queue < int > q;
	while (!q.empty())
		q.pop();
	for (int i = 1; i <= n; i++)
		if (tag[i] == 0)
			q.push(i), vis[i] = 1;
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (auto v : G[u]) {
			if (dp[v] != inf || vis[v])
				continue;
			vis[v] = 1;
			q.push(v);
		}
	} 
}
void slv() {
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		dp[i] = inf, tag[i] = 0;
		g[i].clear();
		G[i].clear();
	}
	for (int i = 1, u, v; i <= m; i++) {
		cin >> u >> v;
		g[u].pb(v);
		G[v].pb(u);
	}
    cin  >> s >> t;
	bfs1();
	dp[t] = 0;
	for (int i = 1; i <= n; i++)
		vis[i] = 0;
	bfs2();
	for (int i = 1; i <= n; i++)
		if (vis[i] == 0 && tag[i] == 1)
			dp[i] = 0;
	for (int i = 1; i <= n; i++) {
		for (int u = 1; u <= n; u++) {
			if (dp[u] != inf)
				continue;
			for (auto v : g[u])
				if (dp[v] == i - 1)
					dp[u] = i;
		}
		for (int j = 1; j <= n; j++)
			vis[j] = 0;
		bfs2();
		for (int j = 1; j <= n; j++)
			if (vis[j] == 0 && tag[j] == 1 && dp[j] == inf)
				dp[j] = i;
	}
	cout << (dp[s] == inf ? -1 : dp[s]) << '\n';
}
int T = 1;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
	//cin >> T;
	while (T--)
		slv();
    return 0;
}
```
