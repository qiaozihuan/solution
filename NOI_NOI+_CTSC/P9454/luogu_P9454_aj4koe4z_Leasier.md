### 测试点 $3 \sim 5$：$m = n - 1$ 即原图为一棵树
对于求“期望第几个访问到”、“期望排名”之类的问题，我们可以考虑：

- 设我们在求 $u$ 第几个访问到。
- 答案为 $\displaystyle\sum_i P(rk_i \leq rk_u)$。

对本题而言：

- 对于 $1 \to fa_u$ 路径上的所有点 $v$，$rk_v \leq rk_u$ 一定成立。
- 对于 $u$ 子树中除 $u$ 以外的点 $v$，$rk_v > rk_u$ 一定成立。
- 对于其他点 $v$，是否成立取决于国王在 $lca(u, v)$ 处先走 $u$ 所在子树还是 $v$ 所在子树，于是 $P(rk_v \leq rk_u) = \frac{1}{2}$。

进而可以得到 $u$ 的答案为 $\frac{n + depth_u - size_u + 1}{2}$，这里 $depth_1 = 1$。

处理出深度和子树大小后即可 $O(n)$ 求解。
### 一般情况
考虑这张图的性质。

看到“任何两个城市之间的路径至多只有一条不经过首都”，考虑**把 $1$ 删掉**，此时任意两点间至多只有一条简单路径，即删后原图变成了**森林**。

对于这片森林中的一棵树 $T$，考虑抓出原图中所有 $1 \to u, u \in T$ 的点 $u$（我们称这样的 $u$ 为关键点），设 $cnt(T)$ 表示 $T$ 中关键点的数量，则对于每个 $u$，我们都有 $\frac{1}{cnt(T)}$ 的概率以它为根。在树的算法的基础上换根 dp 即可。

接下来考虑两棵树 $T_1, T_2$ 的点间的贡献，则我们有 $\frac{cnt(T_2)}{cnt(T_1) + cnt(T_2)}$ 的概率先遍历完 $T_2$，且贡献为 $|T_2|$。注意到不同的 $cnt(T)$ 有 $O(\sqrt{n})$ 个，于是我们暴力枚举两个不同的 $cnt(T)$ 即可。

综上，时间复杂度为 $O(n + m)$。

代码：
```cpp
#include <stdio.h>

typedef long long ll;

typedef struct {
	int nxt;
	int end;
} Edge;

const int mod = 998244353, inv2 = 499122177;
int cnt = 0;
int head[500007], belong[500007], fa[500007], size[500007], dp1[500007], dp2[500007], dp3[500007], dp4[500007], bucket[500007], sum[500007], item[1007], ref[500007];
ll inv[1000007], cross1[1007], cross2[500007];
bool mark[500007], vis[500007];
Edge edge[1000007];

inline void init(int n){
	inv[0] = inv[1] = 1;
	for (register int i = 2; i <= n; i++){
		inv[i] = mod - (mod / i) * inv[mod % i] % mod;
	}
}

inline int read(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

inline void add_edge(int start, int end){
	cnt++;
	edge[cnt].nxt = head[start];
	head[start] = cnt;
	edge[cnt].end = end;
}

void dfs1(int u, int father, int bel){
	vis[u] = true;
	belong[u] = bel;
	fa[u] = father;
	size[u] = 1;
	if (mark[u]) dp1[u] = 1;
	for (register int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		if (x != father){
			dfs1(x, u, bel);
			size[u] += size[x];
			dp1[u] += dp1[x];
			dp2[u] = (dp2[u] + dp2[x] + dp1[x]) % mod;
		}
	}
}

void dfs2(int u){
	for (register int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		if (x != fa[u]){
			dp3[x] = dp3[u] + (dp1[u] - dp1[x]);
			dp4[x] = ((dp4[u] + dp3[u] + (dp2[u] - dp2[x] - dp1[x]) + (dp1[u] - dp1[x])) % mod + mod) % mod;
			dfs2(x);
		}
	}
}

int main(){
	int n = read(), m = read(), cnt = 0;
	init((n - 1) * 2);
	for (register int i = 1; i <= m; i++){
		int u = read(), v = read();
		if (u == 1){
			mark[v] = true;
		} else if (v == 1){
			mark[u] = true;
		} else {
			add_edge(u, v);
			add_edge(v, u);
		}
	}
	for (register int i = 2; i <= n; i++){
		if (!vis[i]){
			dfs1(i, 0, i);
			dfs2(i);
			bucket[dp1[i]]++;
			sum[dp1[i]] += size[i];
		}
	}
	for (register int i = 1; i < n; i++){
		if (bucket[i] > 0){
			cnt++;
			item[cnt] = i;
			ref[i] = cnt;
		}
	}
	for (register int i = 1; i <= cnt; i++){
		for (register int j = 1; j <= cnt; j++){
			cross1[i] = (cross1[i] + sum[item[j]] * (item[j] * inv[item[i] + item[j]] % mod) % mod) % mod;
		}
	}
	for (register int i = 2; i <= n; i++){
		if (belong[i] == i) cross2[i] = ((cross1[ref[dp1[i]]] - (ll)size[i] * inv2 % mod) % mod + mod) % mod;
	}
	printf("1 ");
	for (register int i = 2; i <= n; i++){
		ll val = (ll)dp3[i] * size[i] % mod;
		if (mark[i]) val = (val + size[belong[i]]) % mod;
		for (register int j = head[i]; j != 0; j = edge[j].nxt){
			int x = edge[j].end;
			if (x != fa[i]) val = (val + (ll)dp1[x] * (size[belong[i]] - size[x]) % mod) % mod;
		}
		printf("%lld ", (((size[belong[i]] + (dp2[i] + dp4[i] - val) * inv[dp1[belong[i]]] % mod) * inv2 % mod + cross2[belong[i]] + 2) % mod + mod) % mod);
	}
	return 0;
}
```
