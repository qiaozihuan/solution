此文摘自我自己写的[网络流与二分图详解](https://www.luogu.com.cn/article/kw6klidj)。

前几天，Libingyue2011 看到[此题](https://www.luogu.com.cn/problem/P1004)。

woc，两条路径，TMD 还不让多取。

于是大蒟蒻 Libingyue2011 不想写 dp 了，他觉得太难。

又从一本蓝色的书上得知，此题可以用费用流，还能把加强版也顺带切了。

于是，他就切了。

所以，这其实是个网络流详解。

## 关于网络与流的一些知识 

一个网络是一张有向图，每条边都有一个权值 $c$。

在网络中，有两个特殊节点，称为源点（$S$）与汇点（$T$）。

$c(x,y)$ 为 $(x,y)$ 边的容量。

定义函数 $f(x,y)$ 为边 $(x,y)$ 的流函数。

它满足如下性质。

1. 容量限制：$f(x,y)<c(x,y)$。
2. 斜对称：$f(x,y)=-f(y,x)$。
3. 流量守恒：对于点 $x$ 不等于 $S$ 且不等于 $T$，满足 $\sum_{(u,x)}f(u,x)=\sum_{(x,v)}f(x,v)$，其中 $(u,x)$ 与 $(x,v)$ 都是图上的边。

由于有斜对称性质，其实网络中，每条边会有反向边的。

$c(x,y)-f(x,y)$ 被称为一条边的剩余容量 $\text{rest}(i,j)$。

一个网络的流量是 $\sum_{(S,v)}f(S,v)$，其中 $(S,v)$ 为图上的边。

一个网络流好比运输自来水的管道，在源点不停产生水，汇点不停的贮存水，每个节点不贮存水，只运输水。

其中，一个网络中，合法的流函数 $f$ 有很多，让那个网络的流量（上面说的）最大的流函数就是最大流。

[最大流模板题](https://www.luogu.com.cn/problem/P3376)。

## Edmonds-Karp 增广路算法 

一条从 $S$ 到 $T$ 的每条边剩余容量都大于 $0$ 的路径。

可以多流 $\min\operatorname{rest}(x,y)$ 的流量，最大流可以加等于 $\min\operatorname{rest}(x,y)$，那路径上的所有边的 $\operatorname{rest}$ 需要减等于 $\min\operatorname{rest}(x,y)$。

其中 $(x,y)$ 在那条路径上。

有时我们有些边还需要支持其它边的流入，所以不一定要减满 $\min\operatorname{rest}(x,y)$。

难道要 `dfs`，变为指数级的吗？

聪慧的人想到一个办法，就是建反向边（退流操作）。

找到一条增广路，可以将反向边的剩余流量 $\operatorname{rest}(y,x)$ 的值加 $\min\operatorname{rest}(x,y)$。

这样就可以支持反悔，找到一条含反向边的增广路（更优的），就可以将正向边的剩余流量加回来。

且依旧满足**流量守恒**。

这样就可以抵消一些错误的增广路上的边。

这样不停增广，就能找到答案。（有反悔）

怎么找到增广路呢？

BFS，DFS，其实都行。

但是我写的是 BFS，~~因为下一个算法用 BFS 简单一点~~。

只要能找到增广路，就把增广路上的路径更新，直到没有增广路。

时间复杂度 $O(nm^2)$，oi-wiki 上可证。

但是在大多数网络上，它跑不太满。

所以一般此算法能处理 $10^3-10^4$ 规模的网络。

代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,s,t;
int head[10010],to[20010],nxt[20010],val[20010],tot=1;//这边 tot=1，使得反向边能用异或访问 
void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
}
int maxflow,dis[10010],pre[10010];
bool vis[10010];
bool bfs(){
	queue<int>q;
	memset(vis,0,sizeof vis);
	vis[s]=1,dis[s]=1e18;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=nxt[i]){
			if(vis[to[i]] || !val[i]) continue;//如果访问过或流不动就 continue 
			dis[to[i]]=min(dis[u],val[i]);//找出增广路 min 值 
			pre[to[i]]=i,vis[to[i]]=1;//为了找出增广路 
			q.push(to[i]);
			if(to[i]==t) return 1;//找到增广路了就直接 return 
		}
	}
	return 0;
}
void update(){//更新路径 
	int x=t;
	while(x!=s){
		int i=pre[x];
		val[i]-=dis[t];
		val[i^1]+=dis[t];//注意反向边，用异或访问  
		x=to[i^1];//反着走
	}
	maxflow+=dis[t];//最大流更新 
}
signed main() {
	cin>>n>>m>>s>>t;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		add(u,v,w),add(v,u,0);//反向边最开始不流 
	}
	while(bfs()) update();//只要有增广路，那就修改 
	cout<<maxflow;
	return 0;
}
```
## Dinic 算法

EK 算法一次 BFS 有可能遍历整个残量网络，但是只能找出一条增广路。

于是我们怎么用一个 BFS，找到多条增广路。

可以用 BFS 将图分层，用 DFS 在分层图（只能从 $u$ 层流向 $u+1$ 层）上去寻找增广路。

详细的，就是从源点 $S$，在分层图上向下 `dfs` 到 $T$。

回溯时像 EK 一样更新增广路，注意看一下这个点如果有多条增广路，能否承受那么大的流量。

### 当前弧优化

重点来了，这就是 Dinic 比 EK 快的原因。

首先，一个点 $u$ 会被多次遍历。

每次枚举 $u$ 的边时，只要流出的流量等于流进的流量，直接 `return`。

因为再更新就不满足**流量守恒**了。

所以我们第二次遍历到 $u$ 的时候，就不用遍历那些增广完毕的边了。

这是保证复杂度的一个优化。

接着，下一个问题。

那为什么要分层呢？

首先，分层图上的层数小于等于点数 $n$。

在 oi-wiki 上有证明，用以上的东西可以证明单次增广的时间复杂度为 $O(n)$（$n$ 为点数）。

总时间复杂度 $O(n^2m)$。

但是在大多数网络上，它跑不太满。

所以一般此算法能处理 $10^4-10^5$ 规模的网络。

**注意，不加当前弧会将时间复杂度降低至 EK**。

代码。
```cpp
//Dinic 算法  
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,s,t;
int head[10010],to[20010],nxt[20010],val[20010],tot=1;
void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
}
int maxflow,dis[10010],now[10010];
bool vis[10010];
bool bfs(){
	queue<int>q;
	memset(vis,0,sizeof vis);
	vis[s]=1,dis[s]=0,now[s]=head[s];
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=nxt[i]){
			if(vis[to[i]] || !val[i]) continue;
			now[to[i]]=head[to[i]];//当前弧重置 
			dis[to[i]]=dis[u]+1,vis[to[i]]=1;
			q.push(to[i]);
			if(to[i]==t) return 1;
		}
	}
	return 0;
}
int dinic(int x,int flow){
	if(x==t) return flow;//到了汇点
	int rest=flow;//维护流出量（这是流入量）
	for(int i=now[x];i && rest;i=nxt[i]){//枚举，rest=0 时，不能再增广了
		now[x]=i;//当前弧优化 
		if(dis[to[i]]!=dis[x]+1 || !val[i]) continue;//不是分层边或者剩余容量为 0，不行
		int v=dinic(to[i],min(rest,val[i]));//增广
		if(!v) dis[to[i]]=0;//这条路不能再增广，剪枝 
		val[i]-=v,val[i^1]+=v;//更新 
		rest-=v;//更新 rest 
	}
	return flow-rest;
}
signed main() {
	cin>>n>>m>>s>>t;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		add(u,v,w),add(v,u,0);
	}
	int flow=0;
	while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;
	cout<<maxflow;
	return 0;
}
```
[习题](https://www.luogu.com.cn/problem/P1343)。
## Dinic 优化 

[【模板】最大流 加强版 / 预流推进](https://www.luogu.com.cn/problem/P4722)。

预流推进是什么，我不道。

开始玄学优化。

### 优化 1，按位分段

Dinic 算法在流量差异大的时候跑的慢。

所以，可以将流量按二进制位分段。

将所有 $2^p \le x < 2^{p+1}$ 分为一组。

从大到小枚举组，去跑 Dinic。

将每次跑组跑完的边留下来，放到下一组接着跑。

这样时间复杂度能大大降低，变为 $O(nm\log C)$。

具体我不会证。

看代码。
```cpp
//Dinic 算法  
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,s,t;
int head[10010],to[240010],nxt[240010],val[240010],tot=1;
void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
}
int maxflow,dis[10010],now[10010];
bool vis[10010];
bool bfs(){//BFS 分层 
	queue<int>q;//STL 队列 
	memset(vis,0,sizeof vis);
	vis[s]=1,dis[s]=0,now[s]=head[s];
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=nxt[i]){
			if(vis[to[i]] || !val[i]) continue;
			now[to[i]]=head[to[i]];
			dis[to[i]]=dis[u]+1,vis[to[i]]=1;
			q.push(to[i]);
			if(to[i]==t) return 1;//有增广路，直接 return
		}
	}
	return 0;
}
int dinic(int x,int flow){
	if(x==t) return flow;
	int rest=flow;
	for(int i=now[x];i && rest;i=nxt[i]){
		now[x]=i;//当前弧优化
		if(dis[to[i]]!=dis[x]+1 || !val[i]) continue;
		int v=dinic(to[i],min(rest,val[i]));
		if(!v) dis[to[i]]=0;
		val[i]-=v,val[i^1]+=v;
		rest-=v;
	}
	return flow-rest;
}
struct node{
	int u,v,w;
}e[120010];
signed main() {
	ios::sync_with_stdio(0);
	cin>>n>>m>>s>>t;
	for(int i=1;i<=m;i++) cin>>e[i].u>>e[i].v>>e[i].w;//存边
	for(int i=30;i>=0;i--){//枚举位
		int p=(1<<i);
		for(int j=1;j<=m;j++) if(e[j].w>=p && e[j].w<p*2) add(e[j].u,e[j].v,e[j].w),add(e[j].v,e[j].u,0);//枚举边并加入，注意反向边
		int flow=0;//跑 Dinic 并统计答案
		while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;//不删边，留到下一组接着跑
	} 
	cout<<maxflow;
	return 0;
}
```

有 [68 pts](https://www.luogu.com.cn/record/169178727)。

### 优化 2，反向滞留

~~这我自己取的名字~~。

你看，上一个优化都可以先跑一部分的图。

那这也可以。

发现反向边有点影响效率（人家跑过来的，你跑回去）。

于是先不算反向边跑一边 Dinic，但计算反向边的权值。

跑完后，直接加上反向边，再跑一次 Dinic。

发现效率大大提升。

代码。
```cpp
//Dinic 算法  
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,s,t;
int head[10010],to[240010],nxt[240010],val[240010],tot=1;
vector<int>e[10010];
void add(int u,int v,int w){//注意 add 函数有变化
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
	e[u].push_back(tot);//这里存的是要去跑 Dinic 的边 
	to[++tot]=u,val[tot]=0;
	nxt[tot]=head[v];
	head[v]=tot;//反向边先不参与 Dinic，但参与更新
}
int maxflow,dis[10010],now[10010];
bitset<10010>vis;
bool Flag=0;
int Q[10010],H,T;
inline bool bfs(){
	H=1,T=0;
	for(int i=1;i<=n;i++) vis[i]=0;
	vis[s]=1,dis[s]=0,now[s]=0;
	Q[++T]=s;
	while(H<=T){
		int u=Q[H++];
		for(int i=0;i<e[u].size();i++){
			if(vis[to[e[u][i]]] || !val[e[u][i]]) continue;
			now[to[e[u][i]]]=0;
			dis[to[e[u][i]]]=dis[u]+1,vis[to[e[u][i]]]=1;
			Q[++T]=to[e[u][i]];
			if(to[e[u][i]]==t) return 1;
		}
	}
	return 0; 
}
int dinic(int x,int flow){
	if(x==t) return flow;
	int rest=flow;
	for(int i=now[x];i<e[x].size() && rest;i++){
		now[x]=i;
		if(dis[to[e[x][i]]]!=dis[x]+1 || !val[e[x][i]]) continue;
		int v=dinic(to[e[x][i]],min(rest,val[e[x][i]]));
		if(!v) dis[to[e[x][i]]]=0;
		val[e[x][i]]-=v,val[e[x][i]^1]+=v;
		rest-=v;
	}
	return flow-rest;
}
struct node{
	int u,v,w;
}E[120010];
signed main() {
	ios::sync_with_stdio(0);
	cin>>n>>m>>s>>t;
	for(int i=1;i<=m;i++) cin>>E[i].u>>E[i].v>>E[i].w;
	for(int i=30;i>=0;i--){//下面与上面很不一样 
		int p=(1<<i);
		int kt=tot;
		for(int j=1;j<=m;j++)
			if(E[j].w>=p && E[j].w<p*2)
				add(E[j].u,E[j].v,E[j].w);//存边 
		int flow=0;//跑 Dinic 
		while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;
		for(int j=1;j<=m;j++){//加反向边
			if(E[j].w>=p && E[j].w<p*2){
				kt+=2;
				e[E[j].v].push_back(kt);
			}
		}
		while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;//再跑一次 
	} 
	cout<<maxflow;
	return 0;
}
```
有 [84 pts](https://www.luogu.com.cn/record/169372193)。

### 优化 3，对优化 1 的优化（压位优化）

将每次枚举一个二进制位变成三个二进制位，这样效率也许会高一些。

因为枚举次数会少，但是 Dinic 的值域增加。

所以效率因数据而定。

反正这样是过了。

代码。
```cpp
//Dinic 算法  
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,s,t;
int head[1210],to[240010],nxt[240010],val[240010],tot=1;
vector<int>e[1210];
void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
	e[u].push_back(tot);
