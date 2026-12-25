# P4722 题解

**前言：本题解使用 Dinic 算法。** Dinic 算法的时间复杂度看似是 $O(n^2m)$ 没什么问题，但是只是最坏时间复杂度，事实上远远达不到上限。 

普通 Dinic 大家都熟悉，可以看[标准版](https://www.luogu.com.cn/problem/P3376)，所以我就来讲一下优化。

## 1. 分段加边

边权差小的时候，Dinic 跑得很快。如果边权都为 $1$，Dinic 甚至可以达到最慢 $O(n^{\frac23}m)$ 的复杂度，证明见 OI wiki。

所以考虑分段加边，先把边权大的塞进去，跑一边普通 Dinic，再把边权小的塞进去，重新跑一遍。

## 2. 重边自环的处理

重边合并到一起，这样遍历的时候也会稍微快一点。

自环直接忽略，因为自环只会循环浪费自己的流量，没什么用。

## 3. 其实不需要开 long long

题目说“保证答案不超过 $2^{31}-1$”，我们就可以认为：答案对 $2^{32}$ 取模。于是，只需要开 `int`，让它自然溢出，最终答案还是对的。

正式比赛时，不建议使用这种奇奇怪怪的优化，有风险。

## 4. 其他

使用前向星存边，避免了动态内存分配的常数，而且可以一对一对存（对于边 `e`，`e^1` 就是它的反向边）。bfs 时手写队列（虽然快不了多少）。

AC 代码如下，开 O2 后最慢的点跑了 1.21s，[记录](https://www.luogu.com.cn/record/177130778)：

```cpp
#include<bits/stdc++.h>
using namespace std;
int ans, n, m, s, t, now[1201], dis[1201], h[1201], idx, q[1201], qh, qt; // q 使用 (h,v] 部分
struct node {
	int nex, e, w;
} e[240001];
int mp[1201][1201];
inline void add(int u, int v, int w) {
	e[idx++]= {h[u], v, w}, h[u]=idx-1;
}
inline int bfs() {
	for(int i=1; i<=n; i++) dis[i]=1e9;
	q[0]=s, qh=-1, qt=0;
	dis[s]=0, now[s]=h[s];
	while(qh < qt) {
		int x=q[++qh];
		for(int i=h[x]; ~i; i=e[i].nex) {
			int v=e[i].e;
			if(e[i].w>0&&dis[v]==1e9) {
				q[++qt]=v, now[v]=h[v], dis[v]=dis[x]+1;
				if(v==t) return 1;
			}
		}
	}
	return 0;
}
inline int dfs(int x, int lim) {
	if(x==t) return lim;
	int flow, res=0;
	for(int i=now[x]; (~i) && lim>0; i=e[i].nex) {
		now[x]=i; // 当前弧优化
		int v=e[i].e;
		if(e[i].w>0 && (dis[v]==dis[x]+1)) {
			flow=dfs(v, min(lim, e[i].w));
			if(flow==0) dis[v]=1e9;
			e[i].w-=flow, e[i^1].w+=flow, res+=flow, lim-=flow;
		}
	}
	return res;
}
int main() {
	memset(h, -1, sizeof h);
	scanf("%d%d%d%d", &n, &m, &s, &t);
	for(int i=1, u, v, w; i<=m; i++) {
		scanf("%d%d%d", &u, &v, &w);
		mp[u][v] += w;
	}
	for(int b=28; b>=0; b-=4) {
		for(int u=1; u<=n; u++)
			for(int v=u+1; v<=n; v++)
				if((mp[u][v] > 0 || mp[v][u] > 0) && (mp[u][v] >= (1<<b) || mp[v][u] >= (1<<b)))
					add(u, v, mp[u][v]), add(v, u, mp[v][u]), mp[u][v]=0, mp[v][u]=0;
		while(bfs()) ans+=dfs(s, 1e9);
	}
	printf("%d", ans);
	return 0;
}
```

我认为在超小常数的 Dinic 面前，写高效的 HIPP 有点浪费。同时也希望出题人能够再接再厉加强数据。
