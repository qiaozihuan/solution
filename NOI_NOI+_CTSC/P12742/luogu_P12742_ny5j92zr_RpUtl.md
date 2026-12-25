很不错的计数 dp。

# 题意简述

给你一张有向图 $G=(V,E)$，$q$ 次给出 $u,v,d$，求从 $u$ 到 $v$ 的路径数量满足路径边数恰好为 $d$，**但是 $u,v$ 在路径上只能出现一次**。

$n\le 100,d\le 50,q\le 5\times 10^5。$

# 思路分析

不考虑起始点只能走一次的限制，其实是一个非常经典的矩阵优化 dp 问题，但因为本题 $d$ 较小，所以不适合矩阵优化，而 $q$ 又很多，所以考虑预处理出答案，$O(1)$ 回答询问。

设 $f_{i,j,k}$ 表示从 $i$ 出发，恰好走 $k$ 条边，最终走到 $j$ 的方案数，转移式为：

$$f_{i,j,k}=\sum_{(l,j)\in E}f_{i,l,k-1}$$

$\forall (u,v)\in E$，都有 $f_{u,v,1}=1$，这就是 dp 的初值，直接递推可以在 $O(n^3d)$ 的时间复杂度内完成。

回到本题，如何加入起始点只能走一次的限制，一个暴力的算法是将所有询问离线，然后枚举关于以 $u$ 为起点的所有询问，设计一个类似上面的 dp。设 $f_{i,j,k}$ 表示从 $u$ 走 $k$ 步走到 $i$，不经过 $j$ 的方案数。则有：

$$f_{i,j,k}=\sum_{(l,i)\in E}[l\ne j]f_{l,j,k-1}(i\ne u)$$

dp 的初始值为：$\forall (u,v)\in E,x\in V,f_{u,x,1}=1$。

所处所有 $f$ 后处理所有相关询问即可，时间复杂度可以做到 $O(n^2md+q)$。

接下来想要再进一步貌似十分困难，尝试转变思路：求出不带限制的路径数十分简单，是否可以考虑先求出所有方案数，再利用容斥减去不合法的方案数呢？

进一步的，若一条路径不合法，则路径上除了起始点 $i,j$，一定又经过了一次 $i$ 或 $j$，我们定义 $f_{i,j,k}$ 表示从 $i$ 出发，恰好走 $k$ 条边，最终走到 $j$ 的方案数，$h_{i,j,k}$ 表示从 $i$ 出发，恰好走 $k$ 条边，最终走到 $j$ 且路径中间没有经过 $i,j$ 的方案数。

防止算重，只考虑路径上第一个遇到 $i$ 或 $j$ 的位置。若从 $i$ 到 $j$ 的路径上走 $d$ 步遇到了节点 $j$，则这个方案为 $h_{i,j,d}\times f_{j,j,k-d}$。

若从 $i$ 到 $j$ 的路径上走 $d$ 步遇到了节点 $i$，仅靠当前的 dp 似乎难以转移（要从 $i$ 到 $i$ 走 $d$ 步且不碰到 $j$）。新定义 $g_{i,j,k}$ 表示表示从 $i$ 出发，恰好走 $k$ 条边，最终**走到 $i$ 且**路径中间没有经过 $i,j$ 的方案数，则这个方案为 $g_{i,j,d}\times f_{i,j,k-d}$。

最终可以得到 $h,g,f$ 的转移式：

$$f_{i,j,k}=\sum_{(l,j)\in E}f_{i,l,k-1}$$

$$h_{i,j,k}=f_{i,j,k}-\sum_{d=1}^{k-1}\left(g_{i,j,d}\times f_{i,j,k-d}+h_{i,j,d}\times f_{j,j,k-d}\right)$$

$$g_{i,j,k}=f_{{\color{red}i,i},k}-\sum_{d=1}^{k-1}\left(g_{i,j,d}\times f_{i,i,k-d}+h_{i,j,d}\times f_{j,i,k-d}\right)$$

~~注意下标啊，蒟蒻调了 30 min~~。

因为保证没有自环，只需要初始化 $f,h$ 即可，求出所有 $h$ 后，直接处理询问即可，时间复杂度 $O(n^3d+n^2d^2+q)$。

# Code

```cpp
#include <iostream>
#include <cstdio>
#include <vector>
using namespace std;
const int N=105,V=55;
int n,m,mod,q,w[N][N];
int f[N][N][V],g[N][N][V],h[N][N][V];
int main(){
	scanf("%d %d %d",&n,&m,&mod);
	for(int i=1,u,v;i<=m;i++){
		scanf("%d %d",&u,&v);
		w[u][v]=1;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(w[i][j])f[i][j][1]=h[i][j][1]=1;
		}
	}
	for(int k=2;k<=50;k++){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				for(int l=1;l<=n;l++){
					if(w[l][j]){
						f[i][j][k]+=f[i][l][k-1];
						f[i][j][k]%=mod;
					}
				}
			}
		}
	}
	for(int k=2;k<=50;k++){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				if(i==j)continue;
				long long x=0,y=0;
				for(int d=1;d<k;d++){
					x+=1ll*g[i][j][d]*f[i][j][k-d]%mod,x%=mod; // i->i->j 
					x+=1ll*h[i][j][d]*f[j][j][k-d]%mod,x%=mod; // i->j->j 
					y+=1ll*g[i][j][d]*f[i][i][k-d]%mod,y%=mod; // i->i->i 
					y+=1ll*h[i][j][d]*f[j][i][k-d]%mod,y%=mod; // i->j->i 
				}
				h[i][j][k]=(f[i][j][k]-x+mod)%mod;
				g[i][j][k]=(f[i][i][k]-y+mod)%mod;
			}
		}
	}
	scanf("%d",&q);
	int u,v,k;
	while(q--){
		scanf("%d %d %d",&u,&v,&k);
		printf("%d\n",h[u][v][k]);
	}
	return 0;
} 
```
如有错误，请指出。
