不会玩 Hall 定理，还是网络流好玩，而且网络流是最优解。

本题二分之后转判定是平凡的，然后建图跑最大流也不难想到，但是这个做法在本题的数据范围下应该过不去，正解应该是根据 Hall 定理状压判定，应该有紫了吧。
:::epigraph[——[关于本题难度](https://www.luogu.com.cn/discuss/973257)]
According to [To_our_starry_sea](https://www.luogu.com.cn/user/397329)
:::

## 暴力做法

经过一番不正规的分析，我认为直接跑网络流完全跑得过去，先简单地讲一下做法。

首先对每个关键点跑单源最短路，可以堆优化 Dijkstra，也可以 SLF 优化 SPFA，现在谁还会记得卡 SPFA 啊，实测 SLF 优化的 SPFA 是要比 Dijkstra 快的。时间复杂度分别是 $O(kM\log M)$ 和 $O(knM)$，SPFA 在随机图上也可以看作 $O(kM)$。

初始的 $n$ 个点为二分图的左部点，新开 $k$ 个点作为二分图的右部点，第 $i$ 个点分别往左部点连边，边权为第 $i$ 个关键点到该点的最短路。

然后我们二分长度，检查 $mid$ 是否为合法的答案，判定也很简单，把二分图中边权大于 $mid$ 的边删掉，源点 $s$ 给连左部点连容量为 $1$ 的边，右部点 $i$ 给汇点 $t$ 连容量为 $S_i$ 的边，然后跑最大流，看最大流是否为 $n$。

这么做的时间复杂度是 $O(nk\sqrt{n}\log V)$，其中 $V$ 是最短路的值域。$V$ 很大，可达 $10^{14}$，$\log V\approx 47$，无法通过。

我们对最短路离散化，这样就可以把二分的范围降到 $O(nk)$，实际可能更小，我们不妨假设其为 $O(m)$，那么我们的复杂度就为 $O(nk\sqrt{n}\log m)$，$\log m\approx 21$，检查的次数减少了一半以上，效率的提升很明显。

虽然时间复杂度看上去确实够呛，$nk=1.7\times 10^6$，乘个 $\sqrt{n}$，看起来跑一次就会超时，不过 Dinic 很明显跑不满，实际上是可以通过的。但是为什么呢？让我们分析一下。

考虑两种极端数据：

1. 最短路不同值特别多，也就是去重去掉的距离值很少，$nk\approx m$，此时二分次数达到上界，最多可以跑 $21$ 次 Dinic，但是每次建图会删掉很多条边权大于 $mid$ 的边，平均边数低，单次 Dinic 很快，卡不掉。
2. 最短路相同值特别多，删掉边权大于 $mid$ 的边的数量就变少了，平均边数多，但二分次数少，只会跑几次 Dinic，也卡不掉。

可以发现很难构造出二分次数接近上界且平均边数多的数据，如果真要卡，就需要在最大值附近造出大量不同的距离值，且累积增长非常平缓，形成一个“长尾”。然后容量限制需要恰好把答案逼到“长尾”的位置，并且每一步边数增量很小，使得二分不得不在多个不同的大阈值上停下来检查。这是相当困难的，因此网络流可以轻松通过本题。

实测所有点都可以在 $3$ 秒内跑完，如果用 SLF 优化 SPFA 的话可以在 $2.5$ 秒内跑完。

:::success[参考代码]{open}
```cpp
#include<bits/stdc++.h>
#define cin_fast ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0)
#define fi first
#define se second
#define in(a) a = read()
#define rep(i , a , b) for(int i = a ; i <= b ; i ++)
using namespace std;
typedef long long ll;
const int N = 2e5 + 25 , M = 3e6 + 5 , mod = 998244353;
const int inf = 0x3f3f3f3f;
const long long INF = 0x3f3f3f3f3f3f3f3f; 
inline int read() {
	int x = 0;
	char ch = getchar();
	bool f = 0;
	while('9' < ch || ch < '0') f |= ch == '-' , ch = getchar();    
	while('0' <= ch && ch <= '9') x = (x << 3) + (x << 1) + ch - '0' , ch = getchar();
	return f ? -x : x;
}
struct Edge{
	int n , v , limite;
}edge[M << 1];
int head[N] , eid = 1;
void eadd(int u , int v , int limite) {
	edge[++ eid].n = head[u] , edge[head[u] = eid].v = v , edge[eid].limite = limite;
}
vector<pair<int , int>>g[N];
int A[N] , S[N] , vt2;
ll dis[N];
int vis[N];
void DJ(int s) {
	priority_queue<pair<ll , int> , vector<pair<ll , int>> , greater<pair<ll , int>>>q;
	memset(dis , 0x3f , sizeof(dis));
	q.push({0 , s});
	dis[s] = 0;
    vt2 ++;
	while(!q.empty()) {
		int u = q.top().second;
		q.pop();
		if(vis[u] == vt2) continue;
		vis[u] = vt2;
		for(auto p : g[u]) {
			int v = p.first;
			ll w = p.second;
			if(dis[v] > dis[u] + w) {
				dis[v] = dis[u] + w;
                q.push({dis[v] , v});
			}
		}
	}
}
int s , t;
int cur[N] , dfn[N] , vt;
int dfs(int u , int limite) {
	if(u == t) return limite;
	int flow = 0;
	for(int i = cur[u] ; i ; i = edge[i].n) {
		cur[u] = i;
		int v = edge[i].v;
		if(dis[v] == dis[u] + 1 && edge[i].limite > 0) {
			int lim = dfs(v , min(limite , edge[i].limite));
			edge[i].limite -= lim , edge[i ^ 1].limite += lim;
			limite -= lim , flow += lim; 
			if(limite <= 0) break;
		}
	} 
	if(!flow) dis[u] = -1;
	return flow;
}
int Dinic() {
	int maxflow = 0;
	while(1) {
		queue<int>q;
		q.push(s);
		dis[s] = 1;
		dfn[s] = ++ vt;
		while(!q.empty()) {
			int u = q.front();
			if(u == t) break;
			q.pop();
			for(int i = head[u] ; i ; i = edge[i].n) {
				int v = edge[i].v;
				if(dfn[v] == vt || !edge[i].limite) continue;
				dis[v] = dis[u] + 1 , dfn[v] = vt;
				q.push(v);
			}
		}
		if(dfn[t] != vt) break;
		for(int i = 1 ; i <= t ; i ++) cur[i] = head[i];
		int flow;
        while ((flow = dfs(s , inf)) > 0) maxflow += flow;
	}
	return maxflow;
}
int n , m , k , cnt;
ll b[M] , d[18][100005];
bool check(ll x) {
    eid = 1 , memset(head , 0 , sizeof(head));
    s = n + k + 1 , t = n + k + 2;
	for(int i = 1 ; i <= n ; i ++) {
		eadd(s , i , 1) , eadd(i , s , 0);
	}
	for(int i = 1 ; i <= k ; i ++) {
		eadd(i + n , t , S[i]) , eadd(t , i + n , 0);
		for(int j = 1 ; j <= n ; j ++) {
            if(d[i][j] > x) continue;
			eadd(j , i + n , 1) , eadd(i + n , j , 0);
		}
	}
	return Dinic() == n;
}
signed main() {
	//cin_fast;
	in(n) , in(m) , in(k); 
	for(int i = 1 ; i <= m ; i ++) {
		int u , v , w;
		in(u) , in(v) , in(w); 
		g[u].push_back({v , w}) , g[v].push_back({u , w});
	}
	for(int i = 1 ; i <= k ; i ++) {
		in(A[i]) , in(S[i]);
		DJ(A[i]);
		for(int j = 1 ; j <= n ; j ++) {
			d[i][j] = b[++ cnt] = dis[j];
		}
	}
	sort(b + 1 , b + cnt + 1) , cnt = unique(b + 1 , b + cnt + 1) - b - 1;
	int l = 1 , r = cnt;
	ll ans;
	while(l <= r) {
		int mid = (l + r) >> 1;
		if(check(b[mid])) ans = b[mid] , r = mid - 1;
		else l = mid + 1;
	}
	cout << ans;
	return 0;
}
```
:::

## 小优化
为了避免被 Hack，稍稍优化一下就成最优解了。

注意到 $k$ 很小，设 $bit_u$ 表示左部点 $u$ 连接的右部点编号按位状压的集合，注意到有很多个点的 $bit_u$ 相同，于是我们可以缩点，这样点数就降到 $O(2^k)$。边数跟 $bit_u$ 中 $1$ 的个数有关，因此边数最多为 $2^{k-1}k$，优化到 $O(2^kk)$。大多数情况下，实际点数远小于 $2^k$，边数也对应地大量减少，常数特别小。

时间复杂度为 $O(2^kk\sqrt{2^k}\log m)$，常数极小，最慢的点在 $500ms$ 左右，如果用 SLF 优化 SPFA 的话甚至可以在 $300ms$ 内跑完，直接成为最优解。

:::success[参考代码]{open}
```cpp
#include<bits/stdc++.h>
#define cin_fast ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0)
#define fi first
#define se second
#define in(a) a = read()
#define rep(i , a , b) for(int i = a ; i <= b ; i ++)
using namespace std;
typedef long long ll;
const int N = 2e5 + 25 , M = 3e6 + 5 , mod = 998244353;
const int inf = 0x3f3f3f3f;
const long long INF = 0x3f3f3f3f3f3f3f3f; 
inline int read() {
	int x = 0;
	char ch = getchar();
	bool f = 0;
	while('9' < ch || ch < '0') f |= ch == '-' , ch = getchar();    
	while('0' <= ch && ch <= '9') x = (x << 3) + (x << 1) + ch - '0' , ch = getchar();
	return f ? -x : x;
}
struct Edge{
	int n , v , limite;
}edge[M << 1] , e[M << 1];
int head[N] , eid = 1;
inline void eadd(int u , int v , int limite) {
	edge[++ eid].n = head[u] , edge[head[u] = eid].v = v , edge[eid].limite = limite;
}
vector<pair<int , int>>g[N];
int A[N] , S[N] , vt2;
ll dis[N];
int vis[N];
void DJ(int s) {
	priority_queue<pair<ll , int> , vector<pair<ll , int>> , greater<pair<ll , int>>>q;
	memset(dis , 0x3f , sizeof(dis));
	q.push({0 , s});
	dis[s] = 0;
    vt2 ++;
	while(!q.empty()) {
		int u = q.top().second;
		q.pop();
		if(vis[u] == vt2) continue;
		vis[u] = vt2;
		for(auto p : g[u]) {
			int v = p.first;
			ll w = p.second;
			if(dis[v] > dis[u] + w) {
				dis[v] = dis[u] + w;
                q.push({dis[v] , v});
			}
		}
	}
}
int s , t , tot;
int cur[N] , dfn[N] , q[N] , hd , tl , vt;
int dfs(int u , int limite) {
	if(u == t) return limite;
	int flow = 0;
	for(int i = cur[u] ; i ; i = edge[i].n) {
		cur[u] = i;
		int v = edge[i].v;
		if(dis[v] == dis[u] + 1 && edge[i].limite > 0) {
			int lim = dfs(v , min(limite , edge[i].limite));
			edge[i].limite -= lim , edge[i ^ 1].limite += lim;
			limite -= lim , flow += lim; 
			if(limite <= 0) break;
		}
	} 
	if(!flow) dis[u] = -1;
	return flow;
}
int Dinic() {
	int maxflow = 0;
	while(1) {
		hd = tl = 0;
		hd = 1;
		q[++ tl] = s;
		dis[s] = 1;
		dfn[s] = ++ vt;
		while(hd <= tl) {
			int u = q[hd];
			if(u == t) break;
			hd ++;
			for(int i = head[u] ; i ; i = edge[i].n) {
				int v = edge[i].v;
				if(dfn[v] == vt || !edge[i].limite) continue;
				dis[v] = dis[u] + 1 , dfn[v] = vt;
				q[++ tl] = v; 
			}
		}
		if(dfn[t] != vt) break;
		for(int i = 1 ; i <= t ; i ++) cur[i] = head[i];
		int flow;
        while ((flow = dfs(s , inf)) > 0) maxflow += flow;
	}
	return maxflow;
}
int n , m , k , cnt;
ll b[M] , d[18][100005];
int bit[N] , c[(1 << 17) + 5];
bool check(ll x) {
    eid = 1 , memset(head , 0 , sizeof(head));
    s = n + k + 1 , t = n + k + 2;
	for(int i = 1 ; i <= k ; i ++) {
		eadd(i + n , t , S[i]) , eadd(t , i + n , 0);
		for(int j = 1 ; j <= n ; j ++) {
            if(d[i][j] > x) continue;
			bit[j] |= (1 << (i - 1));
		}
	}
	for(int i = 1 ; i <= n ; i ++) {
		c[bit[i]] ++;
	}
	for(int i = 1 ; i <= n ; i ++) {
		if(c[bit[i]] > 0) {
			eadd(s , i , c[bit[i]]) , eadd(i , s , 0);
			for(int j = 1 ; j <= k ; j ++) {
				if(bit[i] >> (j - 1) & 1) {
					eadd(i , n + j , c[bit[i]]) , eadd(n + j , i , 0);
				}
			}
			c[bit[i]] = 0;
		}
		bit[i] = 0;
	}
	return Dinic() == n;
}
signed main() {
	//cin_fast;
	in(n) , in(m) , in(k); 
	for(int i = 1 ; i <= m ; i ++) {
		int u , v , w;
		in(u) , in(v) , in(w); 
		g[u].push_back({v , w}) , g[v].push_back({u , w});
	}
	for(int i = 1 ; i <= k ; i ++) {
		in(A[i]) , in(S[i]);
		DJ(A[i]);
		for(int j = 1 ; j <= n ; j ++) {
			d[i][j] = b[++ cnt] = dis[j];
		}
	}
	sort(b + 1 , b + cnt + 1) , cnt = unique(b + 1 , b + cnt + 1) - b - 1;
	int l = 1 , r = cnt;
	ll ans;
	while(l <= r) {
		int mid = (l + r) >> 1;
		if(check(b[mid])) ans = b[mid] , r = mid - 1;
		else l = mid + 1;
	}
	cout << ans;
	return 0;
}
```
:::
