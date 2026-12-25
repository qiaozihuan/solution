# 题目分析

LCT 维护边双模板。

因为需要环路经过，而 LCT 又不能维护图的信息，所以只有考虑缩环后用 LCT 维护边双即可。

加边时，如果两个点联通，就将这条链上的点用并查集缩起来，因为每个点只被缩一次，复杂度可以保证。

时间复杂度 $O((m+p)\log n)$。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
//
const int maxn=2e5+10;
int n,m,q;
int fa[maxn],sz[maxn]; //记录边双的大小
int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
void merge(int x,int y){
	x=find(x),y=find(y);
	if(x==y)return ;
	fa[y]=x;
	sz[x]+=sz[y];
}
//
struct LCT{
	int fa,son[2];
	int sz;
	int tag;
}tree[maxn];
void newnode(int v){
	tree[v].fa=tree[v].son[0]=tree[v].son[1]=0;
	tree[v].tag=0;
	tree[v].sz=1;
}
int isroot(int v){return v!=tree[tree[v].fa].son[0]&&v!=tree[tree[v].fa].son[1];}
int get(int v){return v==tree[tree[v].fa].son[1];}
void pushup(int v){
	tree[v].sz=tree[tree[v].son[0]].sz+tree[tree[v].son[1]].sz+1;
}
void reverse(int v){
	tree[v].tag^=1;
	swap(tree[v].son[0],tree[v].son[1]);
}
void pushdown(int v){
	if(!tree[v].tag)return ;
	reverse(tree[v].son[0]);
	reverse(tree[v].son[1]);
	tree[v].tag=0;
}
void pushtag(int v){
	if(!isroot(v))pushtag(tree[v].fa);
	pushdown(v);
}
void rotate(int v){
	int f=tree[v].fa,g=tree[f].fa,chk=get(v);
	if(!isroot(f))tree[g].son[get(f)]=v;
	tree[v].fa=g;
	tree[f].son[chk]=tree[v].son[chk^1];
	if(tree[v].son[chk^1])tree[tree[v].son[chk^1]].fa=f;
	tree[v].son[chk^1]=f;
	tree[f].fa=v;
	pushup(f);
	pushup(v);
}
void splay(int v){
	pushtag(v);
	while(!isroot(v)){
		int f=tree[v].fa;
		if(!isroot(f))rotate(get(f)==get(v)?f:v);
		rotate(v);
	}
}
void access(int v){
	int p=0;
	while(v){
		splay(v);
		tree[v].son[1]=p;
		pushup(v);
		p=v,v=tree[v].fa=find(tree[v].fa);
	}
}
void mkroot(int v){
	access(v);
	splay(v);
	reverse(v);
}
int findroot(int v){
	access(v);
	splay(v);
	while(tree[v].son[0])v=tree[v].son[0];
	splay(v);
	return v;
}
void split(int x,int y){
	mkroot(x);
	access(y);
	splay(y);
}
void link(int x,int y){
	mkroot(x),mkroot(y);
	tree[x].fa=y;
}
void dfs(int v,int rt){
	if(!v)return ;
	merge(rt,v);
	dfs(tree[v].son[0],rt);
	dfs(tree[v].son[1],rt);
	tree[v].son[0]=tree[v].son[1]=0;
	pushup(v);
}
void add(int x,int y){
	x=find(x),y=find(y);
	if(x==y)return ;
	if(findroot(x)!=findroot(y)){
		link(x,y);
	}else{
		split(x,y);
		dfs(y,y);
	}
}
int ask(int x,int y){
	x=find(x),y=find(y);
	if(x!=y)return -1;
	else return sz[x];
}
//
void init(){
	for(int i=1;i<=n;i++){
		newnode(i);
		fa[i]=i;
		sz[i]=1;
	}
}
int main(){
	cin>>n>>m>>q;
	init();
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		add(x,y);
	}
	for(int i=1;i<=q;i++){
		int x,y;
		cin>>x>>y;
		add(x,y);
		int res=ask(x,y);
		if(res==-1)cout<<"No\n";
		else cout<<res<<'\n';
	}
	
	return 0;
}
```
