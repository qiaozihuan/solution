[题目传送门](https://www.luogu.com.cn/problem/P2499)
## 思路
将棋盘抽象成图，再用最小费用流求解。

把每个无障碍格子看作一个节点。对每个节点，按八种走法向可达的无障碍格子连无向边，边权为 $1$（一步）。

然后起点 $s$ 向初始位置连边，目标位置向汇点 $t$ 连边。

跑最小费用最大流即可。

### 关于“不能同时在同一格”
代码中没有给格子加容量限制，这是合理的。
题目禁止的是“多颗棋子同时在同一格”，但不同棋子先后经过同一格是允许的。我们可以在方案中调整移动顺序，让先到的棋子离开后，后一个棋子再进入。这样不会增加步数，因此建模时不需要限制格点容量。

### 代码
```cpp
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
using pii=pair<int,int>;
using ll=long long;
using ld=long double;
using i128=__int128;
#define fi first
#define se second
const int N=2e4+5,M=4e6+5,INF=1e9+214;
int head[N],to[M],nxt[M],val[M],cost[M],cnt=1;
int cur[N],high[N],dis[N],ans_cost,ans_flow;
bool vis[N];
int s,t,u,v,w,c,n,m,k,a,b;
int nx,ny;
char mp[105][105];
void add(int u,int v,int w,int c){
	to[++cnt]=v;
	nxt[cnt]=head[u];
	head[u]=cnt;
	val[cnt]=w;
	cost[cnt]=c;

	to[++cnt]=u;
	nxt[cnt]=head[v];
	head[v]=cnt;
	val[cnt]=0;
	cost[cnt]=-c;
}
int dfs(int u,int mf){
	if(u==t)return mf;
	int sum=0;
	vis[u]=1;
	for(int &i=cur[u];i;i=nxt[i]){
		v=to[i];
		if(val[i] && !vis[v] && high[v]==high[u]+cost[i]){
			int ff=dfs(v,min(mf,val[i]));
			if(ff){
				val[i]-=ff;
				val[i^1]+=ff;
				sum+=ff;
				ans_cost+=ff*cost[i];
				mf-=ff;
				if(!mf)break;
			}
		}
	}
	vis[u]=0;
	return sum;
}
bool dij(){
	std::priority_queue<pii>pq;
	for(int i=0;i<=t;i++){
		dis[i]=INF;
		vis[i]=0;
	}
	pq.push({0,s});
	dis[s]=0;
	while(!pq.empty()){
		u=pq.top().se;
		v=pq.top().fi;
		pq.pop();
		if(vis[u] || -v!=dis[u])continue;
		vis[u]=1;
		for(int i=head[u];i;i=nxt[i]){
			v=to[i];
			if(val[i] && dis[v]>dis[u]+cost[i]+high[u]-high[v]){
				dis[v]=dis[u]+cost[i]+high[u]-high[v];
				pq.push({-dis[v],v});
			}
		}
	}
	if(dis[t]==INF)return 0;
	for(int i=0;i<=t;i++){
		if(dis[i]<INF) high[i]+=dis[i];
	}
	return 1;
}
void min_cost_max_flow(){
	queue<int>q;
	memset(high,0x3f,sizeof(high));
	q.push(s);
	vis[s]=1;
	high[s]=0;
	while(!q.empty()){
		u=q.front();
		q.pop();
		vis[u]=0;
		for(int i=head[u];i;i=nxt[i]){
			v=to[i];
			if(val[i] && high[v]>high[u]+cost[i]){
				high[v]=high[u]+cost[i];
				if(!vis[v]){
					vis[v]=1;
					q.push(v);
				}
			}
		}
	}
	while(dij()){
		for(int i=0;i<=t;i++){
			cur[i]=head[i];
			vis[i]=0;
		}
		int ff=dfs(s,INF);
		if(!ff)break;
		ans_flow+=ff;
	}
}
int arr(int i,int j){
	return (i-1)*m+j;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>k>>a>>b;
	s=0;
	t=n*m+1;
	int dx[8]={a,a,-a,-a,b,b,-b,-b};
	int dy[8]={b,-b,b,-b,a,-a,a,-a};
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>mp[i][j];
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(mp[i][j]=='*')continue;
			u=arr(i,j);
			for(int k=0;k<8;k++){
				nx=i+dx[k];
				ny=j+dy[k];
				if(mp[nx][ny]=='*')continue;
				if(nx<1 || ny<1 || nx>n ||ny>m)continue;
				add(u,arr(nx,ny),INF,1);
			}
		}
	}
	for(int i=1;i<=k;i++){
		cin>>nx>>ny;
		v=arr(nx,ny);
		add(s,v,1,0);
	}
	for(int i=1;i<=k;i++){
		cin>>nx>>ny;
		v=arr(nx,ny);
		add(v,t,1,0);
	}
	min_cost_max_flow();
	cout<<ans_cost;
	return 0;
}
```
