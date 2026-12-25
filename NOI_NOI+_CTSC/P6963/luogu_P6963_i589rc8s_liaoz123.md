同样是树剖套线段树，并将所有链按照长度**从大到小**排序依次加入，那么只要新加入的链上的所有点都是同一种颜色即可。不过这里采用了一种虽然略嫌麻烦但和其他题解不同的判定方法。

我们的线段树中只维护最大值，表示覆盖该点的**最晚**的链。如果当前加入的链上，含有一个编号为 $i$ 的链，那么当前链必须被第 $i$ 条链包含。这里之所以要求是最晚的链，是因为这条链对于当前链的限制是最强的（不过如果链上的颜色有出现不同就肯定不满足条件，因为没注意到这个所以有了这个更麻烦的做法）。

现在的问题是如何判断两条链是否存在包含位置。

设更长的链为 $ax\to ay$，当前加入的链为 $x\to y$，且 $dep_{a_x}<dep_{a_y}$，以及 $dep_x<dep_y$。

我们先考虑两条链都是具有祖孙关系的链。那么此时存在包含关系的充要条件为 $\text{LCA}(x,ax)=ax\land\text{LCA}(y,ay)=y$。

如果较长链具有祖孙关系，而当前链没有，则必然没有包含关系。

如果较长链没有祖先关系，那么我们可以在 $\text{LCA}$ 处将其分成两条祖孙链，并对当前链做类似的操作即可，再进行祖孙链对祖孙链的判定即可。
```cpp
#include<bits/stdc++.h>
#define ls (k<<1)
#define rs (k<<1|1)
#define mid (l+r>>1)
using namespace std;
typedef long long ll;
const int N=1e6+5;
int n,m,f[N],s[N],tag[N];
vector<int> e[N];
struct node{
	int x,y,len;
	bool operator <(const node a)const{
		return len>a.len;
	}
}a[N];
int dep[N],dfn[N],rev[N],tim,top[N],son[N],siz[N];
void dfs1(int u,int fa){
	dep[u]=dep[fa]+1;
	siz[u]=1;f[u]=fa;
	for(int v:e[u]){
		if(v==fa)continue;
		dfs1(v,u);
		if(!son[u]||siz[son[u]]<siz[v])
		son[u]=v;
	}
}
void dfs2(int u,int val){
	top[u]=val;dfn[u]=++tim;rev[tim]=u;
	if(son[u])dfs2(son[u],val);
	for(int v:e[u])
	if(v!=f[u]&&v!=son[u])dfs2(v,v);
}
int LCA(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		x=f[top[x]]; 
	}
	if(dep[x]>dep[y])swap(x,y);
	return x;
}
int getlen(int x,int y){
	int lca=LCA(x,y);
	return dep[x]+dep[y]-2*dep[lca]+1;
}
void due(int k,int z){
	s[k]=z;tag[k]=z;
}
void pushdown(int k){
	if(!tag[k])return;
	due(ls,tag[k]);
	due(rs,tag[k]);
	tag[k]=0;
}
int query(int k,int l,int r,int x,int y){
	if(l>y||r<x)return 0;
	if(l>=x&&r<=y)return s[k];
	pushdown(k);
	return max(query(ls,l,mid,x,y),query(rs,mid+1,r,x,y));
}
void change(int k,int l,int r,int x,int y,int z){
	if(l>y||r<x)return;
	if(l>=x&&r<=y){
		due(k,z);
		return;
	}
	pushdown(k);
	change(ls,l,mid,x,y,z);
	change(rs,mid+1,r,x,y,z);
	s[k]=max(s[ls],s[rs]);
}
int ask(int x,int y){
	int ss=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		ss=max(ss,query(1,1,n,dfn[top[x]],dfn[x]));
		x=f[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	ss=max(ss,query(1,1,n,dfn[x],dfn[y]));
	return ss;
}
void modify(int x,int y,int z){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		change(1,1,n,dfn[top[x]],dfn[x],z);x=f[top[x]]; 
	}
	if(dep[x]>dep[y])swap(x,y);
	change(1,1,n,dfn[x],dfn[y],z);
}
bool chain(int ax,int ay,int x,int y){
	int aa=LCA(ax,x),bb=LCA(y,ay);
	if(aa!=ax||bb!=y)return false;
	return true;
}
bool check(int ax,int ay,int x,int y){
	if(dep[ax]>dep[ay])swap(ax,ay);
	if(dep[x]>dep[y])swap(x,y);
	int la=LCA(ax,ay),lb=LCA(x,y);
	if(la==ax){
		if(lb!=x)return false;
		else return chain(ax,ay,x,y);
	}
	else{
		if(lb==x)return chain(la,ax,x,y)||chain(la,ay,x,y);
		else return (chain(la,ax,lb,x)&&chain(la,ay,lb,y))||(chain(la,ay,lb,x)&&chain(la,ax,lb,y));
	}
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<n;i++){
		int x,y;scanf("%d%d",&x,&y);
		e[x].push_back(y);e[y].push_back(x);
	}
	dfs1(1,0);dfs2(1,1);
	for(int i=1;i<=m;i++){
		scanf("%d%d",&a[i].x,&a[i].y);
		a[i].len=getlen(a[i].x,a[i].y);
	}
	sort(a+1,a+m+1);
	for(int i=1;i<=m;i++){
		int val=ask(a[i].x,a[i].y);
		if(val&&!check(a[val].x,a[val].y,a[i].x,a[i].y)){
			puts("No");
			return 0;
		}
		modify(a[i].x,a[i].y,i);
	}
	puts("Yes"); 
	return 0;
}
```
