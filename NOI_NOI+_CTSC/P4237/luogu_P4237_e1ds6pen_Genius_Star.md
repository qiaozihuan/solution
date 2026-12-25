### 思路：

这么板的费用流现在可不好找了。

考虑经典套路，对于岛 $i$，拆成一个入点 $in_i$ 一个出点 $out_i$，然后建立 $in_i \to out_i$ 容量为 $+\inf$ 费用为 $h_i$（野兽数量）的边。

然后对于一条 $u \to v$ 长度为 $w$ 的桥，由于是双向的，故要建立 $out_u \to in_v, out_v \to in_u$ 容量为 $+\inf$ 费用为 $w$ 的边。

然后对于一个雇佣兵 $i$，由源点向其所在岛屿 $p_i$ 的入点连一条容量为 $1$（只能雇佣一次）费用为 $q_i$ 的边；对于一个奖赏，由其所在岛屿 $q_i$ 的出点连向汇点容量为 $1$（只能找到一次）费用为 $0$ 的边。

跑一个最小费用最大流即可，可以通过最大流流量判断是否找到所有奖赏。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e3 + 10, M = 1e5 + 10; 
const ll INF = 1e18, inf = 1e9;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
struct edge{
	int v, c, w, nxt;
}e[M];
ll ans = 0;
int n, m, k, a, b, x, y, u, v, c, w, s, t, node, idx = 1;
int head[N], now[N];
ll dis[N];
bool vis[N];
inline void add(int u, int v, int c, int w){
	e[++idx] = {v, c, w, head[u]};
	head[u] = idx;
}
inline void Add(int u, int v, int c, int w){
	add(u, v, c, w);
	add(v, u, 0, -w);
}
inline bool spfa(){
	for(int i = 0; i <= node; ++i)
	  dis[i] = INF;
	queue<int> q;
	q.push(s);
	dis[s] = 0, vis[s] = 1;
	while(!q.empty()){
		int u = q.front();
		q.pop();
		vis[u] = 0;
		for(int i = head[u]; i; i = e[i].nxt){
			int v = e[i].v, c = e[i].c, w = e[i].w;
			if(dis[v] > dis[u] + w && c){
				dis[v] = dis[u] + w;
				if(!vis[v]){
					q.push(v);
					vis[v] = 1;
				}
			}
		}
	}
	return dis[t] != INF;
}
inline ll dfs(int u, ll mf, ll &ans){
	if(u == t)
	  return mf;
	vis[u] = 1;
	ll sum = 0;
	for(int i = now[u]; i && mf; i = e[i].nxt){
		now[u] = i;
		int v = e[i].v, c = e[i].c, w = e[i].w;
		if(!vis[v] && dis[v] == dis[u] + w && c){
			ll flow = dfs(v, min((ll)c, mf), ans);
			if(!flow)
			  dis[v] = INF;
			ans += flow * w;
			e[i].c -= flow;
			e[i ^ 1].c += flow;
			sum += flow;
			mf -= flow;
		}
	}
	vis[u] = 0;
	return sum;
}
inline pair<ll, ll> dinic(){
	ll sum = 0, ans = 0;
	while(spfa()){
		memcpy(now, head, sizeof(int) * (node + 1));
		sum += dfs(s, INF, ans);
	}
	return {sum, ans};
}
bool End;
int main(){
	n = read(), m = read(), a = read(), b = read(), s = 0, t = node = n << 1 | 1;
	for(int i = 1; i <= n; ++i){
		x = read();
		Add(i, i + n, inf, x);	
	}
	while(m--){
		u = read(), v = read(), w = read();
		Add(u + n, v, inf, w);
		Add(v + n, u, inf, w);
	}
	while(a--){
		x = read(), y = read();
		Add(s, y, 1, x);
	}
	for(int i = 1; i <= b; ++i){
		x = read(), y = read();
		Add(y + n, t, 1, 0);
		ans += x;
	}
	auto t = dinic();
	if(t.fi != b){
		puts("No");
		write(t.fi);
		return 0;
	}
	puts("Yes");
	write(ans - t.se);
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
