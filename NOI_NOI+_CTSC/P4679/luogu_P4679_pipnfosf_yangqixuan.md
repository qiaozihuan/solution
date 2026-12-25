## 题目大意

给定一颗树，树上每个节点由两个字符组成，可能为 `#` 或者 `.`，其中 `#` 不能进入，而到达相邻的结点只能到达对应的位置。同时，挑战者只能从起点 $u$ 往终点 $v$ 行走。

## 算法分析

由于道馆的结构是一棵树，所以挑战者从起点 $u$ 到达终点 $v$ 只有一条路，这条路是 $u$ 到 $v$ 的最短路。由于这题查询的是树上的区间，所以需要使用**树剖**加**线段树**存储区间中的答案。

不知道树剖和线段树的可以进这两道题。

[树链剖分模板](https://www.luogu.com.cn/problem/P3384)\
[线段树模板](https://www.luogu.com.cn/problem/P3372)

线段树的每一个节点需要存储四种情况，分别是从 $A$ 区域进，从 $A$ 区域出；从 $A$ 区域进，从 $B$ 区域出；从 $B$ 区域进，从 $A$ 区域出；从 $B$ 区域进，从 $B$ 区域出。我们只需要在每一个线段树节点中记录一个数组 $dp_{ij}$，其中 $i$ 代表从哪个区域进入，$j$ 代表从哪个区域离开。

然而，挑战者不一定能到达馆主那，所以线段树查询不能使用传统的方式从起点和终点分别到同一条链上。

那有什么解决方法呢？

前面说了挑战者的路线是 $u$ 到 $v$ 的最短路，而道馆是一个树形结构，那么 $u$ 到 $v$ 的路线一定为 $u\to lca(u,v)\to v$。所以我们可以将问题分成 $u\to lca(u,v)$ 和 $lca(u,v)\to v$ 两部分。其中的 $u\to lca(u,v)$ 可以使用正常的树剖加线段树的查询方式。而 $ lca(u,v)\to v$ 可以先正常计算，计算过程中用 vector 存储，然后将 vector 翻转过来，将其与第一段的结果合并，得到正确答案。

大家肯定都觉得这样可以通过，我最开始也是这么想，结果~顺利地~ WA 了。

其实，在树剖得到答案的过程中，只会看一整条连着的链的值，而不会看跨链的值，所以我们还需要在每个结点维护一个数组 $best_{ij}$，代表最好的情况。其中 $i=0$ 代表从前往后走的最好的情况 $i=1$ 代表从后往前走的情况，而 $j$ 代表进入的区域，这样，我们便能跨链维护最大值。

最后一点，由于在 $u\to lca(u,v)$ 中已经计算了 $lca(u,v)$ 的值，所以在 $lca(u,v)\to v$ 中无需再计算，应去除。

剩下的就看代码，算法时间复杂度 $O(m\log^2 n)$。

## Code

~~~cpp
#include<iostream>
#include<vector>
#include<cstring>
using namespace std;
const int maxn=5e4+10;
int n,m,Fa[maxn][32],size[maxn],son[maxn],fa[maxn],dep[maxn],top[maxn],id[maxn],rp[maxn],root[maxn],cnt=0,tot=0;
char room[maxn][5];
vector<int>G[maxn];
struct node{
	long long many[2][2],best1[2],best2[2];
	int has;
	node(){
		has=0;
		many[0][0]=many[1][0]=many[0][1]=many[1][1]=-0x3f3f3f3f;
	}
	void turn(){
		swap(many[0][1],many[1][0]);//倒置结点 
		swap(best1,best2);
	}
}tree[maxn*4];
node operator+(const node a,const node b){
	if(a.has==0)return b;
	if(b.has==0)return a;
	node back;
	back.has=1;
	back.many[0][0]=max(a.many[0][1]+b.many[1][0],a.many[0][0]+b.many[0][0]);
	back.many[1][0]=max(a.many[1][1]+b.many[1][0],a.many[1][0]+b.many[0][0]);
	back.many[0][1]=max(a.many[0][1]+b.many[1][1],a.many[0][0]+b.many[0][1]);
	back.many[1][1]=max(a.many[1][1]+b.many[1][1],a.many[1][0]+b.many[0][1]);
    back.best1[0]=a.best1[0];//转移best 
	back.best1[0]=max(back.best1[0],max(back.many[0][0],back.many[0][1]));
	back.best1[0]=max(back.best1[0],max(a.many[0][1]+b.best1[1],a.many[0][0]+b.best1[0]));
	back.best1[1]=a.best1[1];
	back.best1[1]=max(back.best1[1],max(back.many[1][0],back.many[1][1]));
	back.best1[1]=max(back.best1[1],max(a.many[1][1]+b.best1[1],a.many[1][0]+b.best1[0]));
	back.best2[0]=b.best2[0];
	back.best2[0]=max(back.best2[0],max(back.many[0][0],back.many[1][0]));
	back.best2[0]=max(back.best2[0],max(b.many[1][0]+a.best2[1],b.many[0][0]+a.best2[0]));
	back.best2[1]=b.best2[1];
	back.best2[1]=max(back.best2[1],max(back.many[1][1],back.many[0][1]));
	back.best2[1]=max(back.best2[1],max(b.many[1][1]+a.best2[1],b.many[0][1]+a.best2[0]));
	return back;
}
void dfs(int u,int f,int d){
	fa[u]=f;
	Fa[u][0]=f;
	size[u]=1;
	son[u]=-1;
	dep[u]=d;
	int maxx=0;
	for(int v:G[u]){
		if(v==f)continue;
		dfs(v,u,d+1);
		size[u]+=size[v];
		if(maxx<size[v]){
			maxx=size[v];
			son[u]=v;
		}
	}
}
void dfs2(int u,int t){
	top[u]=t;
	id[u]=++cnt;
	rp[cnt]=u;
	if(son[u]==-1)return;
	dfs2(son[u],t);
	for(int v:G[u]){
		if(v==son[u]||v==fa[u])continue;
		dfs2(v,v);
	}
}
void make_tree(int u,int where){
	tree[u].has=1;
	if(room[rp[where]][0]=='.'&&room[rp[where]][1]=='.'){//初始化many 
		tree[u].many[0][0]=1;
		tree[u].many[1][0]=2;
		tree[u].many[0][1]=2;
		tree[u].many[1][1]=1;
	}
	else if(room[rp[where]][0]=='.'&&room[rp[where]][1]=='#'){
		tree[u].many[0][0]=1;
		tree[u].many[1][0]=-0x3f3f3f3f;
		tree[u].many[0][1]=-0x3f3f3f3f;
		tree[u].many[1][1]=-0x3f3f3f3f;
	}
	else if(room[rp[where]][0]=='#'&&room[rp[where]][1]=='.'){
		tree[u].many[0][0]=-0x3f3f3f3f;
		tree[u].many[1][0]=-0x3f3f3f3f;
		tree[u].many[0][1]=-0x3f3f3f3f;
		tree[u].many[1][1]=1;
	}
	else if(room[rp[where]][0]=='#'&&room[rp[where]][1]=='#'){
		tree[u].many[0][0]=-0x3f3f3f3f;
		tree[u].many[1][0]=-0x3f3f3f3f;
		tree[u].many[0][1]=-0x3f3f3f3f;
		tree[u].many[1][1]=-0x3f3f3f3f;
	}
}
void build(int u,int tl,int tr){
	if(tl==tr){
		make_tree(u,tl);
		tree[u].best1[0]=max(tree[u].many[0][0],tree[u].many[0][1]);
		tree[u].best1[1]=max(tree[u].many[1][0],tree[u].many[1][1]);
		tree[u].best2[0]=max(tree[u].many[1][0],tree[u].many[0][0]);
		tree[u].best2[1]=max(tree[u].many[0][1],tree[u].many[1][1]);
		return;
	}
	int tm=(tl+tr)/2;
	build(u*2,tl,tm);
	build(u*2+1,tm+1,tr);
	tree[u]=tree[u*2]+tree[u*2+1];
}
void insert(int u,int tl,int tr,int p,string x){
	if(tl==tr){
		room[rp[p]][0]=x[0];//修改room和many的信息 
		room[rp[p]][1]=x[1];
		make_tree(u,tl);
		tree[u].best1[0]=max(tree[u].many[0][0],tree[u].many[0][1]);
		tree[u].best1[1]=max(tree[u].many[1][0],tree[u].many[1][1]);
		tree[u].best2[0]=max(tree[u].many[1][0],tree[u].many[0][0]);
		tree[u].best2[1]=max(tree[u].many[0][1],tree[u].many[1][1]);
		return;
	}
	int tm=(tl+tr)/2;
	if(tm>=p)
	insert(u*2,tl,tm,p,x);
	else
	insert(u*2+1,tm+1,tr,p,x);
	tree[u]=tree[u*2]+tree[u*2+1];
}
node sum(int u,int tl,int tr,int l,int r){//计算连续的区间节点情况 
	if(l<=tl&&tr<=r){
		return tree[u];
	}
	int tm=(tl+tr)/2;
	node turn;
	turn.has=0;
	turn.best1[0]=turn.best1[1]=turn.best2[0]=turn.best2[1]=-0x3f3f3f3f;
	if(tm>=l)
	turn=turn+sum(u*2,tl,tm,l,r);
	if(tm+1<=r)
	turn=turn+sum(u*2+1,tm+1,tr,l,r);
	return turn;
}
int lca(int u,int v){
	if(dep[u]<dep[v])swap(u,v);
	int k=dep[u]-dep[v];
	for(int i=0;i<=30;i++)
		if(k&(1<<i))u=Fa[u][i];
	if(u==v)return u;
	for(int i=30;i>=0;i--){
		if(Fa[u][i]!=Fa[v][i]){
			u=Fa[u][i];
			v=Fa[v][i];
		}
	}
	return Fa[u][0];
}
int ans(int u,int v){
	/*
	这段代码先进行u->lca(u,v)的计算，
	然后计算lca(u,v)->v的部分， 
	最后反过来合并 
	*/
	if(room[u][0]=='#'&&room[u][1]=='#')return 0;
	long long back=0;
	int l=lca(u,v);
	node U;
	U.has=0;
	while(top[l]!=top[u]){
		node A=sum(1,1,n,id[top[u]],id[u]);
		A.turn();
		U=U+A;
		u=fa[top[u]];
		back=max(back,max(U.best1[0],U.best1[1]));
	}
	node A=sum(1,1,n,id[l],id[u]);
	A.turn();
	U=U+A;
	back=max(back,max(U.best1[0],U.best1[1]));
	vector<node>V;
	while(top[l]!=top[v]){
		node A=sum(1,1,n,id[top[v]],id[v]);
		V.push_back(A);
		v=fa[top[v]];
	}
	V.push_back(sum(1,1,n,id[l]+1,id[v]));//l已经被计算，所以再一次计算要去掉它 
	for(int i=V.size()-1;i>=0;i--){
		U=U+V[i];
		back=max(back,max(U.best1[0],U.best1[1]));
	}
	return back;
}
int main(){
	cin>>n>>m;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dfs(1,1,0);
	dfs2(1,1);
	for(int p=1;p<=30;p++){
		for(int i=1;i<=n;i++){
			Fa[i][p]=Fa[Fa[i][p-1]][p-1];
		}
	}
	for(int i=1;i<=n;i++){
		string a;
		cin>>a;
		room[i][0]=a[0];//记录room信息 
		room[i][1]=a[1];
	}
	build(1,1,n);
	for(int i=1;i<=m;i++){
		char op;
		cin>>op;
		if(op=='C'){
			int u;
			string x;
			cin>>u>>x;
			insert(1,1,n,id[u],x);
		}
		if(op=='Q'){
			int u,v;
			cin>>u>>v;
			cout<<ans(u,v)<<endl;
		}
	}
}
~~~

:::info[ai 使用说明]{open}
本题解代码由 deekseek 帮助 debug，内容由 deepseek 帮忙校对。
:::
