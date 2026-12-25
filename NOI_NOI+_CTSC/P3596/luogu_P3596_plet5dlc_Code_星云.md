我们对断掉的每条边进行考虑。断边后，树会变成两颗。然后贪心选取，很容易得到以下结论：令两棵树的直径分别为 $d_u,d_v$，则加边后直径最大值为 $d_u+d_v+1$，最小值为 $\max(\lceil{\dfrac{d_u}{2}}\rceil+\lceil{\dfrac{d_v}{2}}\rceil+1, d_u,d_v)$。

维护两颗树的直径可以用换根 DP 实现，同时需要用前后缀来优化复杂度。具体的，令 $f_i$ 表示单边的最长链，$g_i$ 表示子树内的直径。更新时用 $f_u+f_{son}+1$ 更新 $g_u$，$f_{son}+1$ 更新 $f_u$ 即可。用结构体实现可能更方便。

这题最好用链式前向星，用 vector 好像只能拿 90。

```cpp
#include <cstdio>
#include <vector>
#include <cstring>
#include <iostream>
#include <algorithm>
using namespace std;

const int inf = 1e9;
const int N = 500005;
struct edges{int to, next;}; edges edge[N << 1];
struct fnode{
	int u, d;
	fnode operator + (const int &r1) const {return {u, d + r1};}
	bool operator < (const fnode &r1) const {return d < r1.d;}
};
struct gnode{
	int u, v, d;
	gnode operator + (const int &r1) const {return {u, v, d + r1};}
	bool operator < (const gnode &r1) const {return d < r1.d;}
};
gnode operator + (const fnode &r1, const fnode &r2){return {r1.u, r2.u, r1.d + r2.d};}
int n, maxn, maxd1, maxd2, minn, mind1, mind2, cnt, head[N]; vector<int> pu, pv;
fnode f[N], ff[N]; gnode g[N], gg[N], maxi1, maxi2, mini1, mini2;

void dfs(int u, int fa){
	f[u] = {u, 0}; g[u] = {u, u, 0};
	for(int i = head[u]; ~ i; i = edge[i].next){
		int v = edge[i].to;
		if(v == fa) continue; dfs(v, u);
		g[u] = max(g[u], max(g[v], f[u] + f[v] + 1));
		f[u] = max(f[u], f[v] + 1);
	}
}
int bar[N];
void changeroot(int u, int fa){
	if(fa){
		int tmp = g[u].d + g[fa].d + 1;
		if(tmp > maxn){maxn = tmp; maxd1 = u, maxd2 = fa; maxi1 = g[u]; maxi2 = g[fa];}
		tmp = max(max(g[u].d, g[fa].d), ((g[u].d + 1) / 2 + (g[fa].d + 1) / 2 + 1));
		if(tmp < minn){minn = tmp; mind1 = u; mind2 = fa; mini1 = g[u]; mini2 = g[fa];}
	}
	static fnode fp[N], fs[N];
	static gnode gp[N], gs[N];
	int m = 0;
	for(int i = head[u]; ~ i; i = edge[i].next) bar[++ m] = edge[i].to;
	fp[0] = fs[m + 1] = {u, 0};
	gp[0] = gs[m + 1] = {u, u, 0};
	for(int i = 1; i <= m; i ++){
		int x = bar[i];
		gp[i] = max(gp[i - 1], max(g[x], fp[i - 1] + f[x] + 1));
		fp[i] = max(fp[i - 1], f[x] + 1);
	}
	for(int i = m; i; i --){
		int x = bar[i];
		gs[i] = max(gs[i + 1], max(g[x], fs[i + 1] + f[x] + 1));
		fs[i] = max(fs[i + 1], f[x] + 1);
	}
	for(int i = 1; i <= m; i ++){
		int x = bar[i];
		ff[x] = max(fp[i - 1], fs[i + 1]);
		gg[x] = max(max(gp[i - 1], gs[i + 1]), fp[i - 1] + fs[i + 1]);
	}
	for(int i = head[u]; ~ i; i = edge[i].next){int v = edge[i].to; if(v != fa) f[u] = ff[v], g[u] = gg[v], changeroot(v, u);}
}
bool getpath(int u, int lst, int t, vector<int> &ps){
	ps.push_back(u); if(u == t) return true;
	for(int i = head[u]; ~ i; i = edge[i].next){int v = edge[i].to; if(lst != v && getpath(v, u, t, ps)) return true;}
	ps.pop_back(); return false;
}
void add_edge(int u, int v){
	edge[++ cnt].to = v; edge[cnt].next = head[u]; head[u] = cnt;
}
int main(){
	memset(head, -1, sizeof head);
	scanf("%d", &n); minn = inf;
	for(int i = 1; i < n; i ++){
		int u, v; scanf("%d %d", &u, &v); add_edge(u, v); add_edge(v, u);
    }
    dfs(1, 0); changeroot(1, 0);
    printf("%d %d %d ", minn, mind1, mind2);
    getpath(mini1.u, 0, mini1.v, pu); getpath(mini2.u, 0, mini2.v, pv);
    printf("%d %d\n", pu[mini1.d >> 1], pv[mini2.d >> 1]);
    printf("%d %d %d %d %d\n", maxn, maxd1, maxd2, maxi1.v, maxi2.u); return 0;
}
```
