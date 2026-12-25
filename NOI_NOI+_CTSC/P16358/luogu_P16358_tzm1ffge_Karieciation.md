简单题，但是为什么我会想不到分开算呢？

# 思路

发现海洋和陆地分别都联通，发现陆地本质是棵“树”。对于树点内的点，点与点的距离为曼哈顿距离。

但是你这么按照后半句想你就完蛋了，你就再也做不出这个题了。

首先肯定不方便把一个一个矩形缩成一个点，因为点于点之间相邻的方式可能是一条边，完全不方便转移，缩点也会较麻烦。

那考虑把连续的一行或者一列缩成一个点。但是我们还是不能基于上面的思路做，因为相邻方式还是可能是一条边，还是不可做。

但是这样缩点有什么好处呢？你发现连续的一行缩成一个点后，建出边权为 $1$ 的树后，我们可以轻松用 LCA 完整地算出关于列的所有答案，这个答案就是树上两点距离，缩列同理。所以建出两棵树拆贡献算就做完了。


# 代码
::::success[code]
倍增 LCA：
```cpp
#include <bits/stdc++.h>
char buf[1000010], obuf[1000010], *p1, *p2, *p3=obuf;
#define gc (p1==p2&&(p2=(p1=buf)+fread(buf, 1, 1000000, stdin), p1==p2) ? EOF : *p1++)
#define pc(x) (p3==obuf+1000000&&fwrite(p3=obuf, 1, 1000000, stdout), *p3++=(x))
#define LF pc('\n')
#define ll unsigned long long
#define ui unsigned int
#define N 1005
#define M 500005
#define K 19
#define tT template<typename T>
#define tA template<typename T, typename... Ts>
#define TX for(ui i=head[u]; i; i=edge[i].nxt)
using namespace std;
constexpr ui _2[K]= { 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536, 131072, 262144 } ;
namespace FastIO {
	tT inline void read(T& x) {
		x=0; char ch=gc; while(ch<'0'||ch>'9') ch=gc;
		while(ch>='0'&&ch<='9') x=(x<<3)+(x<<1)+(ch&15), ch=gc;
	}
	tA inline void read(T& x, Ts&... args) { read(x); read(args...); }
	tT inline void write(T x) {
		if(x==0) { pc('0'); return ; }
		static ui a[40]; ui t=0; while(x) a[++t]=x%10, x/=10; while(t) pc(a[t--]|48);
	}
}
using namespace FastIO;
namespace M_K_W_ {
	tT inline T max(const T a, const T b) { return a>b ? a : b; }
	tT inline T min(const T a, const T b) { return a<b ? a : b; }
	inline ui ABS(const ui a, const ui b) { return a<b ? b-a : a-b; }
	tT inline void S(T& a, T& b) { a^=b, b^=a, a^=b; }
	ui n, m, q, lg[M], rt, cnt, a[N][N], b[N][N];
	struct EDGE {
		struct Edge { ui to, nxt; } edge[M<<1];
		ui head[M], idx, dep[M], fat[M][K];
		inline void A(const ui u, const ui v) {
			edge[++idx].to=v, edge[idx].nxt=head[u], head[u]=idx;
		}
		inline void dfs(const ui u, const ui fa) {
			dep[u]=dep[fat[u][0]=fa]+1;
			for(ui i=1, j=0; j<lg[dep[u]]; ++i, ++j)
				fat[u][i]=fat[fat[u][j]][j];
			TX {
				const ui v=edge[i].to;
				if(v==fa) continue;
				dfs(v, u);
			}
		}
		inline ui LCA(ui x, ui y) {
			if(dep[x]<dep[y]) S(x, y);
			ui t=dep[x]-dep[y];
			while(t) x=fat[x][lg[t]], t-=_2[lg[t]];
			if(x==y) return x;
			for(ui i=lg[dep[x]]; i; --i)
				if(fat[x][i]!=fat[y][i])
					x=fat[x][i], y=fat[y][i];
			return fat[x][0]==fat[y][0] ? fat[x][0] : fat[x][1];
		}
		inline ui LEN(const ui x, const ui y) {
			const ui lca=LCA(x, y);
			return dep[x]+dep[y]-(dep[lca]<<1);
		}
	} F, E;
	char s[N][N];
	inline void solve() {
		read(n, q); m=n*n;
		for(ui i=1; i<=n; ++i) {
			s[i][1]=gc;
			while(s[i][1]!='.'&&s[i][1]!='#') s[i][1]=gc;
			for(ui j=2; j<=n; ++j) s[i][j]=gc;
			ui pre=2;
			for(ui j=2; j<=n; ++j)
				if(s[i][j]=='.') {
					if(pre<j) ++cnt;
					pre=j+1;
				} else a[i][j]=cnt+1;
		} cnt=0;
		for(ui j=1; j<=n; ++j) {
			ui pre=2;
			for(ui i=2; i<=n; ++i)
				if(s[i][j]=='.') {
					if(pre<i) ++cnt;
					pre=i+1;
				} else b[i][j]=cnt+1;
		} for(ui i=1; i<M-1; ++i, lg[i]=lg[i>>1]+1) ;
		for(ui i=1; i<n; ++i)
			for(ui j=2; j<n; ++j)
				if(s[i][j]=='#'&&s[i+1][j]=='#'&&(s[i][j-1]=='.'||s[i+1][j-1]=='.'))
					F.A(a[i][j], a[i+1][j]), F.A(a[i+1][j], a[i][j]);
		for(ui j=1; j<n; ++j)
			for(ui i=2; i<n; ++i)
				if(s[i][j]=='#'&&s[i][j+1]=='#'&&(s[i-1][j]=='.'||s[i-1][j+1]=='.'))
					E.A(b[i][j], b[i][j+1]), E.A(b[i][j+1], b[i][j]);
		F.dfs(1, 0), E.dfs(1, 0);
		while(q--) {
			ui sx, sy, ex, ey;
			read(sx, sy, ex, ey);
			if(sx==ex&&sy==ey) pc('0'), LF;
			else write(F.LEN(a[sx][sy], a[ex][ey])+E.LEN(b[sx][sy], b[ex][ey])), LF;
		}
	}
}
int main() {
	M_K_W_ :: solve();
	fwrite(obuf, 1, p3-obuf, stdout);
	return 0;
}
```


