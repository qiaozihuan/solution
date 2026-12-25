模拟赛 T1，题面描述太屎，读了半小时才读懂题。形式化题意：给你一个森林，点有重量 $d$，有 $q$ 次询问，问你给你一个重量为 $s$ 的背包，最多能选几个点，要求对于每个被选的点，都有一个与其相邻的点被选。

看到森林，直接建一个超级根向所有树的根节点连边，问题转化成树。像这种强要求选连通块的问题，可以树上 dp，正常会设 $f_{i,j}$ 表示在 $i$ 子树内，给 $j$ 的重量的最大价值，但重量过大，考虑交换下标和值，即记 $f_{i,j}$ 表示在 $i$ 子树内，价值为 $j$ 的最小花费。

再考虑怎么转移，发现每个点要么选，要么不选，但选的话有两种情况，要么父亲被选了，要么有子节点被选。但你在子树内，决策不了父亲，只能你的父亲决策你，于是多记一种情况：只选了自己，没有子节点被选的情况。一共三种状态，对于每种状态和子节点的每种状态转移即可。

然后处理询问，对于一个 $s$，直接二分再判掉 $1$ 的特殊情况即可。但我赛时太唐，以为全局都不具有单调性，于是还写了个 ST 表。

至于时间复杂度，看上去枚举三维是 $O(n^3)$ 的，但实际是 $O(n^2)$ 的，因为每个点只会被它的父亲算一次。

代码：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=1005,INF=1e13;
int n,m,q,d[N],siz[N];
bool vis[N];
ll f[N][N][3],g[N],s,st[N][12];
vector<int> p[N];
void dfs(int u,int fa){vis[u]=1;for(int v:p[u]) if(v!=fa) dfs(v,u);}
void DP(int u,int fa){
	siz[u]=1,f[u][0][2]=INF,f[u][0][1]=d[u],f[u][0][0]=0;
	for(int v:p[u])if(v!=fa){
		DP(v,u);
		for(int j=siz[u];~j;j--)for(int k=siz[v];~k;k--)
			f[u][j+k][0]=min(f[u][j+k][0],f[u][j][0]+f[v][k][0]),
			f[u][j+k][0]=min(f[u][j+k][0],f[u][j][0]+f[v][k][1]),
			f[u][j+k][0]=min(f[u][j+k][0],f[u][j][0]+f[v][k][2]),
			f[u][j+k][2]=min(f[u][j+k][2],f[u][j][2]+f[v][k][0]),
			f[u][j+k][2]=min(f[u][j+k][2],f[u][j][2]+f[v][k][2]),
			f[u][j+k+2][2]=min(f[u][j+k+2][2],f[u][j][1]+f[v][k][1]),
			f[u][j+k+1][2]=min(f[u][j+k+1][2],f[u][j][2]+f[v][k][1]),
			f[u][j+k+1][2]=min(f[u][j+k+1][2],f[u][j][1]+f[v][k][2]),
			f[u][j+k][1]=min(f[u][j+k][1],f[u][j][1]+f[v][k][0]);			
		siz[u]+=siz[v];
	}
}
ll query(int l,int r){int k=__lg(r-l+1);return min(st[l][k],st[r-(1<<k)+1][k]);}
int ck(int l,int r){
	if(l==r) return g[l]<=s?l:0;
	int mid=(l+r)>>1;
	if(query(mid+1,r)<=s) return ck(mid+1,r);
	return ck(l,mid);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	memset(st,0x3f,sizeof(st));
	cin>>n>>m;for(int i=1;i<=n;i++) cin>>d[i];
	for(int i=0;i<=n;i++)for(int j=0;j<=n;j++)for(int p=0;p<=2;p++) f[i][j][p]=INF;	
	for(int i=1,u,v;i<=m;i++) cin>>u>>v,p[u].push_back(v),p[v].push_back(u);
	for(int i=1;i<=n;i++) if(!vis[i]) dfs(i,N),p[0].push_back(i);
	DP(0,N);
	for(int i=1;i<=n;i++) st[i][0]=g[i]=f[0][i][0];
	for(int k=1;k<=10;k++)for(int i=1;i+(1<<k)-1<=n;i++) st[i][k]=min(st[i][k-1],st[i+(1<<k-1)][k-1]);
	cin>>q;
	while(q--) cin>>s,cout<<ck(1,n)<<'\n'; 
	return 0;
}
```
