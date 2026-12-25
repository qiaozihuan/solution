额有个不一样的想法，没有弹飞绵羊，大家可以听个乐子。

题解重点在“优化”部分。

## 说明

- 以下的“不小于 $k$”均指以其为中心的**回文半径**不小于 $k$。

## 题意

给定一个字符串 $S$，每次询问给定 $l,r,k$，问最多能选出多少个**不重叠**的 $[l,r]$ 的子串满足：

- 长度不小于 $k$。
- 回文。

$$1\le n,q\le 2\times10^5\quad 1\le k\le n$$

给了 $1.5$ s。

## 思路

首先看到回文先 Manacher，这个没啥好说的。

注意到答案的上限和 $k$ 是成反比的，也就是答案最多为 $\dfrac{n}{k}$，所以考虑对 $k$ 根号分治。

对于 $k$ 大的情况，答案小，可以暴力跳。

需要维护当前位置有效范围后面第一个不小于 $k$ 的位置（这个对于 $k$ 来说是静态的），可以线段树维护最大值，然后线段树上二分。

对于 $k$ 小的情况，这部分 $k$ 少，可以预处理一些东西然后统一处理询问，用预处理的复杂度换询问的复杂度。

预处理什么呢？当然是预处理后继，也就是刚刚说的当前位置有效范围后面第一个不小于 $k$ 的位置。可以把不小于 $k$ 的所有位置放到一起双指针扫。

但是这个时候 $k$ 小，跳的次数多，当然就不能暴力跳了。聪明的你一定想到：我们可以倍增！

倍增是可以，但是预处理代价太大了，要带一个裸的 $\log$，我们观察这个后继的性质。

当要观察一种**关系**的性质的时候，我们可以转化为**图论**。如果对于每个位置，从它的后继连向它，最终会构成什么？

聪明的你一定又观察到：最后会形成一棵树（这里用一个虚拟根连接所有没有后继的位置）！~~其实这是显然的，因为只有一个后继且编号严格大于自己。~~

也就是说，我们现在的任务就是：给定一个节点，找到最浅的，右端点不大于 $r$ 的祖先，然后还要提升跳的速度。

这个很容易想到倍增或树剖，但是刚刚说过，倍增预处理代价太高，所以我们选用树剖。

### 复杂度

设阈值为 $B$，$k\ge B$ 暴力，否则树剖。

- 暴力复杂度：$O(q\cdot \dfrac{n}{B}\cdot \log n)$。（跳 $\dfrac{n}{B}$ 次，线段树查询 $O(\log n)$）。
- 树剖复杂度：$O(nB+q\log n)$。（遍历树 $O(n)$，每次询问 $O(\log n)$）。

由于 $n,q$ 同阶，所以树剖复杂度来源是 $O(nB)$。

$O(q\cdot \dfrac{n}{B}\cdot \log n+nB)$，取 $B=\sqrt{q\log n}$ 取得最优复杂度 $O(n\sqrt{q\log n})$，似乎可以通过。

## 优化

你发现 $3\times 10^8$ 很悬，决定优化时间。

### part 1

树剖的建树最少 $O(n)$ 优化不了，看线段树能不能优化。

由于找后面第一个 $\ge k$ 的，并且可以离线，所以可以按照 $k$ 从小到大删除，然后维护后面第一个有效位置。

如何维护后面第一个有效位置？可以并查集路径压缩优化到 $O(\alpha(n))$。这部分不是优化的重点，大家可以参照代码或其它题解。

### part 2

现在忽略并查集的复杂度是 $O((n+q)\sqrt{n})$（重新取 $B=\sqrt{n}$），但是还是过不去。

你盯着代码无从下手，突然看到了每次树剖前这个：

```
for (int i = 1; i <= m; i++) chd[i].clear();
```

其中 $m=2n-1$ 是 Manacher 后的长度（不算首尾），$chd$ 是存树边用的。

这……每一次都要把 $m$ 个位置都清空？应该不用吧，用到啥清啥就行了。刚好，并查集维护的就是所有 $\ge k$ 的位置，所以用并查集优化清空。

### part 3

你突然想到优化决策（这是我认为**最启发思考**的优化）。

因为如果询问很少，并查集反而会更优；如果询问很多，树剖的单 $\log$ 复杂度是很占优的。

