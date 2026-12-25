首先考虑给定树怎么做，记一下树上异或前缀和 $xs$，那么 $u,v$ 之间的路径异或和就是 $xs_u\oplus xs_v$，统计相同对即可。

删边看上去就很烦，考虑时光倒流变成加边。

那么每次就是统计有多少对相同的数分布在两个可重集中，然后合并。

显然启发式合并，时间复杂度 $O(n\log^2n)$。

突然发现 multiset 的 count 是 $O(\log size+cnt)$ 的，所以要用 map。

本题启示我们解题的时候不能太严格。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace ax_by_c{
typedef long long ll;
const int N=1e5+5;
int n,a[N];
struct E{
	int u,v,w;
}e[N];
struct EE{
	int v,w;
};
vector<EE>g[N];
int de[N],xs[N];
void dfs(int u,int fa){
	for(auto e:g[u]){
		if(e.v==fa)continue;
		de[e.v]=de[u]+1;
		xs[e.v]=xs[u]^e.w;
		dfs(e.v,u);
	}
}
ll res,ans[N];
map<int,int>S[N];
int fa[N];
int find(int x){
	if(fa[x]==x)return x;
	return fa[x]=find(fa[x]);
}
void main(){
	scanf("%d",&n);
	for(int i=1;i<n;i++){
		scanf("%d %d %d",&e[i].u,&e[i].v,&e[i].w);
		g[e[i].u].push_back({e[i].v,e[i].w});
		g[e[i].v].push_back({e[i].u,e[i].w});
	}
	dfs(1,-1);
	for(int i=1;i<n;i++)scanf("%d",&a[i]);
	for(int i=1;i<=n;i++)S[i][xs[i]]++,fa[i]=i;
	for(int i=n-1;i>=1;i--){
		e[a[i]].u=find(e[a[i]].u);
		e[a[i]].v=find(e[a[i]].v);
		if(de[e[a[i]].u]>de[e[a[i]].v])swap(e[a[i]].u,e[a[i]].v);
		fa[e[a[i]].v]=e[a[i]].u;
		if(S[e[a[i]].u].size()>S[e[a[i]].v].size()){
			for(auto x:S[e[a[i]].v])res+=(ll)S[e[a[i]].u][x.first]*x.second;
			for(auto x:S[e[a[i]].v])S[e[a[i]].u][x.first]+=x.second;
		}
		else{
			for(auto x:S[e[a[i]].u])res+=(ll)S[e[a[i]].v][x.first]*x.second;
			for(auto x:S[e[a[i]].u])S[e[a[i]].v][x.first]+=x.second;
			swap(S[e[a[i]].u],S[e[a[i]].v]);
		}
		ans[i]=res;
	}
	for(int i=1;i<=n;i++)printf("%lld\n",ans[i]);
}
}
int main(){
	ax_by_c::main();
	return 0;
}
```
