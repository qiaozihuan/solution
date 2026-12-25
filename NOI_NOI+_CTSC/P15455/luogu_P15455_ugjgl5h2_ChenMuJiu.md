## 1. Description

JOI 国由 $N$ 个岛屿组成，各岛屿编号为 $1$ 到 $N$。目前，该国没有连接岛屿之间的桥梁，居民生活十分不便。

因此，作为 JOI 国的大臣，你决定以国家事业的名义新建桥梁。现有 $M$ 个建桥计划，第 $j$ 个计划（$1 \le j \le M$）是用费用 $C_j$ 在岛屿 $A_j$ 和 $B_j$ 之间架设一座双向桥梁。这里，保证 $C_1, C_2, \dots, C_M$ 互不相同。另外，保证如果执行所有建设计划，所有岛屿将通过若干桥梁互相可达。

由于 JOI 国预算有限，你决定按以下方式实施国家事业：

1. 从 $N$ 个岛屿中选择一个岛屿 $s$，将其设为首都。
2. 进行以下操作 $N-1$ 次：
   - 在进行每次操作前，将已经通过若干桥梁从首都可达的岛屿称为**近岛**，其余岛屿称为**远岛**。从那些一端为近岛、另一端为远岛的建设计划中，选择费用最低的一个，并执行它。
3. 进行 $N-1$ 次操作后，国家事业结束。

这里，由建设计划满足的约束条件，可以证明以下事实：

- 每次操作中，必定存在可供选择的建设计划。此外，被执行的建设计划是唯一确定的。
- 事业结束时，所有岛屿通过若干桥梁互相可达。

正在考虑移居 JOI 国的凛，为了决定住在哪个岛屿，决定按如下方式计算每个岛屿的“不便度”。岛屿 $i$（$1 \le i \le N$）的不便度定义如下：

- 设以岛屿 $s$（$1 \le s \le N$）为首都实施国家事业时，岛屿 $i$ 从首都变为可达为止所执行的建设计划的数量为 $D_{s,i}$。这里，当 $s = i$ 时，$D_{s,i}$ 为 $0$。
- 岛屿 $i$ 的不便度是所有 $1 \le s \le N$ 的 $D_{s,i}$ 之和。

凛想要计算她考虑的 $Q$ 个候选迁居岛屿 $X_1, X_2, \dots, X_Q$ 的不便度。给定建设计划和候选迁居岛屿的信息，请编写程序求出这些岛屿的不便度。

## 2. Solution

首先我们简单观察一下就可以发现，不管以哪个点为起点，最后得到的树一定是一样的，就是原图的 MST，所以我们也只保留 MST 上的边。  
接着我们发现 $D_{u,v}$ 的值不太好求，考虑进一步刻画这个东西。  
考虑加入一条边 $(x,y)$，连接两个点集 $A,B$，如果在 MST 上，一个点 $u$ 需要经过点集 $A$ 中的任意一个点到达点集 $B$ 中的任意一个点，则在经过 $(x,y)$ 这条边之前，都需要先经过 $A$ 中的所有边。点 $u$ 的数量就是 MST 上去掉 $(x,y)$ 这条边后，$x$ 所在连通块的大小 $cnt$，经过的边数就是 $|A|$，所以我们只需要对 $B$ 中的所有点的答案加 $cnt|A|$ 即可。  
注意，不是对 $y$ 所在的连通块加！不然 $|A|$ 这个集合中的边显然会多加很多次。  
实现方法很多，可以利用克鲁斯卡尔重构树转换为子树加，也可以利用懒惰标记加启发式合并维护。 

## 3. Code

```c++
/*by ChenMuJiu*/
/*略去缺省源与快读快写*/
const int N=3e5+5,M=6e5+5;
int n,m,q;
ll ans[N];
int siz[N<<1];
ll tag[N<<1];
int ch[N<<1][2];
struct Edge{
	int u,v,w;
	bool operator <(const Edge &T)const{
		return w<T.w;
	}
}E[M];
struct DSU{
	int n;
	int fa[N<<1];
	void init(int _n=0){
		n=_n;
		for(int i=1;i<=n;i++)
			fa[i]=i;
	}
	int find(int x){
		if(x==fa[x])return x;
		return fa[x]=find(fa[x]);
	}
	void merge(int x,int y){
		x=find(x),y=find(y);
		if(x==y)return ;
		fa[x]=y;
	}
}dsu;
struct Tree{
	int fa[N],siz[N];
	vector<int>e[N];
	void AddEdge(int u,int v){
		e[u].push_back(v);
		e[v].push_back(u);
	}
	void dfs(int u){
		siz[u]=1;
		for(int v:e[u]){
			if(v==fa[u])continue;
			fa[v]=u;
			dfs(v);
			siz[u]+=siz[v];
		}
	}
	void init(){
		fa[1]=0;
		dfs(1);
	}
	int query(int u,int v){
		return fa[u]==v?siz[u]:n-siz[v];
	}
}tree;
void dfs(int u){
	if(u<=n)return siz[u]=1,void();
	dfs(ch[u][0]),dfs(ch[u][1]);
	siz[u]=siz[ch[u][0]]+siz[ch[u][1]];
	int x=E[u-n].u,y=E[u-n].v;
	tag[ch[u][0]]+=1ll*tree.query(y,x)*siz[ch[u][1]];
	tag[ch[u][1]]+=1ll*tree.query(x,y)*siz[ch[u][0]];
}
void redfs(int u,ll sum){
	sum+=tag[u];
	if(u<=n){
		ans[u]=sum;
		return ;
	}
	redfs(ch[u][0],sum);
	redfs(ch[u][1],sum);
}
signed main(){
	read(n),read(m),read(q);
	for(int i=1;i<=m;i++)
		read(E[i].u),read(E[i].v),read(E[i].w);

	sort(E+1,E+m+1);
	dsu.init(2*n-1);
	for(int i=1,num=n;i<=m;i++){
		int u=E[i].u,v=E[i].v;
		int uu=dsu.find(u),vv=dsu.find(v);
		if(uu==vv)continue;
		num++;
		E[num-n]=E[i];
		ch[num][0]=uu,ch[num][1]=vv;
		dsu.fa[uu]=dsu.fa[vv]=num;
		tree.AddEdge(u,v);
	}

	tree.init();

	dfs(2*n-1);
	redfs(2*n-1,0);
	
	for(int i=1,x;i<=q;i++){
		read(x);
		write(ans[x]),Nxt;
	}
}
```
