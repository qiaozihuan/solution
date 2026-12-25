>给定平面上 $n$ 个点构成的一张平面图，$q$ 次询问，每次给出一个由几个面构成的边界，求这些边界中 $\sum S^2/\sum S$，其中 $S$ 为每个面的面积。

这道题相当于一个已经展开的平面图求出每个极小环。很显然，对于一般的平面图，这个问题比较困难，我们可能可以先搞出 dfs 树，然后对于每条非树边使用 bitset 存下所有环，再分别消去之类的。因此我们必须抓住本题的性质：输入的图已经展开成任意两条边不在端点处相交的平面图。

![](https://cdn.luogu.com.cn/upload/image_hosting/g9ipz9da.png)

我们把每一条无向边拆成两条有向边，这样每个有向边就属于唯一一个平面（包括无限面）。然后我们对于每一个点将以该点为起点的边按照极角排序。对于当前遍历到的边 $u\to v$（即上左图中的红色边），找到其反向边 $v\to u$ 按照极角顺序的上一条边（即上右图中的绿色边），那么绿色边也必然是这个平面所属的边。以此类推知道点 $u$ 再一次被访问到即可。

然后我们考虑建出平面图的对偶图，并任意得到以无限面为根的一棵生成树。我们维护每个子树对应的 $\sum S,\sum S^2$，然后对于每一次询问割掉的边，如果这条边是非树边那么不用管，如果割掉的边是树边；那么如果当前边对应的平面是儿子那么加上这个节点的值；如果当前边对应的平面是父亲那么减去其儿子的值。

代码实现参考了第一篇题解。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(ii,aa,bb) for(re int ii = aa; ii <= bb; ii++)
#define Rep(ii,aa,bb) for(re int ii = aa; ii >= bb; ii--)
typedef long long ll;
typedef unsigned long long ull;
typedef double db;
typedef pair<int, int> PII;
const int maxn = 2e5 + 5;
const db eps = 1e-10;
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
int n, m, Q, tot = 1, cnt, rt;
inline ll gcd(ll a, ll b) {return !b ? a : gcd(b, a % b);}
struct Point {
	int x, y;
	Point operator -(const Point &X)const {
		Point ans;
		ans.x = x - X.x, ans.y = y - X.y;
		return ans;
	}
} p[maxn];
ll operator *(Point A, Point B) {return 1ll * A.x * B.y - 1ll * A.y * B.x;}
ll ans1, ans2;
struct edges {
	int u, v, id;
	db theta;
	bool operator <(const edges &X)const {
		return fabs(theta - X.theta) < eps ? v < X.v : theta < X.theta;
	}
} e[maxn * 6];
int nxt[maxn * 6], pos[maxn * 6];
ll sum1[maxn * 6], sum2[maxn * 6];
vector <edges> g[maxn], G[maxn * 6];
inline void add(int u, int v) {
	e[++ tot] = {u, v, tot, atan2(p[v].y - p[u].y, p[v].x - p[u].x)};
	g[u].push_back(e[tot]);
}
inline void build() {
	rep(i, 1, n) sort(g[i].begin(), g[i].end());
	rep(i, 2, tot) {
		int v = e[i].v;
		auto it = lower_bound(g[v].begin(), g[v].end(), e[i ^ 1]);
		if(it == g[v].begin()) it = g[v].end();
		it --;
		nxt[i] = it->id;
	}
	rep(i, 2, tot) {
		if(pos[i]) continue;
		pos[i] = pos[nxt[i]] = ++ cnt; // 所属的平面编号
		for(int j = nxt[i]; e[j].v != e[i].u; j = nxt[j], pos[j] = cnt) {
			sum1[cnt] += (p[e[j].u] - p[e[i].u]) * (p[e[j].v] - p[e[i].u]);
		}
		if(sum1[cnt] <= 0) rt = cnt; // 无穷平面
	}
	rep(i, 2, tot) G[pos[i]].push_back({pos[i], pos[i ^ 1], i, 0});
}
ll f[maxn * 6];
bool vis[maxn * 6], is[maxn * 6];
inline void dfs(int u, int lst) {
	f[u] = lst;
	sum2[u] = 1ll * sum1[u] * sum1[u];
	sum1[u] <<= 1;
	vis[u] = 1;
	for(auto [u, v, id, theta] : G[u]) if(!vis[v]) {
		is[id] = is[id ^ 1] = 1;
		dfs(v, u);
		sum1[u] += sum1[v];
		sum2[u] += sum2[v];
	}
}
int tmp[maxn * 10];
int main () {
	read(n); read(m); read(Q);
	rep(i, 1, n) {
		int x, y; read(x), read(y);
		p[i] = {x, y};
	}
	rep(i, 1, m) {
		int u, v; read(u), read(v);
		add(u, v), add(v, u);
	}
	build();
	dfs(rt, 0);
	while(Q --) {
		int d; read(d);
		d = (d + ans1) % n + 1;
		rep(i, 1, d) read(tmp[i]), tmp[i] = (tmp[i] + ans1) % n + 1;
		tmp[d + 1] = tmp[1];
		ans1 = ans2 = 0;
		rep(i, 1, d) {
			int u = tmp[i], v = tmp[i + 1];
			edges now = {u, v, 0, atan2(p[v].y - p[u].y, p[v].x - p[u].x)};
			auto it = lower_bound(g[u].begin(), g[u].end(), now);
			int j = it->id;
			if(!is[j]) continue;
			if(f[pos[j]] == pos[j ^ 1]) ans1 += sum2[pos[j]], ans2 += sum1[pos[j]];
			else ans1 -= sum2[pos[j ^ 1]], ans2 -= sum1[pos[j ^ 1]];
		}
		ll Gcd = gcd(ans1, ans2);
		ans1 /= Gcd, ans2 /= Gcd;
		write(ans1), putchar(' '), writeln(ans2);
	}
	
	return 0;
}
```
