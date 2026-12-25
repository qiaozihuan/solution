很好玩的题！

可以容易发现，割边只有可能在图的生成树上，所以先使用并查集得到任意一棵生成树。然后对于每条非树边 $(u,v)$，在这颗树上 $u$ 到 $v$ 的路径上的边，都不可能为割边。

然而我们大量的 $(u,v)$ 是无用的，不难发现我们可以对每条非树边再求一棵生成树，这样剩下有用的 $(u,v)$ 个数就最多只有 $n-1$ 个了。

使用倍增维护 LCA，树上差分判断一条边是否被覆盖。

时间复杂度 $O(n\log n+m)$，空间复杂度 $O(n\log n)$，稍劣，如果将倍增维护 LCA 换为树剖，可以做到空间复杂度 $O(n)$。

代码展示：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,u,v,x[100001],y[100001],c,p1[100001],p2[100001],fa[18][100001],dep[100001],val[100001];
bool vis[100001];
vector<int>g[100001];
inline int find1(int i){
	return p1[i]==i?i:p1[i]=find1(p1[i]);
}
inline int find2(int i){
	return p2[i]==i?i:p2[i]=find2(p2[i]);
}
inline void dfs(int i,int j){
	fa[0][i]=j;
	dep[i]=dep[j]+1;
	for(int k=1;k<=17;k++){
		fa[k][i]=fa[k-1][fa[k-1][i]];
	}
	for(int k:g[i]){
		if(k!=j){
			dfs(k,i);
		}
	}
}
inline int lca(int i,int j){
	if(dep[i]<=dep[j]){
		swap(i,j);
	}
	for(int k=17;k>=0;k--){
		if(dep[fa[k][i]]>=dep[j]){
			i=fa[k][i];
		}
	}
	if(i==j){
		return i;
	}
	for(int k=17;k>=0;k--){
		if(fa[k][i]!=fa[k][j]){
			i=fa[k][i];
			j=fa[k][j];
		}
	}
	return fa[0][i];
}
inline void calc(int i){
	vis[i]=true;
	for(int k:g[i]){
		if(!vis[k]){
			calc(k);
			val[i]+=val[k];
			if(val[k]==0){
				cout<<i<<' '<<k<<'\n';
			}
		}
	}
}
signed main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		p1[i]=p2[i]=i;
	}
	while(m--){
		cin>>u>>v;
		if(find1(u)!=find1(v)){
			p1[find1(u)]=find1(v);
			g[u].push_back(v);
			g[v].push_back(u);
		}
		else if(find2(u)!=find2(v)){
			p2[find2(u)]=find2(v);
			c++;
			x[c]=u;
			y[c]=v;
		}
	}
	for(int i=1;i<=n;i++){
		if(dep[i]==0){
			dfs(i,0);
		}
	}
	for(int i=1;i<=c;i++){
		val[x[i]]++;
		val[y[i]]++;
		val[lca(x[i],y[i])]-=2;
	}
	for(int i=1;i<=n;i++){
		if(!vis[i]){
			calc(i);
		}
	}
	return 0;
}
```
