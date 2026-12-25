神了。令 $dfn_u$ 为 $u$ 的拓扑序。

考虑一条路径 $(v_1,v_2,\cdots)$ 是如何给 $u$ 做贡献的。我们在拓扑序上考虑。发现**一定有且只有一条边** $(v_x,v_{x+1})$ 使得 $dfn_{v_x}<dfn_u<dfn_{v_{x+1}}$。

考虑用这个性质去做。先用拓扑求出 $pre_{u,j}$ 为 $1$ 到 $u$ 重量模 $k$ 为 $j$ 的答案，$suf_{u,j}$ 为 $u$ 到 $n$ 的答案。于是可以通过这个快速算出某一条边的答案。

$dfn_{v_x}<dfn_u<dfn_{v_{x+1}}$ 说明 $(v_x,v_{x+1})$ 一定只能贡献出一段区间，由区间想到线段树。

于是对于每个节点，维护出拓扑序在这段区间能做的贡献。而删去某个节点相当于是单点查询。

时间复杂度 $O(nk+m+m\log n+n\log n)$。

:::success[AC code]
```cpp
#include <bits/stdc++.h>
#define ti chrono::system_clock::now().time_since_epoch().count()
#define rep(a,l,r) for(int a=l;a<=r;a++)
#define req(a,r,l) for(int a=r;a>=l;a--)
#define ll long long
#define ull unsigned long long
#define pf(x) push_front(x)
#define pb(x) push_back(x)
#define mkp(x,y) make_pair(x,y)
#define PII pair<int,int>
#define PLL pair<ll,ll>
#define fir first
#define sec second
using namespace std;
const ll INF = 1e17;
mt19937 gen(ti);
uniform_int_distribution<> rnd(1, 1e9);
namespace FastIO {
	template<typename T>inline void read(T &x) {
		x=0;int f=1;char c=getchar();
		for(;!isdigit(c);c=getchar()) if(c=='-')f=-1;
		for(;isdigit(c);c=getchar()) x=(x<<1)+(x<<3)+(c^48);x*=f;
	}
	inline void read(char &c) {
		c=getchar();
		while(isspace(c)) c=getchar();
	}
	inline void read(std::string &s) {
		s.clear();char c=getchar();
		for(;isspace(c);c=getchar());
		for(;!isspace(c)&&c!=EOF;c=getchar()) s+=c;
	}
	template<typename T,typename...Args>
	void read(T &x,Args&...args) {
		read(x);read(args...);
	}
	template<typename T>void print(T x) {
		if(x<0)x=-x,putchar('-');
		if(x>9)print(x/10);
		putchar((x%10)^48);
	}
	inline void print(char c) {
		putchar(c);
	}
	inline void print(std::string s) {
		rep(i,0,(int)s.size())putchar(s[i]);
	}
	inline void print(const char*s) {
		while(*s)putchar(*s++);
	}
	template<typename T,typename...Args>
	void print(const T &x,const Args&...args) {
		print(x);print(args...);
	}
}
using namespace FastIO;
#define go(u,tp) for(int i=g[tp].hd[u];i;i=g[tp].G[i].nxt)
const int N = 1e5+8;
const int p = 1e9+7;
PLL operator +(PLL x, PLL y) {
	if(x.fir == y.fir) return mkp(x.fir, (x.sec+y.sec)%p);
	return x.fir > y.fir?x:y;
}
int n, m;
int k, t;
struct graph {
	struct edge {
		int v, nxt;
	}G[N<<2];
	int tot, hd[N];
	int ind[N];
	void addedge(int u, int v) {
		G[++tot].v = v;	
		G[tot].nxt = hd[u];
		hd[u] = tot;
		ind[v]++;
	}
}g[2];
int w[N], c[N];

PLL pre[N][108], suf[N][108];
queue<int> q;
int dfn[N];

void topo0() {
	int cnt = 0;
	rep(i,1,n) rep(j,0,k-1) pre[i][j] = mkp(-INF, 0);
	pre[1][w[1]] = mkp(c[1], 1); 
	
	rep(i,1,n) if(!g[0].ind[i]) q.push(i);
	while(!q.empty()) {
		int u = q.front(); q.pop();
		dfn[u] = ++cnt;
		go(u,0) {
			int v = g[0].G[i].v;
			if(!--g[0].ind[v]) q.push(v); 
			rep(j,0,k-1) {
				if(pre[u][j].fir == -INF) continue;
				int nj = (j + w[v]) % k; 
				pre[v][nj] = pre[v][nj] + mkp(pre[u][j].fir + c[v], pre[u][j].sec);
			}
		}
	}
}

void topo1() {
	rep(i,1,n) rep(j,0,k-1) suf[i][j] = mkp(-INF, 0);
	suf[n][w[n]] = mkp(c[n], 1); 
	
	rep(i,1,n) if(!g[1].ind[i]) q.push(i);
	while(!q.empty()) {
		int u = q.front(); q.pop();
		go(u,1) {
			int v = g[1].G[i].v;
			if(!--g[1].ind[v]) q.push(v); 
			rep(j,0,k-1) {
				if(suf[u][j].fir == -INF) continue;
				int nj = (j + w[v]) % k; 
				suf[v][nj] = suf[v][nj] + mkp(suf[u][j].fir + c[v], suf[u][j].sec);
			}
		}
	}   
}

struct SGT {
#define ls (o<<1)
#define rs (o<<1|1)
#define mid ((l+r)>>1)
	PLL tag[N<<2]; 
	void pd(int o) {
		tag[ls] = tag[ls] + tag[o];
		tag[rs] = tag[rs] + tag[o];
		tag[o] = mkp(-INF, 0); 
	}
	void build(int o, int l, int r) {
		tag[o] = mkp(-INF, 0);
		if(l == r) return;
		build(ls, l, mid);
		build(rs, mid+1, r);
	}
	void upd(int o, int l, int r, int L, int R, PLL v) {
		if(L <= l && r <= R) { 
			tag[o] = tag[o] + v;
			return;
		}
		pd(o);
		if(L <= mid) upd(ls, l, mid, L, R, v);
		if(R > mid) upd(rs, mid+1, r, L, R, v); 
	}
	PLL qry(int o, int l, int r, int pos) {
		if(l == r) return tag[o];
		pd(o);
		if(pos <= mid) return qry(ls, l, mid, pos);
		return qry(rs, mid+1, r, pos);
	}
}T;


void init() {
	g[0].tot = g[1].tot = 0;
	rep(i,1,n) {
		g[0].hd[i] = g[1].hd[i] = 0;
		g[0].ind[i] = g[1].ind[i] = 0;
	}
}
void solve() {
	init();
	read(n), read(m);
	rep(i,1,n) read(w[i]), read(c[i]);
	rep(i,1,m) {
		int u, v;
		read(u), read(v);
		g[0].addedge(u, v);
		g[1].addedge(v, u);
	} 
	read(k), read(t);
	rep(i,1,n) w[i] %= k;
	topo0();
	topo1();
	T.build(1, 1, n);
	rep(u,1,n) 
		go(u,0) {
			int v = g[0].G[i].v;
			if(dfn[u]+1 > dfn[v]-1) continue;
			PLL res = mkp(-INF, 0);
			rep(j,0,k-1) {
				int vj = (t-j+k)%k;
				PLL tmp = mkp(pre[u][j].fir+suf[v][vj].fir,pre[u][j].sec*suf[v][vj].sec%p);
				res = res+tmp;
			}
			T.upd(1, 1, n, dfn[u]+1, dfn[v]-1, res);
		}
	if(dfn[1] > 1) T.upd(1, 1, n, 1, dfn[1]-1, pre[n][t]);
	if(dfn[n] < n) T.upd(1, 1, n, dfn[n]+1, n, pre[n][t]);
	rep(i,1,n) {
		PLL res = T.qry(1, 1, n, dfn[i]);
		if(res.fir < 0) puts("-1");
		else print(res.fir), print(' '), print(res.sec), print('\n');
	}
}
int main()
{
//	freopen("detour.in","r",stdin);
//	freopen("detour.out","w",stdout);
	int T;
	read(T);
	while(T--) 
		solve();
	return 0;
}
```
:::
