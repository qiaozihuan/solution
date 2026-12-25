## 1. Description

给定一个 $n$ 个点，$m$ 条边的无向图，保证图中的最长简单路径的长度不超过 $10$，已知让每个点成为关键点的代价，求让每个点与最近的关键点的距离均不超过 $1$ 的最小代价。

## 2. Solution

首先这是独立集问题的变式，所以我们考虑在 dfs 生成森林上进行 DP，而我们不难发现在决策过程中，一个点只有三种状态：

1. 本身就是关键点 
2. 本身不是关键点但是附近有关键点
3. 本身不是关键点且附近没有关键点

而题中又保证了图中的最长简单路径的长度不超过 $10$，所以 dfs 生成树的最大深度不超过 $10$，又因为 dfs 生成树的一个重要性质：非树边只有返祖边，因此我们就可以直接把一个节点的所有祖先的状态压成一个三进数，那么状态数最多只有 $3^{10}=59049$，这是可以接受的，所以我们考虑一个 DP，$f_{u,st}$ 表示当前在节点 $u$，$u$ 与 $u$ 的祖先的状态是 $st$，且 $u$ 已经考虑的子树**完成**覆盖的最小代价。

首先约定在三进制中对应位为 $0$ 表示本身是关键点，$1$ 表示不是关键点但是附近有关键点，$2$ 表示不是关键点且附近也没有关键点。

那么初始化 dfs 生成树的根的 DP 值时，就有 $\begin{cases}f_{rt,0}=c_{rt}\\f_{rt,1}=\infty\\f_{rt,2}=0\end{cases}$，因为此时还没有考虑任何子树。

然后对于一般节点，初始化 $f_{u,st}=\infty$，首先从父亲转移，枚举祖先的所有状态与当前节点选或不选，分类讨论：

1. 当 $u$ 不选时，判断 $u$ 可以到达的祖先中是否存在关键点，如果存在，那么 $u$ 的状态为 $1$，否则状态为 $2$。
2. 当 $u$ 被选择时，将 $u$ 所有可以到达的状态为 $2$ 的祖先修改为 $1$。

得到新状态后转移即可。

然后向每一个儿子递归求解，注意递归完一个儿子后要根据儿子的 DP 值修改当前节点的 DP 值，因为 DP 的状态是 $u$ 已经考虑的子树**完成**覆盖，但是新递归完一个儿子后，当前节点的原 DP 值并没有考虑这个新增的儿子，而这个儿子的 DP 值却考虑了这个儿子的所有子树，所以要用这个儿子的 DP 值强制更新当前节点的 DP 值，这个儿子对应的状态只能是 $0$ 或 $1$。

最后的答案就是每棵生成树的最优解之和。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=20005,M=59055;
int n,m;
ll ans;
int c[N],dep[N],num[M][11],pw[15];
ll f[15][M];
bool vis[N];
vector<int>e[N];
void init(){//预处理每个数在三进制下每位的值，方便查询
	pw[0]=1;
	for(int j=1;j<=10;j++)pw[j]=pw[j-1]*3;
	for(int i=1,carry;i<59049;i++){
		carry=1;
		for(int j=0;j<10;j++){
			num[i][j]=num[i-1][j]+carry;
			if(num[i][j]==3)carry=1,num[i][j]=0;
			else carry=0; 
		}
	}
}
void dfs(int u){
	vis[u]=1;
	if(!dep[u]){
		f[0][0]=c[u];
		f[0][1]=8e18;
		f[0][2]=0;
	}else{
		vector<int>anc;
		for(int v:e[u])
			if(vis[v])anc.push_back(dep[v]);
		fill(f[dep[u]],f[dep[u]]+pw[dep[u]+1],8e18);
		for(int st=0;st<pw[dep[u]];st++){
			bool flag=0;
			for(int v:anc)
				if(num[st][v]==0)flag=1;
			if(flag)tomin(f[dep[u]][st+pw[dep[u]]],f[dep[u]-1][st]);
			else tomin(f[dep[u]][st+2*pw[dep[u]]],f[dep[u]-1][st]); 
		}
		for(int st=0,nxt;st<pw[dep[u]];st++){
			nxt=st;
			for(int v:anc)
				if(num[st][v]==2)
					nxt-=pw[v];
			tomin(f[dep[u]][nxt],f[dep[u]-1][st]+c[u]);
		}
	}
	for(int v:e[u]){
		if(vis[v])continue;
		dep[v]=dep[u]+1;
		dfs(v);
		for(int st=0;st<pw[dep[v]];st++)
			f[dep[u]][st]=min(f[dep[v]][st],f[dep[v]][st+pw[dep[v]]]); 
	}
}
signed main(){
	read(n),read(m);
	for(int i=1;i<=n;i++)read(c[i]);
	for(int i=1,u,v;i<=m;i++){
		read(u),read(v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	init();
	for(int i=1;i<=n;i++){
		if(vis[i])continue;
		dfs(i);
		ans+=min(f[0][0],f[0][1]);
	}
	write(ans),Nxt;
}
```
