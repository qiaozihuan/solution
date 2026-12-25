2026 年第一篇题解！

### 解法

注意到题目中有前缀后缀和 LCP，可以考虑 SA 或者 SAM。这里给出 SAM 的做法。

首先由 SAM 得到的 Parent 树有一个性质：Parent 树上两个点的 LCA 是两点所代表的字符串状态的公共后缀。放到本题，发现这个性质正好可以用上，于是考虑对反串建立 SAM（因为要把最长公共前缀转化为最长公共后缀），求出它的 Parent 树。定义一个 Parent 树上一个点的权值为该点代表的字符串状态的长度，于是问题转化为：给定 Parent 树上的一些点，求这些点两两之间的 LCA 权值和。

注意到 $\sum t$，考虑对这些关键点建出虚树。枚举 LCA，那么对于它的子节点 $u$，$u$ 产生的贡献就是 $u$ 本身的贡献乘上它的子树大小。令 $f_u$ 表示以 $u$ 为根的子树的贡献和，容易得到 $f_u=\sum_{v\in \text{subtree}(u)} f_v\times siz_v$，其中 $siz_v$ 表示 $v$ 的子树大小。那么在虚树上树形 dp 即可。

记住每一次询问过后要清空，还要取模。

时间复杂度 $O(|S|\log|S|+\sum t\log |S|)$。

::::success[Code]
```cpp
#include <bits/stdc++.h>
#define loop(i,a,b) for(int i=(a);~i;i=(b))
#define Mem(a,b) memset ((a),(b),sizeof((a)))
#define eb emplace_back
#define pb push_back
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
constexpr int N = 1e6 + 15;
constexpr ll mod = 23333333333333333ll;

namespace FAST_IO {
//快读快写已为您省略
}
using namespace FAST_IO;

bool MS;

char s[N];
int n, m;
int h[N * 3], k, a[N * 3], L;
int id[N];
vector <int> g[N];//用来建 Parent 树的
ll f[N];
struct SAM {
	int len, lk;
	int trs[26];
	SAM () {len = lk = 0; Mem (trs, 0);}
}sam[N << 1];//SAM
int lst = 1, tot = 1;
int head[N], to[N << 1], nxt[N << 1], idx;//用来建虚树的
int dfn[N], cnt, st[N][30];//O(1) LCA
ll ans;

bool MT;

void insert (int c) {
	int cur = ++ tot;
	sam[cur].len = sam[lst].len + 1;
	int p = lst;
	for (; p && !sam[p].trs[c]; p = sam[p].lk) sam[p].trs[c] = cur;
	if (!p) sam[cur].lk = 1;
	else {
		int q = sam[p].trs[c];
		if (sam[q].len == sam[p].len + 1) sam[cur].lk = q;
		else {
			int now = ++ tot;
			sam[now] = sam[q];
			sam[now].len = sam[p].len + 1;
			for (; p && sam[p].trs[c] == q; p = sam[p].lk) sam[p].trs[c] = now;
			sam[q].lk = sam[cur].lk = now;
		}
	}
	lst = cur;
}//建立 SAM

void add (int u, int v)  {
	to[idx] = v;
	nxt[idx] = head[u];
	head[u] = idx ++;
}

int get (int x, int y) {
	return dfn[x] < dfn[y] ? x : y;
}

void dfs (int u, int fa) {
	dfn[u] = ++ cnt;
	st[dfn[u]][0] = fa;
	for (int v : g[u]) { 
		if (v == fa) continue;
		dfs (v, u);
	}
}

int LCA (int u, int v) {
	if (u == v) return u;
	int x = dfn[u], y = dfn[v];
	if (x > y) swap (x, y);
	int d = __lg (y - x);
	++ x;
	return get (st[x][d], st[y - (1 << d) + 1][d]);
}

bool cmp (int x, int y) {
	return dfn[x] < dfn[y];
}

void build_vt () {
	sort (h + 1, h + k + 1);
	k = unique (h + 1, h + k + 1) - h - 1;
	sort (h + 1, h + k + 1, cmp);
	for (int i = 1; i <= k; ++ i) {
		a[++ L] = h[i];
		if (i > 1) a[++ L] = LCA (h[i - 1], h[i]);
	}
	sort (a + 1, a + L + 1);
	L = unique (a + 1, a + L + 1) - a - 1;
	sort (a + 1, a + L + 1, cmp);
	for (int i = 2; i <= L; ++ i) {
		int lca = LCA (a[i - 1], a[i]);
		add (lca, a[i]);
	}
}//建立虚树

void DF5 (int u) {
	loop (i, head[u], nxt[i]) {
		int v = to[i];
		DF5 (v);
		ans = (ans + f[u] * f[v] % mod * sam[u].len % mod) % mod;
		(f[u] += f[v]) %= mod;
	}
}//树形 dp

int main () {
	Mem (head, -1);
	read (n, m);
	read (s + 1);
	for (int i = n; i; -- i) insert (s[i] - 'a'), id[i] = lst;
	for (int i = 2; i <= tot; ++ i) {
		g[sam[i].lk].eb (i);
	}
	dfs (1, 0);
	for (int j = 1; (1 << j) <= cnt; ++ j) {
		for (int i = 1; i + (1 << j) - 1 <= cnt; ++ i) {
			st[i][j] = get (st[i][j - 1], st[i + (1 << j - 1)][j - 1]);
		}
	}//预处理 ST 表
	while (m --) {
		read (k);
		for (int i = 1; i <= k; ++ i) read (h[i]), h[i] = id[h[i]], f[h[i]] = 1;
		build_vt ();
		ans = 0;
		DF5 (a[1]);
		print (ans % mod, '\n');
		for (int i = 1; i <= L; ++ i) head[a[i]] = -1, f[a[i]] = 0;
		L = idx = 0;
	}
	cerr << "Memory:" << (&MS - &MT) / 1048576.0 << "MB Time:" << clock () << "ms\n";
	return 0;
}
```
::::
