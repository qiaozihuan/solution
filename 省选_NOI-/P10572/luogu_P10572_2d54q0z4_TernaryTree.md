首先合法括号序列的充要条件是，把左括号右括号分别看成 $+1$ 和 $-1$，前缀和最小值非负并且总和等于 $0$。不必多说。

非简单路径，这个显然瞎搞一下。也就是说如果你遇到一条边两端都是左括号，你就可以反复横跳，让前缀和一直变大，这样可以避免前缀和最小值为负；然后再找个两端都是右括号的地方消回来就行。

定义一条边具有三种类型。

- 两端不同，记为 `()` 型。
- 两端相同
   - 都为 `(`，记为 `(` 型。
   - 都为 `)`，记为 `)` 型。
   
那么我们所需要的就是让 $x$ 走到 $y$，路上在一个 `(` 型边横跳一下，再在一个 `)` 型边横跳一下。当然这并不够。考虑如果一个 `(` 走出去一步，每个点都是 `)`，再走出去一步，每个点也还是 `)`。也就是说你两步之后出不去了。

结合一下上面的思考可以得到结论：可以构造一种优的路径方式，使得从 $x$ 先走若干条 `()` 边，在遇到 `(` 边时反复横跳，中间瞎走走到 `)` 边继续横跳回来，最后再走若干条 `()` 到 $y$。

于是我们把所有 `()` 边先拉出来，形成了若干个连通块；对于 `(` 型边连接的两个连通块（也可能是一个），分别标记这两个连通块的 `(` 型点是有效的，可以从这里出去；`)` 型边同理。

那么如何判断。首先 $u$ 必须是 `(`，$v$ 必须是 `)`。其次它们必须在原图上连通。以及，若所在原图连通块为二分图且这两个点同色是无解的，这样不存在经过偶数个点的路径。核心判断是，若两个点仅通过 `()` 型边可达，答案为 `1`；否则，$x$ 所在 `()` 连通块的 `(` 型点必须被标记为有效，$y$ 同理。

写的是并查集，所以复杂度瓶颈并查集。

```cpp
#include <bits/stdc++.h>
#define int long long
#define fs first
#define sc second
#define ls (u << 1)
#define rs (u << 1 | 1)
#define mid ((l + r) >> 1)
#define lc ls, l, mid
#define rc rs, mid + 1, r
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define per(i, r, l) for (int i = (r); i >= (l); --i)
#define gc getchar
#define pc putchar

using namespace std;
using pii = pair<int, int>;
using vi = vector<int>;

const int maxn = 1e6 + 10;
const bool multidata = 0;

template<typename T = int>
T read() {
	T x = 0, f = 1; char c = gc();
	while (c < '0' || c > '9') { if (c == '-') f = -f; c = gc(); }
	while (c >= '0' && c <= '9') x = x * 10 + c - '0', c = gc();
	return x * f;
}

template<typename T = int>
void write(T x) {
	if (x < 0) pc('-'), x = -x;
	if (x < 10) return void (pc(x + '0'));
	write<T>(x / 10), pc(x % 10 + '0');
}

int n, m, q;
char s[maxn];
pii e[maxn];
vector<int> g[maxn];
int fa[maxn];
bool al[maxn], ar[maxn];
string ans;
int c1[maxn], c2[maxn], tot;
int jud[maxn];

int find(int x) {
	return x == fa[x] ? x : fa[x] = find(fa[x]);
}

void dfs(int u, int p1, int p2) {
	c1[u] = p1, c2[u] = p2;
	for (int v : g[u]) {
		if (!c2[v]) dfs(v, p1 ^ 1, p2);
		else if (c1[v] == p1) jud[p2] = 0;
	}
}

void fake_main() {
	n = read(), m = read(), q = read();
	cin >> s + 1;
	rep(i, 1, n) fa[i] = i;
	rep(i, 1, m) {
		int u = read(), v = read();
		e[i] = {u, v};
		if (s[u] != s[v]) fa[find(v)] = find(u);
		g[u].push_back(v);
		g[v].push_back(u);
	}
	rep(i, 1, n) if (!c2[i]) ++tot, jud[tot] = 1, dfs(i, 0, tot);
	rep(i, 1, m) {
		int u = e[i].fs, v = e[i].sc;
		if (s[u] == s[v]) {
			char c = s[u];
			u = find(u), v = find(v);
			if (c == '(') al[u] = al[v] = 1;
			if (c == ')') ar[u] = ar[v] = 1;
		}
	}
	while (q--) {
		int u = read(), v = read();
		if (s[u] != '(' || s[v] != ')' || c2[u] != c2[v] || (jud[c2[u]] && c1[u] == c1[v])) {
			ans += '0';
			continue;
		}
		if (find(u) == find(v)) {
			ans += '1';
			continue;
		}
		if (al[find(u)] && ar[find(v)]) {
			ans += '1';
		} else {
			ans += '0';
		}
	}
	cout << ans;
}

signed main() {
	int T = multidata ? read() : 1;
	while (T--) fake_main();
	return 0;
}

```
