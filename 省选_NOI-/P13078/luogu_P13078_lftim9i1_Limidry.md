首先考虑平方时间复杂度怎么做。

将给出的边分为树边和非树边，并建出最小生成树。由于题目要求让所有边边权的排列字典序最小，考虑按照编号从小到大遍历每条边。
+ 若该边已经被赋值，跳过。
+ 若该边是树边，赋予当前未使用的最小权值。
+ 若该边是非树边。设当前边为 $(u,v)$，则需要考虑在最小生成树上 $u\to v$ 的路径，使得这条边联通。显然的，此时 $u\to v$ 路径上的所有边的边权应当都比 $(u,v)$ 小。因此，若 $u\to v$ 路径上有未赋权的边，就按照编号顺序赋予依次赋予它们权值，最后给自己赋值。

此时时间复杂度大概是 $O(NE)$ 的。（使用一些方法可以消掉 $\log$，具体的与正解类似）

考虑优化。发现时间复杂度的瓶颈在于非树边的处理需要遍历整个路径。考虑使用并查集维护自己所有祖先中第一个没有被赋权的边，保证每次只处理未赋权的边。

当某条边被赋权时，将它的两个点合并（将儿子合并到父亲集合中）。当需要给一条路径赋权时，我们用不断提升深度较大的节点。并将其与父亲节点合并。直到走到 $\operatorname{lca}$。这样就能枚举路径上所有未赋权的边。

实现细节：
  + 为了方便并查集处理，将树边边权下方到儿子的点权。
+ 在处理路径时不直接赋值路径上的边，而是将儿子染色，并记录每个颜色的当前赋权值。在后面按照编号枚举到这条路径的边时再赋值，就实现了按照编号顺序给路径上的边赋值。
+ 因此，一条路径的 $\operatorname{lca}$ 是不能染色的。

::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf=1000000000;
int cnt,n,E;
struct edge{
	int to,nextt;
}e[600010];
struct data{
	int a,b,id,is,ans;
}s[600010];
int fir[600010];
int fa[600010],col[600010],val[600010];
int tot;
int getfather(int x){
	if(fa[x]==x)return fa[x];
	return fa[x]=getfather(fa[x]);
}
int fath[600010],dep[600010],son[600010],siz[600010],top[600010];
void add(int u,int v){
	e[++cnt].to=v,e[cnt].nextt=fir[u],fir[u]=cnt;
}
void dfs(int u,int father){
//	printf("?");
//	printf("%d %d\n",u,father);
	fath[u]=father;
	siz[u]=1;
	dep[u]=dep[father]+1;
	int ma=0;
	for(int i=fir[u];i;i=e[i].nextt){
		int v=e[i].to;
		if(v==father)continue;
		dfs(v,u);
		if(siz[v]>ma)
			ma=siz[v],son[u]=v;
		siz[u]+=siz[v];
	}
//	printf("?");
}
void dfs2(int u,int father,int fr){
	top[u]=fr;
	if(son[u])
		dfs2(son[u],u,fr);
	for(int i=fir[u];i;i=e[i].nextt){
		int v=e[i].to;
		if(v==son[u]||v==father)continue;
		dfs2(v,u,v);
	}
}
int lca(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		x=fath[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	return x;
}
void merge(int x,int y){
	int fx=getfather(x),fy=getfather(y);
	if(fx==fy)return;
	fa[fx]=fy;
}
int main(){
//	freopen("road.in","r",stdin);
//	freopen("road.out","w",stdout);
	scanf("%d%d",&n,&E);
	for(int i=1;i<=E;i++){
		scanf("%d%d",&s[i].a,&s[i].b);
		s[i].id=i;
	}
	for(int i=1;i<=E;i++)
		fa[i]=i;
	for(int i=1;i<n;i++){
		int x;
		scanf("%d",&x);
		s[x].is=1;
		add(s[x].a,s[x].b);
		add(s[x].b,s[x].a);
	}
	cnt=0; 
	dfs(1,0);
	dfs2(1,0,1);
	cnt=0;
	int now=0;
	for(int i=1;i<=E;i++){
		int u=s[i].a,v=s[i].b;
		if(s[i].is){
			if(dep[u]>dep[v])swap(u,v);
			if(col[v]!=inf&&col[v])
				s[i].ans=++val[col[v]];
			else s[i].ans=++now;
			col[v]=inf;
		}
		else{
			tot++;
			int lc=lca(u,v),sum=0;
			while(u!=v){
				if(dep[u]<dep[v]||u==lc)
					swap(u,v);
				if(!col[u])col[u]=tot,sum++;
				merge(u,fath[u]);
				if(dep[getfather(u)]<dep[lc])u=lc;
				else u=getfather(u);
			}
			val[tot]=now;
			now+=sum+1;
			s[i].ans=now;
		}
	}
	for(int i=1;i<=E;i++)
		printf("%d ",s[i].ans);
	return 0;
}
```
::::