所以分别考虑两种的复杂度和常数，选择暴力还是树剖。

具体一点：

设当前有效（也就是 $\ge k$）的位置有 $rem$ 个，询问个数为 $tot$：

设树剖的常数为 $C_1$，暴力的常数为 $C_2$，$C=\dfrac{C_1}{C_2}$。

- 若选暴力，复杂度为：$C_2\cdot tot\cdot\min\{rem,\dfrac{m}{k}\}$。
- 若选树剖，复杂度为：$C_1\cdot(rem+\log m\cdot tot)$。

所以暴力优于树剖当且仅当：

$$tot\cdot\min\{rem,\dfrac{m}{k}\}<C\cdot(rem+\log m\cdot tot)$$

在本地采集数据得到 $C\approx 25$。然后你会发现只会 T 两个点 #33 和 #34 了。

### part 4

好像又无从下手了，你打算随便优化一下。

首先加上快读，然后存图改成链式前向星。

你发现链式前向星的清空可以优化，特别是 $head$ 数组。可以用一个桶存用过的节点，这样就可以降低清空的时间。

::::error[错误示范]

用无序 set 当作桶，会加大很多的常数。~~别问我是怎么知道的。~~

改成像平衡树回收节点一样，用一个回收栈。

::::

然后~~不抱期望地~~交上去测最大的点 $1.40$ s，来源于 #33，极限卡过。

