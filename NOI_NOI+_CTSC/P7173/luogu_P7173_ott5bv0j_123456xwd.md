## 前置知识： 

### 无源汇上下界可行流：

无源汇上下界可行流就是一张没有源点和汇点的图，问你是否有可行的每条边分配的流量。

我们考虑，对于一条边，他的下界为 $l(u,v)$，我们不妨直接先假定他的流量就为 $l(u,v)$，则它变为一个上界为 $r(u,v)-l(u,v)$ 的管道，而流出 $u$ 的流量 $out_u$ 和流入 $v$ 的流量 $in_v$ 都增加 $l(u,v)$，然后我们考虑在新图上调整。

考虑一下，若是一个可行流，则对于每个点 $u$，设其在满足下界后额外流入的流量之和为 $x$，额外流出的流量之和为 $y$，则很明显，有：$in_u+x=out_u+y$，则$in_u-out_u=y-x$。

分讨一下：

1. 若 $in_u-out_u>0$，**则表示满足下界后，额外流出的流量比因该额外流入的流量多一些**，但是我们在新图上调整的话，也要想办法满足流量守恒，不如建立一个虚拟源点 $s$，将其连向 $u$，容量为 $in_u-out_u$，表示有一股的流量是**肯定**要从 $u$ 流出的。

2. 若 $in_u-out_u=0$，不管他。

3. 若 $in_u-out_u<0$，**则表示满足下界后，额外流入的流量比额外流出的流量多一些**，同理，建立一个虚拟汇点 $t$，$u$ 连向其，容量为 $out_u-in_u$，表示有一股的流量是**肯定**要流入 $u$ 的。

其实可以理解为在满足了下界后，他产生的一些流量不守恒的地方需要调整，而虚拟源汇就帮助我们进行调整。

由于我们新连接的这些边的流量只有在满流的时候，才使得其合法，所以跑一个最大流（相当于帮我们找到一个合法的方案，分配那些坑定要流入流出的流量），判断其是否等于我们所有和 $s$ 相连的边的容量之和，然后每条边的实际容量加上其跑最大流时的流量。

### 有源汇上下界可行流：

他同无汇源上下界可行流的最大区别就在于 $s,t$ 不满足流量守恒，但是从 $s$ 出发的流量肯定是等于流入 $t$ 的流量。

那么我们直接在前新建一条从 $t$ 到 $s$ ，流量为正无穷的边，原图就转化为了无源汇上下界可行流。

这个可行流的流量就相当于这条边的反边的流量。（其实就是有多少流量从 $t$ 又回到了 $s$）。

### 有源汇上下界最大流：

我们求出可行流后，把新增的这条边删掉，然后在残量网络上跑从 $s$ 到 $t$ 的最大流，和之前的可行流加起来即可。

证明：

设 $in_u,out_u$ 是每条边都流其下界的情况下，点 $u$ 流入流出的流量，**$x,y$ 表示我们找到的可行流中 $s$ 额外流出的和 $t$ 额外流入**的流量，满足：$out_s+x=in_t+y$。

而我们求的最大流，肯定满足这样的形式：$in_s+x+z=out_t+y+z$。

想要最大化 $z$，很明显在残量网络上跑最大流时，求得 $z$ 的最大值。

### 有源汇上下界最小费用流：

其实求解十分的简单，就是在求解有汇源上下界可行流的基础上将最大流算法改为求最小费用的算法即可，注意，还要加上每条边初始的保底流量产生的费用。

## 关于本题：
 难点在于对负权边的处理。

设有一条边 $(u,v,f,w)(w<0)$，（$f,w$ 分别表示流量和花费），我们先假设其为满流，其实就相当于在有汇源上下界最小费用流中有一条上下流都为 $f$ 的边。

但是在实际操作中我们其实是没有加的（因为根据有汇源上下界最大流的模型，这条边的流量为 $0$，加上去无意义），只是在最小费用的统计中算上。

但是，我们这条边又不一定全部用完，由于网络流的退回操作，我们可以建立一条 $(v,u,-w)$ 的边，上下界为 $0$ 和 $f$，执行退回操作。

对于正权边，类似，建立一条 $(u,v,w)$，上下界为 $0$ 和 $f$ 的边。

然后直接跑有汇源上下界最小费用流即可。

答案费用不要忘记了强制满流的费用。

注意，在第一次 SSP-EK 后的实际增加的流量并不是在算法内统计的，而是从 $T$ 到 $S$ 的流量。（这里的是题目给定的 $T,S$），但费用可以是因为虚拟汇源同图上点的连边费用都为  $0$。

代码：
```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int rd(){
	int x=0,f=1; char ch=getchar();
	for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
	return x*f;
}
const int N=250,M=10005,INF=0x3f3f3f3f3f3f3f3f;

int n,m,s,t,s1,t1;
struct node{
	int to,nt,flow,cost;
}a[(N+N+M)<<1];
int head[N],at=1;
void add(int u,int v,int flow,int cost){
	a[++at].nt=head[u],head[u]=at,a[at].to=v,a[at].flow=flow,a[at].cost=cost;
}
void Add(int u,int v,int flow,int cost){
	add(u,v,flow,cost);
	add(v,u,0,-cost);
}
bool vis[N];
int dis[N],incf[N],pre[N];
int in[N],out[N];
int ans,flow;
bool spfa(){
	memset(dis,0x3f,sizeof(dis));memset(vis,0,sizeof(vis));
	dis[s]=0,vis[s]=1,incf[s]=INF;
	queue<int> q;q.push(s);
	int u,v,w,flow;
	while(!q.empty()){
		u=q.front();q.pop();vis[u]=0;
		for(int i=head[u];i;i=a[i].nt){
			v=a[i].to,flow=a[i].flow,w=a[i].cost;
			if(flow&&dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				incf[v]=min(incf[u],flow);
				pre[v]=i;
				if(!vis[v]) q.push(v),vis[v]=1;
			}
		}
	}
	return (dis[t]==INF)?0:1;
}
void EK(){
	while(spfa()){
		flow+=incf[t],ans+=incf[t]*dis[t];
		int u=t,i;
		while(u!=s){
			i=pre[u];
			a[i].flow-=incf[t],a[i^1].flow+=incf[t];
			u=a[i^1].to;
		}
	}
}
signed main(){
	n=rd(),m=rd(),s1=rd(),t1=rd();
	s=n+1,t=n+2;
	int u,v,f,w;
	for(int i=1;i<=m;i++){
		u=rd(),v=rd(),f=rd(),w=rd();
		if(!f) continue;
		if(w>=0) Add(u,v,f,w);
		else{
			Add(v,u,f,-w);
			ans+=w*f;
			out[u]+=f,in[v]+=f;
		}
	}
	for(int i=1;i<=n;i++){
		if(in[i]>out[i]) Add(s,i,in[i]-out[i],0); 
		if(in[i]<out[i]) Add(i,t,out[i]-in[i],0);
	}
	Add(t1,s1,INF,0);
	EK();
	flow=a[at].flow;
	head[s1]=a[head[s1]].nt,head[t1]=a[head[t1]].nt;
	s=s1,t=t1;
	EK();
	printf("%lld %lld\n",flow,ans);
	return 0;
}
```
