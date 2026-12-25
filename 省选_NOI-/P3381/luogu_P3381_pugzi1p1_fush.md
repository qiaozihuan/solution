前置：[**最大流**](https://fush-netlify.netlify.app/article/graph/flow/max-flow/)。

我们只需要在做最大流的时候，把 bfs 换成以代价作为边权的 spfa 就好了。  
这样我们每次会贪心的找费用最少得增广路增广。

记得把反边的代价设为 $-g(u, v)$，因为我们还需要退回费用。

我们成这个算法为 SSP，最坏时间复杂度是 $O(nmf)$，其中 $f$ 表示该网络的最大流。

---
正确性证明：  
我们考虑使用数学归纳法和反证法来证明。

设流量为 $i$ 的时候最小费用为 $f_i$。我们假设最初的网络上**没有负圈**，这种情况下 $f_0=0$。

假设求出的 $f_i$ 是最小费用，我们在 $f_i$ 的基础上，找到一条最短的增广路，从而求出 $f_{i+1}$。这时 $f_{i+1}-f_i$ 是这条最短增广路的长度。

假设存在更小的 $f_{i+1}$，设它为 
$f'_{i+1}$。因为 $f_{i+1}-f_i$ 已经是最短增广路了，所以 
$f'_{i+1}-f_i$ 一定对应一个经过**至少一个负圈**的增广路。

这时候矛盾就出现了：既然存在一条经过至少一个负圈的增广路，那么 $f_i$ 就不是最小费用了。因为只要给这个负圈添加流量，就可以在不增加 $s$ 流出的流量的前提下，使 $f_i$ 对应的费用更小。

综上，算法可以正确求出**无负圈**网络的最小费用最大流。

---

EK 示例：
```c++
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
#define FL(a, b, c) for (int a = (b), a##end = (c); a <= a##end; ++a)
#define FR(a, b, c) for (int a = (b), a##end = (c); a >= a##end; --a)
#define lowbit(x) ((x) & -(x))
#define eb emplace_back
#define int long long
#define vt vector
#define ar(x) array<int, x>
#define PII pair<int, int>
#define max(a, b) ({auto b5k5u7=(a),tmd67v8=(b);b5k5u7<tmd67v8?tmd67v8:b5k5u7; })
#define cmax(a, b) ({auto tmd67v8=(b);(tmd67v8>a)&&(a=tmd67v8); })
#define min(a, b) ({auto b5k5u7=(a),tmd67v8=(b);b5k5u7>tmd67v8?tmd67v8:b5k5u7; })
#define cmin(a, b) ({auto tmd67v8=(b);(tmd67v8<a)&&(a=tmd67v8); })
constexpr int N = 5e3 + 10, inf = 1e18;
struct edge{int to, next, w, g;}e[50010 * 2];
int n, h[N], dis[N], vis[N], pre[N], tot = 1;
queue<int> q;
void add(int u, int v, int w, int g) { e[++tot] = {v, h[u], w, g}, h[u] = tot; }
PII EK(int s, int t){
	int ans = 0, mi, cost = 0;
	auto spfa = [&](){
		memset(vis, 0, sizeof vis), memset(dis, 0x7f, sizeof dis);
		vis[s] = 1, q.emplace(s), dis[s] = 0;
		while (!q.empty()){
			for (int u = q.front(), i = (q.pop(), h[vis[u] = 0, u]), v; i; i = e[i].next)
				if (e[i].w && dis[u] + e[i].g < dis[v = e[i].to]){
					dis[v] = dis[u] + e[i].g, pre[v] = i;
					if (!vis[v])
						q.emplace(v), vis[v] = 1;
				}
		}
		return dis[t] < dis[0];
	};
	while (spfa()){
		for (int i = (mi = inf, t); i ^ s; i = e[pre[i] ^ 1].to)
			mi = min(mi, e[pre[i]].w);
		for (int i = (ans += mi, cost += dis[t] * mi, t); i ^ s; i = e[pre[i] ^ 1].to)
			e[pre[i]].w -= mi, e[pre[i] ^ 1].w += mi;
	}
	return {ans, cost};
}
int32_t main(){
	cin.tie(0)->sync_with_stdio(0);
	int n, m, s, t, a, b, c, d;
	cin >> n >> m >> s >> t;
	while (m--)
		cin >> a >> b >> c >> d, add(a, b, c, d), add(b, a, 0, -d);
	auto w = EK(s, t);
	cout << w.first << " " << w.second << endl;
	return 0;
}
```

Dinic 示例：
```c++
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
#define FL(a, b, c) for (int a = (b), a##end = (c); a <= a##end; ++a)
#define FR(a, b, c) for (int a = (b), a##end = (c); a >= a##end; --a)
#define lowbit(x) ((x) & -(x))
#define eb emplace_back
#define int long long
#define vt vector
#define ar(x) array<int, x>
#define PII pair<int, int>
#define max(a, b) ({auto b5k5u7=(a),tmd67v8=(b);b5k5u7<tmd67v8?tmd67v8:b5k5u7; })
#define cmax(a, b) ({auto tmd67v8=(b);(tmd67v8>a)&&(a=tmd67v8); })
#define min(a, b) ({auto b5k5u7=(a),tmd67v8=(b);b5k5u7>tmd67v8?tmd67v8:b5k5u7; })
#define cmin(a, b) ({auto tmd67v8=(b);(tmd67v8<a)&&(a=tmd67v8); })
constexpr int N = 5e3 + 10, inf = 1e18;
struct edge{int to, next, w, g;}e[50010 * 2];
int n, h[N], dis[N], vis[N], pre[N], tot = 1;
queue<int> q;
void add(int u, int v, int w, int g) { e[++tot] = {v, h[u], w, g}, h[u] = tot; }
PII Dinic(int s, int t){
	auto spfa = [&](){
		memset(vis, 0, sizeof vis), memset(dis, 0x7f, sizeof dis);
		vis[s] = 1, q.emplace(s), dis[s] = 0;
		while (!q.empty()){
			for (int u = q.front(), i = (q.pop(), pre[u] = h[vis[u] = 0, u]), v; i; i = e[i].next)
				if (e[i].w && dis[u] + e[i].g < dis[v = e[i].to]){
					dis[v] = dis[u] + e[i].g, pre[v] = i;
					if (!vis[v])q.emplace(v), vis[v] = 1;
				}
		}
		return dis[t] < dis[0];
	};
	int ans = 0, cost = 0;
	auto dfs = [&, Dfs = [&](auto &&self, int x, int last) -> int{
		if(x == t)return last;
		vis[x] = 1;
		int res = last, k;
		for(int i = pre[x], v; i && res; i = e[i].next)
			if(e[pre[x] = i].w && dis[v = e[i].to] == dis[x] + e[i].g && !vis[v])
				if(k = self(self, v, min(res, e[i].w)))
					e[i].w -= k, e[i ^ 1].w += k,res -= k, cost += k * e[i].g;
				else dis[v] = 0;
		vis[x] = 0;
		return last - res; 
	}](){ return Dfs(Dfs, s, inf); };
	while (spfa()) ans += dfs();
	return {ans, cost};
}
int32_t main(){
	cin.tie(0)->sync_with_stdio(0);
	int n, m, s, t, a, b, c, d;
	cin >> n >> m >> s >> t;
	while (m--)
		cin >> a >> b >> c >> d, add(a, b, c, d), add(b, a, 0, -d);
	auto w = Dinic(s, t);
	cout << w.first << " " << w.second << endl;
	return 0;
}
```