树剖 lca + 奇奇怪怪优化得到的次优解：
```cpp
#include <cstdio>
char buf[1000001], obuf[700010], *p1, *p2, *p3=obuf;
#define gc (p1==p2&&(p2=(p1=buf)+fread(buf, 1, 1000000, stdin)), *p1++)
#define ui unsigned int
#define N 1002
#define M 500002
#define tT template<typename T>
#define tA template<typename T, typename... Ts>
#define TX for(ui i=head[u]; i; i=edge[i].nxt)
namespace M_K_W_ {
	tT inline void read(T& x) {
		x=0; char ch=gc; while(ch<'0'||ch>'9') ch=gc;
		while(ch>='0'&&ch<='9') x=(x<<3)+(x<<1)+(ch&15), ch=gc;
	}
	tA inline void read(T& x, Ts&... args) { read(x); read(args...); }
	tT inline void write(T x) {
		if(x==0) { *p3++='0'; return ; }
		static ui a[8]; ui t=0; while(x) a[++t]=x%10, x/=10; while(t) *p3++=a[t--]|48;
	}
	char s[N][N];
	ui n, q, rt, cnt, a[N][N], b[N][N];
	struct EDGE {
		struct Edge { ui nxt, to; } edge[M<<1];
		ui head[M], idx, dep[M], fat[M], siz[M], son[M], wfa[M];
		inline void A(const ui u, const ui v) {
			edge[++idx].nxt=head[u], edge[head[u]=idx].to=v;
		}
		inline void dfs(const ui u, const ui fa) {
			dep[u]=dep[fat[u]=fa]+1, siz[u]=1;
			TX {
				const ui v=edge[i].to;
				if(v==fa) continue;
				dfs(v, u);
				siz[u]+=siz[v];
				if(siz[v]>siz[son[u]])
					son[u]=v;
			}
		}
		inline void dfs2(const ui u, const ui t) {
			wfa[u]=t;
			if(!son[u]) return ;
			dfs2(son[u], t);
			TX if(!wfa[edge[i].to]) dfs2(edge[i].to, edge[i].to);
		}
		inline ui LCA(ui x, ui y) {
			while(wfa[x]!=wfa[y])
				if(dep[wfa[x]]>dep[wfa[y]]) x=fat[wfa[x]];
				else y=fat[wfa[y]];
			return dep[x]>dep[y] ? y : x;
		}
		inline ui LEN(const ui x, const ui y) {
			const ui lca=LCA(x, y);
			return dep[x]+dep[y]-(dep[lca]<<1);
		}
	} F, E;
	inline void solve() {
		read(n, q);
		for(ui i=1; i<=n; ++i) {
			s[i][1]=gc;
			while(s[i][1]!='.'&&s[i][1]!='#') s[i][1]=gc;
			for(ui j=2; j<=n; ++j) s[i][j]=gc;
			ui pre=2;
			for(ui j=2; j<=n; ++j)
				if(s[i][j]=='.') {
					if(pre<j) ++cnt;
					pre=j+1;
				} else a[i][j]=cnt+1;
		} cnt=0;
		for(ui j=1; j<=n; ++j) {
			ui pre=2;
			for(ui i=2; i<=n; ++i)
				if(s[i][j]=='.') {
					if(pre<i) ++cnt;
					pre=i+1;
				} else b[i][j]=cnt+1;
		} for(ui i=1; i<n; ++i)
			for(ui j=2; j<n; ++j)
				if(s[i][j]=='#'&&s[i+1][j]=='#'&&(s[i][j-1]=='.'||s[i+1][j-1]=='.'))
					F.A(a[i][j], a[i+1][j]), F.A(a[i+1][j], a[i][j]);
		for(ui j=1; j<n; ++j)
			for(ui i=2; i<n; ++i)
				if(s[i][j]=='#'&&s[i][j+1]=='#'&&(s[i-1][j]=='.'||s[i-1][j+1]=='.'))
					E.A(b[i][j], b[i][j+1]), E.A(b[i][j+1], b[i][j]);
		F.dfs(1, 0), F.dfs2(1, 1), E.dfs(1, 0), E.dfs2(1, 1);
		while(q--) {
			ui sx, sy, ex, ey;
			read(sx, sy, ex, ey);
			if(sx==ex&&sy==ey) *p3++='0', *p3++='\n';
			else write(F.LEN(a[sx][sy], a[ex][ey])+E.LEN(b[sx][sy], b[ex][ey])), *p3++='\n';
		}
	}
}
int main() {
	M_K_W_ :: solve();
	fwrite(obuf, 1, p3-obuf, stdout);
	return 0;
}
```
::::
***
为啥我想不到拆贡献呢？
