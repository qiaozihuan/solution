首先不难发现确定根时，$SG_r(u)$ 为以 $r$ 为根时 $u$ 子树内最大深度（这里深度不包括 $u$ 自己）。

于是我们就不难写出一个 $O(n(n + m))$ 暴力了：换根预处理 SG 函数，修改时维护以每个点为根的 SG 值 $f_u$，查询时求 $f_u > SG_u(u)$ 的 $u$ 个数即可。

不妨来思考一下哪些东西束缚了我们的时间复杂度：

- 换根。
- 临域计数。

不妨一开始钦定 $1$ 为根，则以 $u$ 为根的 SG 值包括：

- $f_1$。
- 修改 $f_1, f_u$ 不同的部分，这部分包括 $1 \to u$ 路径上的所有点，即 $\operatorname{xor}_{\text{v 在 1 到 u 的路径上且 v 出现奇数次}} (f_u(v) \operatorname{xor} f_1(v))$。

考虑把两部分分开维护。

- $f_1(v)$ 的贡献在翻转一个点的状态时进行一个子树异或即可。
- 换根 dp 求出外子树的情况，$f_u(v)$ 的贡献在翻转一个点 $u$ 的状态时还需要讨论一下那个**唯一**的 SG 值最大的子树（可能不存在），其他部分的贡献只会来自 $u$ 的外子树和 SG 值最大的子树。**这里不维护 $u$ 自己的情况，因为它作为根的情况我们需要最后单独处理。**

在以上的基础上，如果查询依然直接暴力，我们只需要进行两次单点查询。于是我们开两棵树状数组维护区间异或、单点查询即可。

现在我们来考虑邻域计数的问题。首先暴力判掉 $u, fa_u$ 的查询。

剩下的儿子看上去是不便于直接维护的，由于它们跟 $u$ 有着不小的关系，不妨尝试在 $f_u$ 的基础上增删一些项得到一个儿子 $v$ 的 $f_v$：

- 如果 $u$ 被计入贡献，删掉 $SG_u(u)$ 并加入 $SG_v(u)$。
- 如果 $v$ 被计入贡献，删掉 $SG_1(v)$ 并加入 $SG_v(v)$。
- 如果 $u$ 被计入贡献，加入 $SG_v(u)$。

于是 $f_v = f_u \operatorname{xor} [\text{u 出现奇数次}](SG_v(u) \operatorname{xor} SG_u(u)) \operatorname{xor} [\text{v 出现奇数次}](SG_v(v) \operatorname{xor} SG_1(v))$。

现在我们要判断 $f_v > SG_v(v)$ 是否成立，但两边都有 $SG_v(v)$，左边还有一个 $SG_v(u)$，看上去不是很好搞。

注意到如果 $v$ 不是那个**唯一**的 SG 值最大的儿子，则 $SG_v(v), SG_v(u)$ 恒定，则我们把那个儿子单独抓出来讨论，把剩下儿子的 $[\text{v 出现奇数次}](SG_v(v) \operatorname{xor} SG_1(v))$ 放进一棵 01-Trie 维护、查询时在上面一边走一边统计贡献即可。时间复杂度为 $O((n + m) \log n)$。

