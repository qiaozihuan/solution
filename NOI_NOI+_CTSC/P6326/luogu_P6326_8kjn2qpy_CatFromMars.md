第一次接触到利用 dfs 序做的树上背包鸭，给大蛇们磕头了。

我们很容易想到这样一个暴力：对于每个点为根暴力跑一遍树上有依赖背包。朴素的树上背包时候，虽然 $u$ 点上我们要跑一个多重背包，但是这个并不太重要，单调队列一下这个是 $O(nm)$ 的。重点在于合并 $u$ 的儿子，这个怎么做都要做 $O(nm^2)$ 的，不能用我们最熟悉的上下界优化。因为这个时候上界和子树大小没有任何关系。于是我们得到了优秀的 $O(n^2m^2)$ 的算法。~~总之是多项式的（划掉~~

注意到，如果我们不选择根，那么答案一定不会跨过根，换而言之根把整棵树分成几个联通块，各个联通块之间可以独立求解，互不影响。很显然可以利用点分治，做到 $O(nm^2\log_2 n)$。然后我就不会了，这个树上背包我不会做。

---
于是我抄题解看到了这么大蛇的做法，给大蛇们磕头了。

我们分析一下此时的瓶颈。首先我们发现我们根本没必要求出每一个 $f_u$，事实上我们只关心根的 $f$。其次我们发现我们没有充分利用好联通块的结构性质。树上一个含根的联通块可以看成树砍掉若干个子树。投射到 dfs 序上就是砍掉若干个区间内的点后操作。去掉部分区间的多重背包，这个问题看上去没有那么难。

我们来尝试在 dfs 序上 dp。子树相当于一个子结构，是在一个点后面的，所以我们从后向前 dp。显然 dfs 序是要设计进状态的，不难想到设 $f[i, x]$ 为 dfs 序考虑到了 $i\sim n$ 个点，花费的体积为 $x$ 的最大收益。这下是不是会容易一点了？如果我们不选择 $i$，那么就变成 $f[i + siz_i, x]$。如果选择的话我们就将 $i$ 点上的物品合并到 $f[i + 1]$ 中去。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 500, M = 4000;
vector <int> gra[N + 10];
int c[N + 10], w[N + 10], d[N + 10];
int n, m;
int f[N + 10][M + 10];
bool vis[N + 10];
int siz[N + 10], remain = N, maxpart = N, root = 0;
void getsiz(int u, int fa) {
	siz[u] = 1;
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i];
		if(v == fa || vis[v]) continue;
		getsiz(v, u);
		siz[u] += siz[v];
	}
}
void getroot(int u, int fa) {
	int rest = 0;
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i];
		if(v == fa || vis[v]) continue;
		getroot(v, u);
		rest = max(rest, siz[v]);
	}
	rest = max(rest, remain - siz[u]);
	if(rest < maxpart) {
		maxpart = rest;
		root = u;
	}
}

int dfn[N + 10], C = 0, who[N + 10];
int Ans[N + 10];
void dfs(int u, int fa) {
	dfn[u] = ++C;
	who[C] = u;
	siz[u] = 1;
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i];
		if(v == fa || vis[v]) continue;
		dfs(v, u);
		siz[u] += siz[v];
	}
}

int que[M + 10], fr = 1, tl = 0, ssum = 0;
void calc(int u) {
	C = 0; dfs(u, 0);

	for(int i = 0; i <= m; i++)
		f[C + 1][i] = 0;
	for(int i = C; i >= 1; i--) {
		for(int j = 0; j <= m; j++) f[i][j] = 0;
		for(int j = 0; j <= m; j++)
			f[i][j] = max(f[i][j], f[i + siz[who[i]]][j]);

		for(int r = 0; r < c[who[i]]; r++) {
			fr = 1, tl = 0;
			for(int t = 0; t * c[who[i]] + r <= m; t++) {
				while(fr <= tl && que[fr] < t - d[who[i]]) fr++;
				if(fr <= tl) {
					int j = que[fr];
					f[i][r + t * c[who[i]]] = max(f[i][r + t * c[who[i]]], 
						f[i + 1][r + j * c[who[i]]] + w[who[i]] * (t - j));
				}
				while(fr <= tl) {
					if(f[i + 1][r + que[tl] * c[who[i]]] - w[who[i]] * que[tl] <=
						f[i + 1][r + t * c[who[i]]] - w[who[i]] * t)
						tl--;
					else break;
				}
				que[++tl] = t;
			}
		}
	}
	Ans[u] = f[1][m];
}
void work(int u, int dep = 0) {
	// cout << u << ' ' << dep << endl;
	calc(u);
	vis[u] = 1;
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i];
		if(vis[v]) continue;
		getsiz(v, 0);
		remain = siz[v], maxpart = siz[v], root = 0;
		getroot(v, 0);
		work(root, dep + 1);
	}
}

void clear() {
    
	for(int i = 1; i <= n; i++)
		vis[i] = Ans[i] = 0;
	for(int i = 1; i <= n; i++)
		gra[i].clear();
}
void init() {
	cin >> n >> m;
	for(int i = 1; i <= n; i++) cin >> w[i];
	for(int i = 1; i <= n; i++) cin >> c[i];
	for(int i = 1; i <= n; i++) cin >> d[i];
	for(int i = 1, x, y; i < n; i++) {
		cin >> x >> y;
		gra[x].push_back(y);
		gra[y].push_back(x);
	}
	getsiz(1, 0);
	remain = n, maxpart = n, root = 0;
	getroot(1, 0);
	work(root);

	int maxn = 0;
	for(int i = 1; i <= n; i++) {
		maxn = max(maxn, Ans[i]);
	}
	cout << maxn << endl;
	clear();//Pay Attention to This!
}
int main() {
	int T; cin >> T;
	while(T--) init();
}
```
