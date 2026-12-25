# 题意（不是怎么这么模糊）：

我们钦定**小 E 树**和**监狱长 PF 树**，边集相同，从输入中获取，权值分别为**小 E 走这条航线的时间**和**监狱长 PF 走这条航线的时间**，**监狱长 PF 图**表示**监狱长 PF 树**加上**附加边**。

记 $\text{dist2}(u, v)$ 表示在监狱长 PF 树上 $u$ 和 $v$ 路径权值和。
记 $\text{Cnt2}(u, v)$ 表示在监狱长 PF 树上 $u$ 和 $v$ 路径长度。\
记 $\text{dist}(u)$ 表示在小 E 树上 $1$ 和 $u$ 路径权值和。\
记 $\text{Mx}(u)$ 表示在小 E 树上 $1$ 和 $u$ 路径权值最大值。\
记 $\text{F}(u)$ 表示在监狱长 PF 树上 $1$ 和 $u$ 路径权值和。\
记 $\text{G}(u)$ 表示在监狱长 PF 图上 $1$ 和 $u$ 最短路径权值和。\
记 $\text{vist}(u)$ 表示点 $u$ 的到根链是否全部合法。

若有 $(u,v),(v,u)\in E$，而且仅当 $\text{dist2}(u,v) \le d \cap \text{Cnt2}(u,v)\ge q + 2$ 或者 $(u,v) \in Tree_{PF}$，其边权为 $\lfloor\frac{\text{dist2}(u,v)}{2}\rfloor$。

求最小 $k$，满足：

$$
\sum[\text{vist}(u)][\text{dist(u)}\le\text{G}(u)+t][\text{Mx}_u\ge k]\ge l
$$

# 解法

