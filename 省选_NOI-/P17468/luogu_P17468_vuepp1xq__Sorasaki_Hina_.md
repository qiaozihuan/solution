好神奇的题目。

### 思路

首先解决 `?` 询问和移动操作。

操作只改变横坐标或纵坐标，所以很容易想到两个维度分开考虑。

两维独立，我们以某一个维度为例。

我们一开始的情况中，$x$ 是互不相同的，区间在 $[1,n]$ 中，我们设为 $L=1,R=n,\Delta=0$。

如果进行了一次 `L x'` 的操作，发现 $x\in(x',n]$ 会移到 $(1,n-x']$，$x\in[1,x']$ 都会到 $\{1\}$，发现 $L=1,R=n-x',\Delta=-x'$，区间 $[1,n]$ 变成了 $[1,n-x']$。

容易发现 $x$ 的区间是连续且只有一个的，在 $[L,R]$ 中，并且仅可能有 $L,R$ 两个位置会有 $\ge 2$ 个 $x$。

然后 $R$ 是同理的，发现所有初始的 $x$，我们都可以通过 $L,R,\Delta$，来 $O(1)$ 地算出操作后 $x$ 的位置。

可以去画画图模拟一下，就可以发现 $f(x_0)=\max(L,\min(R,x_0+\Delta))$。

于是我们解决了 `? x` 的操作，具体地，我们动态维护 $L,R,\Delta$，可以 $O(1)$ 算出一个点横坐标的值（纵坐标同理）。

对于这三个值的更新（以 `L x`、`R x`）为例：

1. `L x`：

$$
L \gets \max(1,L - x)\\R \gets \max(1,R-x)\\\Delta\gets\Delta-x
$$

2. `R x`：

$$
L \gets \min(n,L + x)\\R \gets \min(n,R+x)\\\Delta\gets\Delta+x
$$

于是考虑 `!` 询问。

由上面的分析得出，以横坐标为例，在 $[L,R]$ 中，并且仅可能有 $L,R$ 两个位置会有 $\ge 2$ 个 $x$（题目保证一开始点的行列互不相同）。

相当于我们会有两行（第 $L,R$ 行）会有一堆点在一个格子内。

纵坐标同理，所以最多会有 $4$ 个格子内点数 $\ge2$。

所以我们考虑这 $4$ 个格子内的点都是从哪些初始坐标过来的（求范围）：

对于点 $P(x,y)$，初始坐标 $(x_0,y_0)$，如果 $P$ 在那四个点内，$x_0,y_0$ 的范围满足：

（$1\le x_0\le \min(n,xL - x\Delta)$ 或 $\max(1,xR-x\Delta) \le x_0 \le n$）且（$1\le y_0 \le \min(n,yL-y\Delta)$ 或 $\max(1,yR-y\Delta) \le y_0\le n$）。

我们将 $x_0$ 的两种范围和 $y_0$ 的两种范围乘法原理一下，对应原来网格图里四个矩形（也对应那操作后的四个格子）：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/av2j5gmz.webp)

这表明了我们需要统计这四个矩形点的个数（令为 $x_1,x_2,x_3,x_4$），答案就是：

$$
\operatorname{C}_{x_1}^2 + \operatorname{C}_{x_2}^2 + \operatorname{C}_{x_3}^2 + \operatorname{C}_{x_4}^2
$$

但是我们若 $xL=xR$ 或 $yL=yR$，就说明只有两个（或 $xL=xR$ 且 $yL=yR$ 那就只有 $1$ 个）格子有两个以上的点，我们注意边界。

所以把 `!` 一离线，扫描线 + 树状数组去统计矩形内点的个数就做完了。

时间 $O((n+m)\log n)$。

### 赛时代码

