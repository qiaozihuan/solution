首先考虑建个圆方树，那么两点间距离即为树上边权异或和。

考虑这个环会造成什么影响，注意到对于环上固定的两个点来说，它们间的异或和至多只会有两种值，且一条路径异或上整个环的权值之后即为另外一条路径的权值。

那么你可以直接随机这张图的一棵生成树，则问题转化为两点间的路径上的点可以选择是否异或上一个值，求最小异或和。

这个问题可以直接树上前缀线性基，即每个点储存到根的线性基，然后查询的时候将两个点上的线性基合并即可。

时间复杂度 $ O(n\log V + q \log^2 V) $。

```cpp
//どうしてどうしてどうしてどうして
#include<bits/stdc++.h>
#define siz(u) ((int)(u.size()))
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
#define IOSIZE 100000
	unsigned int precision = 6, POW[10] = {1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000, 1000000000};
	char obuf[IOSIZE], *p3 = obuf;
	char ibuf[IOSIZE], *p1 = ibuf, *p2 = ibuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
	template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !(ch>47 and ch<58) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while ((ch>47 and ch<58)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
	inline bool read(char &s) { while (s = getchar(), isspace(s) and s != EOF); return s != EOF; }
	inline void print(char x) { putchar(x); }
	inline bool read(char *s) { char ch; while (ch = getchar(), (ch<33) && ch != EOF); if (ch == EOF) return false; while (!(ch<33) and (ch != EOF)) *s++ = ch, ch = getchar(); *s = '\0'; return true; }
	inline void print(char *x) { while (*x) putchar(*x++); }
	inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), (ch<33) and ch != EOF); if (ch == EOF) return false; while (!(ch<33)) s += ch, ch = getchar(); return true; }
	inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	inline bool read(bool &b) { char ch; while(ch=getchar(), (ch<33) and ch != EOF); return ch == EOF ?false :(b=ch^48, true); }
	inline void print(bool b) { putchar(b+48); }
	inline bool read(double &x) { char ch = getchar(); int f = 1; for(x=0; (ch<48 or 57<ch) and (ch != EOF); ch=getchar()) if(ch == '-')	f = -1; if(ch == EOF)	return false; for(x=0; 47<ch and ch<58; ch=getchar())	x = x*10 + (ch^48); if(ch != '.')	return x *= f, true; double y = 0.1; for(ch=getchar(); 47<ch and ch<58; ch=getchar())	x += y*(ch^48), y /= 10; return x *= f, true; }
	inline void print(double x) { if(x < 0) putchar('-'), x = -x; if(!precision) print((unsigned long long)(x-(unsigned long long)(x)>=0.5 ?x+1 :x)); else { unsigned long long xx = x; double y = ((x-xx)*POW[precision]); unsigned long long yy = (y-(unsigned long long)(y)>=0.5 ?y+1 :y); if(yy == POW[precision])	xx++, yy = 0; print(xx), putchar('.'); for(int j=precision-1; ~j; j--)	putchar(48+yy/POW[j]%10); } }
	template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
	template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
	template<typename T> inline T read() { T a; return read(a), a; }
	struct Fast_IO { 
		bool flag = 1;
		inline ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } 
		inline void SetPrecision(int x) { if(x > 9)	throw std::runtime_error("Precision too high!"); else if(x < 0) throw std::runtime_error("Precision too low!"); else precision = x; } 
		inline operator bool() { return flag; }
	} io;
	Fast_IO& operator >> (Fast_IO &io, char *b) { return io.flag &= read(b), io; }
	template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return io.flag &= read(b), io; }
	template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
bool MS;
const int N=1e6+10;

int n,m,q,a[N],p,c[N];
int dfn[N],low[N],cnt,stk[N],tp,bel[N];
int dep[N],fa[N];
bitset<N> instk;
struct Edge {
	int v,w,val;
};
vector<Edge> e[N];
vector<int> g[N];
vector<vector<int> > ans;
struct Base {
	int p[32],pos[32];
	void insert(int c,int it) {
		if (!c) return ;
		Rep(i,31,0) {
			if (!(c&(1<<i))) continue;
			if (!p[i]) {
				p[i]=c,pos[i]=it;
				return ;
			}
			if (dep[it]>dep[pos[i]]) swap(c,p[i]),swap(it,pos[i]);
			c^=p[i];
		}
		return ;
	}
	void Merge(Base x) {
		Rep(i,31,0) if (x.p[i]) insert(x.p[i],x.pos[i]);
		return ;
	}
}b[N];
bitset<N> vis;
int d[N];
inline void dfz(int u,int f,int lst) {
	fa[u]=f,vis[u]=1,dep[u]=dep[f]+1;
	for (auto [v,w,val] : e[u]) {
		if ((w^1)==lst) continue;
		if (!vis[v]) {
			d[v]=d[u]^val;
			dfz(v,u,w);
		} else {
			if (dep[v]<dep[u]) {
				p++;
				int x=u;
				while (x!=v) bel[x]=p,x=fa[x];
				c[p]=d[v]^d[u]^val;
			}
		}
	}
	return ;
}
namespace newgraph {
	int siz[N],son[N],top[N];
	bitset<N> vis;
	void dfs(int u,int f) {
		dep[u]=dep[f]+1,siz[u]=1,fa[u]=f;
		b[u].insert(c[bel[u]],u);
		for (auto v : g[u]) { 
			if (v==f) continue;
			b[v]=b[u];
			dfs(v,u);
			siz[u]+=siz[v];
			if (siz[v]>siz[son[u]]) son[u]=v;
		}
		return ;
	}
	void df5(int u,int tp) {
		top[u]=tp;
		if (!son[u]) return ;
		df5(son[u],tp);
		for (auto v : g[u]) {
			if (v==fa[u] or v==son[u]) continue;
			df5(v,v);
		}
		return ;
	}
	int calc_LCA(int u,int v) {
		while (top[u]!=top[v]) {
			if (dep[top[u]]<dep[top[v]]) swap(u,v);
			u=fa[top[u]];
		}
		return (dep[u]<dep[v]?u:v);
	}
	void init() {
		dfz(1,0,2e9);
		rep(i,1,n) if (fa[i]) g[fa[i]].eb(i),g[i].eb(fa[i]);
		rep(i,1,n) fa[i]=0,dep[i]=0;
		dfs(1,0),df5(1,1);
		return ;
	}
}
bool MT;
signed main() {
	// freopen("cmq.in","r",stdin);
	// freopen("cmq.out","w",stdout);
	cin>>n>>m>>q;p=n;
	rep(i,1,m) {
		int u,v,w;cin>>u>>v>>w;
		e[u].pb({v,i<<1,w}),e[v].pb({u,i<<1|1,w});
	}
	newgraph::init();
	while (q--) {
		int u,v;cin>>u>>v;
		int lca=newgraph::calc_LCA(u,v);
		Base now=b[u];now.Merge(b[v]);
		int val=d[u]^d[v];
		Rep(i,31,0) if (dep[lca]<dep[now.pos[i]]) val=min(val,val^now.p[i]);
		cout<<val<<endl;
	}
	// cerr<<(&MT-&MS)/1024.0/1024.0<<"MB\n";
	return (0-0);
}
```
