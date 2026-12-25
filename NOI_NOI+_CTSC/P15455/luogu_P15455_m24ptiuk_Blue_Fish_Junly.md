一道考察 $\texttt{prim}$ 和 $\texttt{kruskal}$ 算法本质的好题。

首先题目中以每个点为根节点进行的扩展操作实际上就是求最小生成树的 $\texttt{prim}$ 算法。

题目中给定所有边权不相同，有一个定理是图中的最小生成树一定唯一。这个不难证明，可以假设有两个同权和而不同的最小生成树，之后再构造更小的生成树，推出矛盾。

这个时候直接在树上操作好了。可以发现一个性质：在连接一条较大的边权之前，点一侧较小的连接近远岛的边皆应该被选中。你会发现这个和瓶颈路非常像。

于是跑一次 $\texttt{kruskal}$ 重构树。因为排序，在合并 $S_1$ 和 $S_2$ 两个连通块的时候，新增的边一定比其子树中任何一条边都大。

所以如果出发点在 $S_1$ 里头，该点一定会扩张 $|S_1|$ 次后到达 $S_2$ 中的点。有多少个点可能会扩张这么多次再到达 $S_2$？求出在图的 MST 上的子树的大小即可。

至于怎么将贡献加到 $S_2$ 中的每一个节点，可以直接考虑标记永久化一类的思想，把要增加的值打到父节点上，每个结点的值就是根节点到该节点那条路径上所有权值的和。

将这些贡献累加得到一个点的麻烦值，只需要两次 $\texttt{kruskal}$。此题可解。


```cpp line-numbers
#include<bits/stdc++.h>
#define M 2000002
using namespace std;
struct Edge{
	int x,y,w;
	inline bool operator < (const Edge &p) const{
		return w<p.w;
	}
}e[M];
int n,cur,m,q,fa[M],anc[M],sz[M],tot[M],now;
long long val[M];
bool vis[M];
vector<int> vec[M],vec2[M];
inline int ask(int x){
	if(x==fa[x]) return x;
	return fa[x]=ask(fa[x]);
}
inline void kruskal1(){
	for(int i=1; i<=n; i++) fa[i]=i;
	int tot_add=0;
	for(int i=1; i<=m; i++){
		if(tot_add==n-1) break;
		int F=ask(e[i].x), T=ask(e[i].y);
		if(F==T) continue;
		tot_add++, fa[F]=T;
		vec[e[i].x].push_back(e[i].y);
		vec[e[i].y].push_back(e[i].x);
	}
	return;
}
inline void getsize(int x){
	sz[x]=vis[x]=1;
	for(int i=0; i<vec[x].size(); i++){
		int y=vec[x][i];
		if(vis[y]) continue;
		anc[y]=x;
		getsize(y), sz[x]+=sz[y]; 
	}
}
inline void kruskal2(){
	cur=n;
	for(int i=1; i<=n; i++) fa[i]=i, tot[i]=1;
	int tot_add=0;
	for(int i=1; i<=m; i++){
		if(tot_add==n-1) break;
		int F=ask(e[i].x), T=ask(e[i].y);
		if(F==T) continue;
		tot_add++, cur++;
		fa[F]=fa[T]=fa[cur]=cur;
		tot[cur]=tot[F]+tot[T];
		vec2[cur].push_back(F);
		vec2[cur].push_back(T);
		int szf,szt;
		szf=(anc[e[i].x]==e[i].y)?sz[e[i].x]:(n-sz[e[i].y]);
		szt=n-szf;
		val[F]+=1ll*szt*tot[T];
		val[T]+=1ll*szf*tot[F];
	}
}
inline void deal(int x){
	for(int i=0; i<vec2[x].size(); i++){
		int y=vec2[x][i];
		val[y]+=val[x];
		deal(y);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1; i<=m; i++) cin>>e[i].x>>e[i].y>>e[i].w;
	sort(e+1,e+m+1);
	kruskal1();
	getsize(1);
	kruskal2();
	deal(cur);
	while(q--){
		cin>>now;
		cout<<val[now]<<"\n";
	}
	return 0;
}
```
