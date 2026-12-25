点分治好题。

## 题目大意
给定一棵树和 $m$ 个点对 $(x_i,y_i)$，求
$$\min_{u=1}^n\max_{i=1}^m\{dis(u,x_i)+dis(u,y_i)\}$$

$n,m\le 10^5$。

## 大体思路
做这道题之前可以先看看 [P7215](https://www.luogu.com.cn/problem/P7215)。

对于本题，考虑让当前分治中心作为枚举的中心点 $u$。暴力 dfs 计算出每个点到 $u$ 的距离 $dis_i$，然后对于所有的 $m$ 个点对，看最大值是多少。

假设取到最大距离的点对集合有 $M=\{i_1,i_2,\cdots,i_k\}$，则
- 如果存在 $i\in M$ 使得 $x_i\to y_i$ 的路径跨过了当前的分治中心 $u$，说明这个最大距离不可能更小（因为已经取到了 $dis(x_i,y_i)$，而 $dis(u,x_i)+dis(u,y_i)\ge dis(x_i,y_i)$）。

- 如果存在 $i,j\in M$ 使得 $x_i,x_j$ 位于**以** $u$ **为根的整棵树**的不同子树中时，使得 $i$ 的贡献减小必然使得 $j$ 的贡献增大，因此此时最大距离也不可能更小了。

对于上述两种情况，直接将当前答案作为最终答案输出即可。否则说明取到最大值的点对全部在 $u$ 的一棵子树里面，那么在这棵子树中枚举新的 $u$ 即可。枚举复杂度与子树大小有关，因此考虑点分治，每次以重心作为分治中心，这样枚举的层数至多是 $O(\log n)$ 层，每层中要求出所有 $n$ 个点到分治中心的距离，还要遍历 $m$ 个点对，复杂度为 $O(m+n)$。

因此总的时间复杂度为 $O((n+m)\log n)$。

注：**以 $u$ 为根的整棵树**是因为有些点可能落在当前分治块以外，这在一般的点分治题目如 P7215 中是不允许的。其时间复杂度：$T(n)=\sum T(sz_v)+O(N)$。因此 P7215 的性质使得如果当前分治块以外有关键点就寄了。

但本题每次只递归一个重心，$T(n)=T(\dfrac n 2)+O(N)$，故复杂度为单 $\log$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(ii,aa,bb) for(re int ii = aa; ii <= bb; ii++)
#define Rep(ii,aa,bb) for(re int ii = aa; ii >= bb; ii--)
typedef long long ll;
typedef unsigned long long ull;
typedef double db;
typedef pair<int, int> PII;
const int maxn = 1e5 + 5;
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
int n, sz[maxn], f[maxn], rt, S, m;
PII a[maxn];
vector <PII> e[maxn];
bool vis[maxn];
inline void findrt(int u, int fa) {
	sz[u] = 1, f[u] = 0;
	for(auto [v, w] : e[u]) {
		if(v == fa || vis[v]) continue;
		findrt(v, u);
		sz[u] += sz[v];
		chkmax(f[u], sz[v]);
	}
	chkmax(f[u], S - sz[u]);
	if(f[u] < f[rt]) rt = u;
}
int dis[maxn], in[maxn], now, ans;
inline void dfs(int u, int fa) {
	in[u] = now;
	for(auto [v, w] : e[u]) {
		if(v == fa) continue;
		dis[v] = dis[u] + w;
		dfs(v, u);
	}
}
inline void solve(int u) {
	vis[u] = 1;
	set<int> st;
	auto calc = [&](int u) {
		dis[u] = 0;
		for(auto [v, w] : e[u]) {
//			if(vis[v]) continue;
			now = v;
			dis[v] = w;
			dfs(v, u);
		}
		int res = 0;
		rep(i, 1, m) {
			auto [x, y] = a[i];
			chkmax(res, dis[x] + dis[y]);
		}
		chkmin(ans, res);
		rep(i, 1, m) {
			auto [x, y] = a[i];
			if(dis[x] + dis[y] < res) continue;
			if(in[x] ^ in[y]) {
				writeln(ans);
				exit(0);
			}
			else st.insert(in[x]);
		}
	};
	calc(u);
	if(st.size() > 1) {
		writeln(ans);
		exit(0);
	}
	else if(st.size() == 1){
		int v = *st.begin();
		if(vis[v]) {
			writeln(ans);
			exit(0);			
		}
		S = sz[v], f[rt = 0] = n + 1;
		findrt(v, u);
		solve(rt);
	}
	else {
		writeln(ans);
		exit(0);
	}
}
int main () {
	read(n); read(m);
	rep(i, 1, n-1) {
		int u, v, w;
		read(u); read(v); read(w);
		e[u].emplace_back(v, w);
		e[v].emplace_back(u, w);
	}
	rep(i, 1, m) {
		int u, v;
		read(u), read(v);
		a[i] = {u, v};
	}
	ans = 2e9;
	S = n, f[rt = 0] = n + 1;
	findrt(1, 0);
	solve(rt);
	
	return 0;
}
```