代码：
```cpp
#include <stdio.h>

typedef struct {
	int nxt;
	int end;
} Edge;

inline int lowbit(int x){
	return x & (-x);
}

typedef struct {
	int tree[1000007];
	
	inline void do_xor(int n, int x, int k){
		while (x <= n){
			tree[x] ^= k;
			x += lowbit(x);
		}
	}
	
	inline void do_xor(int n, int l, int r, int k){
		do_xor(n, l, k);
		do_xor(n, r + 1, k);
	}
	
	inline int get_xor(int x){
		int ans = 0;
		while (x > 0){
			ans ^= tree[x];
			x -= lowbit(x);
		}
		return ans;
	}
} BIT;

typedef struct {
	int cnt;
	int son[7];
} Node;

int cnt = 0, trie_id = 0, global_sg = 0;
BIT bit1, bit2;
int head[1000007], a[1000007], in[1000007], fa[1000007], sg1[1000007], max_pos[1000007], cmax_pos[1000007], hs[1000007], out[1000007], root_sg[1000007], sg2[1000007], root[1000007];
bool vis[1000007];
Edge edge[2000007];
Node tree[21000007];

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

inline int max(int a, int b){
	return a > b ? a : b;
}

void dfs1(int u, int father, int &id){
	in[u] = ++id;
	fa[u] = father;
	for (register int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		if (x != father){
			dfs1(x, u, id);
			sg1[u] = max(sg1[u], sg1[x] + 1);
			if (max_pos[u] == 0 || sg1[max_pos[u]] < sg1[x]){
				cmax_pos[u] = max_pos[u];
				max_pos[u] = x;
			} else if (cmax_pos[u] == 0 || sg1[cmax_pos[u]] < sg1[x]){
				cmax_pos[u] = x;
			}
			if (hs[u] == 0 || sg1[hs[u]] < sg1[x]){
				hs[u] = x;
			} else if (sg1[hs[u]] == sg1[x]){
				hs[u] = 0;
			}
		}
	}
	out[u] = id;
}

void dfs2(int u){
	root_sg[u] = max(sg1[u], sg2[u]);
	for (register int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		if (x != fa[u]){
			if (max_pos[u] == x){
				if (cmax_pos[u] == 0){
					sg2[x] = sg2[u] + 1;
				} else {
					sg2[x] = max(sg2[u], sg1[cmax_pos[u]] + 1) + 1;
				}
			} else {
				sg2[x] = max(sg2[u], sg1[u]) + 1;
			}
			dfs2(x);
		}
	}
}

inline void add(int &root, int x, int k){
	int cur;
	if (root == 0) root = ++trie_id;
	cur = root;
	for (register int i = 19; i >= 0; i--){
		int ch = x >> i & 1;
		tree[cur].cnt += k;
		if (tree[cur].son[ch] == 0) tree[cur].son[ch] = ++trie_id;
		cur = tree[cur].son[ch];
	}
	tree[cur].cnt += k;
}

inline void flip(int x, int n){
	if (fa[x] != 0 && x != hs[fa[x]]){
		if (!vis[x]){
			add(root[fa[x]], 0, -1);
			add(root[fa[x]], sg1[x] ^ root_sg[x], 1);
		} else {
			add(root[fa[x]], sg1[x] ^ root_sg[x], -1);
			add(root[fa[x]], 0, 1);
		}
	}
	vis[x] = !vis[x];
	global_sg ^= sg1[x];
	bit1.do_xor(n, in[x], out[x], sg1[x]);
	bit2.do_xor(n, in[x] + 1, out[x], root_sg[x]);
	if (hs[x] != 0){
		if (cmax_pos[x] == 0){
			bit2.do_xor(n, in[hs[x]], out[hs[x]], sg2[x] ^ root_sg[x]);
		} else {
			bit2.do_xor(n, in[hs[x]], out[hs[x]], max(sg2[x], sg1[cmax_pos[x]] + 1) ^ root_sg[x]);
		}
	}
}

inline int do_query(int x){
	return global_sg ^ bit1.get_xor(in[x]) ^ bit2.get_xor(in[x]) ^ (vis[x] ? root_sg[x] : 0);
}

inline int get_cnt(int root, int x, int y){
	int cur = root, ans = 0;
	for (register int i = 19; i >= 0 && cur != 0; i--){
		int ch2 = y >> i & 1, ch1 = x >> i & 1;
		if (ch2 == 0) ans += tree[tree[cur].son[ch1 ^ 1]].cnt;
		cur = tree[cur].son[ch1 ^ ch2];
	}
	return ans;
}

inline int query(int x){
	int qx = do_query(x), ans = 0;
	if (qx > root_sg[x]) ans++;
	if (fa[x] != 0 && do_query(fa[x]) > root_sg[fa[x]]) ans++;
	if (hs[x] != 0 && do_query(hs[x]) > root_sg[hs[x]]) ans++;
	if (cmax_pos[x] != 0) ans += get_cnt(root[x], qx, root_sg[cmax_pos[x]]);
	return ans;
}

void write(int n){
	if (n >= 10) write(n / 10);
	putchar(n % 10 + '0');
}

int main(){
	int id = read(), n = read(), m = read(), dfn_id = 0;
	for (register int i = 1; i < n; i++){
		int u = read(), v = read();
		add_edge(u, v);
		add_edge(v, u);
	}
	for (register int i = 1; i <= n; i++){
		a[i] = read();
	}
	dfs1(1, 0, dfn_id);
	dfs2(1);
	for (register int i = 1; i <= n; i++){
		if (fa[i] != 0 && i != hs[fa[i]]) add(root[fa[i]], 0, 1);
	}
	for (register int i = 1; i <= n; i++){
		if (a[i] % 2 == 1) flip(i, dfn_id);
	}
	for (register int i = 1; i <= m; i++){
		int x = read(), y = read();
		flip(x, dfn_id);
		write(query(y));
		putchar('\n');
	}
	return 0;
}
```
