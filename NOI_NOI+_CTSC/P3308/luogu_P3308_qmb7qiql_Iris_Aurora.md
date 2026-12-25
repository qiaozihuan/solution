我们令 $f_i$ 表示以 $i$ 结尾的最长上升子序列长度，显然若 $i$ 在最终作为答案的最长上升子序列中，$i$ 一定在 $f_i$ 这个位置。

不妨设作为答案的最长上升子序列的长度为 $len$。

如果我们将源点 $S$ 连向 $f_i=1$ 的 $i$，容量为 $\infty$，$f_i=len$ 的 $i$ 连向汇点 $T$，容量为 $\infty$，对于所有满足 $i<j$ 且 $f_j=f_i+1$ 的 $(i,j)$，将 $i$ 连向 $j$，此时我们发现题目要求的就变成了求这张图的**最小割**（即没有一条长度为 $len$ 的路径是可行的，此时最长上升子序列长度 $<len$）。

但我们发现可以删除的是点而不是边，那么我们考虑将点 $i$ 拆成入点 $i$ 和出点 $i+n$，从 $i$ 向 $i+n$ 连一条容量为 $B_i$ 的边，对于合法的 $(i,j)$，将 $i$ 的出点 $i+n$ 连向 $j$ 的入点 $j$，容量为 $\infty$（可以发现除了 $i$ 到 $i+n$ 的边之外其它都是不可割的），所以最小代价即为 $S$ 到 $T$ 的最小割。

求出了最小代价，我们再考虑如何求出附加属性的字典序最小的割边边集。

我们按 $C_i$ 从小到大排序枚举 $i$，即 $i$ 和 $i+n$ 之间的边，跑一遍 bfs 判断是否不存在 $i$ 到 $i+n$ 的增广路（即在残量网络上不连通），如果不存在，那么我们强制删除这条边（容量流量归零，即钦定其为割边），然后还原其他的边，再跑一遍 dinic 跑出新图的最小割再继续枚举即可。

附上代码：
```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 700 + 5;
const int MR = 5e5 + 10;
const ll inf = 0x3f3f3f3f3f3f3f3f;
int n,num,mx,S,T;
ll Mx=0;
int a[MAXN],b[MAXN];
PII c[MAXN];
int f[MAXN];
int ans[MAXN];
struct edge{
	int v,nxt;
	ll w;
}e[MR<<1];
int head[MAXN<<1],now[MAXN<<1],cnt=1;
void Add_edge(int u,int v,ll w){
	e[++cnt].v=v;
	e[cnt].w=w;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}
ll dis[MAXN<<1];
bool bfs(int S,int T){
	queue<int>q;
	FL(i,0,(n<<1)+1) dis[i]=inf;
	dis[S]=0,now[S]=head[S];
	q.push(S);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].v;
			if(e[i].w&&dis[v]==inf){
				dis[v]=dis[u]+1;
				now[v]=head[v];
				q.push(v);
				if(v==T) return 1;
			}
		}
	}
	return 0;
}
ll dfs(int u,int T,ll flow){
	if(u==T) return flow;
	ll res=0;
	for(int i=head[u];i&&flow;i=e[i].nxt){
		int v=e[i].v;
		now[u]=i;
		if(e[i].w&&(dis[v]==dis[u]+1)){
			ll tmp=dfs(v,T,min(flow,e[i].w));
			if(!tmp) dis[v]=inf;
			e[i].w-=tmp;
			e[i^1].w+=tmp;
			res+=tmp,flow-=tmp;
		}
	}
	return res;
}
int main(){
	int Q;
	scanf("%d",&Q);
	while(Q--){
		scanf("%d",&n);
		Mx=num=mx=0,cnt=1,S=0,T=(n<<1)+1;
		FL(i,0,(n<<1)+1) head[i]=0;
		FL(i,1,n) scanf("%d",&a[i]);
		FL(i,1,n){
			f[i]=1;
			FL(j,1,i-1)
				if(a[i]>a[j]) f[i]=max(f[i],f[j]+1);
			mx=max(mx,f[i]);
		}
		FL(i,1,n){
			scanf("%d",&b[i]);
			Add_edge(i,i+n,b[i]);
			Add_edge(i+n,i,0);
		}
		FL(i,1,n){
			if(f[i]==1) Add_edge(S,i,inf),Add_edge(i,S,0);
			if(f[i]==mx) Add_edge(i+n,T,inf),Add_edge(T,i+n,0);
			FL(j,i+1,n)
				if(a[i]<a[j]&&f[j]==f[i]+1)
					Add_edge(i+n,j,inf),Add_edge(j,i+n,0); 
		}
		FL(i,1,n) scanf("%d",&c[i].first),c[i].second=i;
		sort(c+1,c+n+1);
		while(bfs(S,T)) Mx+=dfs(S,T,inf);
		FL(i,1,n){
			int u=c[i].second,v=c[i].second+n;
			if(!bfs(u,v)){
				ans[++num]=u,e[(u<<1)].w=e[(u<<1|1)].w=0;
				for(int j=2;j<=cnt;j+=2) e[j].w+=e[j^1].w,e[j^1].w=0;
				while(bfs(S,T)) dfs(S,T,inf);
			}
		}
		sort(ans+1,ans+num+1);
		printf("%lld %d\n",Mx,num);
		FL(i,1,num) printf("%d ",ans[i]);
		puts("");
	}
}
```
