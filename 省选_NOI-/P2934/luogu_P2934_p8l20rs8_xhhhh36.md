[传送门](https://www.luogu.com.cn/problem/P2934)

根据题目限制：特别地，保证 $1$ 到任何一个点 $i$ 的最短路都是唯一的。容易想到将最短路会经过的所有边建立成一棵最短路树。

建立出最短路树之后，考虑如何求出断开 $i$ 的父亲和 $i$ 之间的边到达 $i$ 的最短路。首先可以发现，最终的答案路径必须经过一条非树边，因为如果该路径经过更多条非树边，那么最多只有一条非树边会包含被断开的边，那么将其他的非树边替换成树边可以使答案更优，如果不经过非树边就必须经过$i$ 的父亲和 $i$ 之间的边。

那么我们可以考虑枚举每条非树边 $(u,v)$，那么位于 $u$ 到 $lca(u,v)$ 和 $v$ 到 $lca(u,v)$ 路径上的点的答案路径都有可能是经过 $(u,v)$ 后得到的，此时经过 $(u,v)$ 到达可能更新的点 $i$ 的代价就为 $dis_u+dis_v-dis_i+w_{u,v}$。

因为 $dis_i$ 为定值，所以可以考虑将每条非树边按照 $dis_u+dis_v+w_{u,v}$ 从小到大排序，每次拿当前的边去尝试更新能够更新的点的答案。因为权值已经从小到大排序，所以已经被更新过的点的答案已经是最有的了，可以考虑使用并查集将被更新过的点和他的父亲合并在一起，每次只用更新每个并查集的父亲即可。

# AC code
```cpp
#include <bits/stdc++.h>
#define int long long
#define pa pair<int,int>
#define f first
#define s second
using namespace std;
const int N=2e5+5;
int n,m,h[N],cnt=0,dis[N],ans[N],fa[N],dep[N],f[N];
struct node{
	int to,nxt,w;
}e[N*2];
void add_edge(int u,int v,int w){
	e[++cnt].to=v;
	e[cnt].nxt=h[u];
	e[cnt].w=w;
	h[u]=cnt;
}
priority_queue<pa,vector<pa>,greater<pa> > q;
void dj(){
	memset(dis,0x3f,sizeof(dis));
	q.push({0,1});
	while (!q.empty()){
		pa t=q.top();q.pop();
		if (t.f>=dis[t.s]) continue ;
		dis[t.s]=t.f;
		for (int i=h[t.s];i!=-1;i=e[i].nxt){
			int v=e[i].to,w=e[i].w;
			if (dis[v]>dis[t.s]+w) q.push({dis[t.s]+w,v});
		}
	}
}
struct ask{
	int u,v,w;
}z[N*2];
void dfs(int x){
	for (int i=h[x];i!=-1;i=e[i].nxt){
		int u=e[i].to,w=e[i].w;if (u==f[x]||dis[x]+w!=dis[u]) continue ;
		f[u]=x;dep[u]=dep[x]+1;dfs(u);
	}
}
int find(int x){
	return fa[x]==x?x:fa[x]=find(fa[x]);
}
bool cmp(ask a,ask b){
	return a.w<b.w;
}
signed main(){
	ios::sync_with_stdio(0);
	memset(h,-1,sizeof(h));memset(ans,-1,sizeof(ans));
	cin>>n>>m;
	for (int i=1;i<=m;i++){
		int u,v,w;cin>>u>>v>>w;
		add_edge(u,v,w);add_edge(v,u,w);
	}dj();cnt=0;dfs(1);f[1]=1;
	for (int i=1;i<=n;i++){
		fa[i]=i;
		for (int j=h[i];j!=-1;j=e[j].nxt){
			int v=e[j].to,w=e[j].w;
			if (dis[v]+w==dis[i]||dis[i]+w==dis[v]) continue ;
			z[++cnt]={i,v,dis[i]+dis[v]+w};
		}
	}sort(z+1,z+1+cnt,cmp);
	for (int i=1;i<=cnt;i++){
		int u=find(z[i].u),v=find(z[i].v);
		while (u!=v){
			if (dep[u]<dep[v]) swap(u,v);
			ans[u]=z[i].w-dis[u];fa[u]=f[u];
			u=find(u);
		}
	}
	for (int i=2;i<=n;i++) cout<<ans[i]<<endl;
	return 0;
}
```
