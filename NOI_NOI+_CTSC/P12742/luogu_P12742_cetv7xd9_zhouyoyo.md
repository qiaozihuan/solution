# Statement
给一张无重边、无自环的有向图。要求求出任意两点 $s,t$ 之间长度 $d$ 的路径数量，且经过 $s,t$ 至多一次。

$n\le 100,d\le 50$。
# Solution
统计定长路径可以联想到矩阵乘法。

我们利用矩阵乘法 ，计算邻接矩阵 $I^d=f_0(d,l,r)$ 。表示 $s,t$ 可以经过多次的方案数。

考虑先禁止经过 $l$，求出 $f_1(d,l,r)$ 。我们直接在矩阵乘法的每一步中，都不计算 $f_1(d,i,i)$ 。这样就保证了其不回到起点。

然后要减去 **多次** 经过 $r$ 的方案数。

先维护辅助状态：设 $f_2(d,r,l)$ 表示从 $r$ 移回到 $r$，且不经过 $l$ 的方案数。转移可以枚举最后一次经过 $l$ 的时间 $t$ ，剩下的部分要合规不经过 $l$ 到达 $r$，这就是预处理的 $f_1$ 。这样可以做到不重不漏的容斥： 

$$f_2(d,r,l)=f_0(d,r,r)-\sum_{t=1}^{d-1}f_0(d,r,l)f_1(d-t,l,r)$$

这样答案也是好算的，枚举第一次重复经过 $r$ 的时刻 $t_0$ ，后面就是一条 $r\to r$ 的路径。

$$g(d,l,r)=f_1(d,l,r)-\sum_{t=1}^{d-1}g(t,l,r)f_2(d-t,r,l)$$

综上，我们解决了此题。

时间复杂度 $O(dn^3+d^2m^2)$ ，可以通过此题。

# Code
```cpp
#include <bits/stdc++.h>
using namespace std;

#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,r,l) for(int i=(r);i>=(l);--i)

const int NR=105,DR=55;
int n,m,P,a,b,q;
int h[NR][NR];
int f0[DR][NR][NR],f1[DR][NR][NR],f2[DR][NR][NR],g[DR][NR][NR];

#define A(x,y) x=(x+y)%P
#define D(x,y) x=(x-y+P)%P 
#define V(x,y) (1ll*x*y%P)

void P1() { //求 F0,F1(F1 ban L)
	rep(i,1,n)
		f0[0][i][i]=1,f1[0][i][i]=1;
	rep(d,1,50)
		rep(k,1,n)
			rep(i,1,n) 
				rep(j,1,n) 
					A(f0[d][i][j],V(f0[d-1][i][k],h[k][j]));
	rep(d,1,50)
		rep(k,1,n)
			rep(i,1,n) 
				rep(j,1,n) 
					if(j^i)
						A(f1[d][i][j],V(f1[d-1][i][k],h[k][j]));
}

void P2() { //求 G 
	rep(d,1,50) {
		rep(l,1,n) 
			rep(r,1,n) {
				if(l==r)continue;
				g[d][l][r]=f1[d][l][r];
				rep(t,1,d-1) 
					D(g[d][l][r],V(g[t][l][r],f2[d-t][r][l]));
			}
		rep(r,1,n) {
			rep(l,1,n) {
				if(l==r)continue; //f2(r->r) 随意经过 (r) 不经过l 
				f2[d][r][l]=f0[d][r][r];
				rep(t,1,d-1) {
					D(f2[d][r][l],V(f0[t][r][l],f1[d-t][l][r]));
				}
			}
		} 
	}
}

void P3(int u=0,int v=0,int d=0) {
	cin>>q;
	while(q--) {
		cin>>u>>v>>d;
		cout<<g[d][u][v]<<'\n';
	}
}

int main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>P;
	rep(i,1,m)
		cin>>a>>b,h[a][b]=1;
	P1();
	P2();
	P3();
	return 0;
}


```
