从假贪心做法自然想到的 DP。

### 题目大意
给定一张 $n$ 个点 $m$ 条边的无向图（不一定联通），求最少添加几条边使得图连通并且 $1\sim n$ 是一个合法的 bfs 序。

$n,m\le 2\times 10^5$。

### 大体思路
我们先考虑什么情况下可以闭着眼睛连边。

比如 $1$ 往 $n$ 连了一条边，那么 $2\sim n-1$ 都得往 $1$ 连边了。

也就是说，如果 $i$ 向 $j$ 连了一条边（$i<j$），那么区间 $(i,j)$ 中的点要么在之前就有边连向他，要么他就得向 $i$ 增添一条边。也就是说，考虑到 $i$ 为止的情况，其对到 $j$ 为止的情况的贡献就是本身的代价加上要连的边数 $cnt(i,j)$ 表示 $(i,j)$ 中没有入边的点的数量。这里区间是开区间还是闭区间不重要，因为后文 DP 转移时会发现 $i,j$ 处一定有入边。

当没有跨过去的边时，容易发现没有贪心策略可以帮助我们直接把当前点挂在之前某个点下面，因此我们考虑 DP。

记 $f_i$ 表示 $1\sim i$ 划分成若干层的代价。考虑 $i$ 可以转移到哪些 $j$。容易发现如果存在一条边 $e=(u,v)$ 满足 $u\le i$ 且 $v\ge j$，则说明 $i$ 处划分一层之后一直到 $v$ 都是下一层，不能在 $j$ 处划分。

也就是说 $i$ 能贡献到的最小的 $j$ 是前 $i$ 个点往后连到的编号最大的点的编号 $mx_i$，即 $f_i+cnt(i,j)\to f_j|j\ge mx_i$。

看似好像有好多 $j$ 会被贡献到，但实际上这样的 $j$ 是一段后缀，并且由于 $j\ge mx_i$，除了 $mx_i$ 后面所有的 $j$ 一定没有入边，进而会使得 $cnt$ 增加一，即 $cnt(i,j+1)=cnt(i,j)+1$，因此 $f_{j+1}=f_j+1$。所以我们把贡献打在 $j=mx_i$ 处，然后处理到每一个 $i$ 时让 $f_i$ 与 $f_{i-1}+1$ 取 $\min$ 即可。

需要特别注意的是，没有位置会这样贡献 $f_1$，因此 $f_2$ 不能和 $f_1+1$ 取 $\min$。

时间复杂度 $\mathcal O(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(ii,aa,bb) for(re int ii = aa; ii <= bb; ii++)
#define Rep(ii,aa,bb) for(re int ii = aa; ii >= bb; ii--)
typedef long long ll;
typedef unsigned long long ull;
typedef double db;
typedef pair<int, int> PII;
const int maxn = 2e5 + 5, inf = 0x3f3f3f3f;
template <typename T>
inline void chkmax(T &x, T y) {x = (x > y ? x : y);}
template <typename T>
inline void chkmin(T &x, T y) {x = (x < y ? x : y);}
namespace IO_ReadWrite {
	#define re register
	#define gg (p1 == p2 && (p2 = (p1 = _buf) + fread(_buf, 1, 1<<21, stdin), p1 == p2) ? EOF :*p1++)
	char _buf[1<<21], *p1 = _buf, *p2 = _buf;
	template <typename T>
	inline void read(T &x){
		x = 0; re T f=1; re char c = gg;
		while(c > 57 || c < 48){if(c == '-') f = -1;c = gg;}
		while(c >= 48 &&c <= 57){x = (x<<1) + (x<<3) + (c^48);c = gg;}
		x *= f;return;
	}
	inline void ReadChar(char &c){
		c = gg;
		while(!isalpha(c)) c = gg;
	}
	template <typename T>
	inline void write(T x){
		if(x < 0) putchar('-'), x = -x;
		if(x > 9) write(x/10);
		putchar('0' + x % 10);
	}
	template <typename T>
	inline void writeln(T x){write(x); putchar('\n');}
}
using namespace IO_ReadWrite;
int n, m, mx[maxn], f[maxn], res;
vector <int> e[maxn];
bool vis[maxn];
inline void add(int u) {res += (!vis[u]), vis[u] = 1;}
int main () {
//	memset(d, inf, sizeof d);
	read(n); read(m);
	rep(i, 1, m) {
		int u, v;
		read(u), read(v);
		chkmax(mx[u], v);
		chkmax(mx[v], u);
		e[min(u, v)].push_back(max(u, v));
	}
	rep(u, 2, n) chkmax(mx[u], mx[u - 1]);
	memset(f, 0x3f, sizeof f);
	f[1] = 0;
	rep(u, 1, n - 1) {
		chkmin(f[u], f[u - 1] + 1);
		add(u); for(auto v : e[u]) add(v);
		int v = max(mx[u], u + 1);
		chkmin(f[v], f[u] + v - res);
		if(u == 1) f[u] = inf;
	}
	chkmin(f[n], f[n - 1] + 1);
	writeln(f[n]);
	return 0;
}
```