如果不信的话丢一个[**评测记录**](https://www.luogu.com.cn/record/297773570)。

## 代码

蛮多细节的，还是非常难调的。

要注意一个点，就是如果你是分隔符并且 $k$ 是奇数的话，你是不能生成长度为 $k$ 的回文，至少要生成 $(k+1)$ 的；反之同理。

但是这样并不影响正确性，大家可以想想为什么。

放一个去掉调试的纯净代码瞬间少了 $70$ 行。

::::info[火车头]

```cpp
#include <bits/stdc++.h>
using std::cin;
using std::cout;
using std::vector;
using std::string;
#define int long long
#define Int __int128
#define double long double
#define fst first
#define scd second
#define pr std::pair<int, int>
#define ep emplace
#define eb emplace_back
#define cl(il, n) std::fill(il, il + n + 1, 0)
std::mt19937 Rand(time(NULL));
template<typename T>
inline T min(T a, T b) { return a < b ? a : b; }
template<typename T>
inline T max(T a, T b) { return a > b ? a : b; }
template<typename T>
inline void cmin(T &a, T b) { a = ::min(a, b); }
template<typename T>
inline void cmax(T &a, T b) { a = ::max(a, b); }
namespace FIO {
	constexpr int Buf = (int)(1e6) + 10;
	inline char Fgetchar() {
		static char buf[Buf];
		static char *p1 = buf, *p2 = buf;
		if (p1 != p2) return *p1++;
		int len = fread(buf, 1, Buf, stdin);
		p1 = buf, p2 = buf + len;
		return len == 0 ? EOF : *p1++;
	}
	template<typename T> inline void scan(T &x) {
		x = 0; int f = 1; char a = Fgetchar();
		for (; !('0' <= a && a <= '9'); a = Fgetchar()) if (a == '-') f = -1;
		for (; ('0' <= a && a <= '9'); a = Fgetchar()) x = (x << 1) + (x << 3) + (a ^ '0'); x *= f;
	}
	template<typename T> inline void print(T x) {
		if (x < 0) putchar('-'), x = -x;
		if (x >= 10) print(x / 10);
		putchar('0' + x % 10);
	}
	inline void scan() {}
	inline void print() {}
	template<typename T, typename... Args>
	void scan(T &x, Args &...other) { scan(x), scan(other...); }
	template<typename T, typename... Args>
	void print(T x, char e, Args ...other) { print(x), putchar(e), print(other...); }
}
namespace Timing {
	using namespace std::chrono;
	high_resolution_clock::time_point Sta_time;
	double All_time, Up;
	void Set(double x, double u) { All_time = x, Up = u; }
	void Start() { Sta_time = high_resolution_clock::now(); }
	inline double Elapsed() {
		return duration<double>
		(high_resolution_clock::now() - Sta_time).count();
	}
	void End() {
		auto us = duration_cast<microseconds>
		(high_resolution_clock::now() - Sta_time).count();
		double ms = us / 1000.0;
		std::cout << '\n' << "Time = " << ms << " ms";
	}
	inline bool Check() { return Elapsed() < Up * All_time; }
}
using Timing::Start;
static const int inf = (int)(1e14);
static const int bs = 1009, bs1 = 1999;
static const int P = (int)(1e9) + 7, P1 = (int)(1e15) + 91;
inline void add(int &a, int b) { ((a += b) >= P) && (a -= P); }
static const int Inv = (P + 1) / 2;
using namespace FIO;
```

::::

```cpp line-numbers
#undef int
static constexpr int N = (int)(2e5), MAXN = N + 10;
static constexpr int MAXM = MAXN << 1, logM = 20, LogM = logM + 5;
static constexpr int MAXQ = (int)(2e5) + 10;

struct Query {
	int l, r, id; Query() {}
	Query(int a, int b, int c) :
		l(a), r(b), id(c) {}
};

struct DSU {
	vector<int> fa;
	void init(int n) {
		fa.resize(n + 10);
		for (int i = 0; i <= n + 5; i++) fa[i] = i;
	}
	int find(int x) {
		if (fa[x] == x) return x;
		return fa[x] = find(fa[x]);
	}
	inline void link(int u, int v) {
		fa[v] = u;
	}
};

struct Graph {
	int tot;
	vector<int> head, to, suc;
	int stk[MAXM], top;
	inline void init(int n, int m) {
		int hsiz = head.size();
		head.resize(n + 10), tot = 0;
		to.resize(m + 10), suc.resize(m + 10);
		for (int i = hsiz; i < head.size(); i++) head[i] = -1;
	}
	inline void clear() {
		while (top > 0) head[stk[top--]] = -1;
		tot = 0;
	}
	inline void add(int u, int v) {
		tot++, to[tot] = v;
		if (!~head[u]) stk[++top] = u;
		suc[tot] = head[u], head[u] = tot;
	}
};

int n, q, m; double C1, C2; string s;
int ans[MAXQ], p[MAXM], w[MAXM];
vector<Query> qs[MAXN], qb[MAXN];
vector<int> idx[MAXM]; DSU dsu;
Graph chd;
int fa[MAXM], dep[MAXM], siz[MAXM];
int hson[MAXM], top[MAXM];
int dfn[MAXM], idfn[MAXM], curt;

void dfs_pre(int u) {
	dep[u] = dep[fa[u]] + 1;
	siz[u] = 1, hson[u] = 0;
	for (int i = chd.head[u]; ~i; i = chd.suc[i]) {
		int v = chd.to[i];
		dfs_pre(v), siz[u] += siz[v];
		if (siz[v] > siz[hson[u]]) hson[u] = v;
	}
}
void dfs_top(int u, int t) {
	top[u] = t;
	curt++, dfn[u] = curt, idfn[curt] = u;
	if (hson[u] == 0) return;
	dfs_top(hson[u], t);
	for (int i = chd.head[u]; ~i; i = chd.suc[i]) {
		int v = chd.to[i];
		if (v != hson[u]) dfs_top(v, v);
	}
}

inline int getl(int pos) {
	return pos - w[pos] + 1;
}
inline int getr(int pos) {
	return pos + w[pos] - 1;
}

inline void setnum();

namespace Brute {
	void solve(int k) {
		for (Query it : qb[k]) {
			int cnt = 0, L = 2 * it.l - 1, R = 2 * it.r - 1;
			int pos = L, cur = pos + k - 1;
			while (cur <= R - k + 1) {
				int tmp = dsu.find(cur);
				if (tmp + k - 1 > R) break;
				int w = k; if (tmp % 2 != k % 2) w++;
				int st = tmp - w + 1, ed = tmp + w - 1;
				if (st >= pos)
					cnt++, pos = ed + 1, cur = pos + k - 1;
				else cur = tmp + 1;
			}
			ans[it.id] = cnt;
		}
	}
}

namespace HLD {
	void solve(int k) {
		vector<int> in;
		static int suc[MAXM];
		if (qb[k].empty()) return;
		int ptr = 1;
		while (true) {
			ptr = dsu.find(ptr);
			if (ptr > m) break;
			in.eb(ptr), w[ptr] = k;
			if (k % 2 != p[ptr] % 2) w[ptr]++;
			ptr++;
		}
		int tot = in.size();
		in.eb(m + 1), w[m + 1] = 0;
		for (int i = tot - 1, j = tot; i >= 0; i--) {
			while (j > 0 && getl(in[j - 1]) > getr(in[i])) j--;
			suc[i] = j;
		}
		for (int i = 0; i < tot; i++) {
			int tmp = in[suc[i]];
			int f = (getr(tmp) > m ? m + 1 : tmp);
			fa[in[i]] = f, chd.add(f, in[i]);
		}
		dep[0] = 0, siz[0] = 0;
		dfs_pre(m + 1);
		curt = 0, dfs_top(m + 1, m + 1);
		for (Query it : qb[k]) {
			int L = 2 * it.l - 1, R = 2 * it.r - 1;
			int pos = std::lower_bound
			(in.begin(), in.end(), L + k - 1) - in.begin();
			while (pos < tot && getl(in[pos]) < L) pos++;
			if (pos >= tot || getr(in[pos]) > R) continue;
			int p = in[pos], orgd = dep[p], tmp = p;
			while (getr(top[p]) <= R) {
				if (top[p] > m) break;
				tmp = top[p], p = fa[tmp];
			}
			int l = dfn[top[p]], r = dfn[p];
			while (l <= r) {
				int mid = (l + r >> 1), u = idfn[mid];
				if (u <= m && getr(u) <= R)
					tmp = u, r = mid - 1;
				else l = mid + 1;
			}
			ans[it.id] = orgd - dep[tmp] + 1;
		}
		chd.clear();
	}
}

signed main() {
	std::ios::sync_with_stdio(false);
	cin.tie(nullptr), cout.tie(nullptr);
	Timing::Set(1.5, 0.9);
	scan(n, q), m = 2 * n - 1, Start(), setnum();
	static int lg[MAXM];
	for (int i = 2; i <= m; i++)
		lg[i] = lg[i >> 1] + 1;
	s.clear(), s += '#';
	for (int i = 1; i <= n; i++) {
		char a; a = Fgetchar();
		while (!isalpha(a)) a = Fgetchar();
		s += a; if (i < n) s += '-';
	}
	s += '$';
	int r = 0, mid = 0;
	for (int i = 1; i <= m; i++) {
		if (i <= r) p[i] = min(p[mid * 2 - i], r - i + 1);
		while (s[i - p[i]] == s[i + p[i]]) p[i]++;
		if (r < i + p[i] - 1) r = i + p[i] - 1, mid = i;
	}
	for (int i = 1; i <= m; i++)
		if ((i - p[i] + 1) % 2 == 0) p[i]--;
	for (int i = m; i >= 1; i--)
		idx[p[i]].eb(i);
	for (int i = 1, k, l, r; i <= q; i++) {
		scan(l, r, k);
		qb[k].eb(l, r, i);
	}
	dsu.init(m), chd.init(m, m);
	int rem = m;
	for (int k = 1; k <= n; k++) {
		for (int i : idx[k - 1])
			dsu.link(dsu.find(i + 1), i), rem--;
		int tot = qb[k].size();
		double time1 = tot * min(rem * 1.0, m * 1.0 / k);
		double time2 = C1 * rem + C2 * lg[rem] * tot;
		if (time1 <= time2) Brute::solve(k);
		else HLD::solve(k);
	}
	for (int i = 1; i <= q; i++)
		print(ans[i], '\n');
	return /*Timing::End(), */0;
}

void setnum() {
	C1 = 25, C2 = 1;
//	这里把常数放在下面是为了好调 
}
```

::::success[judge results]

### 总体情况

| 测试点总数 | 通过数 | 总得分 |
|:---:|:---:|:---:|
| 93 | 93 | 100 |

### 运行时间

| 最大运行时间 | 对应测试点 | 最小运行时间 | 对应测试点 |
|:---:|:---:|:---:|:---:|
| 1400ms | Test #33 | 13ms | Test #46 |

### 内存占用

| 最大内存 | 对应测试点 | 最小内存 | 对应测试点 |
|:---:|:---:|:---:|:---:|
| 72397 KiB | Test #2 | 27208 KiB | Test #55 |

### 统计量

| 总运行时间 | 平均运行时间 | 平均内存 |
|:---:|:---:|:---:|
| 26.538s | 285ms | 53565 KiB |

::::
