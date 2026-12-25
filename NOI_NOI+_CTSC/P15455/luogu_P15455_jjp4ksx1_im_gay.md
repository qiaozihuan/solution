这个过程本质 Prim，又因为边权各不相同，所以 MST 是唯一确定的，先建出来。

考虑用 Kruskal 连最小生成树的过程，设当前加入边 $(u,v)$，则将该边断开，设此时两边点集大小 $S_u,S_v$，最终两边点集大小 $T_u,T_v$，则：

+ 对 $u$ 侧黑树贡献 $|S_v|\cdot |T_v|$；
+ 对 $v$ 侧黑树贡献 $|S_u| \cdot |T_u|$。

简单画图即可说明。

![](https://cdn.luogu.com.cn/upload/image_hosting/fti4439o.png)

> $S$ 对应黑树，$T$ 对应红树。

这样，我们建出 Kruskal 重构树，枚举非叶子结点，算出贡献并累计即可。时间复杂度瓶颈在 Kruskal 重构树。

压行本质坏文明，但是看到别的题解通过压行的方式标榜短解，那我也来试一试。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=300005,M=600005;
struct edge{int u,v,c;bool operator<(const edge&o){return c<o.c;}}e[M];
int n,m,q,idx,fa[M],lc[M],rc[M],ou[M],ov[M],sz[M],add[M],dep[N],tsz[N];
vector<int>g[N];
int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
void dfs(int u,int f){
	tsz[u]=1,dep[u]=dep[f]+1;
	for(int v:g[u])if(v!=f){dfs(v,u);tsz[u]+=tsz[v];} 
}
signed main(){
	cin.tie(0)->sync_with_stdio(false);cin>>n>>m>>q;idx=n;
	for(int i=0;i<m;i++)cin>>e[i].u>>e[i].v>>e[i].c;sort(e,e+m);
	for(int i=1;i<=2*n;i++){fa[i]=i;if(i<=n)sz[i]=1;}
	for(int i=0;i<m;i++){
		int u=e[i].u,v=e[i].v,fu=find(u),fv=find(v);
		if(fu==fv)continue;idx++;
		lc[idx]=fu,rc[idx]=fv,sz[idx]=sz[fv]+sz[fu];
		ou[idx]=u,ov[idx]=v;fa[fu]=fa[fv]=idx;
		g[u].push_back(v),g[v].push_back(u);
		if(idx==2*n-1)break;
	}dfs(1,0);
	for(int i=n+1;i<2*n;i++){
		int u=ou[i],v=ov[i],tu,tv;
		if(dep[u]>dep[v])tu=tsz[u],tv=n-tsz[u];
		else tu=n-tsz[v],tv=tsz[v];
		add[lc[i]]+=sz[rc[i]]*tv;
		add[rc[i]]+=sz[lc[i]]*tu;
	}for(int i=2*n-1;i>n;i--)add[lc[i]]+=add[i],add[rc[i]]+=add[i];
	while(q--){cin>>n;cout<<add[n]<<'\n';}
}
```
