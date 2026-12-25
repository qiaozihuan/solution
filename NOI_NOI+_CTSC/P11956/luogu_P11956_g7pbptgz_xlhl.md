树的直径的结论大杂烩。

- 结论 $1$：离树上某个节点最远的一定是树的两个直径端点之一。
  
  证明就是反证，如果离它最远的节点不是直径端点，就会有更长的直径。设直径两个端点为 $L$ 和 $R$，因此题目中要算的最大生成树边权和就是 $\sum_{i=1}^n\max(dis(i,L),dis(i,R))-dis(L,R)$。
- 结论 $2$：到离树上某个节点最远的地方的路径一定经过直径中点。

  证明也是反证，如果不经过直径的中点，可以让这条路径变得更长。那么可以再转化所求，设直径中点为 $v$，要算的东西就是：
  $\sum_{i=1}^n(\frac{dis(L,R)}{2}+dis(i,v))-dis(L,R)$，这样就把 $\max$ 扔掉了。

  如果直径中点在边上怎么办？可以在每条边上再放一个节点，算贡献时不把它算入。
- 结论 $3$：加叶子时，直径的两个端点最多改变一个，若有改变，则新的端点即为加入的叶子。（可能有点不严谨，这里的“改变”是在新直径长度严格大于原直径时改变）

  证明的话，如果直径的两个端点都改变了，那在加叶子之前它就比原直径长了，如果一个端点不是新叶子的话，在加叶子之前它也会比直径长。

  这样我们就可以在加叶子时算出直径端点，并由此算出当前中点 $v$。
- 结论 $4$：加叶子时，直径中点最多移动一步，即中点不变或来到一个相邻的节点（包括被我们放在边上的节点）。

  可以结合上个结论理解，那么每次加叶子时，$v$ 最多移动一步。把操作离线下来，在最后的树上处理 $v$ 的移动。$v$ 移出子树时，加上子树内的有用点，减去字数外的有用点的贡献，移入子树时亦然。
  
  因为现在面对的是操作完成后的树，在离线询问时，只能算入在此之前加入点的贡献，用树状数组维护子树内有用点个数。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=8e5+10;
long long ans;
int n,q,x,y,tot,L,R,mx,dfu;
vector<int>v[N];
int f[N][21],dep[N],a[N],dfn[N],rx[N];
void link(int x,int y){
	tot++;
	v[tot].push_back(x);
	v[tot].push_back(y);
	v[x].push_back(tot);
	v[y].push_back(tot);
}
void dfs(int u,int fa,int w){
	if(u<=n&&w>mx) mx=w,L=u;
	for(int to:v[u])
	  if(to!=fa) dfs(to,u,w+1);
}
void pre(int u,int fa){
	f[u][0]=fa,dep[u]=dep[fa]+1,dfn[u]=++dfu;
	for(int i=0;i<20;i++)
	  f[u][i+1]=f[f[u][i]][i];
	for(int to:v[u])
	  if(to!=fa) pre(to,u);
	rx[u]=dfu;
}

int lca(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	for(int i=20;i>=0;i--)
	  if(dep[f[x][i]]>=dep[y]) x=f[x][i];
	if(x==y) return x;
	for(int i=20;i>=0;i--)
	  if(f[x][i]!=f[y][i])
	    x=f[x][i],y=f[y][i];
	return f[x][0];
}
int dist(int x,int y){
	return dep[x]+dep[y]-2*dep[lca(x,y)];
}
int jump(int x,int k){
	for(int i=20;i>=0;i--)
		if((k>>i)&1) x=f[x][i];
	return x;
}
int middle(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	return jump(x,dist(x,y)/2);
}

int tr[N];
void add(int x,int y){
	for(int i=x;i<=tot;i+=(i&(-i))) tr[i]+=y;
}
int qry(int x){
	int s=0;
	if(!x) return 0;
	for(int i=x;i;i-=(i&(-i))) s+=tr[i];
	return s;
}
int query(int l,int r){return qry(r)-qry(l-1);}
int main(){
	cin>>n>>q,tot=n+q;
	for(int i=1;i<n;i++){
		scanf("%d%d",&x,&y);
		link(x,y);
	}
	for(int i=1;i<=q;i++) scanf("%d",&a[i]),link(a[i],n+i);
	dfs(1,0,0);
	mx=0,R=L;
	dfs(L,0,0);
	pre(1,0);
	x=middle(L,R);
	for(int i=1;i<=n;i++) ans+=dist(i,x),add(dfn[i],1);
	printf("%lld\n",(ans+1ll*(mx/2)*n-mx)/2);
	for(int i=1;i<=q;i++){
		int u=n+i;
		ans+=dist(u,x),add(dfn[u],1);
		int d1=dist(u,L),d2=dist(u,R);
		if(d1<d2) swap(d1,d2),swap(L,R);
		if(d1>mx){
			mx=d1,R=u,y=middle(L,R);
			if(x!=y){
				if(f[x][0]==y) ans+=query(dfn[x],rx[x])*2-u;
				else ans+=u-query(dfn[y],rx[y])*2;
				x=y;
			}
		}
		printf("%lld\n",(ans+1ll*(mx/2)*u-mx)/2);//因为在边中间多放了节点，距离翻倍，输出时记得除去 
	}
	return 0;
}
```
