没有废话。
## Description
[题目传送门](https://www.luogu.com.cn/problem/P1264)
## Solution
我们枚举每一个队伍是否可以成为冠军，那么易求得第 $i$ 支队伍的最大胜场为
$$
limit = w_i + \sum_{j = 1}^{n}g_{i,j}
$$
如果第 $i$ 支队伍要成为冠军，设其他队伍的总胜场为 $p$，则
$$
p \le limit - w
$$
于是，以该模型建图，源点 $S$ 连接比赛 $g_{i,j}$，比赛 $g_{i,j}$ 连接 $i,j$，$i,j$ 连接汇点 $T$，
跑最大流。如果最大流等于剩余比赛总数，则说明比赛胜场可以分配到每个队伍并使其大小不超过 $limit - w$。
### 丑陋的代码
```cpp line-numbers
#include<iostream>
#include<sstream>
#include<string>
#include<queue>
#include<map>
#include<unordered_map>
#include<set>
#include<vector>
#include<stack>
#include <utility>
#include<list>
#include<bitset>
#include<algorithm>
#include<cstdio>
#include<cmath>
#include<cstdlib>
#include<cstring>
#include<iomanip>
#include<time.h>
#include<random>
using namespace std;
#include<ext/pb_ds/priority_queue.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
using namespace __gnu_pbds;
#include<ext/rope>
using namespace __gnu_cxx;

#define int long long
#define PI acos(-1.0)
#define eps 1e-9
#define lowbit(a) ((a)&-(a))

const int mod = 1e9+7;
int qpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1)ans=(ans*a)%mod;
		a=(a*a)%mod;
		b>>=1;
	}
	return ans;
}
const int INF = 0x3f3f3f3f;
const int N = 1e6+10;
struct edge{
	int to,next,w;
}e[N];
int head[N],cnt;
int n,w[30],g[30][30];
int S,T,id[30][30],vis[N],dis[N],now;
void add(int u,int v,int w){
	e[++cnt]={v,head[u],w}; head[u]=cnt;
}
bool bfs(){
	memset(vis,0,sizeof vis);  memset(dis,0,sizeof dis);
	queue<int>q;
	q.push(S);
	vis[S]=1,dis[S]=0;
	while(!q.empty()){
		int u=q.front(); q.pop();
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to;
			if(e[i].w&&!vis[v]){
				dis[v]=dis[u]+1;
				vis[v]=1;
				q.push(v);
			}
		}
	}
	return vis[T];
}
int dfs(int u,int delta){
	if(u==T)return delta;
	int res=0;
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].to;
		if(dis[v]==dis[u]+1){
			int flow=dfs(v,min(e[i].w,delta));
			e[i].w-=flow,e[i^1].w+=flow;
			delta-=flow,res+=flow;
		}
	}
	return res;
} 
void check(int x){
	cnt=1;
	memset(head,0,sizeof head);
	int limit=w[x],aim=0;
	for(int i=1;i<=n;i++)limit+=g[x][i];
	for(int i=1;i<=n;i++){
		if(i==x)continue;
		if(w[i]>limit)return;
		add(i,T,limit-w[i]),add(T,i,0);//队伍到汇点
		for(int j=1;j<i;j++){
			if(j==x||!g[i][j])continue;
			aim+=g[i][j];//目标是剩余比赛总场次
			add(S,id[i][j],g[i][j]),add(id[i][j],S,0);//源点到比赛
			add(id[i][j],i,g[i][j]),add(i,id[i][j],0);//比赛到队伍i
			add(id[i][j],j,g[i][j]),add(j,id[i][j],0); //比赛到队伍j
		}
	}
	int sum=0;
	while(bfs()){
		sum+=dfs(S,INF);
	}
	if(sum==aim)cout<<x<<" ";//最大流达到总场次
	return;
}
#define endl '\n'
signed main(){
	std::ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n; S=n+1,T=n+2,now=n+2;
	for(int i=1,x;i<=n;i++)cin>>w[i]>>x;
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)cin>>g[i][j];
	for(int i=1;i<=n;i++)for(int j=1;j<i;j++)id[i][j]=++now;//比赛点
	for(int i=1;i<=n;i++)check(i);
}
```
