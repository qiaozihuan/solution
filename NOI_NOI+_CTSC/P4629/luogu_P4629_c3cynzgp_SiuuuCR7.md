### 题意

------------
给定一棵 $n$ 个点的树，每个点有一个启动能量 $d$ 和传递能量 $c$ ，如果一个点被启动了，就会向和他直接相连的点发送 $c$ 的能量，初始所有节点能量为 $0$ ，问最少多少能量才能启动所有节点。

### 分析

------------
- 定义状态 $fi$ 表示先激活父亲再激活 $i$ ， $gi$ 表示先激活 $i$ 再激活父亲。

- 对于前 $50pts$ ，容易发现对于每个 $i$ 来说， $f$ 和 $g$ 的差值最多为 $1$ ，因为 $f$ 除了父亲的贡献，子树内的选择可以复制 $g$ 。

- 如果 $fi=gi$ (父亲一定不传能量)，那么一定选择 $g$ ，这样还 $i$ 还可以向父亲贡献；

- 如果 $gi−fi=1$ (父亲一定传能量)，一定选择 $f$ ，这样 $i$ 和父亲之间稳定传输了 $1$ 能量，反过来不一定。

- 对于后 $50$ 分，考虑对于所有 $i$ 的子节点进行一个 $dp$ ，定义 hi表示一共收到了来自儿子的 $i$ 点能量的最小花费。复杂度 $O(n^2)$ 。

### CODE

------------

```c
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
#define go(u) for(int i = head[u], v = e[i].to; i; i=e[i].lst, v=e[i].to)
#define rep(i, a, b) for(int i = a; i <= b; ++i)
#define pb push_back
#define re(x) memset(x, 0, sizeof x)
inline int gi() {
    int x = 0,f = 1;
    char ch = getchar();
    while(!isdigit(ch)) { if(ch == '-') f = -1; ch = getchar();}
    while(isdigit(ch)) { x = (x << 3) + (x << 1) + ch - 48; ch = getchar();}
    return x * f;
}
template <typename T> inline bool Max(T &a, T b){return a < b ? a = b, 1 : 0;}
template <typename T> inline bool Min(T &a, T b){return a > b ? a = b, 1 : 0;}
const int N = 1e5 + 7, inf = 0x3f3f3f3f;
int n, edc, mx;
int d[N], c[N], head[N];
struct edge {
	int lst, to;
	edge(){}edge(int lst, int to):lst(lst), to(to){}
}e[N << 1];
void Add(int a, int b) {
	e[++edc] = edge(head[a], b), head[a] = edc;
	e[++edc] = edge(head[b], a), head[b] = edc;
}
namespace task1 {
    const int N = 1e5 + 7;
    int f[N], g[N];
    void dfs(int u, int fa) {
    	int cnt = 0;
    	g[u] = d[u];
    	go(u)if(v ^ fa) {
    		dfs(v, u);
    		if(f[v] < g[v]) g[u] += f[v];
    		else {
				g[u] += g[v];
				if(cnt < d[u] && c[v]) {
					++cnt;
					g[u]--;
				}
			}
    	}
    	f[u] = g[u] - (c[fa] && cnt < d[u]);
    }
    void solve() {
    	dfs(1, 0);
    	printf("%d\n", g[1]);
    }
}
namespace task2 {
	const int N = 2007;
	int g[N], f[N], h[N][10004], t[10004];
	void dfs(int u, int fa) {
		memset(h[u], 0x3f, sizeof h[u]);
		h[u][0] = 0;
		go(u)if(v ^ fa) {
			dfs(v, u);
			memset(t, 0x3f, sizeof t);
			for(int tv = min(10000, d[u]); ~tv; --tv) if(h[u][tv] != inf) {
				Min(t[min(d[u], tv + c[v])], h[u][tv] + g[v]);
				Min(t[tv], h[u][tv] + f[v]);
			}
			memcpy(h[u], t, sizeof t);
		}
		g[u] = f[u] = inf;
		for(int i = 0; i <= min(10000, d[u]); ++i) {
			Min(g[u], h[u][i] + d[u] - i);
			Min(f[u], h[u][i] + max(0, d[u] - i - c[fa]));
		}
	}
	void solve() {
		dfs(1, 0);
		printf("%d\n", g[1]);
	}
}
int main() {
    n = gi();
    rep(i, 1, n) d[i] = gi();
    rep(i, 1, n) c[i] = gi(), Max(mx, c[i]);
    rep(i, 1, n - 1) Add(gi(), gi());
    mx <= 1 ? task1::solve() : task2::solve();
	return 0;
}
```


**完结撒花，谢谢！！！**
