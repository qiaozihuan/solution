## 1. Description

给一棵仙人掌，每个点都有一个价值 $val_i$，现在需要选出若干个关键点，使得任意两个不相同的关键点之间的距离不小于 $2$，询问关键点的最大价值之和。

## 2. Solution

首先考虑树的部分分，显然是树形 DP 题，不妨记录 $f_{u,0/1/2}$ 表示在以 $u$ 为根的子树中，$u$ 没有被选取且 $u$ 的子节点也没有被选取，$u$ 没有被选取但是 $u$ 的子节点恰有一个被选取，$u$ 被选取。

那么转移显然：
$$
f_{u,0}=\sum_{v\in son_u}\max(f_{v,0},f_{v,1})\\
f_{u,1}=\sum_{v\in son_u}\max(f_{v,0},f_{v,1})+\max_{v\in son_u}(f_{v,2}-\max(f_{v,0},f_{v,1}))\\f_{u,2}=val_u+\sum_{v\in son_u}f_{v,0}
$$
然后我们可以直接考虑正解，由于是仙人掌上 DP，所以建出圆方树后在圆方树上 DP，对于圆点，我们延续树形 DP 的思路，定义 $f_{u,0/1/2}$ 表示 $u$ 没有被选取且与 $u$ 相邻的节点也没有被选取，$u$ 没有被选取但是与 $u$ 相邻的节点恰有一个被选取，$u$ 被选取。

当我们考虑 $f_u$ 的转移的时候，发现对于每个方点对应的环，与 $u$ 相邻的两个端点的状态都会影响到 $u$ 的决策，所以我们对方点设定状态 $g_{u,0/1/2,0/1/2}$ 分别记录与 $fa_u$ 相邻的两个节点为对应状态时的最大价值。

那么首先考虑方点的转移，考虑将方点对应的部分记录为 $circle$。

那么对环长分类讨论

1. 当环长为 $1$ 时，$g_{u,0,0}=f_{circle_1,0},g_{u,1,1}=f_{circle_2,1},g_{u,2,2}=f_{circle_1,2}$，其余均为不合法状态，设为 $-\inf$。

2. 当环长为 $2$ 时，令 $x=circle_1,y=circle_2$：
   $$
   g_{u,0,0}=f_{x,0}+f_{y,0},g_{u,0,1}=f_{x,0}+f_{y,1}\\
   g_{u,1,0}=f_{x,1}+f_{y,0},g_{u,1,1}=f_{x,1}+f_{y,1}\\
   g_{u,2,1}=f_{x,2}+f_{y,0},g_{u,1,2}=f_{x,0}+f_{y,2}\\
   $$
   **注意，当其中一个节点被选取时，也会占用另一个节点，所以 $g_{u,2,0}$，$g_{0,2,0}$ 和 $g_{u,2,2}$ 均为不合法状态**

3. 否则，枚举起点的状态，然后进行链上 DP 即可。

不妨令 $h_{i,0/1/2}$ 表示当前选取到了链上的第 $i$ 个节点 ，第 $i$ 个节点的状态为 $0/1/2$ 的最大权值，那么转移不难想到。
$$
h_{i,0}=f_{circle_i,0}+\max(h_{i-1,0},h_{i-1,1})\\
h_{i,1}=\max(f_{circle_i,1}+\max(h_{i-1,0},h_{i-1,1}),f_{circle_i,0}+h_{i-1,2})\\
h_{i,2}=f_{circle_i,2}+h_{i-1,0}\\
$$
在开始 DP 时，我们只需要指定 $h_{1,0/1/2}$ 的初始值即可钦定起始状态。

但是这样还是有问题的，因为当我们决策第二个位置的状态时，会对第一个位置的状态产生影响，从而导致错误，所以我们不妨直接手动分类讨论，设定 $h_{2,0/1/2}$ 的初始值即可保证正确。

这里给出三种情况下对 $h_2$ 初始值设定的结果，同样令 $x=circle_1,y=circle_2$：

