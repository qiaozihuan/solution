## 思路
单独考虑某一维 $t$。把 $a_{1,t},a_{2,t},\dots,a_{n,t}$ 在数轴上表示出来，可以发现，如果 $b_t$ 已经确定，那么一定是 $b_t$ 左边的数和 $b_t$ 右边的数两两匹配。换言之，一定是这 $n$ 个数中，前 $\frac{n}{2}$ 小的和前 $\frac{n}{2}$ 大的两两匹配。

如果 $a_{1,t},a_{2,t},\dots,a_{n,t}$ 的中位数不在它们之间，那么前 $\frac{n}{2}$ 个数与后 $\frac{n}{2}$ 个数的划分是唯一的。不妨记录一个新的数组 $c_{i,j}$。若 $a_{i,t}$ 是这些数中前 $\frac{n}{2}$ 小的，那么 $c_{i,t}=0$；否则 $c_{i,t}=1$。那么实际上，如果序列 $c_x$ 与序列 $c_y$ 每一位上的值都不同（也就是异或值全为 $1$），那么 $x$ 和 $y$ 可以匹配。这时可以贪心地能匹配就匹配，然后就做完了。

然而，如果这些数的中位数在它们之间，那么前后的划分就不是唯一的。怎么办呢？

重新定义 $c_{i,j}$。若 $a_{i,t}$ 等于这些数的中位数，那么 $c_{i,t}=2$。

于是，如果序列 $c_x$ 与序列 $c_y$ 满足：对于任意一位 $i$，都有 $c_{x,i}=2$，或者 $c_{y,i}=2$，或者 $c_{x,i}\oplus c_{y,i}=1$，那么 $x$ 和 $y$ 可以匹配。也就是说，$2$ 可以代替 $0$ 或 $1$。

那么如何匹配成了问题。考虑到 $c_{i,1}$ 一定不为 $2$，不妨先按第一维将这 $n$ 个 $k$ 元组分成两半（$c_{i,1}=0$ 的放一边，$c_{i,1}=1$ 的放另一边）。然后把两边能够匹配的点连边。这又变成了一个二分图匹配问题。

然而，点数实在太多了。容易发现，对于某一个 $k$ 元组 $i$，决定它能与谁匹配的只有 $c_{i,2,\dots,k}$ 这个序列，而这个序列至多只有 $3^{k-1}$ 中。直接 $k$ 元组状压成一个序列即可。

那么不妨把这些序列视为点，左部和右部各 $3^{k-1}$ 个点，然后把左右之间可以匹配的点连边。问题变成了：每个点都有一个权值（也就是原来那个图中左、右部点状压后的序列为这个点的 $k$ 元组的数量），要求选出一些边，使得仅保留这些边时，每个点的度数恰好为它的权值。

首先，可以建一些中间点优化建图（把每个序列中的 $2$ 换成 $1$ 或 $0$，得到若干个 0-1 序列，然后左部每个点向它的 0-1 序列连边，右边每个点向它的 0-1 序列补集连边），把边数缩减到 $O(4^k)$。

然后不难想到网络流：源点向左部点连流量为对应点权值的边，右部点向汇点连流量为对应权值的边，中间的边流量为 $+\infty$，直接建图跑最大流就行了。如果最大流为 $\frac{n}{2}$，说明有解，根据残留网络构造解即可；否则，说明无解。

使用 Dinic 理论最坏复杂度为 $O(36^k)$，然而根本跑不满。用 HLPP 还可以做到 $O(18^k)$。总之可以过。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 2e5 + 5, maxv = 730, maxk5 = 2e4 + 5;

