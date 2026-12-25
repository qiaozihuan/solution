最小割树的复杂度是 $O(n^3m)$ 的，竟然能够通过此题。但本文并不是最小割树做法。

题目让我们求所有点对之间的最大流的和。其中所有边的流量均为 $1$，且所有点的度数 $\le 3$。

由于所有点的度数 $\le 3$，因而最大流 $\le 3$。又因为所有的边流量为 $1$，所以两点间的最大流实际上就是两点间的边连通度，即最多能找出多少条边不相交的路径。

那么我们可以对 $x\to y$ 的最大流 $flow$ 的情况进行分析：  
$\bullet$ $flow\le 0$，则 $x$ 和 $y$ 不连通。  
$\bullet$ $flow\le 1$，则 $x$ 和 $y$ 在同一个连通块中。  
$\bullet$ $flow\le 2$，则 $x$ 和 $y$ 边双连通。  
$\bullet$ $flow\le 3$。则 $x$ 和 $y$ 边三连通。

前三种情况都是容易的。对于第四种情况，可以考虑采用 [P6658](https://www.luogu.com.cn/problem/P6658) 的做法实现，做到线性复杂度。不过由于此题可以接受平方复杂度，我们可以考虑更暴力的做法。

考虑两点边三联通，那么至少需要删掉两条边，才能使得两点不在同一个边双中。那么我们考虑枚举所有的边，并将其从原图中删除，在跑一遍边双，如果在所有情况下，两个点所在的边双的编号均相同，那么说明只删除一条边无法使两个点位于不同边双，从而两个点边三连通。这个的判定我们可以考虑将 $m$ 次的边双编号看作一个字符串，然后 hash 判断即可。复杂度 $O(nm+m^2)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5;
const ll mod=1e9+7;
int n,m,fa[N],head[N],num=1,ca=0,tim,nn;
int dfn[N],low[N],col[N],cut[N],ban[N];
ll val[N],ans;
struct node{
	int nxt,to;
}e[N];
void add(int x,int y){
	e[++num]=node{head[x],y};head[x]=num;
}
int find(int x){
	return fa[x]==x?x:fa[x]=find(fa[x]);
}
void tarjan(int u,int fa){
	dfn[u]=low[u]=++tim;ca++;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==fa||ban[i])continue;
		if(!dfn[v]){
			tarjan(v,u);
			low[u]=min(low[u],low[v]);
			if(low[v]>dfn[u])cut[i]=cut[i^1]=1;
		}
		else low[u]=min(low[u],dfn[v]);
	}
}
void dfs(int u){
	col[u]=nn;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(cut[i]||col[v]||ban[i])continue;
		dfs(v);
	}
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int x,y;scanf("%d%d",&x,&y);
		add(x,y);add(y,x);
	}
	for(int i=1;i<=n;i++){
		if(!dfn[i])tarjan(i,0);
		ans+=1ll*ca*(ca-1)/2;ca=0;
	}
	for(int i=1;i<=n;i++)
	if(!col[i])nn++,dfs(i);
	for(int i=1;i<=n;i++)
	for(int j=i+1;j<=n;j++)
	if(col[i]==col[j])ans++;
	for(int i=1;i<=m;i++){
		ban[i*2]=ban[i*2+1]=1;
		for(int i=1;i<=n;i++)col[i]=0;nn=tim=0;
		for(int i=1;i<=n;i++)dfn[i]=low[i]=0;
		for(int i=1;i<=m;i++)cut[i*2]=cut[i*2+1]=0;
		for(int i=1;i<=n;i++)
		if(!dfn[i])tarjan(i,0);
		for(int i=1;i<=n;i++)
		if(!col[i])nn++,dfs(i);
		for(int i=1;i<=n;i++)
		val[i]=(val[i]*13331+col[i])%mod;
		ban[i*2]=ban[i*2+1]=0;
	}
	for(int i=1;i<=n;i++)
	for(int j=i+1;j<=n;j++)
	if(val[i]==val[j])ans++;
	cout<<ans<<endl;
	return 0;
}
```