- 钦定第一个位置的状态为 $0$ 时。

$$
h_{2,0}=f_{x,0}+f_{y,0}\\
h_{2,1}=f_{x,0}+f_{y,1}\\
h_{2,2}=-\inf
$$

- 钦定第一个位置状态为 $1$ 时。

$$
h_{2,0}=f_{x,1}+f_{y,0}\\
h_{2,1}=f_{x,1}+f_{y,1}\\
h_{2,2}=f_{x,0}+f_{y,2}\\
$$

- 钦定第一个位置状态为 $2$ 时：

$$
h_{2,0}=-\inf\\
h_{2,1}=f_{x,2}+f_{y,0}\\
h_{2,2}=-\inf
$$

然后从 $3$ 开始转移即可。

注意此时 $g_{u,2,2}$ 时非法状态，应当设为 $-\inf$。

然后考虑圆点的转移，其实和树上转移差不多，很容易就能写出来：
$$
val_v=\max(g_{v,0,0},g_{v,0,1},g_{v,1,0},g_{v,1,1})\\
f_{u,0}=\sum_{v\in son_u} val_v\\
f_{u,1}=\sum_{v\in son_u} val_v+\max_{v\in son_u}(\max(g_{v,2,2},g_{v,2,1},g_{v,2,0},g_{v,1,2},g_{v,0,2})-val_v)\\
f_{u,2}=val_u+\sum g_{v,0,0}
$$
那么用 Trajan 建出圆方树之后在圆方树上 DP 即可，注意使用邻接表存图会 MLE，要用链式前向星。

## 3. Code

代码长度一言难尽，毕竟，分类讨论，你知道的呀。

