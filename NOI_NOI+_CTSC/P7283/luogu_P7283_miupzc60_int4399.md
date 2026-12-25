模拟赛 T2。

形式化题意：给你一棵树，边有边权，求 $\sum\limits_{i=1}^n \sum\limits_{j=1}^n [\operatorname{ma}(i,j)-\operatorname{dis}(i,j)\ge k]$。其中 $\operatorname{dis}(i,j)$ 表示 $i$ 到 $j$ 的路径长度，$\operatorname{ma}(i,j)$ 表示 $i$ 到 $j$ 路径上的最大边权。

像这种求树上点对的问题，一般用点分治求解。那我们先考虑对于一个根节点，如何进行计算贡献。

记当前的根为 $root$，那我们先求出所有在 $root$ 子树内的点到 $root$ 的距离记为 $dis_i$，再记路径上的最大值为 $ma_i$，那点对 $(i,j)$ 合法的条件即为：$\max(ma_i,ma_j)-dis_i-dis_j\ge k$ 且 $i,j$ 的 LCA 是 $root$。

发现 $\max$ 这个东西不是很好直接带着算贡献，考虑排序一下，这样就可以直接扔掉 $\max$。于是分讨一下。

- 当 $ma_i \ge ma_j$ 时，需满足 $ma_i-dis_i-dis_j\ge k$，把 $i$ 和 $j$ 分开，得到 $ma_i-dis_i-k\ge dis_j$。

-  当 $ma_i<ma_j$ 时，需满足 $ma_j-dis_i-dis_j\ge k$，同理，得到 $-dis_i-k\ge dis_j-ma_j$。

发现这两个东西都是用树状数组好维护的，所以我们现在要考虑如何容斥掉 LCA 不是 $root$ 的那些非法点对。这一步也很简单，只要减去 $root$ 所有子节点内的点对贡献即可（感觉比板子简单）。

代码：
```cpp
#include<bits/stdc++.h>
#define P pair<int,int>
#define F first
#define S second
using namespace std;
const int N=1e5+5,M=2e5+5; 
int n,k,rt,siz[N],vis[N],maxs[N],dis[N],val[N],cnt,a[N];
long long ans;
vector<P> p[N];
struct Tree{
	int tr[M<<1];
	int query(int x,int res=0){x+=M;while(x) res+=tr[x],x-=x&-x;return res;}
	void modify(int x,int a){x+=M;while(x<=M*2) tr[x]+=a,x+=x&-x;}
}B1,B2;
void get_root(int u,int fa,int sum){
	siz[u]=1,maxs[u]=0;
	for(P v:p[u]) if(v.F!=fa&&!vis[v.F]) get_root(v.F,u,sum),siz[u]+=siz[v.F],maxs[u]=max(maxs[u],siz[v.F]);
	maxs[u]=max(maxs[u],sum-siz[u]);if(maxs[u]<maxs[rt]) rt=u;
}
void dfs0(int u,int fa){for(P v:p[u]) if(!vis[v.F]&&v.F!=fa) val[v.F]=max(val[u],v.S),dis[v.F]=dis[u]+1,dfs0(v.F,u);}
void dfs1(int u,int fa){a[++cnt]=u;for(P v:p[u]) if(!vis[v.F]&&v.F!=fa) dfs1(v.F,u);}
bool cmp(int x,int y){return val[x]<val[y];}
void work(int z){
	sort(a+1,a+1+cnt,cmp);
	for(int i=1;i<=cnt;i++) ans+=B1.query(val[a[i]]-dis[a[i]]-k)*z,B1.modify(dis[a[i]],1);
	for(int i=cnt;i>=1;i--) ans+=B2.query(-dis[a[i]]-k)*z,B2.modify(dis[a[i]]-val[a[i]],1);
	for(int i=1;i<=cnt;i++) B1.modify(dis[a[i]],-1),B2.modify(dis[a[i]]-val[a[i]],-1);
} 
void calc(int u){
	dis[u]=val[u]=cnt=0,dfs0(u,0),dfs1(u,0),work(1);
	for(P v:p[u]) if(!vis[v.F]) cnt=0,dfs1(v.F,u),work(-1); 
}
void solve(int u){calc(u),vis[u]=1,get_root(u,0,0);for(P v:p[u]) if(!vis[v.F]) rt=0,get_root(v.F,u,siz[v.F]),solve(rt);}
int main(){
	cin>>n>>k;
	for(int i=1,u,v,w;i<n;i++) cin>>u>>v>>w,p[u].push_back({v,w}),p[v].push_back({u,w});
	maxs[0]=N,get_root(1,0,n),solve(rt);
	return cout<<ans,0;
}
```
