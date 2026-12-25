等红绿灯所花费时间的期望为 $\frac{x^2}{2(a+b)}$。具体的，我们假设一个长度为 $a+b$ 的周期中红灯的出现时间为 $[0,a]$ 这一区间， 我们在 $x$ 时刻到达的概率是 $\frac{1}{a+b}$，等待的时间期望为 $\frac{a-x}{a+b}$
。那么总的期望就是:

$\displaystyle \int_0^x \frac{a-x}{a+b} \mathop{}\!\mathrm{d} x = \frac{x^2}{2(a+b)}$

由于加油站很少，我们考虑预处理出从每个加油站出发能到达哪些加油站。注意，这里我们将起点和终点也视作加油站。那么这就是一个分层图问题，我们设 $d[i][j]$ 
表示经过了 $i$ 个红绿灯到达 $j$ 的最短路，这个东西可以用 SPFA 轻松求出。

现在我们已经知道了每个加油站可以到哪些加油站以及中间需要经过的红绿灯数，那么其余的不是加油站的点都已经没有用了。我们可以建一张新图，只保留加油站，得到的仍是分层图。然后再在新图上跑一边 SPFA 
即可得到答案。

## 放代码：


```cpp
#include<bits/stdc++.h>
#define MAXN 20010
#define INF 0x3f3f3f3f
#define fir first
#define sec second
#define mkp make_pair
using namespace std;
typedef pair<int, int> pa;
double d[15][MAXN];
bool vis[15][MAXN];
map<string, int> ma;
struct Point {
	int r, g; double w;
}p[MAXN];
struct Edge {
	int t, next; double v;
}e[MAXN << 1];
struct New {
	int t, next, w; double v;
}g[MAXN << 1];
int hd1[MAXN], cnt1, hd2[MAXN], cnt2, N, M, K, L, C, gas[MAXN], tot;
inline void Add_Edge(int from, int to, double v) {
	e[++cnt1].t = to; e[cnt1].next = hd1[from]; hd1[from] = cnt1; e[cnt1].v = v;
}
inline void Add_New(int from, int to, double v, int w) {
	g[++cnt2].t = to; g[cnt2].next = hd2[from]; hd2[from] = cnt2; g[cnt2].v = v; g[cnt2].w = w;
}
queue< pa >q;
inline void Spfa1(int S) {
	memset(vis, 0, sizeof(vis));
	memset(d, 0x7f, sizeof(d));
	d[0][S] = 0; q.push(mkp(S, 0)); vis[0][S] = 1;
	while (!q.empty()) {
		int u = q.front().fir, x = q.front().sec; q.pop(); vis[x][u] = 0;
		for (int i = hd1[u]; i; i = e[i].next) {
			int v = e[i].t, y = p[v].r ? x + 1 : x;
			double dis = e[i].v + p[v].w + d[x][u];
			if (dis <= L && dis<d[y][v] && y <= K) {
				d[y][v] = dis;
				if (!vis[y][v])vis[y][v] = 1, q.push(mkp(v, y));
			}
		}
	}
}
inline void Spfa2(int S) {
	memset(vis, 0, sizeof(vis));
	memset(d, 0x7f, sizeof(d));
	d[0][S] = 0; q.push(mkp(S, 0)); vis[0][S] = 1;
	while (!q.empty()) {
		int u = q.front().fir, x = q.front().sec; q.pop(); vis[x][u] = 0;
		for (int i = hd2[u]; i; i = g[i].next) {
			int v = g[i].t, y = x + g[i].w;
			if (y>K)continue;
			double dis = g[i].v + C + d[x][u];
			if (dis<d[y][v]) {
				d[y][v] = dis;
				if (!vis[y][v])vis[y][v] = 1, q.push(mkp(v, y));
			}
		}
	}
}
string s, s1, s2;
int S, T, x, y;
int main() {
#ifndef ONLINE_JUDGE
	freopen("pathplan.in", "r", stdin);
	freopen("pathplan.out", "w", stdout);
#endif
	scanf("%d%d%d%d%d", &N, &M, &K,&L, &C);
	for (int i = 1; i <= N; i++) {
		cin >> s; scanf("%d%d", &p[i].r, &p[i].g);
		ma[s] = i;
		if (s.find("gas") != string::npos)gas[++tot] = i;
		if (!s.compare("start"))S = i, gas[++tot] = i;
		if (!s.compare("end"))T = i, gas[++tot] = i;
		if (p[i].r)p[i].w = (double)p[i].r*p[i].r*0.5 / (p[i].r + p[i].g);
	}
	for (int i = 1; i <= M; i++) {
		cin >> s >> s1 >> s2; scanf("%d", &x);
		Add_Edge(ma[s], ma[s1], x); Add_Edge(ma[s1], ma[s], x);
	}
	for (int i = 1; i <= tot; i++) {
		Spfa1(gas[i]);
		for (int j = 1; j <= tot; j++) {
			if (j == i)continue;
			for (int k = 0; k <= K; k++) {
				if (d[k][gas[j]] != INF)Add_New(gas[i], gas[j], d[k][gas[j]], k);
			}
		}
	}
	Spfa2(S);
	double ans = INF;
	for (int i = 0; i <= K; i++)ans = min(ans, d[i][T]);
	printf("%.3lf", ans - C);
	return 0;
}
```