一些卡常方式：可以对 $h$ 滚动数组，也可以将 $g$ 从三维变成两维，具体的，可以将 $g_{v,0}$ 设为原来的 $g_{v,0,0}$，$g_{v,1}$ 设为 $\max(g_{v,0,0},g_{v,0,1},g_{v,1,0},g_{v,1,1})$，将 $g_{v,2}$ 设为 $\max(g_{v,2,2},g_{v,2,1},g_{v,2,0},g_{v,1,2},g_{v,0,2})$。

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=1e6+5,M=2e6+5,inf=0x3f3f3f3f;
int n,m;
int val[N];
int cnt_dfn,cnt_dcc,top,ans;
int dfn[N],low[N],st[N],a[N];
int f[N][3],g[N][3][3],h[N][3];
bool vis[N],flag[N];
struct Graph{
	struct Edge{
		int v,nxt;
	}e[M<<1];
	int cnt_edge;
	int head[N];
	void AddEdge(int u,int v){
		e[++cnt_edge]={v,head[u]};
		head[u]=cnt_edge;
	}
}G;
struct Tree{
	struct Edge{
		int v,nxt;
	}e[N<<1];
	int cnt_edge;
	int head[N<<1];
	void AddEdge(int u,int v){
		e[++cnt_edge]={v,head[u]};
		head[u]=cnt_edge;
	}
}tree;
void Tarjan(int u){
	vis[u]=1;
	dfn[u]=low[u]=++cnt_dfn;
	st[++top]=u;
	for(int i=G.head[u],v;i;i=G.e[i].nxt){
		v=G.e[i].v;
		if(!vis[v]){
			Tarjan(v);
			tomin(low[u],low[v]);
			if(low[v]>=dfn[u]){
				cnt_dcc++;
				do{
					tree.AddEdge(cnt_dcc+n,st[top]);
								
				}while(st[top--]!=v);
				tree.AddEdge(u,cnt_dcc+n);
			}
		}else tomin(low[u],dfn[v]);
	}
} 
void dfs(int u){
	if(u>n){//方点  
		int idx=u-n,cnt=0;
		for(int i=tree.head[u];i;i=tree.e[i].nxt)
			dfs(tree.e[i].v);
		for(int i=tree.head[u];i;i=tree.e[i].nxt)
			a[++cnt]=tree.e[i].v;
		if(cnt==1){//环长为 1 
			g[idx][0][0]=f[a[1]][0];
			g[idx][1][1]=f[a[1]][1];
			g[idx][2][2]=f[a[1]][2];
			return ;
		}
		if(cnt==2){
			int x=a[1],y=a[2];
			g[idx][0][0]=f[x][0]+f[y][0];
			g[idx][0][1]=f[x][0]+f[y][1];
			g[idx][1][0]=f[x][1]+f[y][0];
			g[idx][1][1]=f[x][1]+f[y][1];
			g[idx][2][1]=f[x][2]+f[y][0];
			g[idx][1][2]=f[x][0]+f[y][2];
			return ;
		}
		
		int x=a[1],y=a[2];
		h[2][0]=f[x][0]+f[y][0];
		h[2][1]=f[x][0]+f[y][1];
		h[2][2]=-inf;
		for(int i=3,tmp;i<=cnt;i++){
			tmp=max(h[i-1][0],h[i-1][1]);
			h[i][0]=f[a[i]][0]+tmp;
			h[i][1]=max(f[a[i]][0]+h[i-1][2],f[a[i]][1]+tmp);
			h[i][2]=f[a[i]][2]+h[i-1][0];
		}
		g[idx][0][0]=h[cnt][0],g[idx][0][1]=h[cnt][1],g[idx][0][2]=h[cnt][2];

		h[2][0]=f[x][1]+f[y][0];
		h[2][1]=f[x][1]+f[y][1];
		h[2][2]=f[x][0]+f[y][2];	
		for(int i=3,tmp;i<=cnt;i++){
			tmp=max(h[i-1][0],h[i-1][1]);
			h[i][0]=f[a[i]][0]+tmp;
			h[i][1]=max(f[a[i]][0]+h[i-1][2],f[a[i]][1]+tmp);
			h[i][2]=f[a[i]][2]+h[i-1][0];
		}
		g[idx][1][0]=h[cnt][0],g[idx][1][1]=h[cnt][1],g[idx][1][2]=h[cnt][2];
		
		h[2][0]=-inf;
		h[2][1]=f[x][2]+f[y][0];
		h[2][2]=-inf;
		for(int i=3,tmp;i<=cnt;i++){
			tmp=max(h[i-1][0],h[i-1][1]);
			h[i][0]=f[a[i]][0]+tmp;
			h[i][1]=max(f[a[i]][0]+h[i-1][2],f[a[i]][1]+tmp);
			h[i][2]=f[a[i]][2]+h[i-1][0];
		}
		g[idx][2][0]=h[cnt][0],g[idx][2][1]=h[cnt][1],g[idx][2][2]=-inf;
	}else{//圆点  
		int mx=-inf;
		f[u][2]=val[u];
		for(int i=tree.head[u],v;i;i=tree.e[i].nxt){
			v=tree.e[i].v;
			dfs(v);
			f[u][0]+=max({g[v-n][0][0],g[v-n][0][1],g[v-n][1][0],g[v-n][1][1]});
			f[u][2]+=g[v-n][0][0];
			tomax(mx,max({g[v-n][2][2],g[v-n][2][0],g[v-n][2][1],g[v-n][0][2],g[v-n][1][2]})-
					 max({g[v-n][0][0],g[v-n][0][1],g[v-n][1][0],g[v-n][1][1]}));
		}
		f[u][1]=f[u][0]+mx;
	}
}
signed main(){
	read(n),read(m);
	for(int i=1;i<=n;i++)read(val[i]);
	for(int i=1,u,v;i<=m;i++){
		read(u),read(v);
		G.AddEdge(u,v);
		G.AddEdge(v,u);
	}
	for(int i=1;i<=n;i++){
		if(vis[i])continue;
		Tarjan(i);
		dfs(i);
		ans+=max({f[i][0],f[i][1],f[i][2]});
	}
	write(ans),Nxt;
}
```