```cpp
/*
_/        _/   _/_/_/_/_/_/   _/        _/         _/_/
_/        _/        _/        _/_/      _/       _/   _/
_/        _/        _/        _/  _/    _/      _/     _/
_/_/_/_/_/_/        _/        _/    _/  _/     _/       _/
_/        _/        _/        _/      _/_/     _/_/_/_/_/_/
_/        _/        _/        _/        _/    _/          _/
_/        _/   _/_/_/_/_/_/   _/        _/   _/            _/
*/
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<vector>
#define re register
#define endl '\n'
#define ll long long
#define fi const int&
#define fl const ll&
#define fc const char&
using namespace std ;
namespace IO {
	template<class T>inline void read(T &x){char c=getchar(),f=false;x=0;while(c<48||c>57) {f|=(c==45),c=getchar();}while(c>=48&&c<=57){x=(x<<3)+(x<<1)+(c^48),c=getchar();}if(f){x=~x+1;}}
	template<class T,class ...Arg>inline void read(T &x,Arg &...arg){read(x),read(arg...);}
	template<class T>inline void write(T x){if(x<0){putchar(45),x=~x+1;}if(x>9){write(x/10);}putchar(x%10|48);}
	template<class T>inline void write(T x,fc c){write(x),putchar(c);}
}using namespace IO ;
const int N = 3e5 + 5 ;
int T ;
int n,m ;
struct node {
	int x,y ;
}d[N] ;
struct daan {
	int x,y ;
	ll ans ;
}ans[N] ;
struct qry2 {
	ll zs,zx,ys,yx ;
}q2[N] ;
struct qry {
	int l,r ;
	int id,frm,op ; // frm: 0->zs, 1->zx, 2->ys, 3->yx
};
vector<qry> q[N] ;
int p[N] ;
class BIT {
	private :
	#define lb(x) ((x) & -(x))
	ll t[N] ;
	public :
	inline void clear (fi n) {fill(t,t + 1 + n,0) ;}
	inline void update (int x,fi k) {while (x <= n) t[x] += k,x += lb(x) ;}
	inline ll query (int l,int r) {
		if (l > r) return 0 ;
		re ll res = 0 ;--l ;
		while (l) res -= t[l],l -= lb(l) ;
		while (r) res += t[r],r -= lb(r) ;
		return res ;
	}
}bit ;
int tot ;
int ask[N] ;
inline ll C2 (fl k) {
	if (k < 2) return 0 ;
	return k * (k - 1) / 2 ;
}
inline void solve () {
	read(n,m) ;
	for (re int i = 1 ; i <= n ; ++i) {
		read(d[i].x,d[i].y) ;
		p[d[i].x] = d[i].y ;
		q[i].clear() ;
	}
	tot = 0 ;
	int xl = 1,xr = n,xd = 0 ;
	int yl = 1,yr = n,yd = 0 ;
	for (re int i = 1,x ; i <= m ; ++i) {
		char op ;
		do {op = getchar() ;} while (op != 'L' && op != 'R' && op != 'U' && op != 'D' && op != '?' && op != '!') ;
		if (op == 'L') {
			read(x) ;
			yd -= x ;
			yl = max(1,yl - x) ;
			yr = max(1,yr - x) ;
		}
		if (op == 'R') {
			read(x) ;
			yd += x ;
			yl = min(n,yl + x) ;
			yr = min(n,yr + x) ;
		}
		if (op == 'U') {
			read(x) ;
			xd -= x ;
			xl = max(1,xl - x) ;
			xr = max(1,xr - x) ;
		}
		if (op == 'D') {
			read(x) ;
			xd += x ;
			xl = min(n,xl + x) ;
			xr = min(n,xr + x) ;
		}
		if (op == '?') {
			read(x) ;
			++tot ;
			ask[tot] = 1 ;
			ans[tot].x = max(xl,min(xr,d[x].x + xd)) ;
			ans[tot].y = max(yl,min(yr,d[x].y + yd)) ;
		}
		if (op == '!') {
			++tot ;
			ask[tot] = 2 ;
			q2[tot] = {0,0,0,0} ;
			if (xl == xr && yl == yr) {
				q2[tot].zs = n ;
				continue ;
			}
			int rx1 = min(n,max(0,xl - xd)) ;
			int lx2 = max(1,min(n + 1,xr - xd)) ;
			int ry1 = min(n,max(0,yl - yd)) ;
			int ly2 = max(1,min(n + 1,yr - yd)) ;
			if (xl == xr) {
				q2[tot].zs = ry1 ;
				q2[tot].ys = n - ly2 + 1 ;
				continue ;
			}
			if (yl == yr) {
				q2[tot].zs = rx1 ;
				q2[tot].zx = n - lx2 + 1 ;
				continue ;
			}
			if (rx1 >= 1 && ry1 >= 1) q[rx1].push_back({1,ry1,tot,0,1}) ;
			if (rx1 >= 1 && ly2 <= n) q[rx1].push_back({ly2,n,tot,2,1}) ;
			if (lx2 <= n && ry1 >= 1) {
				q[n].push_back({1,ry1,tot,1,1}) ;
				if (lx2 > 1) q[lx2 - 1].push_back({1,ry1,tot,1,-1}) ;
			}
			if (lx2 <= n && ly2 <= n) {
				q[n].push_back({ly2,n,tot,3,1}) ;
				if (lx2 > 1) q[lx2 - 1].push_back({ly2,n,tot,3,-1}) ;
			}
		}
	}
	bit.clear(n) ;
	for (re int i = 1 ; i <= n ; ++i) {
		bit.update(p[i],1) ;
		for (re qry &it : q[i]) {
			re ll res = bit.query(it.l,it.r) ;
			if (it.frm == 0) q2[it.id].zs += it.op * res ;
			else if (it.frm == 1) q2[it.id].zx += it.op * res ;
			else if (it.frm == 2) q2[it.id].ys += it.op * res ;
			else if (it.frm == 3) q2[it.id].yx += it.op * res ;
		}
	}
	for (re int i = 1 ; i <= tot ; ++i) {
		if (ask[i] == 1) {
			write(ans[i].x,' ') ;
			write(ans[i].y,endl) ;
		}
		else {
			ans[i].ans = C2(q2[i].zs) + C2(q2[i].zx) + C2(q2[i].ys) + C2(q2[i].yx) ;
			write(ans[i].ans,endl) ;
		}
	}
}
int main () {
	read(T) ;
	while (T--) solve() ;
	return 0 ;
}
```
