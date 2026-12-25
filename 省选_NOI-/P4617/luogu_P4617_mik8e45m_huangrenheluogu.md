[P4617](https://www.luogu.com.cn/problem/P4617)。

进行二分图匹配，然后让 Mirko 沿着匹配边走？

正确性先不说，复杂度先爆炸。

但是，这个思路的方向是正确的。

用 $M$ 代表山峰，用 $V$ 代表山谷。

那么，走的路径就是 $M_1,V_1,M_2,V_2\dots,M_k,(V_k)$。如何判断是谁赢谁输呢？

如果我们要让 Slavko 胜利（他有主动权），显然不能让 Mirko 逼到不能选择的地方。容易想到开始的思路就是因为我们可以利用“匹配”保证 Slavko 总有 $M_i$ 对应的 $V_i$ 可以选择。

但是，如果 Mirko 可以从最后的 $V_k$ 走到 $M_{k+1}$，然后 Slavko 无路可走了，怎么办？

观察两个方案，一个是 $M_1,V_1,M_2,V_2\dots,M_k,V_k$，一个是 $M_1,V_1,M_2,V_2\dots,M_k,V_k,M_{k+1}$。

发现前面的方案，我们不能构造新的匹配，后面的方案，可以用 $M_i$ 和 $V_{i+1}$ 构造新的匹配。

所以，我们可以得出结论，当匹配不一定需要山峰 $(M_1)$ 的时候，从这里出发，就输了。

如果 $M_1$ 在最大匹配中，那么显然 Mirko 就不能进行上面操作了，那 Slavko 就可以顺着匹配走，然后就可以让 Mirko 无路可走，原因是 $M_1$ 总在最大匹配中，就导致不能出现上面的 $M_{k+1}$。

如果 $M_1$ 不一定在最大匹配中，那么 Slavko 是否可以换一种走法呢？

不行的。

但是，如果一边可以换，那另外一边是不是可以走得通呢？

不行。原因在于如果另外一边是恰好匹配，不能换边，那么由于 $M_1$ 已经被“锁定”到另外一边了，它显然会在二分图匹配中；反之，就会出现上面的局面。

简单来说，如果没有让 Mirko 走回来这一步，$M_1$ 必然会锁定，$M_1$ 就必须在二分图匹配中。

这是一个比较经典的问题，用网络流即可。

在残网络上跑一边 Tarjan，缩点，剩余流量为 $0$ 且边上两点不在强联通分量中，说明这条边是必须边。

这个定理蒟蒻不会证明，背下来就好了。

当然在 [TianyiLemon](https://www.luogu.com.cn/user/362346) 的题解中有证明。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5005, inf = 1e9;
int n, m, fir[N << 1], nxt[N << 3], son[N << 3], edge[N << 3], tot = 1, x, y, S = 0, T, now[N << 1], d[N << 1], q[N << 1], h, t;
int tem, low[N << 1], dfn[N << 1], idx, cnt, to[N << 1];
bool vis[N << 1], ans[N << 1];
inline void add(int x, int y, int flow){
	nxt[++tot] = fir[x];
	fir[x] = tot;
	son[tot] = y;
	edge[tot] = flow;
}
inline void Add(int x, int y, int flow){
	add(x, y, flow);
	add(y, x, 0);
}
inline bool bfs(){
	for(int i = S; i <= T; i++) now[i] = fir[i], d[i] = 0;
	h = 0, q[t = 1] = S, d[S] = 1;
	while(h < t){
		h++;
		x = q[h];
		for(int i = fir[x]; i ; i = nxt[i]){
			if(!d[son[i]] && edge[i]){
				d[son[i]] = d[x] + 1;
				q[++t] = son[i];
				if(son[i] == T) return 1;
			}
		}
	}
	return 0;
}
inline int dinic(int x, int flow){
	if(x == T) return flow;
	int res = flow;
	for(int i = now[x]; i && res ; i = nxt[i]){
		now[x] = i;
		if(d[son[i]] == d[x] + 1 && edge[i]){
			tem = dinic(son[i], min(res, edge[i]));
			res -= tem;
			edge[i] -= tem;
			edge[i ^ 1] += tem;
		}
	}
	return flow - res;
}
inline void tarjan(int x){
	low[x] = dfn[x] = ++idx;
	vis[x] = 1;
	q[++t] = x;
	for(int i = fir[x]; i ; i = nxt[i]){
		if(edge[i]){
			if(!dfn[son[i]]){
				tarjan(son[i]);
				low[x] = min(low[x], low[son[i]]);
			}
			else if(vis[son[i]]) low[x] = min(low[x], low[son[i]]);
		}
	}
	if(low[x] == dfn[x]){
		cnt++;
		while(vis[x]){
			to[q[t]] = cnt;
			vis[q[t--]] = 0;
		}
	}
}
int main(){
	scanf("%d%d", &n, &m);
	T = 2 * n + 1;
	for(int i = 1; i <= m; i++){
		scanf("%d%d", &x, &y);
		Add(x, y + n, 1);
	}
	for(int i = 1; i <= n; i++){
		Add(0, i, 1);
		Add(i + n, T, 1);
	}
	while(bfs()){
		dinic(S, inf);
	}
	t = 0;
	for(int i = S; i <= T; i++){
		if(!dfn[i]) tarjan(i);
	}
	for(int i = fir[S]; i ; i = nxt[i]){
		if(edge[i]) continue ;
		if(to[son[i]] == to[S]) continue ;
		ans[son[i]] = 1;
	}
	for(int i = 1; i <= n; i++){
		printf(ans[i] ? "Slavko\n" : "Mirko\n");
	}
	return 0;
}
```
