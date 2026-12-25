如果任意一组操作次数 $\leq O(n \log n)$ 的方案都可以得分，则我们可以按 DSU on Tree 的操作方式给出一组合法方案。

~~可惜交上去[一分没有](https://loj.ac/s/2004523) /ng~~

------------

直接思考构造方式是没有出路的，考虑一组最优方案中 activate 序列的性质。设之为 $p_1, p_2, \cdots, p_n$。

- **相邻操作次数**：若 $p_i, p_{i + 1}$ 无祖先后代关系，则从 $i$ 到 $i + 1$ 的操作次数为 $size_{p_i} + size_{p_{i + 1}}$；否则，操作次数为 $|size_{p_i} - size_{p_{i + 1}}|$。

由此，我们尝试给出哪些 $p$ 一定不优。

- **祖先后代链**：若 $p_i, p_{i + 1}$ 有祖先后代关系（不妨设 $p_i$ 为 $p_{i + 1}$ 的祖先），则 $fa_{p_{i + 1}} = p_i$ 不劣。

证明：若不然，将 $p_i \to p_{i + 1}$ 路径上的点插入 $p_i, p_{i + 1}$ 间，这样显然不劣。

自然地，想到我们可以将 $p$ 分段，使得段内相邻点有祖先后代关系，而段间无。

- **路径形态**：每段只可能是祖先 $-$ 后代的直链（$\mathcal{P}$）或 $u - \operatorname{lca}(u, v) - v$ 的两段直链拼接（$\mathcal{Q}$）。

证明：由相邻点有祖先后代关系不难归纳。

- **路径端点**：若 $\mathcal{P}$，则后代为一个叶子；若 $\mathcal{Q}$，则 $u, v$ 均为叶子。
- **路径对答案的贡献**：路径上最浅点 $size$ 乘 $2$。

于是考虑 dp，设 $f_u$ 表示 $u$ 为一条祖先 $-$ 后代直链上端时 $u$ 子树内的答案，$g_u$ 表示 $u$ 为某个 $\operatorname{lca}(u, v)$ 时 $u$ 子树内的答案，$h_u$ 表示 $u$ 子树内的答案。

转移略去，唯一需要注意的地方是我们可以既不继承儿子的直链，也不为某个 $\operatorname{lca}(u, v)$，而是选择一个 $size$ 最大的儿子，在其 deactivate 前插入 $u$ 子树中其他部分并达成 $u$ 的目标。

~~如果不注意这一点会 [WA 33pts](https://loj.ac/s/2004539)。~~

时间复杂度为 $O(n)$。

代码：
```cpp
#include <stdio.h>

typedef long long ll;

typedef struct {
	int nxt;
	int end;
} Edge;

int cnt = 0;
int head[200007], size[200007];
ll dp1[200007], dp2[200007], dp3[200007];
Edge edge[200007];

inline void add_edge(int start, int end){
	cnt++;
	edge[cnt].nxt = head[start];
	head[start] = cnt;
	edge[cnt].end = end;
}

inline int max(int a, int b){
	return a > b ? a : b;
}

inline ll min(ll a, ll b){
	return a < b ? a : b;
}

void dfs(int u){
	size[u] = 1;
	if (head[u] == 0){
		dp1[u] = dp3[u] = 2;
		dp2[u] = 0x7fffffffffffffffll;
		return;
	}
	if (edge[head[u]].nxt == 0){
		int x = edge[head[u]].end;
		dfs(x);
		size[u] += size[x];
		dp1[u] = dp1[x] + 2;
		dp2[u] = 0x7fffffffffffffffll;
		dp3[u] = dp3[x] + 2;
		return;
	}
	int max_size = 0;
	ll sum = 0, min_val = 0x7fffffffffffffffll, cmin_val = 0x7fffffffffffffffll;
	for (int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		ll y, z;
		dfs(x);
		size[u] += size[x];
		max_size = max(max_size, size[x]);
		y = dp3[x];
		sum += y;
		z = -y + dp1[x] - size[x] * 2;
		if (min_val > z){
			cmin_val = min_val;
			min_val = z;
		} else if (cmin_val > z){
			cmin_val = z;
		}
		dp3[u] += dp3[x];
	}
	dp1[u] = sum + min_val + size[u] * 2;
	dp2[u] = dp1[u] + cmin_val;
	dp3[u] = min(dp3[u] + (size[u] - max_size) * 2, min(dp1[u], dp2[u]));
}

int main(){
	int n;
	ll ans = 0;
	scanf("%d", &n);
	for (int i = 2; i <= n; i++){
		int p;
		scanf("%d", &p);
		add_edge(p, i);
	}
	dfs(1);
	printf("%lld", dp3[1]);
	return 0;
}
```