int a[10][maxn], a2[10][maxn], val[maxn], ct[2][maxv], pos[maxn];
int id1[maxv], id2[maxv], id3[maxv];
int k, k2 = 1, k3 = 1;
int V;
namespace flow{
int n = 2, s = 1, t = 2;
int hd[maxv << 2], nxt[maxk5], to[maxk5], flow[maxk5], cnt = 1;
int head[maxv << 2], op[maxv << 2], inv[maxv << 2];
void match_flow(int u, int v, int w){
	nxt[++ cnt] = hd[u], to[cnt] = v, flow[cnt] = w, hd[u] = cnt;
}
void match(int u, int v, int w){
	match_flow(u, v, w), match_flow(v, u, 0);
}
void init(){
	for(int i = 0; i <= k2; i ++) id3[i] = ++ n;
	for(int i = 0; i <= k3; i ++){
		id1[i] = ++ n, op[n] = 1, inv[n] = i, id2[i] = ++ n, op[n] = 2, inv[n] = i;
		int i1 = i, c2 = 0, v = 0;
		for(int j = 0; j < k - 1; j ++){
			V = i1 % 3, i1 /= 3;
			if(V == 2) c2 |= (1 << j);
			if(V == 1) v |= (1 << j);
		}
		for(int s = 0; s <= k2; s ++){
			if((s | c2) != c2) continue;
			int v_ = v | s;
			match(id1[i], id3[v_], 1e9), match(id3[k2 ^ v_], id2[i], 1e9);
		}
		match(s, id1[i], ct[0][i]), match(id2[i], t, ct[1][i]);
	}
}
int dis[maxv << 2];
queue<int> q;
bool bfs(){
	q.push(s);
	for(int i = 1; i <= n; i ++) dis[i] = -1, head[i] = hd[i];
	dis[s] = 0;
	while(!q.empty()){
		int x = q.front();
		q.pop();
		for(int i = head[x]; i; i = nxt[i]){
			int j = to[i];
			if(dis[j] != -1 || !flow[i]) continue;
			dis[j] = dis[x] + 1;
			q.push(j);
		}
	}
	return dis[t] != -1;
}
int dfs(int x, int fl){
	if(x == t || !fl) return fl;
	int now = 0;
	for(int &i = head[x]; i; i = nxt[i]){
		int j = to[i];
		if(dis[j] != dis[x] + 1) continue;
		int nw = dfs(j, min(fl - now, flow[i]));
		now += nw, flow[i] -= nw, flow[i ^ 1] += nw;
		if(now == fl) return now;
	}
	return now;
}
int Dinic(){
	int ans = 0;
	while(bfs()) ans += dfs(s, 2e9);
	return ans;
}}
stack<int> s1[maxv], s2[maxv];
int st[maxn], tp = 0;

int main(){
	int n;
	scanf("%d %d", &n, &k);
	for(int i = 1; i <= n; i ++) for(int j = 1; j <= k; j ++) scanf("%d", &a[j][i]), a2[j][i] = a[j][i];
	for(int j = 1; j <= k; j ++) sort(a2[j] + 1, a2[j] + n + 1), k2 *= 2, k3 *= 3;
	k2 /= 2, k3 /= 3;
	k2 --, k3 --;
	int mid = n / 2;
	for(int i = 1; i <= n; i ++){
		if(a[1][i] <= a2[1][mid]) pos[i] = 0;
		else pos[i] = 1;
		for(int j = 2; j <= k; j ++){
			if(a2[j][mid] == a2[j][mid + 1]){
				if(a[j][i] < a2[j][mid]) val[i] = val[i] * 3;
				else if(a[j][i] > a2[j][mid]) val[i] = val[i] * 3 + 1;
				else val[i] = val[i] * 3 + 2;
			}else{
				if(a[j][i] <= a2[j][mid]) val[i] = val[i] * 3;
				else val[i] = val[i] * 3 + 1;
			}
		}
		ct[pos[i]][val[i]] ++;
		if(pos[i] == 0) s1[val[i]].push(i);
		else s2[val[i]].push(i);
	}
	flow::init();
	int res = flow::Dinic();
	if(res != n / 2) printf("NO\n");
	else{
		printf("YES\n");
		for(int y = 0; y <= k2; y ++){
			int x = id3[y];
			int now = 1;
			for(int i = flow::head[x]; i; i = flow::nxt[i]){
				int j = flow::to[i];
				if(flow::op[j] == 1){
					int c = flow::flow[i], d = flow::inv[j];
					if(!tp) now = 1;
					if(now == 1){
						while(c) st[++ tp] = s1[d].top(), s1[d].pop(), c --;
					}else{
						while(tp && c) printf("%d %d\n", s1[d].top(), st[tp]), tp --, s1[d].pop(), c --;
						if(c){
							now = 1;
							while(c) st[++ tp] = s1[d].top(), s1[d].pop(), c --;
						}
					}
				}else{
					int c = flow::flow[i ^ 1], d = flow::inv[j];
					if(!tp) now = 2;
					if(now == 2){
						while(c) st[++ tp] = s2[d].top(), s2[d].pop(), c --;
					}else{
						while(tp && c) printf("%d %d\n", st[tp], s2[d].top()), tp --, s2[d].pop(), c --;
						if(c){
							now = 2;
							while(c) st[++ tp] = s2[d].top(), s2[d].pop(), c --;
						}
					}
				}
			}
		}
	}
	return 0;
}
```
