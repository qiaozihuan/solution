# 分析
定义根结点为 $1$，深度为 $0$。

很明显深度大于 $k$ 的结点于我们无用。本题就是询问我们能不能通过某种策略堵住所有深度为 $k$ 的结点（后面我们称其为叶子结点）。我们考虑什么情况对于小 D 最劣，很明显是$\frac{n-1}{k}$ 条深度 $k$ 为的链。而若此时 $\frac{n-1}{k}\leq k$ 即 $k^2+1\geq n$，那么小 D 必胜（因为他一定可以在规定时间内把所有链全都堵死）。类似的，对于所有情况若 $k\geq \sqrt n$，都是小 D 必胜。

剩下的情况 $k$ 都不大于 $20$，考虑状压 dp。我们首先可以发现一个关键性质：每层结点最多有一个会被小 D 标记。证明：由于小 S 所在结点的深度单调递增，小 D 只会在小 S 到达当前深度 $i$ 之前标记该深度。而如果小 D 在小 S 到达深度 $i-1$ 之前标记深度 $i$，把此时小 D 标记的结点上移一层肯定不劣。简而言之，小 D 标记的深度只会是这样：$1,2,\cdots k$。

有了这个性质，我们就将问题转化为了每层选一个点并覆盖其子树内所有叶子结点，问能不能覆盖所有叶子结点。我们先对叶子结点按 dfs 序重新编号为 $[1,tot]$。设 $f_S$ 表示已经选了深度集合为 $S$，能覆盖 $[1,f_S]$ 的叶子结点。我们预处理 $tr_{i,j}$ 表示深度为 $i$ 的结点的子树内叶子结点 $j$ 的最大与其在同一深度为 $i$ 的结点的子树内的叶子结点编号。什么意思呢，就是如果某一个结点 $u$ 能覆盖 $[l_u,r_u]$ 的叶子结点，那么 $tr_{dep_u,[l_u,r_u]}$ 都是 $r_u$。

那么 $f_{S\cup\{x\}}=\max(f_S,tr_{x,f_S+1})$。最后判断是否 $\exist S,f_S=tot$。时间复杂度 $O(k2^k)$。
# 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 405, M = 21;
int n, k, dep[N], tr[M][N]; vector <int> e[N];
int f[(1<<M)], l[N], r[N], cnt;
void dfs(int u, int fa) {
	if(dep[u] == k) { cnt++, l[u] = cnt, r[u] = cnt, tr[k][cnt] = cnt; return ; }
	l[u] = cnt + 1;
	for(auto v : e[u]) if(v != fa) { dep[v] = dep[u] + 1; dfs(v, u); }
	r[u] = cnt;
	for(int i = l[u]; i <= r[u]; i++) tr[dep[u]][i] = r[u];
}
int main() {
	scanf("%d%d", &n, &k);
	if(k > 19) { printf("DA\n"); return 0; }
	for(int i = 1; i < n; i++) { int u, v; scanf("%d%d", &u, &v); e[u].push_back(v); e[v].push_back(u); }
	dfs(1, 0);
	for(int mask = 0; mask < (1 << k); mask++) {
		if(f[mask] == cnt) { printf("DA\n"); return 0; }
		for(int i = 1; i <= k; i++)
			if(!(mask & (1 << (i - 1)))) f[mask|(1<<(i-1))] = max(f[mask|(1<<(i-1))], tr[i][f[mask]+1]);
	}
	printf("NE\n");
	return 0;
}
```