题意看完基本就做完了（怎么跟今年 T2 一样），主要关注 $\text{G}$ 的转移：\
![](https://cdn.luogu.com.cn/upload/image_hosting/f8d3o1mx.webp)\
你可能会说这不是要枚举三个点吗，其实本质上是 $y$ 可以包含到根链和子树的信息，反正全体都要达到最优，你直接用相邻就是对的，注意是 $y$ 达到最优时，你直接推就已经包含了子树**或**到根链。\
具体的：\
用 $x$ 更新 $u$：

```cpp
for(int i = 1;i <= n;++ i) {
  while(!que.empty()) que.pop();
  for(int j = 1;j <= n;++ j) {vis[j] = false;Cnt[j] = 0;dist[j] = 0;}
  que.push(i);
  vis[i] = true;
  while(!que.empty()) {
    int u = que.front();
    que.pop();
    for(int j = head[u];j;j = nxt[j]) {
      if(vis[To[j]]) continue;
      int it = To[j];
      vis[it] = true;
      Cnt[it] = Cnt[u] + 1;
      dist[it] = dist[u] + Weight2[j];
      if(dist[it] > d) continue;
      if(Cnt[it] > q) g[it] = min(g[it], f[i] + dist[it] / 2);
      que.push(it);
    }
  }
}
```

到根链上的 $y$ 更新 $u$：

```cpp
inline void solve(int u, int father) {
  for(int i = head[u];i;i = nxt[i]) {
    int it = To[i];
    if(it == father) continue;
    g[it] = min(g[it], g[u] + Weight2[i]);
    solve(it, u);
  }
  return ;
}
```

子树内的 $y$ 更新 $u$：

```cpp
while(!que.empty()) que.pop();
for(int i = 1;i <= n;++ i)
  if(!du[i]) que.push(i);
while(!que.empty()) {
  int u = que.front();
  que.pop();
  if(!-- du[fa[u]]) que.push(fa[u]);
  g[fa[u]] = min(g[fa[u]], g[u] + WWW[u]);
  //WWW 是返祖边权直接记录
}
```

你可能认为已经写完了，结果写完发现？？？怎么老被炸啊！！！

```
input:
50 85 44 49 2
2 1 21 3
3 1 92 27
4 1 73 98
5 3 30 91
6 5 17 11
7 6 91 20
8 1 77 73
9 7 1 21
10 1 41 81
11 3 9 53
12 10 15 93
13 1 26 1
14 12 43 41
15 4 55 57
16 4 59 30
17 7 5 89
18 4 81 35
19 2 49 47
20 4 35 61
21 14 81 95
22 20 86 43
23 10 87 75
24 4 71 12
25 2 30 57
26 10 4 1
27 18 9 89
28 26 79 15
29 22 65 57
30 12 25 65
31 12 53 64
32 14 15 17
33 6 61 45
34 15 65 16
35 30 48 92
36 35 51 57
37 11 27 33
38 4 63 75
39 2 35 52
40 38 68 29
41 1 30 3
42 10 98 84
43 33 27 46
44 28 21 24
45 22 37 65
46 10 71 1
47 26 21 53
48 19 51 10
49 35 35 65
50 3 69 5
answer:
no solution
```

为什么错，因为你可以返完祖继续往下，这就是因为 $y$ 达到最优时，你直接推才已经包含了子树**或**到根链的所有信息，你循环几遍即可，反正走环必然不优，大概是跑 2 遍就够了。

哦，还有计算 $k$，你发现 $k$ 有单调性，二分直接算就做完了，当然你可以将前两个艾弗森括号合法的所有点按照 $\text{Mx}$ 排序，这样就可以 `upper_bound` 了（bushi。

# 代码

```cpp
/*Sunset_afterglow 于 2026/11/06 书*/
#include <queue>
#include <iostream>
#define int long long
using namespace std;
const int N = 7.5e3 + 5, M = 5e6 + 5;
int n, t, d, l, q, Mx[N], head[N], nxt[N + M], To[N + M], Weight1[N + M], Weight2[N + M], EdgeCnt, dis1[N], f[N], g[N], Cnt[N], dist[N], fa[N], du[N], WWW[N + M];
bool vis[N], vists[N];
queue<int> que;
inline void init(int u, int father) {
  if(father) {++ du[father];}
	for(int i = head[u];i;i = nxt[i]) {
		if(To[i] == father) continue;
		Mx[To[i]] = max(Mx[u], Weight1[i]);
		f[To[i]] = f[u] + Weight2[i];
		dis1[To[i]] = dis1[u] + Weight1[i];
		init(To[i], u);
	}
	return ;
}
inline void add(int u, int v, int w1, int w2) {
	++ EdgeCnt;
	nxt[EdgeCnt] = head[u]; 
	To[EdgeCnt] = v;
	Weight1[EdgeCnt] = w1;
	Weight2[EdgeCnt] = w2;
	head[u] = EdgeCnt;
	return ;
}
inline void solve(int u, int father) {
	fa[u] = father;
	for(int i = head[u];i;i = nxt[i]) {
		int it = To[i];
		if(it == father) continue;
		g[it] = min(g[it], g[u] + Weight2[i]);
    WWW[it] = Weight2[i];
		solve(it, u);
	}
	return ;
}
inline void dfs(int u, int father) {
	for(int i = head[u];i;i = nxt[i]) {
		if(To[i] == father) continue;
		vists[To[i]] |= vists[u];
		dfs(To[i], u);
	}
	return ;
}
inline bool check(int md) {
	int Cnt = 0;
	for(int i = 1;i <= n;++ i)
		if(dis1[i] <= g[i] + t && !vists[fa[i]] && Mx[i] <= md)
			++ Cnt;
	return Cnt >= l;
}
signed main() {
	cin.tie(0) -> ios::sync_with_stdio(0);
	cin >> n >> t >> d >> l >> q;
	for(int i = 1, u, v, w1, w2;i < n;++ i) {
		cin >> u >> v >> w1 >> w2;
		add(u, v, w1, w2);
		add(v, u, w1, w2);
	}
	init(1, 0);
	for(int i = 1;i <= n;++ i) g[i] = f[i];
	for(int i = 1;i <= n;++ i) {
		while(!que.empty()) que.pop();
		for(int j = 1;j <= n;++ j) {vis[j] = false;Cnt[j] = 0;dist[j] = 0;}
		que.push(i);
		vis[i] = true;
		while(!que.empty()) {
			int u = que.front();
			que.pop();
			for(int j = head[u];j;j = nxt[j]) {
				if(vis[To[j]]) continue;
				int it = To[j];
				vis[it] = true;
				Cnt[it] = Cnt[u] + 1;
				dist[it] = dist[u] + Weight2[j];
				if(dist[it] > d) continue;
				if(Cnt[it] > q) g[it] = min(g[it], f[i] + dist[it] / 2);
				que.push(it);
			}
		}
	}
  int TTT = 67;//>=2即可
  while(TTT --) {
    solve(1, 0);
    while(!que.empty()) que.pop();
    for(int i = 1;i <= n;++ i)
      if(!du[i]) que.push(i);
    while(!que.empty()) {
      int u = que.front();
      que.pop();
      if(!-- du[fa[u]]) que.push(fa[u]);
      g[fa[u]] = min(g[fa[u]], g[u] + WWW[u]);
    }
  }
	for(int i = 1;i <= n;++ i)
		if(dis1[i] > g[i] + t) vists[i] = true;
	dfs(1, 0);
	int l = 0, r = 100000000, res = -1;
	while(l <= r) {
		int md = l + r >> 1;
		if(check(md)) {
			res = md;
			r = md - 1;
		} else l = md + 1;
	}
	if(res == -1) {cout << "no solution";return 0;}
	cout << res << '\n';
	int Cnt = 0;
	for(int i = 1;i <= n;++ i)
		if(dis1[i] <= g[i] + t && !vists[fa[i]] && Mx[i] <= res)
			++ Cnt;
	cout << Cnt;
  return 0;
}
```
