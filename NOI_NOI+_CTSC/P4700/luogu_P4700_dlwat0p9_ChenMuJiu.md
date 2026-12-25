## 1. Description

一个左下角为 $(0,0)$，右上角为 $(A,B)$ 的矩形中 $n$ 个不相同的点 $(x_i,y_i)$，我们称 $x_i=0$ 的点为西侧点，$x_i=A$ 的点为东侧点。这些点之间有一些边，满足边只在顶点相交，询问每一个西侧点可以通过这些边到达多少个东侧点。

## 2. Solution

这种可达性问题，我们首先肯定是先强联通分量缩点，使图成为一张 DAG 之后用拓扑排序处理。

容易得到一个 $O(\frac{n^2}{w})$ 的暴力，对于每一个强联通分量维护一个 bitset 表示这个强联通分量可以到达哪些东侧点，在拓扑排序时维护即可。

但是这种做法显然没有利用边只在顶点处相交这一性质，所以我们考虑这个性质会导出什么结论。

很容易想到：去除所有西侧点都无法到达的东侧点，将所有剩下的东侧点按照 $y$ 坐标排序并重新标号后，每一个可以到达的点一定是一个连续的区间。

考虑证明这个结论，下文所述的东侧点编号均为重标号后的。~~显然正确，无需证明。~~

不妨假定一个点 $u$ 可以到达 $L$ 和 $R$，而无法到达 $x$，其中 $L< x< R$，因而存在 $u\rightarrow L$ 和 $u\rightarrow R$ 的路径，那么这两条路径和直线 $x=A$ 构成一个封闭的三角形，由于我们已经将所有西侧点都无法到达的东侧点除去了，那么 $x$ 一定可以被一个点 $v$ 到达，也就是存在一条 $v\rightarrow x$ 的路径，这条路径一定处于矩形之中（废话，因为所有点都在矩形内），那么这条路径一定与 $u\rightarrow L$ 或者 $u\rightarrow R$ 存在交点，这里不妨假设 $v\rightarrow x$ 与 $u\rightarrow L$ 有交点，另一种情况同理。

那么交点的位置可以分为两类：

1. 交点在两条边上，显然和边只在顶点相交矛盾。
2. 交点处于一个顶点处，设这个顶点为 $y$，那么一定存在一条 $y\rightarrow x$ 的路径，而又存在 $u\rightarrow y$ 的路径，因而一定存在 $u\rightarrow x$ 的路径，和 $u$ 无法到达 $x$ 矛盾。

从而，命题得证。

那么就简单了，只需要记录每一个点可以到达的东侧点编号最小值和最大值，拓扑排序求解即可。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=3e5+5;
int n,m,A,B,cnt_scc,cnt_dfn,top,tot;
int x[N],y[N],st[N],dfn[N],low[N],id[N],L[N],R[N],d[N],east[N];
bool vis[N],flag[N];
pii ans[N];
vector<int>e[N],E[N];
void bfs(){
	queue<int>q;
	for(int i=1;i<=n;i++){
		if(x[i]==0){
			q.push(i);
			vis[i]=1;
		}
	}
	while(!q.empty()){
		int u=q.front();
		q.pop();
		if(x[u]==A)east[++tot]=y[u];
		for(int v:e[u]){
			if(vis[v])continue;
			q.push(v);
			vis[v]=1;
		}
	}
}
void Tarjan(int u){
	vis[u]=1;
	st[++top]=u;
	flag[u]=1;
	dfn[u]=low[u]=++cnt_dfn;
	for(int v:e[u]){
		if(!vis[v]){
			Tarjan(v);
			tomin(low[u],low[v]);
		}else if(flag[v])tomin(low[u],dfn[v]);
	}
	if(dfn[u]==low[u]){
		cnt_scc++;
		L[cnt_scc]=0x3f3f3f3f;
		R[cnt_scc]=-0x3f3f3f3f;
		do{
			flag[st[top]]=0;
			id[st[top]]=cnt_scc;
			if(x[st[top]]==A){
				int p=lower_bound(east+1,east+tot+1,y[st[top]])-east;
				tomin(L[cnt_scc],p);
				tomax(R[cnt_scc],p);
			}
		}while(st[top--]!=u);
	}
	
}
void topo(){
	queue<int>q;
	for(int i=1;i<=cnt_scc;i++)
		if(d[i]==0)q.push(i);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int v:E[u]){
			d[v]--;
			tomin(L[v],L[u]);
			tomax(R[v],R[u]);
			if(!d[v])q.push(v);
		}
	}
}
signed main(){
	raed(n),read(m),read(A),read(B);
	for(int i=1;i<=n;i++)
		read(x[i]),read(y[i]);
	for(int i=1,u,v,k;i<=m;i++){
		read(u),read(v),read(k);
		e[u].push_back(v);
		if(k==2)e[v].push_back(u);
	}
	bfs();
	sort(east+1,east+tot+1);
	memset(vis,0,sizeof(vis));
	for(int i=1;i<=n;i++){
		if(vis[i])continue;
		Tarjan(i);
	}
	for(int u=1;u<=n;u++){
		for(int v:e[u]){
			if(id[u]==id[v])continue;
			E[id[v]].push_back(id[u]);
			d[id[u]]++; 
		}
	}
	topo();
	int now=0;
	for(int i=1;i<=n;i++){
		if(x[i]!=0)continue;
		ans[++now]={y[i],max(0,R[id[i]]-L[id[i]]+1)};
	}
	sort(ans+1,ans+now+1);
	for(int i=now;i>=1;i--)write(ans[i].second),Nxt;
}
```
