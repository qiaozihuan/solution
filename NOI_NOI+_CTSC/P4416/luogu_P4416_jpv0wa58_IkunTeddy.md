# 题目分析

**引理：** 对于任意个几何图形，若他们间只存在包含或相邻关系，那么他们可以构成一个森林。

有了这个性质，我们就可以把这道题的平面直角坐标系转到树上，考虑树上算法解决。

现在我们考虑修改的影响，不难发现，这次修改会对包含其的最小矩形到根节点上的一根链产生影响，直接暴力改这根链，肯定是超时的。这里树链剖分当然可以解决，但是我们可以通过树上差分更简单的完成，然后就类似[[Vani有约会] 雨天的尾巴](https://www.luogu.com.cn/problem/P4556)一样 dfs 一遍线段树合并上去即可。

现在的问题就是，如何建出这片森林呢？矩形，二维信息，我们可以考虑扫描线降一维，这里就考虑扫 $y$ 轴，另一维用一个值域数据结化换量。

1. 如果碰到下边界，那么当前覆盖这个坐标区间的矩形，就是他的父亲。

2. 如果碰到了上边界，我们就要把这个矩形删除掉，用新的矩形来重新覆盖这段区间，这个矩形其实就是他的父亲。

![](https://cdn.luogu.com.cn/upload/image_hosting/grodiaat.png)

看上面这张图，我们先扫到红色矩形的下边界，发现 $1 \sim 6$ 这个区间并没有被覆盖，说明红色矩形没有父亲，我们再将 $1\sim 6$ 这个区间覆盖成红色。

接下来扫到蓝色矩形的下边界，发现 $2\sim 4$ 这个区间被红色覆盖了，说明蓝色矩形的父亲就是红色矩形，再将 $2\sim4$ 覆盖成蓝色。

接下来扫到蓝色区间的上边界，蓝色这个矩形就结束了，所以我们考虑把他的影响删掉，我们发现蓝色矩形一出去就是红色矩形，即他的父亲，那我们将蓝色矩形的 $2\sim 4$ 区间覆盖成他父亲的颜色，即可消除他的影响。

操作流程为：

1. 找到父亲。
2. 将自己的区间覆盖。
3. 消除自己的影响，即将自己的区间覆盖成父亲。

所以我们需要一个能够区间覆盖的数据结构，线段树或平衡树都可以。

需要合并的线段树以颜色作为下标即可统计答案。

有一个易错点是懒标记的初始值一定要设为 $-1$，因为有可能会区间覆盖成 $0$。

# Code
```cpp
#include<bits/stdc++.h>
const int maxn=2e5+10;
int n,q;
int disc[maxn*3],N,col[maxn],c;
int fa[maxn],bel[maxn];
int ans[maxn];
void Disc(int &x){ //离散化
	x=lower_bound(disc+1,disc+1+N,x)-disc;
}
struct Edge{
	int v,next;
}edge[maxn];
int head[maxn],tot;
void add_edge(int u,int v){
	edge[++tot].v=v;
	edge[tot].next=head[u];
	head[u]=tot;
}
struct Mat{
	int x1,y1,x2,y2;
}mat[maxn];
struct Upt{
	int x,y,k;
}upt[maxn];
struct scan{
	int x1,x2,id;
};
vector<scan>add[maxn*3],del[maxn*3],qry[maxn*3];
//扫描线
int rt[maxn],node;
struct Node{
	int ls,rs;
	int col,s;
	Node(){
		col=-1; //一定要设为-1
	}
}tree[maxn*16];
void pushdown(int v){
	if(tree[v].col==-1)return ;
	if(!tree[v].ls)tree[v].ls=++node;
	if(!tree[v].rs)tree[v].rs=++node;
	tree[tree[v].ls].col=tree[v].col;
	tree[tree[v].rs].col=tree[v].col;
	tree[v].col=-1;
}
int ask(int v,int l,int r,int x){
	if(!v)return 0;
	if(l==r)return tree[v].col;
	int mid=(l+r)>>1;
	pushdown(v);
	if(x<=mid)return ask(tree[v].ls,l,mid,x);
	else return ask(tree[v].rs,mid+1,r,x);
}
void pushup(int v){
	tree[v].s=tree[tree[v].ls].s+tree[tree[v].rs].s;
}
void update(int &v,int l,int r,int x,int y,int k,int flg){
	if(l>y||r<x)return ;
	if(!v)v=++node;
	if(l>=x&&r<=y){
		if(!flg)tree[v].col=k;
		else tree[v].s=k;
		return ; 
	}
	if(!flg)pushdown(v);
	int mid=(l+r)>>1;
	update(tree[v].ls,l,mid,x,y,k,flg);
	update(tree[v].rs,mid+1,r,x,y,k,flg);
	if(flg)pushup(v);
}
int merge(int x,int y,int l,int r){
	if(!x||!y)return x|y;
	if(l==r){
		tree[x].s=tree[x].s|tree[y].s;
		return x;
	}
	int mid=(l+r)>>1;
	tree[x].ls=merge(tree[x].ls,tree[y].ls,l,mid);
	tree[x].rs=merge(tree[x].rs,tree[y].rs,mid+1,r);
	pushup(x);
	return x;
}
void dfs(int u){
	for(int i=head[u];i;i=edge[i].next){
		int v=edge[i].v;
		dfs(v);
		rt[u]=merge(rt[u],rt[v],1,c);// 线段树合并
	}
	ans[u]=tree[rt[u]].s;
}
int main(){
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>mat[i].x1>>mat[i].y1>>mat[i].x2>>mat[i].y2;
		disc[++N]=mat[i].x1,disc[++N]=mat[i].y1,disc[++N]=mat[i].x2,disc[++N]=mat[i].y2;
	}
	for(int i=1;i<=q;i++){
		cin>>upt[i].x>>upt[i].y>>upt[i].k;
		disc[++N]=upt[i].x,disc[++N]=upt[i].y,col[++c]=upt[i].k;
	}
	sort(disc+1,disc+1+N);
	N=unique(disc+1,disc+1+N)-disc-1;
	sort(col+1,col+1+c);
	c=unique(col+1,col+1+c)-col-1;
	for(int i=1;i<=n;i++){
		Disc(mat[i].x1),Disc(mat[i].y1),Disc(mat[i].x2),Disc(mat[i].y2);
		add[mat[i].y1].push_back({mat[i].x1,mat[i].x2,i});
		del[mat[i].y2].push_back({mat[i].x1,mat[i].x2,i});
	}
	for(int i=1;i<=q;i++){
		Disc(upt[i].x),Disc(upt[i].y);
		upt[i].k=lower_bound(col+1,col+1+c,upt[i].k)-col;
		qry[upt[i].y].push_back({upt[i].x,upt[i].k,i});
	}
	for(int i=1;i<=N;i++){ //扫描线时各操作的顺序不能错
		for(int j=0;j<add[i].size();j++){
			int id=add[i][j].id;
			fa[id]=ask(rt[0],1,N,add[i][j].x1);
			if(fa[id]==-1)fa[id]=0;
			add_edge(fa[id],id);
			update(rt[0],1,N,add[i][j].x1,add[i][j].x2,id,0);
		}
		for(int j=0;j<qry[i].size();j++){
			int id=qry[i][j].id;
			bel[id]=ask(rt[0],1,N,qry[i][j].x1);
		}
		for(int j=0;j<del[i].size();j++){
			int id=del[i][j].id;
			update(rt[0],1,N,del[i][j].x1,del[i][j].x2,fa[id],0);
		}
	}
	memset(tree,0,sizeof(tree));
	for(int i=1;i<=q;i++){
		update(rt[bel[i]],1,c,upt[i].k,upt[i].k,1,1);
	}
	for(int i=1;i<=n;i++){
		if(!fa[i])dfs(i);
	}
	for(int i=1;i<=n;i++)cout<<ans[i]<<'\n';

	return 0;
}
```
