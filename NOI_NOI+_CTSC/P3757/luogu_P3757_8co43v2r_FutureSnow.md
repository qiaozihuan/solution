本题是[P4099](https://www.luogu.com.cn/problem/P4099)的加弱版（这题需要 $O(n^2)$，而本题 $O(n^3)$ 就能过，本题解会提到 $O(n^2)$ 做法，双倍经验请自行领取）。

按照题目给出的大于号和小于号连有向边，不难发现如果把有向边改成无向边，则建出的图是一棵树（本题是完全二叉树，参考线段树的建法），题目要求的就是这个树形结构上不同拓扑序的数量。

考虑 $\texttt{DP}$。设 $f_{a,k}$ 表示结点 $a$ 在其子树中的拓扑序排在第 $k$ 位的方案数。不难想到可以自叶子节点向上合并。考虑将子树 $y$ 并入子树 $x$ 的转移。由于 我们固定了 $x$ 这一个结点在拓扑序中的位置，所以我们可以计算 $x$ 之前和之后元素的组合数。枚举 $x$ 子树中有 $i$ 个结点在 $x$ 或 $x$ 之前（注意这里包含 $x$），$y$ 子树中有 $j$ 个在 $x$ 之前（注意这里不包含 $x$），则可以计算对 $f_{x, i + j}$ 的贡献：
$$\sum_k{\binom{i + j - 1}{j}\binom{s_x + s_y - i - j}{s_y - j}} f_{y,k} f_{x,i}$$
+ 如果是结点 $x$ 连向结点 $y$，则 $k$ 取值范围为 $1 \le k \le j$。
+ 如果是结点 $y$ 连向结点 $x$，则 $k$ 取值范围为 $j + 1 \le k \le s_y$。

其中 $s_a$ 表示子树 $a$ 的大小。这样计算的时间复杂度是 $O(n^3)$，可以通过本题。

观察到无论边的方向是什么，$k$ 的取值范围都是一段连续的区间，于是我们可以预先计算前缀和，减少一维时间复杂度，最终时间复杂度为 $O(n^2)$。

一些细节看代码注释。
```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;
const int mod = 1e9 + 7;
int n, ans, f[110][110], sz[110], c[110][110], g[110] /*g[]是临时存储贡献的数组，防止原状态被覆盖*/ , sum[110];
char ch[110];
struct edge{
	int next, to, w; // w 表示箭头方向，由于转移需要，不能只建单向边 
}e[210];
int ne, head[1010];

inline void AE(int from, int to, int w){
	e[++ne] = (edge){head[from], to, w};
	head[from] = ne;
}

void dfs(int x, int fa){
	f[x][1] = 1; sz[x] = 1;
	for(int p = head[x]; p; p = e[p].next){
		int y = e[p].to, w = e[p].w;
		if(y == fa) continue;
		dfs(y, x);
		int num = sz[x] + sz[y];
		for(int i = 1; i <= sz[y]; i++) sum[i] = (sum[i - 1] + f[y][i]) % mod; //这里计算前缀和 
		for(int i = 1; i <= num; i++) g[i] = 0;
		for(int i = 1; i <= sz[x]; i++){
			for(int j = 0; j <= sz[y]; j++){ //不同方向边的转移 
				if(!w) g[i + j] = (g[i + j] + c[i + j - 1][j] * c[num - i - j][sz[y] - j] % mod * sum[j] /*用前缀和代替原数组求和，下同*/ % mod * f[x][i] % mod) % mod;
				else g[i + j] = (g[i + j] + c[i + j - 1][j] * c[num - i - j][sz[y] - j] % mod * (sum[sz[y]] - sum[j]) % mod * f[x][i] % mod) % mod;
			}
		}
		for(int i = 1; i <= num; i++) f[x][i] = g[i];
		sz[x] += sz[y];
	}
}

inline void comb(){
	for(int i = 0; i <= 105; i++){
		c[i][0] = 1;
		for(int j = 1; j <= i; j++) c[i][j] = (c[i - 1][j - 1] + c[i - 1][j]) % mod;
	}
}

signed main (){
	cin >> n >> ch + 2;
	for(int i = 2; i <= n; i++){
		int w = (ch[i] == '>' ? 0 : 1);
		AE(i / 2, i, w);
		AE(i, i / 2, w ^ 1);
	}
	comb();
	dfs(1, 0); 
	for(int i = 1; i <= n; i++) ans = (ans + f[1][i]) % mod;
	cout << (ans + mod) % mod << endl; //答案可能在模 mod 意义下是负数 
	return 0;
}
```
