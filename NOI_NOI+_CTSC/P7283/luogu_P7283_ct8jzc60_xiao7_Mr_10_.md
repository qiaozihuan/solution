## 前言

说实话有的时候无聊就想做点分治的题，很神奇。

## 正文

统计路径问题，显然点分治。枚举 $lca=u$，设 $dis_i$ 为目前点 $i$ 至根节点 $u$ 的距离，令 $g_i$ 为目前点 $i$ 至根节点 $u$ 的最大值。

很显然可以推导出一组 $(x,y)$ 合法的充要条件是：$\max(g_x,g_y)-dis_x-dis_y \ge k$。当然我们同时需要满足这两点的最近公共祖先就是 $u$。

然后考虑分类讨论 $g_x$ 与 $g_y$ 的大小。

1. 当 $g_x \ge g_y$ 时，有 $g_x-dis_x-dis_y \ge k$。

2. 当 $g_x \le g_y$ 时，有 $g_y-dis_x-dis_y \ge k$。

我们把所有点 $g$ 从小到大排序，逐步枚举点计算贡献并做对应更新。移项后我们有：

- $g_y-dis_y \ge k+dis_x$，其中 $x>y$。

- $-dis_x-k \ge dis_y−g_ y$，其中 $x<y$。

然而我们并没有考虑最近公共祖先是 $u$ 的限制，其实这也不难解决，直接容斥把每个子树内的贡献减去就可以了。

由于操作是前缀求和，单点修改，就可以采用树状数组维护。时间复杂度 $O(n \log n^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5;
struct Point{
	int v,val;
};
vector <Point> e[N];
int rt,n,m,u,v,w,K,vis[N],dis[N],g[N],siz[N],mx[N];
void getrt(int u,int fa,int nowsiz){
	siz[u]=1,mx[u]=0;
	for(int i = 0;i < e[u].size();i++){
		int v=e[u][i].v;
		if(vis[v]||v==fa)continue;
		getrt(v,u,nowsiz),siz[u]+=siz[v],mx[u]=max(mx[u],siz[v]);
	}mx[u]=max(mx[u],nowsiz-siz[u]);
	if(mx[rt]>mx[u])rt=u;
}
void dfs(int u,int fa){
	for(int i = 0;i < e[u].size();i++){
		int v=e[u][i].v,val=e[u][i].val;
		if(v==fa||vis[v])continue;
		g[v]=max(g[u],val),dis[v]=dis[u]+1,dfs(v,u);		
	}
}int b[N],len;
void dfs1(int u,int fa){
	b[++len]=u;
	for(int i = 0;i < e[u].size();i++){
		int v=e[u][i].v;
		if(v==fa||vis[v])continue;
		dfs1(v,u);
	}
}int maxn=4e5,V=2e5;
struct BIT{
	int c[N<<2];
	void add(int x,int y){x+=V;
		for(;x<=maxn;x+=x&(-x))c[x]+=y;
	}
	int calc(int x){x+=V;
		int ans=0;
		for(;x;x-=x&(-x))ans+=c[x];
		return ans;
	}
}f1,f2;
bool cmp(int x,int y){
	return g[x]<g[y];
}int ans;
void work(int mul){
	sort(b+1,b+1+len,cmp);
	for(int i = 1;i <= len;i++)ans+=f1.calc(g[b[i]]-dis[b[i]])*mul,f1.add(K+dis[b[i]],1);
	for(int i = len;i >= 1;i--)ans+=f2.calc(-dis[b[i]]-K)*mul,f2.add(-g[b[i]]+dis[b[i]],1);
	for(int i = 1;i <= len;i++)f1.add(K+dis[b[i]],-1),f2.add(-g[b[i]]+dis[b[i]],-1);
}
void calc(int u){
	dis[u]=g[u]=len=0,dfs(u,0),dfs1(u,0);work(1);
	for(int i = 0;i < e[u].size();i++){
		int v=e[u][i].v;
		if(vis[v])continue;
		len=0,dfs1(v,u);work(-1);
	}
}
void dfs2(int u){
	calc(u);vis[u]=1;getrt(u,0,0);
	for(int i = 0;i < e[u].size();i++){
		int v=e[u][i].v;
		if(vis[v])continue;
		rt=0,getrt(v,u,siz[v]);
		dfs2(rt);
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
 	cin >> n >> K;
	for(int i = 1;i < n;i++){
		cin >> u >> v >> w;
		e[u].push_back((Point){v,w});
		e[v].push_back((Point){u,w});
	}mx[0]=114514,rt=0;getrt(1,0,n);
	dfs2(rt);cout << ans;
	return 0;
}
//dis[u],g[u]
//max(g[x],g[y])-dis[x]-dis[y]
//g[x]-dis[x]>=k+dis[y],g[x]>=g[y]
//-dis[x]-k>=-g[y]+dis[y],g[y]>=g[x]
//所有链拉出来按g排序，然后两个树桩数组简单维护
//容斥一下，一个子树内的答案就减去 
```
