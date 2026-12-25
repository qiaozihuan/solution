## [原题传送门](https://www.luogu.com.cn/problem/P7736)

## 前置知识

[LGV 引理](https://www.luogu.com.cn/problem/P6657)

## 解法

首先我们发现这道题要求两个点集之间路径无重复点的方案数，所以 LGV 引理是跳不掉的。
我们先把 LGV 引理的公式放出来：

$M = \begin{bmatrix}
e(A_1,B_1) & e(A_1,B_2) & \cdots & e(A_1,B_n)\\
e(A_2,B_1) & e(A_2,B_2) & \cdots & e(A_2,B_n)\\
\vdots & \vdots & \ddots & \vdots \\
e(A_n,B_1) & e(A_n,B_2) & \cdots & e(A_n,B_n)
\end{bmatrix}$

$\det(M) = \sum_{S:\,A\to B} (-1)^{N(\sigma(S))}\prod_{i=1}^{n} w(S_i)$

相信各位大佬都知道这个式子的意义，要是看不懂可以去[学习](https://oi-wiki.org/graph/lgv/)一下。

那么我们发现这道题非常符合这个公式，现在只要证明路径交点与终点逆序对的关系就可以直接套原来的公式。

我们设一条终点的起点为 $u_i$，终点为 $v_i$。
我们发现如果要是原来的起点 $u_1$ 在 $u_2$ 的上方，那么抵达终点是要是 $v_1$ 仍然在 $v_2$ 的上面，那么这两条路径的交点数量一定为偶数，否则一定为奇数。考虑他们每次产生交点，上下交点的相对顺序一定颠倒，那么要保持相对顺序不变，交点一定为偶数。将这个结论推广一下，发现终点序列每增加一个逆序对会增加奇数个交点。换句话说，逆序对数的奇偶性与交点的奇偶性是一样的。于是我们求出每个起点到每个终点的的路径数量，然后塞入行列式求值即可。

解决这个问题我们可以用 BFS，也可以递推，两种方法差不多，这里用递推的方法，我们设假设 $u_i$ 为起点，设 $d_{i,j}$ 表示当前起点到达第 $i$ 层 $j$ 号点的路径条数，那么从小到大枚举层数，再枚举边，每次将边的终点加上边起点的方案数即可，注意初始 $d_{1,u_i}=1$。

我的代码在实现递推时用了一个更傻的方法，多枚举了当前层的点，这里讲的是后面想起的，但懒得改了，与代码实际上是一致的。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define inf 1e18
#define mod 998244353
using namespace std;
const int maxn = 2e2 + 100;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
inline bool blank(const char x) {return !(x^32)||!(x^10)||!(x^13)||!(x^9);}
template<typename Tp> inline void read(Tp &x) {x=0; register bool z=true; register char a=gc(); for(;!isdigit(a);a=gc()) if(a=='-') z=false; for(;isdigit(a);a=gc()) x=(x<<1)+(x<<3)+(a^48); x=(z?x:~x+1);}
inline void read(double &x) {x=0.0; register bool z=true; register double y=0.1; register char a=gc(); for(;!isdigit(a);a=gc()) if(a=='-') z=false; for(;isdigit(a);a=gc()) x=x*10+(a^48); if(a!='.') return x=z?x:-x,void(); for(a=gc();isdigit(a);a=gc(),y/=10) x+=y*(a^48); x=(z?x:-x);}
inline void read(char &x) {for(x=gc();blank(x)&&(x^-1);x=gc());}
inline void read(char *x) {register char a=gc(); for(;blank(a)&&(a^-1);a=gc()); for(;!blank(a)&&(a^-1);a=gc()) *x++=a; *x=0;}
inline void read(string &x) {x=""; register char a=gc(); for(;blank(a)&&(a^-1);a=gc()); for(;!blank(a)&&(a^-1);a=gc()) x+=a;}
template<typename T,typename ...Tp> inline void read(T &x,Tp &...y) {read(x),read(y...);}
template<typename Tp> inline void write(Tp x) {if(!x) return pc(48),void(); if(x<0) pc('-'),x=~x+1; register int len=0; register char tmp[64]; for(;x;x/=10) tmp[++len]=x%10+48; while(len) pc(tmp[len--]);}
inline void write(const double x) {register int a=6; register double b=x,c=b; if(b<0) pc('-'),b=-b,c=-c; register double y=5*powl(10,-a-1); b+=y,c+=y; register int len=0; register char tmp[64]; if(b<1) pc(48); else for(;b>=1;b/=10) tmp[++len]=floor(b)-floor(b/10)*10+48; while(len) pc(tmp[len--]); pc('.'); for(c*=10;a;a--,c*=10) pc(floor(c)-floor(c/10)*10+48);}
inline void write(const pair<int,double>x) {register int a=x.first; if(a<7) {register double b=x.second,c=b; if(b<0) pc('-'),b=-b,c=-c; register double y=5*powl(10,-a-1); b+=y,c+=y; register int len=0; register char tmp[64]; if(b<1) pc(48); else for(;b>=1;b/=10) tmp[++len]=floor(b)-floor(b/10)*10+48; while(len) pc(tmp[len--]); a&&(pc('.')); for(c*=10;a;a--,c*=10) pc(floor(c)-floor(c/10)*10+48);} else cout<<fixed<<setprecision(a)<<x.second;}
inline void write(const char x) {pc(x);}
inline void write(const bool x) {pc(x?49:48);}
inline void write(char *x) {fputs(x,stdout);}
inline void write(const char *x) {fputs(x,stdout);}
inline void write(const string &x) {fputs(x.c_str(),stdout);}
template<typename T,typename ...Tp> inline void write(T x,Tp ...y) {write(x),write(y...);}
int T , K , n[maxn] , c[maxn][maxn] , m[maxn] , d[maxn][maxn];
vector<int> t[maxn][maxn];
inline int ksm(int x , int k) {
	int res = 1;
	while(k) {
		if(k & 1) res = res * x % mod;
		x = x * x % mod;
		k >>= 1;
	}
	return res;
}
inline void init() {
	for(int i = 1; i <= K; ++i) for(int j = 1; j <= n[i] + 10; ++j) t[i][j].clear();
}
inline int det() {
	int w = 1;
	for(int i = 1; i <= n[1]; ++i) {
		int to = i;
		while(!c[to][i] && to <= n[1]) to++;
		if(!c[to][i] || to > n[1]) return 0ll;
		if(to != i) swap(c[i] , c[to]) , w = mod - w;
		int inv = ksm(c[i][i] , mod - 2);
		for(int j = i + 1; j <= n[1]; ++j) {
			int d = c[j][i] * inv % mod;
			for(int k = i; k <= n[1]; ++k) c[j][k] = (c[j][k] - c[i][k] * d % mod + mod) % mod;
		}
		w = w * c[i][i] % mod;
	} 
	return w;
}
inline void work() {
	read(K);
	for(int i = 1; i <= K; ++i) read(n[i]);
	init();
	for(int i = 1; i < K; ++i) read(m[i]);
	for(int i = 1; i < K; ++i) {
		for(int j = 1; j <= m[i]; ++j) {
			int u , v;
			read(u , v);
			t[i][u].push_back(v);
		}
	}
	for(int i = 1; i <= n[1]; ++i) {
		for(int j = 1; j <= K; ++j) for(int o = 1; o <= n[j] + 10; ++o) d[j][o] = 0;
		d[1][i] = 1;
		for(int j = 1; j < K; ++j) for(int u = 1; u <= n[j]; ++u) if(d[j][u]) for(auto v:t[j][u]) (d[j + 1][v] += d[j][u]) %= mod;
		for(int j = 1; j <= n[K]; ++j) c[i][j] = d[K][j];
	}
	write(det() , '\n');
}
signed main() {
	read(T);
	while(T--) work();
	return !("May this journey lead me to the stars!");
}
```
:::
