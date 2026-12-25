## solution

首先有一个关键观察，当一个树是轴对称时，树的重心一定在对称轴上，证明很显然：因为对称轴上的点到对称轴两边的大小一致，这满足重心的性质。

接下来有几种分类讨论：

1. 树仅有一个重心，将子结点的对应的子树转为哈希，其中存在奇数个的哈希值有 $x$ 种。若 $x=0$ 则树一定轴对称；若 $x\in\{1,2\}$ 且这 $x$ 个子结点的子树轴对称则树一定轴对称，否则不是轴对称；若 $x>2$ 则树不是轴对称。
2. 树有两个重心，有两种独立的情况。若两个重心的边被对称轴平分，则只需要这两个重心衍生的子树相同即可；若两个重心的边是对称轴，则需要这两个重心衍生出的子树都轴对称。

对于一个有根的子树如何判断其轴对称？若其子结点的子树转化为哈希，其中存在奇数个的哈希值有 $x$ 种。若 $x=0$ 则这个子树是轴对称；若 $x=1$ 则从这一个子结点的子树递归求解。

最后就是有根树的树哈希，因为子树中子结点对应子树哈希的顺序无关，只需要全部加起来即可，但是因为最后要算上子树根结点的权值，所以对于子结点子树哈希值进行一个偏移再求和即可。

## code

再代码中，函数 `dfs1` 用于求重心，函数 `dfs2` 用于求有根树的哈希值，函数 `check` 用于判断有根树是否轴对称，函数 `check2` 用于解决树有一个重心的情况。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define int long long
using namespace std;
using ull = unsigned __int128; 
const int maxn = 1e4 + 5, inf = 1e18;
int n, f[maxn], siz[maxn], A, B;
vector <int> G[maxn];
char col[maxn];
ull ha[maxn], rnd[26];
#define sym1 (cout << "Case #" << Case << ": SYMMETRIC\n", void())
#define sym0 (cout << "Case #" << Case << ": NOT SYMMETRIC\n", void())
inline ull X(ull x) { return x ^= x << 13, x ^= x >> 7, x ^= x << 17; } 
void dfs1(int u, int fa) {
	f[u] = 0, siz[u] = 1;
	for (int v : G[u]) if (v != fa)
		dfs1(v, u), siz[u] += siz[v],
		f[u] = max(f[u], siz[v]);
	f[u] = max(f[u], n - siz[u]);
	return;
}
void dfs2(int u, int fa) {
	ha[u] = rnd[col[u] - 'A'];
	for (int v : G[u]) if (v != fa)
		dfs2(v, u), ha[u] += X(ha[v]);
	return;
}
bool check(int u, int fa) {
	map <ull, int> mp;
	for (int v : G[u]) if (v != fa)
		mp[ha[v]]++;
	int cnt = 0, p = 0; ull pos = 0;
	for (pair <ull, int> tmp : mp)
		if (tmp.se & 1) cnt++, pos = tmp.fi;
	if (cnt == 0) return true;
	if (cnt > 1) return false;
	for (int v : G[u]) if (v != fa)
		if (ha[v] == pos) p = v;
	return check(p, u);
}
bool check2(int u, int cnt = 0) {
	map <ull, int> mp;
	for (int v : G[u]) mp[ha[v]]++;
	for (pair <ull, int> tmp : mp) {
		if (!(tmp.se & 1)) continue;
		if (++cnt > 2) return false;
		for (int v : G[u]) if (ha[v] == tmp.fi) {
			if (!check(v, u)) return false;
			break;
		}
	}
	return true;
}
void solve(int Case, int minn = inf) {
	cin >> n;
	for (int i = 1; i <= n; i++) G[i].clear();
	for (int i = 1; i <= n; i++) cin >> col[i];
	for (int i = 1, u, v; i < n; i++) cin >> u >> v, G[u].push_back(v), G[v].push_back(u);
	dfs1(1, 0), A = B = 0;
	for (int i = 1; i <= n; i++) minn = min(minn, f[i]);
	for (int i = 1; i <= n; i++) if (minn == f[i])
		if (!A) A = i; else if (!B) B = i;
	if (B == 0) 
		return dfs2(A, 0), (check2(A, 0)? sym1 : sym0);
	dfs2(A, B), dfs2(B, A);
	return ha[A] == ha[B] || (check(A, B) && check(B, A)) ? sym1 : sym0;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0); 
	mt19937 rng(time(0));
	for (int i = 0; i < 26; i++) for (int s = 0; s < 128; s++)
		rnd[i] |= ((unsigned __int128)(rng() & 1) << s);
	int T; cin >> T; for (int i = 1; i <= T; i++) solve(i);
	return 0;
}
```
