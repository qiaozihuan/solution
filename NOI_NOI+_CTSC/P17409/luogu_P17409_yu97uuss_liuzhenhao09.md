经典套路，但是之前其实也只见过一次。

首先题目可以看成做一个邻域背包，然后因为是计数背包所以是可删的，那么暴力可以做到每次查询 $O(1)$，每次修改则是 $O(Vdeg_u)$。

然后我们想一下树怎么做，我们发现每次修改改儿子很烦，我们考虑只记录每个点的所有儿子组成的背包，然后再枚举父亲有没有选，那么每次修改也只要改父亲的背包就好了。修改变成了 $O(V)$。

然后考虑一个经典的平面图定向的套路，我们有一个定理就是平面图可以定向，使得每个点的出度 $\leq 3$。我们有两种方法。第一种只能做到出度 $\leq 5$，就是每次找到度数最小的点然后把它删了，把所有的连边定向成它指出去，然后把边也删了。因为如果目前所有点度数 $\geq 6$，那么总边数 $m=\frac{\sum{deg_u}}{2}\geq\frac{6n}{2}=3n$，不能构成平面图。

第二种就是因为能定向所以直接跑一个网络流，源点连向每个边代表的点，流量限制为 $1$，然后每条边连向两个端点，限制为 $1$，然后每个点连向汇点，限制为 $3$。

定向结束之后就和树差不多了，我们每次修改就修改所有点的出边的对应点的背包，然后查询的时候枚举一下出边的点是否被选中，总复杂度就是 $O(kq_1V+2^kq_2)$ 的了。其中 $k=3$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD = 998244353,inv2 = (MOD + 1) / 2;
char buf[1<<21],*p1,*p2;
#define gc() getchar()
template <typename T>
inline void read(T& x){
    x = 0;
    int f = 1;
    char ch = gc();
    while(!isdigit(ch)){
        if(ch == '-') f = -1;
        ch = gc();
    }
    while(isdigit(ch)){
        x = (x << 1) + (x << 3) + ch - '0';
        ch = gc();
    }
    x *= f;
}
template <typename T>
inline void write(T x){
	if(x < 0) putchar('-'),x = -x;
	if(x > 9) write(x / 10);
	putchar(x % 10 + '0');
}
int qpow(int a,int b,int P = MOD){
	int res = 1;
	for( ; b; b >>= 1){
		if(b & 1) res = (res * a) % P;
		a = (a * a) % P;
	}
	return res;
}
const int INF = 1e18 + 7;
int n,m,S,T,q,qq;
int U[100010],V[100010];
struct edge{
	int to,nxt,w;
}e[200010];
int nE = 1,hd[100010],cur[100010];
void add(int u,int v,int w){
	e[++nE] = (edge){v,hd[u],w};
	hd[u] = nE;
}
void addedge(int u,int v,int w){
	add(u,v,w),add(v,u,0);
}
int idu[100010],idv[100010];
int d[100010];
bool bfs(){
	memset(d,0,sizeof(d));
	queue<int>q;
	d[S] = 1;
	q.push(S);
	while(!q.empty()){
		int u = q.front();
		q.pop();
		for(int i = hd[u]; i; i = e[i].nxt){
			int v = e[i].to,w = e[i].w;
			if(!w || d[v]) continue;
			d[v] = d[u] + 1;
			q.push(v);
			if(v == T) return 1;
		}
	}
	return 0;
}
int dinic(int u,int flow){
	if(u == T || flow <= 0) return flow;
	int rest = flow,k;
	for(int &i = cur[u]; i; i = e[i].nxt){
		int v = e[i].to,w = e[i].w;
		if(w && d[v] == d[u] + 1){
			k = dinic(v,min(rest,w));
			if(k <= 0) d[v] = 0;
			e[i].w -= k,e[i ^ 1].w += k,rest -= k;
			if(rest <= 0) break;
		}
	}
	return flow - rest;
}
vector<int>E[5010];
int a[5010],f[5010][5010];
signed main(){
	read(n),read(m),read(q),read(qq);
	int o = 0;
	for(int i = 1,k; i <= n; i++){
		read(k);
		for(int j = 1,x; j <= k; j++){
			read(x);
			if(i < x){
				o++;
				U[o] = i,V[o] = x;
			}
		}
	}
	S = m + n + 1,T = m + n + 2;
	for(int i = 1; i <= m; i++) addedge(S,i,1);
	for(int i = m + 1; i <= m + n; i++) addedge(i,T,3);
	for(int i = 1; i <= m; i++){
		idu[i] = nE + 1;
		addedge(i,U[i] + m,1);
		idv[i] = nE + 1;
		addedge(i,V[i] + m,1);
	}
	int maxflow = 0,flow;
	while(bfs()){
		memcpy(cur,hd,sizeof(hd));
		while(flow = dinic(S,INF)) maxflow += flow;
	}
	for(int i = 1; i <= m; i++){
		if(!e[idu[i]].w) E[U[i]].push_back(V[i]);
		else E[V[i]].push_back(U[i]);
	}
	q += qq;
	for(int i = 1; i <= n; i++){
		read(a[i]);
		for(int j = 0; j <= 5000; j++) f[i][j] = 1;
	}
	for(int u = 1; u <= n; u++){
		for(auto v : E[u]){
			for(int j = 5000; j >= a[u]; j--) (f[v][j] += f[v][j - a[u]]) %= MOD;
		}
	}
	int op,x,y;
	while(q--){
		read(op),read(x),read(y);
		if(op == 1){
			for(auto v : E[x]){
				for(int j = a[x]; j <= 5000; j++) (f[v][j] -= f[v][j - a[x]]) %= MOD;
			}
			a[x] = y;
			for(auto v : E[x]){
				for(int j = 5000; j >= a[x]; j--) (f[v][j] += f[v][j - a[x]]) %= MOD;
			}
		}
		else{
			int ans = 0;
			int sz = (int)E[x].size();
			for(int s = 0; s < (1LL << sz); s++){
				int tmp = 0;
				for(int i = 0; i < sz; i++) if(s >> i & 1LL) tmp += a[E[x][i]];
				if(y >= tmp) (ans += f[x][y - tmp]) %= MOD;
			}
			printf("%lld\n",(ans + MOD) % MOD);
		}
	}
	return 0;
}
```
