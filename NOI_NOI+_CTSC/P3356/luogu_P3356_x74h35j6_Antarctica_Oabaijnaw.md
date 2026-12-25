还能交题解，好耶！

其实这道题很水。

**注：下文中 $x$ 点的描述均指状态为 $x$ 的点。**

首先，我们令火星车的数量为流量，火星车取到的石块数为费用。

每个点拆成两个：入点和出点。$0$ 点拆开的点之间连容量为 $n$，费用为 $0$ 的边；$2$ 点拆开的点之间连一条容量为 $1$，费用为 $1$ 的边，再连一条容量为 $n-1$，费用为 $0$ 的边；$1$ 点不管。

相邻的点之间，出点向入点连一条容量为 $n$，费用为 $0$ 的边。但同样的，$1$ 点不管，也就是相邻的点之间有 $1$ 点都不连。

然后跑一边最大费用最大流，求出的最大费用就是最多能取到的石块。正确性显然，对于每一个 $2$ 点，为了取到最大费用，一定是先流费用为 $1$ 的边；每条边流量最多为 $n$，因为只有 $n$ 辆火星车。

这是个很板的套路，类似的题目有 [P2045 方格取数加强版](https://www.luogu.com.cn/problem/P2045)，笔者当时做这题还是很轻松的。

关键在输出方案。其实也不难想：因为 $n,p,q$ 都很小，只有 $35$。可以对于每一辆火星车，分别在求最大费用后的图上跑，每次经过一条边将反向边流量减 $1$，正向边流量加 $1$，一边跑一边输出方案就可以了。

然后发现 TLE 16 pts。造了几组数据，发现会出现跑到半路没路了的情况，然后 while 循环就会直接卡死。很简单，只需要 break 就可以了，因为如果没路了说明石块已经取完了，就可以不用走了。

讲得不是很清楚，大概看看代码吧，主要是实现时我加了一些比较方便于写代码，与文字有些出入的地方，如果有理解不到的地方敬请谅解，可以私信我细说。

```cpp
#include<bits/stdc++.h>
#define int  long long
using namespace std;
int n,p,q,s,t,num,cnt;
int in[105][105],out[105][105];
int c[100][100];
int head[100005],prenode[100005],preedge[100005];
struct node{
	int v,val,cost,nxt;
}e[1000005];
int maxflow,mincost;
int dis[100005],h[100005];
bool vis[100005];
void addedge(int u,int v,int val,int cost){
	e[++cnt].v=v;
	e[cnt].val=val;
	e[cnt].cost=cost;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}
void bellman_ford(){
	for(int i=1;i<=num;i++)h[i]=-1e18,vis[i]=false;
	queue<int>q;
	h[s]=0;
	vis[s]=true;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		vis[u]=false;
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].v;
			if(e[i].val&&h[v]<h[u]+e[i].cost){
				h[v]=h[u]+e[i].cost;
				if(!vis[v]){
					vis[v]=true;
					q.push(v);
				}
			}
		}
	}
}
bool dijkstra(){
	for(int i=1;i<=num;i++)dis[i]=-1e18,vis[i]=false,prenode[i]=preedge[i]=-1;
	priority_queue<pair<int,int>>q;
	dis[s]=0;
	q.push({0,s});
	while(!q.empty()){
		int u=q.top().second;
		q.pop();
		if(vis[u])continue;
		vis[u]=true;
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].v;
			if(e[i].val&&dis[v]<dis[u]+e[i].cost+h[u]-h[v]){
				dis[v]=dis[u]+e[i].cost+h[u]-h[v];
				prenode[v]=u;
				preedge[v]=i;
				q.push({dis[v],v});
			}
		}
	}
	return dis[t]!=-1e18;
}
void solve(){
	bellman_ford();
	while(dijkstra()){
		int flow=1e18;
		for(int i=1;i<=num;i++){
			if(dis[i]!=-1e18)h[i]+=dis[i];
		}
		for(int i=t;i!=s;i=prenode[i])flow=min(flow,e[preedge[i]].val);
		for(int i=t;i!=s;i=prenode[i]){
			e[preedge[i]].val-=flow;
			e[preedge[i]^1].val+=flow;
		}
		maxflow+=flow;
		mincost+=h[t]*flow;
	}
}
int dx[2]={0,1},dy[2]={1,0};
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>q>>p;
	s=p*q*2+1,t=p*q*2+2,num=p*q*2+2,cnt=1;
	for(int i=1;i<=p;i++){
		for(int j=1;j<=q;j++){
			cin>>c[i][j];
			in[i][j]=(i-1)*q+j;
			out[i][j]=(i-1)*q+j+p*q;
			if(c[i][j]==0){
				addedge(in[i][j],out[i][j],n,0);
				addedge(out[i][j],in[i][j],0,0);
			}else if(c[i][j]==2){
				addedge(in[i][j],out[i][j],1,1);
				addedge(out[i][j],in[i][j],0,-1);
				addedge(in[i][j],out[i][j],n-1,0);
				addedge(out[i][j],in[i][j],0,0);
			}
		}
	}
	for(int i=1;i<=p;i++){
		for(int j=1;j<=q;j++){
			if(c[i][j]==1)continue;
			for(int k=0;k<2;k++){
				int ni=i+dx[k],nj=j+dy[k];
				if(c[ni][nj]==1)continue;
				if(ni<=p&&nj<=q){
					addedge(out[i][j],in[ni][nj],n,0);
					addedge(in[ni][nj],out[i][j],0,0);
				}
			}
		}
	}
	addedge(s,in[1][1],n,0);
	addedge(in[1][1],s,0,0);
	addedge(out[p][q],t,n,0);
	addedge(t,out[p][q],0,0);
	solve();
	for(int o=1;o<=n;o++){
		int id=1;
		while(id!=p*q){
			bool flag=true;
			for(int i=head[id+p*q];i;i=e[i].nxt){
				if(e[i].v==id)continue;
				if(e[i^1].val){
					e[i].val++;
					e[i^1].val--;
					if(e[i].v==id+1)cout<<o<<" 1\n";
					else cout<<o<<" 0\n";
					id=e[i].v;
					flag=false;
					break;
				}
			}
			if(flag)break;
		}
	}
}
```

~完结撒花（伪）~

推荐一些我最近在做的网络流题——

一眼题，建模难度约等于橙，爽爽涨估值用的：

- [分配问题](https://www.luogu.com.cn/problem/P4014)
- [运输问题](https://www.luogu.com.cn/problem/P4015)
- [订货](https://www.luogu.com.cn/problem/P2517)
- [晨跑](https://www.luogu.com.cn/problem/P2153)

建模有些难度，不过想一想还是可以做：

- [方格取数加强版](https://www.luogu.com.cn/problem/P2045)
- [负载平衡问题](https://www.luogu.com.cn/problem/P4016)
- [本题](https://www.luogu.com.cn/problem/P3356)

神仙题，本人不看题解根本不会：

- [Machine Programming](https://codeforces.com/problemset/problem/164/C)
- [最长k可重区间集问题](https://www.luogu.com.cn/problem/P3358)（上面两道区别不大）
- [餐巾计划问题](https://www.luogu.com.cn/problem/P1251)
- [星际竞速](https://www.luogu.com.cn/problem/P2469)（上面两道建图思路大致相同，虽然我会了餐巾计划之后还是不会星际竞速）
- [修车](https://www.luogu.com.cn/problem/P2053)（~我修车还是车修我？~）

**完结撒花！！**
