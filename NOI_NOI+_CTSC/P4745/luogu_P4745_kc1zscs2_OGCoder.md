$dp_i$ 表示 $i$ 到 $n$ 的期望花费。
$$
dp_i=\frac{1}{d_i}\sum_{(i,v)\in E}\min(dp_i,dp_v)+1
$$
其中 $d_i$ 表示节点 $i$ 的度数。

如果有 $k$ 个比它小的 $v$，那么有
$$
dp_i=\frac{d_i-k}{d_i}dp_i+\frac{1}{d_i}\sum_{(i,v)\in E \wedge dp_v<dp_i} dp_v+1
$$
整理得
$$
dp_i=\frac{\sum_{(i,v)\in E \wedge dp_v<dp_i} dp_v+d_i}{k}
$$
这个可以跑一个 Dijkstra，按 $dp_i$ 从小到大排序，这样转移到 $i$ 的时候，$dp_v<dp_i$ 的肯定都转移完了，那就可以统计出 $\sum$ 和 $k$ 了。

```c++
#include<bits/stdc++.h>
using namespace std;
#define int long long
#ifdef OGCoder
#define dc(x) cerr<<(x)
#define de(x) cerr<<#x<<"="<<(x)<<' '
#define bug(x) cerr<<#x<<"="<<(x)<<'\n'
#else
#define dc(x) (void)0
#define de(x) (void)0
#define bug(x) (void)0
#endif
#define rep(i,j,k) for(int i=(j);i<=(k);i++)
#define per(i,j,k) for(int i=(j);i>=(k);i--)
template<class T>inline bool ckmin(T &x,const T &y){return x>y?x=y,1:0;}
template<class T>inline bool ckmax(T &x,const T &y){return x<y?x=y,1:0;}
inline int read(){
    int f=1,w=0,ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar()) if(ch == '-')f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar()) w=(w<<3)+(w<<1)+(ch^48);
    return f*w;
}
#define pii pair<int,int>
#define fi first
#define se second
#define pdi pair<double,int>
inline int read();
const int N = 3e5 + 10, INF = 1e14;
int n, m;
int h[N], e[N * 2], ne[N * 2], idx;
void add(int a, int b) {
	idx++;
	e[idx] = b, ne[idx] = h[a], h[a] = idx;
}
double sum[N];
int cnt[N], du[N], st[N];
double f[N];
void dijkstra(int s) {
	priority_queue<pdi, vector<pdi>, greater<pdi> > pq;
	pq.push({0, s});
	while (pq.size()) {
		auto t = pq.top();
		pq.pop();
		int u = t.se;
		de(u), bug(f[u]);
		if (st[u]) continue;
		st[u] = true;
		for (int i = h[u]; i; i = ne[i]) {
			int v = e[i];
			if (st[v]) continue;
			cnt[v]++;
			sum[v] += f[u];
			f[v] = (sum[v] + du[v]) / cnt[v];
			pq.push({f[v], v});
		}
	}
}
signed main() {
	n = read(), m = read();
	rep(i, 1, n - 1) f[i] = INF;
	rep(i, 1, m) {
		int u = read(), v = read();
		add(u, v);
		add(v, u);
		du[u]++, du[v]++;
	}
	dijkstra(n);
	printf("%.9lf", f[1]);
	return 0;
}
```
