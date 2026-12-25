先将式子化为 $z(u) + z(v) =w(u,v)-p(u)-p(v)$。然后发现对于不同的连通块贡献是独立的。考虑如何做一个连通块。

我们先钦定联通块内任意一个点 $x$，使其 $z(x)=t$。然后可以发现，连通块内任意一个点 $i$ 都能被表示为 $k_it+c_i$ 的形式，其中 $k_i=1$ 或 $-1$。这是因为每条边其实是一个二元的方程，知道了一个一定能推出另外一个。因此我们找出连通块的一个 DFS 树并求出每个结点的 $k_i$ 和 $c_i$。此时考虑非树边。容易发现非树边 $(u,v)$ 可能有以下几种情况：

1. $k_u+k_v=0$，此时若 $c_u+c_v=w(u,v)$，则解不受限制，否则无解。
2. $k_u=-k_v$，那么令 $k_ut+c_u+k_vt+c_t=w(u,v)$，可以解出 $t$。在这种情况下，若有多条非树边解出的 $t$ 不一样，则也无解。另外，由于 $k_i=1$ 或 $-1$，则若 $t$ 为整数，则必有 $w(u,v)-c_u-c_t$ 为偶数。

然后其实还有限制。对于连通块的一个权值为 $p_u$ 的点，令其 $z(u)=k_ut+c_u$，必须要满足 $0 \le z(u)\le \min(p_u,l_u)$。其中 $l_u$ 表示与 $u$ 相连的边的边权的最小值。那么我们就可以利用这些不等式求出 $t$ 的取值范围 $[l,r]$。

接下来考虑如何求极值。对于一个联通块 $D$，其答案为 $\sum_{i\in D}^{}{k_i}t+\sum_{i \in D}c_i$，其极值一定在 $t=l$ 或 $r$ 时取到。那么最大值最小值也就可以求得了。

```cpp
#include <cmath>
#include <cstdio>
#include <vector>
#include <cstring>
#include <utility>
#include <cstdlib>
#include <iostream>
#include <algorithm>
using namespace std;
typedef pair<int, int> pii;
typedef long long ll;
#define pb push_back
#define px first
#define py second

const int N = 500005;
const int M = 3000005;
const int inf = 1e8;
struct edges{int to, next, w;}; edges edge[M << 1];
int n, m, cnt, tmpans; ll minn, maxn; vector<int> v;
int p[N], head[N], lim[N]; bool vis[N]; pii sol[N];
void chmin(int &x, int y){x = min(x, y);}
void chmax(int &x, int y){x = max(x, y);}

void add_edge(int u, int v, int w){
	edge[++ cnt].to = v; edge[cnt].next = head[u]; edge[cnt].w = w; head[u] = cnt;
}
void dfs(int u, int fa){
	vis[u] = true; v.pb(u);
	for(int i = head[u]; ~ i; i = edge[i].next){
		int v = edge[i].to, w = edge[i].w;
		if(v == fa) continue;
		if(! vis[v]){
			sol[v].px = - sol[u].px;
			sol[v].py = w - sol[u].py;
		    dfs(v, u);
		}else{
			if(sol[u].px == - sol[v].px){
				int tmp = sol[u].py + sol[v].py;
				if(tmp != w){puts("NIE"); exit(0);}
			}else{
				if(sol[u].px == 1){
					if((w - (sol[u].py + sol[v].py)) % 2 == 1){puts("NIE"); exit(0);}
					if(tmpans != inf){if(tmpans != (w - (sol[u].py + sol[v].py)) / 2){puts("NIE"); exit(0);}}
					else tmpans = (w - (sol[u].py + sol[v].py)) / 2;
				}else{
					if(((sol[u].py + sol[v].py) - w) % 2 == 1){puts("NIE"); exit(0);}
					if(tmpans != inf){if(tmpans != ((sol[u].py + sol[v].py) - w) / 2){puts("NIE"); exit(0);}}
					else tmpans = ((sol[u].py + sol[v].py) - w) / 2;
				}
			}
		}
	}
}
bool inseg(int x, int l, int r){if(x < l | x > r) return false; return true;}
int main(){
	scanf("%d %d", &n, &m); memset(head, -1, sizeof head); memset(lim, 0x3f, sizeof lim);
	for(int i = 1; i <= n; i ++) scanf("%d", &p[i]), lim[i] = p[i];
	for(int i = 1; i <= m; i ++){
		int u, v, w; scanf("%d %d %d", &u, &v, &w);
		w = p[u] + p[v] - w; add_edge(u, v, w); add_edge(v, u, w);
	}
	for(int u = 1; u <= n; u ++) for(int i = head[u]; ~ i; i = edge[i].next) chmin(lim[u], edge[i].w);
	for(int i = 1; i <= n; i ++) if(! vis[i]){
		sol[i] = {1, 0}; tmpans = inf; v.clear(); dfs(i, 0);
		ll k = 0, b = 0; int l = 0, r = inf;
		for(auto u: v){
			k += 1ll * sol[u].px; b += 1ll * sol[u].py;
			if(sol[u].px == 1) chmin(r, lim[u] - sol[u].py);
			else{chmin(r, sol[u].py); chmax(l, sol[u].py - lim[u]);}
		}
		if(l > r){puts("NIE"); exit(0);}
		if(tmpans != inf){
		    if(inseg(tmpans, l, r)){minn += k * tmpans + b; maxn += k * tmpans + b;} 
			else{puts("NIE"); exit(0);}
		}else{
		    ll tmax, tmin; tmax = max(k * l + b, k * r + b); tmin = min(k * l + b, k * r + b);
		    maxn += tmax; minn += tmin;
		}
	}
	printf("%lld %lld\n", minn, maxn); return 0;
}
```
