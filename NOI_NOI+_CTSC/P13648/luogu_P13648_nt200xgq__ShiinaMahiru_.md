绷。题面何意味，害我想了很久这个建边的性质。

---

一句话题面：给定一个 DAG，求最小的 $k$ 使得从点集中任选 $k$ 个点必然存在至少一对点连通。

也可以理解为求图的最大独立集然后 +1。

然后我们使用 Dilworth 定理转化为最小链覆盖然后直接跑最小链覆盖即可。

```
#include <bits/stdc++.h>
#define llong long long
#define N 1005
using namespace std;

#define bs (1<<20)
char buf[bs], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,bs,stdin),p1==p2)?EOF:*p1++)
template<typename T>
inline void read(T& x){
	x = 0; int w = 1;
	char ch = gc();
	while(ch < '0' || ch > '9'){
		if(ch == '-') w = -w;
		ch = gc();
	}
	while(ch >= '0' && ch <= '9')
		x = (x<<3)+(x<<1)+(ch^48), ch = gc();
	x *= w;
}
template<typename T, typename ...Args>
inline void read(T& x, Args& ...y){
	return read(x), read(y...);
}

int x[N], y[N], s[N];
bitset<N> G[N];
int n;

int to[N*N], siz[N*N], nxt[N*N], head[N<<1], gsiz = 1;
#define mkarc(u,v,w) (++gsiz, to[gsiz]=v, siz[gsiz]=w, nxt[gsiz]=head[u], head[u]=gsiz)
int lev[N], cur[N];

int que[N], he, ta;
inline bool bfs(){
	for(int i = 1; i <= n*2+2; ++i) lev[i] = 0, cur[i] = head[i];
	que[he = ta = 1] = n*2+1, lev[n*2+1] = 1;
	while(he <= ta){
		int u = que[he++];
		if(u == n*2+2) return true;
		for(int i = head[u]; i; i = nxt[i]){
			int v = to[i];
			if(lev[v] || !siz[i]) continue;
			lev[v] = lev[u]+1;
			que[++ta] = v;
		}
	}
	return false;
}
inline int dfs(int u, int f){
	if(u == n*2+2) return f;
	int res = 0;
	for(int &i = cur[u]; i; i = nxt[i]){
		int v = to[i];
		if(lev[v] != lev[u]+1 || !siz[i]) continue;
		int d = dfs(v, min(f, siz[i]));
		if(!d) lev[v] = -1;
		siz[i] -= d, f -= d;
		siz[i^1] += d, res += d;
		if(!f) break;
	}
	return res;
}
inline int dinic(){
	int res = 0;
	while(bfs()) res += dfs(n*2+1, 1e9+7);
	return res;
}

int main(){
	freopen("in.txt", "r", stdin);
	read(n);
	for(int i = 1; i <= n; ++i) read(x[i], y[i], s[i]);
	for(int i = 1; i <= n; ++i)
		for(int j = 1; j <= n; ++j)
			if(max(abs(x[i]-x[j]), abs(y[i]-y[j])) <= max(s[i], s[j]) && y[i] < y[j])
				G[i][j] = true;
	for(int k = 1; k <= n; ++k)
		for(int i = 1; i <= n; ++i)
			if(G[i][k]) G[i] |= G[k];
	for(int i = 1; i <= n; ++i)
		for(int j = 1; j <= n; ++j)
			if(G[i][j] && i != j) mkarc(i, j+n, 1), mkarc(j+n, i, 0);
	for(int i = 1; i <= n; ++i){
		mkarc(n*2+1, i, 1), mkarc(i, n*2+1, 0);
		mkarc(i+n, n*2+2, 1), mkarc(n*2+2, i+n, 0);
	}
	int res = dinic();
	if(!res) puts("-1");
	else printf("%d", n-res+1);
	return 0;
}

```