//	cout<<to[e[u][e[u].size()-1]]<<" "<<w<<"\n";
	to[++tot]=u,val[tot]=0;
	nxt[tot]=head[v];
	head[v]=tot;
}
int maxflow,dis[1210],now[1210];
bitset<1210>vis;
bool Flag=0;
int Q[1210],H,T;
inline bool bfs(){
	H=1,T=0;
	for(int i=1;i<=n;i++) vis[i]=0;
	vis[s]=1,dis[s]=0,now[s]=0;
	Q[++T]=s;
	while(H<=T){
		int u=Q[H++];
		for(int i=0;i<e[u].size();i++){
			if(vis[to[e[u][i]]] || !val[e[u][i]]) continue;
			now[to[e[u][i]]]=0;
			dis[to[e[u][i]]]=dis[u]+1,vis[to[e[u][i]]]=1;
			Q[++T]=to[e[u][i]];
			if(to[e[u][i]]==t) return 1;
		}
	}
	return 0; 
}
int dinic(int x,int flow){
	if(x==t) return flow;
	int rest=flow;
	for(int i=now[x];i<e[x].size() && rest;i++){
		now[x]=i;
		if(dis[to[e[x][i]]]!=dis[x]+1 || !val[e[x][i]]) continue;
		int v=dinic(to[e[x][i]],min(rest,val[e[x][i]]));
		if(!v) dis[to[e[x][i]]]=0;
		val[e[x][i]]-=v,val[e[x][i]^1]+=v;
		rest-=v;
	}
	return flow-rest;
}
struct node{
	int u,v,w;
}E[120010];
signed main() {
	ios::sync_with_stdio(0);
	cin>>n>>m>>s>>t;
	for(int i=1;i<=m;i++) cin>>E[i].u>>E[i].v>>E[i].w;
	for(int i=30;i>=0;i-=3){//3位一次枚举
		int p=(1<<i);
		int kt=tot;
		for(int j=1;j<=m;j++)
			if(E[j].w>=p && E[j].w<p*8)//3位一次枚举
				add(E[j].u,E[j].v,E[j].w);
		int flow=0;
		while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;
		for(int j=1;j<=m;j++){
			if(E[j].w>=p && E[j].w<p*8){//3位一次枚举
				kt+=2;
				e[E[j].v].push_back(kt);
			}
		}
		while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;
	} 
	cout<<maxflow;
	return 0;
}
```
[AC 记录](https://www.luogu.com.cn/record/169372645)。

时间复杂度玄学。

[我的题解](https://www.luogu.com.cn/article/1jmnl3oj)。
