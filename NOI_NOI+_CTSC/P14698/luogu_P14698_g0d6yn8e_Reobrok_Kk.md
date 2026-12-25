我们令第一个我们考虑把第一个雷达的位置转到 $0$，即对硬币所在的房子编号进行旋转 $r1$ 步。

令 $dis = (r_2 - r_1 + k) % k$，那么我们的问题就变成，雷达一在 $0$，雷达二在 $dis$ 上的问题了。

分析一下，你发现能收集到的位置是在一个区间内的。

你考虑收集一个区间，中途有折返是不优的，你收集一个区间一定是先到达左端点，然后一直走到右端点（或者先右后左）。

然后你考虑怎么做这个事情，初始位置在 $0$ 或 $dis$ 直接被逮捕；初始位置在 $(0, dis)$，时，相当于左右端点一直往中间收缩的子问题；在 $(dis, k)$ 时，相当于做一个左右端点先扩张再收缩的子问题。

你发现两个子问题，你都可以求出每个点能被小偷到达的时间是一段区间 $[e, d]$，$e, d$ 两个端点也可以通过一些分讨求出来。

那么这个就好办了，你对于两个子问题，都去枚举合法的左（右）端点，然后求能到达的最远的右（左）端点，算一下价值和取 max 就好了。

这个随便上点数据结构就能做的，我是用线段树做的这个东西。

感觉难度其实是蓝（？）

代码感觉就是分讨那里有点小石，其他还好。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define inf 1145141919810114514ll
typedef long long ll;
char *p1, *p2, buf[1 << 20];
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1 ++)
template <typename T> inline void read(T &u) {
	u = 0; bool fl = 0; char c = gc();
	while (!isdigit(c)) fl |= c == '-', c = gc();
	while (isdigit(c)) u = (u << 3) + (u << 1) + (c ^ 48), c = gc();
	if (fl) u = ~(u - 1);
}
char obuf[1 << 20], *oS = obuf, *oT = obuf + (1 << 20);
inline void pc(char c) { if (oS == oT) fwrite(obuf, 1, 1 << 20, stdout), oS = obuf; *oS ++ = c; }
template <typename T> inline void write(T u) {
	static int stk[40], top = 0;
	if (u < 0) pc('-'), u = ~(u - 1);
	while (u) stk[++ top] = u % 10, u /= 10;
	if (!top) pc('0');
	while (top) pc(stk[top --] ^ 48);
}
template <typename T> inline void chkmx(T &u, T v) { if (u < v) u = v; }
template <typename T> inline void chkmn(T &u, T v) { if (u > v) u = v; }
const int N = 1e5 + 5;
int n, tot;
ll k, v, r1, v1, r2, v2;
ll x[N], w[N], sum[N], mn[N << 2];
struct Node { ll x, w, d, e; } a[N];
#define ls (u << 1)
#define rs (u << 1 | 1)
#define lp l, mid
#define rp mid + 1, r
inline void Build(int u, int l, int r, int op, ll c) {
	if (l == r) {
		if (a[l].e >= a[l].d) mn[u] = inf;
		else mn[u] = a[l].e + (op ? c * a[l].x : -c * a[l].x);
		return ;
	}
	int mid = (l + r) >> 1;
	Build(ls, lp, op, c); Build(rs, rp, op, c);
	mn[u] = min(mn[ls], mn[rs]);
}
inline int Findl(int u, int l, int r, int L, int R, ll val) {
	if (R < l || r < L || mn[u] >= val) return 0;
	if (l == r) return l;
	int mid = (l + r) >> 1, pos = Findl(ls, lp, L, R, val);
	return pos ? pos : Findl(rs, rp, L, R, val);
}
inline int Findr(int u, int l, int r, int L, int R, ll val) {
	if (R < l || r < L || mn[u] >= val) return 0;
	if (l == r) return l;
	int mid = (l + r) >> 1, pos = Findr(rs, rp, L, R, val);
	return pos ? pos : Findr(ls, lp, L, R, val);
}
inline ll calc(int m, ll c) {
	if (!m) return 0;
	sort(a + 1, a + m + 1, [&](Node &u, Node &v) { return u.x < v.x; });
	ll ans = 0; sum[0] = 0;
	for (int i = 1; i <= m; ++ i) sum[i] = sum[i - 1] + a[i].w;
	// 枚举右端点
	Build(1, 1, m, 0, c);
	for (int i = 1; i <= m; ++ i) {
		ll lim = a[i].d - c * a[i].x;
		int j = Findl(1, 1, m, 1, i, lim);
		if (j) chkmx(ans, sum[i] - sum[j - 1]);
	}
	// 枚举左端点
	Build(1, 1, m, 1, c);
	for (int i = 1; i <= m; ++ i) {
		ll lim = a[i].d + c * a[i].x;
		int j = Findr(1, 1, m, i, m, lim);
		if (j) chkmx(ans, sum[j] - sum[i - 1]);
	}
	return ans;
}
inline void solve() {
	read(n), read(k), read(v);
	read(r1), read(v1), read(r2), read(v2);
	for (int i = 1; i <= n; ++ i) read(x[i]);
	for (int i = 1; i <= n; ++ i) read(w[i]);
	ll dis = (r2 - r1 + k) % k, ans = 0; tot = 0;
	// 把雷达一转到 0 的位置
	for (int i = 1; i <= n; ++ i) x[i] = (x[i] - r1 + k) % k;
	// 处理起点在 (0, d) 的子问题，这个子问题的 e, d 很好求
	for (int i = 1; i <= n; ++ i) if (x[i] && x[i] < dis)
		a[++ tot] = (Node) {x[i], w[i], min(v1 * x[i], v2 * (dis - x[i])), 0};
	ans = max(ans, calc(tot, v));
	// 处理起点在 (d, k) 的子问题
	ll s = v1 + v2, m = dis * v2, t = dis * v1 * v2; tot = 0;
	for (int i = 1; i <= n; ++ i) {
		ll y = x[i] * s >= m ? x[i] : x[i] + k;
		// 由于初始有个扩张的过程，这里求 e 要做点小分讨
		ll e, d = min(t + v2 * (s * y - m), t + v1 * (m + s * k - s * y));
		if (y < dis) e = max(v * (dis + 1 - y), v2 * (dis - y));
		else if (y == dis || y == k) e = v;
		else if (y < k) e = 0;
		else e = max(v * (y - k + 1), v1 * (y - k));
		a[++ tot] = (Node) {y, w[i], d, e * s};
	}
	ans = max(ans, calc(tot, v * s));
	write(ans), pc('\n');
}
signed main() {
	int T = 1; while (T --) solve();
	fwrite(obuf, 1, oS - obuf, stdout);
}
```
