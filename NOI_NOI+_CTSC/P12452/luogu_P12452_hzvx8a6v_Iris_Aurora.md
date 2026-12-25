> 给定 $n$ 个节点的树，你要给 $n-1$ 条树边染色。
>
> 问在不存在一条长度为 $k$ 的路径满足，路径中**所有边**的颜色互不相同的染色方案中，使用颜色数的最大值。
>
> $2\le n\le 10^5,2\le k\le \min(n,30)$。

发现要在路径上一个节点切断一条路径，就是把这个节点连接的路径边染成同色，在这个基础上考虑树形 dp。

我们很自然地想到定义 dp 状态，令 $f_{u,i}$ 表示染完 $u$ 子树内所有边，颜色互不相同的向下路径**最大长度限制为 $i$** 的最大合法颜色数。

但我们发现当我们从 $u$ 转移到 $fa_u$ 的时候还需要讨论 $(fa_u,u)$ 这条边的选法，很不方便，于是我们把 $f$ 的状态扩大到染完 $u$ 子树内所有边和 $(fa_u,u)$。

讨论 $f$ 的转移，先假设 $(fa_u,u)$ 和其余 $u$ 相连的边均异色，**从 $u$ 出发的**，和 $u$ 相连边颜色和 $(fa_u,u)$ **颜色不同**的最长向下路径长度 $\le i$，只考虑子树内的边：

- 子树内所有和 $u$ 相连的边异色，那么我们对于 $v$ 子树可以选 $f_{v,j}$ 种颜色当且仅当 $j\le i\land i+j< k$。

- 子树内有和 $u$ 相连的边集同色，那么一开始有 $1$ 种公共颜色。

  对于 $v$ 子树：

  - 如果 $(u,v)$ 选择公共颜色，那么可以采用状态 $f_{v,j}$ 当且仅当 $i+j<k$，贡献 $f_{v,j}-1$ 种新颜色。

  - 否则 $(u,v)$ 不选择公共颜色，那么可以采用状态 $f_{v,j}$ 当且仅当 $j\le i\land i+j<k$，贡献 $f_{v,j}$ 种新颜色。

  遍历时记录当前选过/没选 $(u,v)$ 染为公共颜色的最大颜色数 $res/sum$。

  上述两种情况对于 $u\not=1$，$f_{u,i+1}=\max(f_{u,i+1},res+1)$，否则记录答案。

- 然后此时如果 $u=1$ 我们不用继续转移，否则讨论 $(fa_u,u)$ 和 $u$ 相连的边集同色，同理一开始有 $1$ 种公共颜色。

  对于 $v$ 子树：

  - 如果 $(u,v)$ 选择公共颜色，那么可以采用状态 $f_{v,j}$ 当且仅当 $i+j<k$，贡献 $f_{v,j}-1$ 种新颜色。

  - 否则 $(u,v)$ 不选择公共颜色，那么可以采用状态 $f_{v,j}$ 当且仅当 $j\le i\land i+j<k$，贡献 $f_{v,j}$ 种新颜色。

  同第 $2$ 种情况，记录 $res/sum$，有 $f_{u,i+1}=\max(f_{u,i+1},res)$。

时间复杂度 $\mathcal{O}(nk^2)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 1e5 + 10;
const int MAXK = 30 + 5;
const int inf = 0x3f3f3f3f;

int n,K;
ll ans=0;
ll f[MAXN][MAXK];
vector<int>G[MAXN],E[MAXN];

void dfs(int u,int fth){
	for(int v:G[u]){
		if(v==fth) continue;
		E[u].push_back(v);
		dfs(v,u);
	}
	FL(i,0,K-1) f[u][i]=-inf;
	if(E[u].empty()){
		f[u][1]=1;
		return;
	}
	FL(i,1,K-1){
		ll sum=0,res=-inf;
		for(int v:E[u]){
			ll mx=-inf;
			FL(j,1,min(K-1-i,i)) mx=max(mx,f[v][j]);
			res=max(res,sum+mx),sum+=mx;
		}
		if(u==1) ans=max(ans,res);
		else f[u][i+1]=max(f[u][i+1],res+1);
	}
	FL(i,1,K-1){
		ll sum=1,res=-inf;
		for(int v:E[u]){
			ll nmx=-inf,cmx=-inf;
			FL(j,1,min(K-1-i,i)) nmx=max(nmx,f[v][j]);
			FL(j,1,i) cmx=max(cmx,f[v][j]-1);
			res=max(sum+cmx,res+max(nmx,cmx)),sum+=nmx;
		}
		if(u==1) ans=max(ans,res);
		else f[u][i+1]=max(f[u][i+1],res+1);
	}
	if(u==1) return ;
	FL(i,0,K-1){
		ll sum=1,res=-inf;
		for(int v:E[u]){
			ll nmx=-inf,cmx=-inf;
			FL(j,1,min(K-1-i,i)) nmx=max(nmx,f[v][j]);
			FL(j,1,K-1-i) cmx=max(cmx,f[v][j]-1);
			res=max(res+max(nmx,cmx),sum+cmx),sum+=nmx;
		}
		f[u][i+1]=max(f[u][i+1],res);
	}
}

int main(){
	freopen("tree.in","r",stdin);
	freopen("tree.out","w",stdout);
	scanf("%d%d",&n,&K);
	FL(i,1,n-1){
		int u,v;
		scanf("%d%d",&u,&v);
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dfs(1,0);
	printf("%lld\n",ans);
}
```
