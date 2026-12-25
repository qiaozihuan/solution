## 题意

给定一个图，每条边有容量，每天能通过的人数限量，一个人一天最多走一条边，问给定的 $t$ 个人要多久才能从起点走到终点。

## 思路

刚看完还以为是普通的最大流，原本想跑一遍再用人数除以流量，结果发现一个人一天只能走一条边。便改成费用流，又发现也不是费用流，毕竟后面的人不一定要等到前面的人到终点再开始走。

考虑建立分层图，按天数分层，上一层的节点向下一层的节点连边，然后跑最大流就行了，不过题目要求的是天数的最小值，所以并不能直接跑。

注意到所有人都到达终点的时间一定不超过 $n+t$ 天，也就是不超过 $100$ 天，因此我们按天数从小到大，依次加入点和边，每次更新残余网络，继续跑最大流，等到流量超过 $t$ 时就停止，此时枚举到的天就是最小值。

具体实现：

构建分层图，第 $d$ 天的节点 $i$ 编号为 $i+dn+1$。**（主要是为了方便，这样就能腾出一个位置当汇点）**

每天增加三种边：

- 连接同一节点相邻时间的边，代表当天在原地停留，容量为无限。
- 连接不同节点相邻时间的边，代表当天坐了一次飞机，容量为原始图上的容量。
- 连接不同时间的终点与汇点的边，代表已经到达终点了，容量为无限。

每天扩展网络后，在残余网络上继续增广，直到流量超过 $t$。

## 代码

代码很简洁。

```cpp
#include<bits/stdc++.h>
#define INF 1e9+5
using namespace std;
const int N=7e4+5;
const int M=1e6+5;
int n,m,day,per,dep[N],s,t,x[N],y[N],z[N];//储存原始图的信息
struct stu{
	int v,next,w;
}side[M];
int ide=1,head[N],now[N];
void insert(int x,int y,int w){
	ide++;
	side[ide].v=y;
	side[ide].next=head[x];
	side[ide].w=w;
	head[x]=ide;
	ide++;
	side[ide].v=x;
	side[ide].next=head[y];
	side[ide].w=0;
	head[y]=ide;
}
bool bfs(){
	queue<int>p;
	for(int i=1;i<=n*(day+2);i++)//这里不能写成n
		dep[i]=INF;
	dep[s]=1;
	now[s]=head[s];
	p.push(s);
	while(p.size()){
		int u=p.front();
		p.pop();
		for(int i=head[u];i;i=side[i].next){
			int v=side[i].v;
			if(dep[v]==INF&&side[i].w>0){
				dep[v]=dep[u]+1;
				now[v]=head[v];
				p.push(v);
				if(v==t)return true;
			}
		}
	}
	return false;
}
int dfs(int u,int sum){
	if(u==t)return sum;
	int flow=0;
	for(int i=now[u];i;i=side[i].next){
		now[u]=i;
		int v=side[i].v;
		if(side[i].w>0&&dep[v]==dep[u]+1){
			int k=dfs(v,min(sum,side[i].w));
			side[i].w-=k;
			side[i^1].w+=k;
			sum-=k;
			flow+=k;
		}
	}
	return flow;
} 
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>per;
	for(int i=1;i<=m;i++)
		cin>>x[i]>>y[i]>>z[i]; 
	day=0;
	s=2,t=1;//源点和汇点 
	while(1){
		day++;//枚举天数 
		for(int i=1;i<=n;i++)
			insert(i+(day-1)*n+1,i+day*n+1,INF); 
		for(int i=1;i<=m;i++)
			insert(x[i]+(day-1)*n+1,y[i]+day*n+1,z[i]);
		insert(n+day*n+1,t,INF);//向汇点连边 
		//加入新的边 
		while(bfs())per-=dfs(s,INF);//跑最大流 
		if(per<=0)break;//人数够了就直接退出 
	}
	cout<<day<<"\n";
	return 0;
}
```
