# $O(Dn^2)$ 做法复杂度证明

复杂度分析，朴素换根是一个可删的背包，是 $O(Dn^2)$ 的。

因为换根到 $u$ 的复杂度有
$$sz_u(n-sz_u)=sz_un-sz_u^2$$
$$\le n\sum sz$$
$$=n\sum dep$$
$$\le Dn$$

所以总复杂度 $\le Dn^2$

# $O(n^2)$ 做法

有一个 $n^2$ 的做法。

选定方案构成一颗虚树，要么是只有叶子的虚树，然后再在上面选一个首都，要么把一个叶子当成首都。

称一个选择了 $i$ 个点的虚树为 $i$ 虚树。

要算的其实是只有叶子的 $k-1$ 虚树不包括叶子的 $\sum sz$ 和 $k$ 虚树的叶子的 $\sum sz$，后者其实就是方案数 $\times k$。

考虑计数这样的联通块的形态，发现要么是一个满足 “$u$ 选后 $tr_u$ 内不再选”的虚树，要么 $u$ 是一个选择点，其下有一个上述结构。


考虑 $dp$，每次在这样的联通块的 LCA 算答案。

设 $f_{u, i}$ 为 $u$ 子树内的 $i$ 虚树的 $\sum sz + d$，$d$ 为虚树到 $u$ 的距离，这部分目前是不在虚树内的点，但是在祖先合并时会被算进去。  
然后 $g_{u,i}$ 为上述的方案数。

考虑转移，设 $(u, i)\leftarrow(u, j),(v, i-j)$，设两个辅助数组，那么有 
$$tf_{u,i}\leftarrow \sum_{j=1}^{i-1} f_{u,j}\times g_{v, i-j}+g_{u,j}\times f_{v,i-j}(i\ge 1)$$
$$tg_{u,i}\leftarrow \sum_{j=1}^{i-1}g_{u, j}\times g_{v, i-j}(i\ge 1)$$
上面的转移是算贡献，也就是左边枚举一个方案，右边枚举一个方案，贡献可以分开算，同时要保证两边都选了点，否则也不会在 $u$ 处合并。而在合并之后，$d$ 都是 $0$，所以很对。

算完这些之后可以得到最终方案的 LCA 在 $u$ 处的答案，令
$$A_i\leftarrow\sum_{i=1}^{sz_u} tf_{u, i}$$
$$B_i\leftarrow\sum_{i=1}^{sz_u} tg_{u,i}$$

然后再考虑从 $u,v$ 处继承一边的转移
$$f_{v,i}+g_{v, i}\rightarrow tf_{u,i}$$
$$g_{v, i}\rightarrow tg_{u, i}$$




合并完所有 $v$ 之后，再考虑选 $u$，此时要么 $u$ 内没有选，可以令 $g_{u,1}\leftarrow g_{u,1}+1$。然后还要算 $u$ 选了而某个子树 $v$ 内还有一个无祖先关系的结果的贡献，那么枚举 $v$。
$$f_{v,i}\rightarrow A_{i+1}$$
$$g_{v,i}\rightarrow B_{i+1}$$

最后处理一下 $B_1 = n$ 的边界，答案有
$$ans_k = A_{k-1} + B_{k}\times k $$

复杂度通过树形背包的严格上下界做到 $O(n^2)$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
//#define int long long
#define DEBUG(x, y) (cerr << #x << ": " << (x) <<(y))

constexpr int MAXN = 3e3+10, MAXE = 6e3+10;
constexpr int MOD = 1e9+7;
int n;
int tot, head[MAXN], nxt[MAXE], to[MAXE];
int f[MAXN][MAXN], g[MAXN][MAXN];
int tf[MAXN][MAXN], tg[MAXN][MAXN]; // 辅助转移 
int sz[MAXN];
int ans1[MAXN], ans2[MAXN]; // 1->sz 2->内部 

void adde(int u, int v) {
	to[tot] = v;
	nxt[tot] = head[u];
	head[u] = tot++;
}

void dfs(int x, int fa) { // 算中空的方案 
	sz[x] = 1; // 先不选u 
	for (int ei = head[x], v; ~ei; ei = nxt[ei])
		if ((v=to[ei]) != fa) {
			dfs(v, x);
			for (int i = 1; i<=sz[x]+sz[v]; i++) tf[x][i] = tg[x][i] = 0;
			for (int i = 1; i<=sz[x]+sz[v]; i++)
				for (int j = max(1, i-sz[v]); j<i && j <= sz[x]; j++) { // 此时转移出来的部分会算进答案
					tf[x][i] = (tf[x][i] + ( ( (LL)f[x][j] * g[v][i-j]) % MOD + ( (LL)g[x][j] * f[v][i-j]) % MOD) % MOD) % MOD;
					tg[x][i] = (tg[x][i] + (LL)g[x][j] * g[v][i-j] % MOD) % MOD;
				}
			for (int i = 1; i<=sz[x]+sz[v]; i++) {
				ans1[i] = (ans1[i] + tf[x][i]) % MOD; // 此时会触碰在x处 
				ans2[i] = (ans2[i] + tg[x][i]) % MOD; // 算i的方案数	
			}
			for (int i = 1; i<=sz[x]+sz[v]; i++) {
				tf[x][i] = (f[x][i] + tf[x][i]) % MOD;
				tg[x][i] = (g[x][i] + tg[x][i]) % MOD;
			}
			for (int i = 1; i<=sz[v]; i++) {
				tf[x][i] = (tf[x][i] + f[v][i]) % MOD;
				tf[x][i] = (tf[x][i] + g[v][i]) % MOD; // 要多！ 
				tg[x][i] = (tg[x][i] + g[v][i]) % MOD;
			}
			for (int i = 1; i<=sz[x]+sz[v]; i++)
				f[x][i] = tf[x][i], g[x][i] = tg[x][i];
			sz[x] += sz[v];
		}
	g[x][1] = (g[x][1] + 1) % MOD; // 只选x
	for (int ei = head[x], v; ~ei; ei = nxt[ei])
		if ((v=to[ei]) != fa) { // 考虑钦定这方向的选 
			for (int i = 1; i<=sz[v]; i++)  {
				ans1[i+1] = (ans1[i+1] + f[v][i]) % MOD;
				ans2[i+1] = (ans2[i+1] + g[v][i]) % MOD;
			}
		} 
}

int main() {
	ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
	memset(head, -1, sizeof(head));
	cin >> n;
	for (int i = 1, u, v; i<n; i++) {
		cin >> u >> v;
		adde(u, v); adde(v, u);
	}
	dfs(1, 0);
	ans2[1] = n; // 边界 
	for (int i = 2; i<=n; i++)
		ans2[i] = (LL) i * ans2[i] % MOD;
	for (int i = 1; i<=n; i++)
		cout << ((ans2[i] + ans1[i-1]) % MOD) % MOD << ' ';
	return 0;
}
```


>计数 $dp$，若你知道你要算什么，你就可以算；若你不知道你要算什么，你就算不了。
>——沃兹基硕德
