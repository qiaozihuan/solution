不妨将所有与当前点 $u$ 相邻且不需要增加权值就能到达的点连边。则会构成一个个连通块，记为 $G_u$。不难发现若 $u>v$ 则 $G_v \subseteq G_u$。

从 $u$ 到 $v$ 的过程相当于拓展连通块。从一个点往外拓展相当于花费 $1$ 权值拓展能到达更大的点。贪心的想，每次最优的方案即为拓展到当前连通块连通的最大的那个点。因为这样可以走到更多的点。记当前能到达的最大点为 $x$，能走到的点满足 $id<x$ 即可，$id$ 为点权。

判断 $u$ 和 $v$ 是否连通。我们求出 $x$ 大于 $u$ 到 $v$ 所有路径中，最大点权的最小值，若 $x$ 大于等于该值则可以到达。求这个用 Kruskal 重构树即可。

最后考虑要往上跳几次。显然所有连通块构成一棵树，所以我们用倍增优化往上跳的这个过程即可。

::::success[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
// typedef long long ll;
#define int long long
inline int read(){
    int x=0;
	int f=1;
	char ch=getchar();
	while(!isdigit(ch)){
	    if(ch=='-') f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
	    x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	x*=f;
	return x;
}
const int ri=2e5+5;
struct node{
	int u,v,w;
}e[ri];
bool cmp(node a,node b){return a.w<b.w;}
int n,m,q,u,v,maxn[ri<<1],up[ri<<1][25];
int dep[ri<<1],fa[ri<<1][25],val[ri<<1],Fa[2][ri<<1];
int head[ri<<1],to[ri<<2],nxt[ri<<2],tot;
void add(int u,int v){
    nxt[++tot]=head[u];
	to[tot]=v;
	head[u]=tot;
}
int find(int id,int x){
	if(Fa[id][x]==x) return x;
	return Fa[id][x]=find(id,Fa[id][x]);
}

void dfs(int x,int p){
	dep[x]=dep[p]+1;
	fa[x][0]=p;
	for(int i=1;i<=20;i++){
		fa[x][i]=fa[fa[x][i-1]][i-1];
	}
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]!=p){
			dfs(to[i],x);
		}
	}
}

int Lca(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	for(int i=20;i>=0;i--){
		if(dep[fa[x][i]]>=dep[y]) x=fa[x][i];
	}
	if(x==y) return x;
	for(int i=20;i>=0;i--){
		if(fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
	}
	return fa[x][0];
} 

signed main(){
    scanf("%lld%lld%lld",&n,&m,&q);
    for(int i=1;i<=(n<<1);i++) 
	    Fa[0][i]=Fa[1][i]=i,maxn[i]=i;
    for(int i=1;i<=m;i++){
    	scanf("%lld%lld",&e[i].u,&e[i].v);
    	e[i].w=max(e[i].u,e[i].v);
    	add(e[i].u,e[i].v);
    	add(e[i].v,e[i].u);
	}
	sort(e+1,e+m+1,cmp);
	for(int x=1;x<=n;x++){
		for(int i=head[x];i;i=nxt[i]){
			if(to[i]>x) maxn[x]=max(maxn[x],to[i]);
			else maxn[x]=max(maxn[x],maxn[find(0,to[i])]);
		}
		for(int i=head[x];i;i=nxt[i]){
			if(to[i]>x) continue;
			int u=find(0,x),v=find(0,to[i]);
			if(u!=v){
				Fa[0][v]=u;
				maxn[u]=max(maxn[u],maxn[v]);
			}
		} 
	}
	for(int i=1;i<=n;i++) up[i][0]=maxn[i];
		
//      cout<<maxn[i]<<" ";
	for(int j=1;j<=20;j++)
        for(int i=1;i<=n;i++) up[i][j]=up[up[i][j-1]][j-1];
//  cout<<endl;
	memset(head,0,sizeof head);
	memset(to,0,sizeof to);
	memset(nxt,0,sizeof nxt);
	tot=0;
	for(int i=1;i<=m;i++){
		int u=find(1,e[i].u),v=find(1,e[i].v);
//		cout<<e[i].u<<" "<<e[i].v<<endl;
		if(u!=v){
			Fa[1][u]=Fa[1][v]=++n;
			val[n]=e[i].w;
			add(u,n),add(v,n),add(n,u),add(n,v);
		}
	}
	dfs(n,0);
	while(q--){
		scanf("%lld%lld",&u,&v);
//		cout<<Lca(u,v)<<endl;
//      cout<<find(1,u)<<" "<<find(1,v)<<endl;
		int ar=val[Lca(u,v)],sum=1;
		if(ar<=u){
			puts("1");
			continue;
		}
		for(int i=20;i>=0;i--){
			if(up[u][i]<ar&&up[u][i]) u=up[u][i],sum+=(1<<i);
		}
		printf("%lld\n",sum+1);
	}
	return 0;
} 
```
::::
