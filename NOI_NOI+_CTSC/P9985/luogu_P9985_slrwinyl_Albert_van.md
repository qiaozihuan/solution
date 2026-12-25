[题](https://www.luogu.com.cn/problem/P9985)。看到题想到[摆渡车](https://www.luogu.com.cn/problem/P5017)和最近的 [Shipping](https://www.luogu.com.cn/problem/AT_abc374_f) 这一类题，都是发车之后间隔 $T$ 才能再次发车并最小化等待时间（这题是一端发车完毕后间隔 $T$ 另一端才能发车）。那两题的核心想法就是，把发车时刻集合划分为若干形如“某个 $t_i$ 开始**连续地每隔 $T$ 发一班车**”（可以只发一班），DP 状态定义为 $f(i)$ 表示“（按 $t$ 排序后）第 $i$ 辆车开始准备连续发车，此时前 $i$ 辆车等待时间和的最小值”，设置哨兵 $t_{n+1}=\inf$ 那么答案即为 $f(n+1)$，转移枚举上次开始连续发车的时间点即可，$\mathcal O(n^2)$，Shipping 那题要加一维状态记录 $k$。

考虑搬到这题。两座车站的车子分别按 $t$ 排序存进 $a$ 和 $b$ 里。第一直觉是想一维状态能不能直接做，发现有点问题，因为在做同一端不断发车的转移时，你无法实时获知对向列车的等待时间和。

![](https://s3.bmp.ovh/imgs/2024/12/10/9be8c71a0400deb5.png)

（类似柳卡图，纵轴时间，线是列车的行进，点是左/右端列车出现的时间点。考虑 $i$ 为左端蓝点的情况，按照摆渡车的做法，图中对应的转移是 $f(i)\gets f(i-1)$ 即从上一个蓝点【红点】转移过来，但同时要考虑到 $f(i)$ 从绿点转移的情况，仅靠 $i$ 一维状态无法获知有哪些绿点在等待发车）

那自然想到加一维状态。左侧 $n$ 辆车，右侧 $m$ 辆车，$f(x,y)(b_y\le a_x-T)$ 表示：左侧第 $x$ 辆车**准备连续发车**（这辆车开走后，左侧不再发车，间隔 $T$ 后右侧积压的车辆全部发车，如此左右交替，可以只发一次）、右侧的前 $y$ 辆车**已经全部开出**，此时左侧前 $x$ 辆和右侧前 $y$ 辆的最小等待时间和；$f(x,y)(a_x\le b_y-T)$ 同理。例子，图中 $x$ 为蓝/红点、$y$ 为黄点时状态有良定义。

转移两种，一是 $f(x,y)\to f(x+1,y),f(x,y+1)$，二是左右交替的连续发车，这个用刷表法做，一轮左右交替不会超过 $n$ 次，直接实现是 $\Theta(n^3)$ 的。发现你做这个刷表，以 $b_y\le a_x-T$ 为例，实际上只关心 $x$ 的值以及一个贡献 $s_y$ 等于 $f(x,y)$ 加上 $y$ 以后的、时间点在 $a_x+T$ 以前的右侧车辆（例子，图中绿点）等待时间和，那么取 $\min\{s_y\}$ 去刷表即可，一个 $x$ 只用刷一轮，整体 $\mathcal O(n^2)$。实现细节：

- 新建两个哨兵 $a_{n+1}=2\times 10^{12},b_{m+1}=3\times 10^{12}$。
- $x$ 和 $y$ 只有一个能放在外层枚举。$x$ 放外层，内层枚举 $y$，对于一个 $y$ 找到最大的 $a_x\le b_y-T$ 时，从 $y$ 开始做一轮左右交替刷表。
- 停止刷表的判断，就是某次去对面并折返形成的长 $2\times T$ 的时间段内本侧没有车，此时从对面折返后退出。
- $x=0/y=0$ 的边界问题。
- 多次涉及查找某个 $a_i/b_i+kT$ 的时间点前后最近的车子。偷懒直接二分了，所以实际上是 $\mathcal O(n^2\log n)$ 的，精细可以离线扫一遍严格 $\mathcal O(n^2)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define ll long long

using namespace std;

void cmn(ll& x,ll y){if(x>y) x=y;}

const int N=5141;

int n,m;ll a[N],b[N],sa[N],sb[N],f[N][N],T;

void ext(int p,int q,ll t,ll s,bool sid,bool brk){switch(sid){
	case 0:{
		int y=lower_bound(b+1,b+m+1,t+T)-b;
		cmn(f[p][y],s);if(brk) return ;
		int x=upper_bound(a+1,a+n+1,t+2*T)-1-a;
		ext(q,x,t+T,s+(x-p)*(t+2*T)-(sa[x]-sa[p]),1,x==p);
		break;
	}case 1:{
		int x=lower_bound(a+1,a+n+1,t+T)-a;
		cmn(f[x][p],s);if(brk) return ;
		int y=upper_bound(b+1,b+m+1,t+2*T)-1-b;
		ext(q,y,t+T,s+(y-p)*(t+2*T)-(sb[y]-sb[p]),0,y==p);
		break;
	}
}}

int X[N],Y[N];ll t[N];

//#include "xzr.hpp"

int main()
{
	//wxd;//Xzr;
	int M;scanf("%d%lld",&M,&T);while(M--){
		char s[3];ll x;scanf("%s%lld",s,&x);switch(s[0]){
			case'A':a[++n]=x;break;
			case'B':b[++m]=x;break;
		}
	}
	a[++n]=2e12;b[++m]=3e12;a[n+1]=b[m+1]=1e18;
	sort(a+1,a+n+1);sort(b+1,b+m+1);
	for(int x=1;x<=n;++x) sa[x]=sa[x-1]+a[x];
	for(int y=1;y<=m;++y) sb[y]=sb[y-1]+b[y];
	for(int x=1,y=1;x<=n;++x){
		while(b[y]<=a[x]+T) ++y;
		--y;Y[x]=y;
	}
	for(int y=1,x=1;y<=m;++y){
		while(a[x]<=b[y]+T) ++x;
		--x;X[y]=x;
	}
	memset(t,63,sizeof(t));memset(f,63,sizeof(f));f[0][0]=0;
	for(int x=0;x<=n;++x){ll s=1e18;
		for(int y=0;!y||b[y]<=a[x]-T;++y) cmn(f[x+1][y],f[x][y]),
			cmn(s,f[x][y]+(Y[x]-y)*(a[x]+T)-(sb[Y[x]]-sb[y]));
		if(x) ext(x,upper_bound(b+1,b+m+1,a[x]+T)-1-b,a[x],s,0,0);
		for(int y=x?Y[x]+(b[Y[x]]<a[x]+T):0;y<=m;++y){
			cmn(t[y],f[x][y]+(X[y]-x)*(b[y]+T)-(sa[X[y]]-sa[x]));
			if(a[x+1]>b[y]-T) ext(y,upper_bound(a+1,a+n+1,b[y]+T)-1-a,b[y],t[y],1,0);
			cmn(f[x][y+1],f[x][y]);
		}
	}
	printf("%lld",f[n][m]);
}
```
