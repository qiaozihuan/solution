提供一个非点分治做法。

多重背包插入一个元素是 $O(m)$ 的，而合并是 $O(m^2)$ 的，如果使用一般的树形 dp 方法复杂度是 $O(nm^2)$，过不去，考虑把合并改为插入以降低复杂度。

与一般的树形 dp 类似，记 $f_{i,j}$ 表示仅考虑 $i$ 的子树内的元素，且选的元素构成一个包含 $i$ 的连通块（为了方便，一个物品也不选也是合法状态），背包容量为 $j$ 时能获得的最大价值。相当于选择时若选择某元素则必须选其父亲（前提是其父亲位于 $i$ 子树内）。

设 $son_x$ 为 $x$ 的重儿子，$nfd_x$ 为 dfn 为 $x$ 的点的编号，$sz_x$ 为 $x$ 子树内点数。虽然合并是做不了了，但是继承一个子树的信息是可以的。直接继承 $f_{son_x}$，然后暴力插入轻子树内的元素即可，即启发式合并。插入时做法与其他题解相同，但是只考虑 $x$ 子树内元素。

具体地，在 dfs 时最后进入重子树，使重儿子 dfn 最大，记 $g_{i,j}$ 表示考虑了 $x$ 子树内 dfn 不小于 $i$ 的元素，且这些元素构成的森林中，若选了某元素则必选其父亲（前提是其父亲 dfn 不小于 $i$），背包容量为 $j$ 时能获得的最大价值。讨论 $nfd_i$ 处的元素选不选，可分别从 $g_{i+1}$ 和 $g_{i+sz_{nfd_i}}$ 处转移，方程不再赘述。注意到在计算重儿子 $son_x$ 子树外的信息时，最多只会访问 $g_{dfn_{son_x}}$ 而不关心 $son_x$ 子树内其他结点的 $g$ 值，而 $g_{dfn_{son_x}}$ 等于 $f_{son_x}$，直接将 $f_{son_x}$ 复制过来然后计算 $i<dfn_{son_x}$ 的 $g_i$ 即可。

$f_i$ 是选择的连通块的根恰为 $i$ 时各容量的最大价值，将所有 $f_{i,m}$ 取 $\max$ 即为答案。

时间复杂度 $O(Tnm\log n)$，常数小。

代码（由于不如某些二进制分组的劣复杂度点分治短，一气之下压了下行）：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=505,M=4005;
int T,n,m,w[N],c[N],d[N],sz[N],son[N],dfn[N],nfd[N],tim,ans,f[N][M];
vector<int>E[N];
void dfs(int x,int pr){
	sz[x]=1,son[x]=0;
	for(int y:E[x])
		if(y^pr&&(dfs(y,x),sz[x]+=sz[y],sz[y]>sz[son[x]]))
			son[x]=y;
}
void dsu(int L,int R){
	static int q[M],g[N][M];
	memcpy(g[R+1],f[nfd[R+1]],m+1<<2);
	for(int i=R,x;i>=L;--i){
		if(x=nfd[i],i>L) memcpy(g[i],g[i+sz[x]],m+1<<2);
		else memset(g[i],0,m+1<<2);
		for(int k=0;k<c[x];++k)
			for(int j=k,l=0,r=-1,t=0;j<=m;j+=c[x],++t){
				l+=l<=r&&t-q[l]>d[x];
				if(t) g[i][j]=max(g[i][j],g[i+1][q[l]*c[x]+k]+(t-q[l])*w[x]);
				while(l<=r&&g[i+1][q[r]*c[x]+k]-q[r]*w[x]<=g[i+1][t*c[x]+k]-t*w[x]) --r;
				q[++r]=t;
			}
	}
	memcpy(f[nfd[L]],g[L],m+1<<2);
}
void calc(int x,int pr){
	nfd[dfn[x]=++tim]=x;
	for(int y:E[x]) if(y^pr&&y^son[x]) calc(y,x);
	if(son[x]) calc(son[x],x),dsu(dfn[x],dfn[son[x]]-1);
	else for(int i=0,t=0;i<=m;++i) f[x][i]=w[x]*(t+=t<d[x]&&(t+1)*c[x]<=i);
	ans=max(ans,f[x][m]);
}
void work(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;++i) scanf("%d",&w[i]);
	for(int i=1;i<=n;++i) scanf("%d",&c[i]);
	for(int i=1;i<=n;++i) scanf("%d",&d[i]);
	for(int i=1,u,v;i<n;++i) scanf("%d%d",&u,&v),E[u].push_back(v),E[v].push_back(u);
	dfs(1,1),calc(1,1),printf("%d\n",ans),ans=tim=0;
	for(int i=1;i<=n;++i) E[i].clear();
}
int main(){
	for(scanf("%d",&T);T--;work()) ;
	return 0;
}
```
