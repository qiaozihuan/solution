[题目链接](https://www.luogu.com.cn/problem/P3324)  
## 题意：  
$N$ 个机器人，每个生命值为$a_i$，$M$ 个激光武器，每个每秒造成 $b_i$ 点伤害，**激光武器的攻击是连续的**，并且每个武器只能攻击特定的机器人，以一个 $N*M$ 的矩阵给出了这种对应关系。  
输出结果与标准答案的绝对误差不超过 $10^{-3}$ 即视为正确。
## 分析：
首先，什么叫攻击是连续的呢？  
可以想象，激光武器在攻击时是持续造成伤害的，并非每秒造成一次对应数值的伤害，这就使得激光武器攻击每个机器人的时间并不一定是一个整数，这也是为什么题目说输出可以有不超过 $10^{-3}$ 的误差。  
因为时间不是整数，所以普通的 dp 并不好写，此时注意到，当时间足够大时，一定可以摧毁所有机器人，这让我们想到使用二分答案来求最小的时间。  
最后，如何判断当前的时间是否可行呢？  
我们发现，当时间 $t$ 固定时，每个激光武器所能造成的最大伤害就固定了，所以我们只需要判断这些伤害能否分配到所有机器人上，使得每个机器人都被摧毁。  
不难看出这是一个最大流模型，我们由源点向每个激光武器连容量为 $t \times a_i$ 的边，每个机器人向汇点连容量为 $b_i$ 的边，每个激光武器向可以攻击的机器人连容量为 $+ \infty$ 的边，最后跑一遍最大流，如果最大流小于机器人生命值总和，则无法摧毁所有机器人，反之可以。  
还有一些细节，题目要求精度为 $10^{-3}$，但二分时最好在整数域二分，所以我们提前把所有机器人的生命值乘 $10000$，最后输出时再除掉。  
## 代码：  
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf=1e16+5;
const int N=1e5+5;
int n,m,S,T;
int a[105],b[105],f[105][105],sum=0;
int to[N],nxt[N],val[N],cnt=1;
int head[N],cur[N],dis[N];
queue<int> q;
void add(int u,int v,int w){//前向星 
	to[++cnt]=v,nxt[cnt]=head[u],head[u]=cnt,val[cnt]=w;
	to[++cnt]=u,nxt[cnt]=head[v],head[v]=cnt,val[cnt]=0;
}
void build(int t){
	cnt=1;//每次重新判断时要清空数组重新连边 
	memset(to,0,sizeof(to));
	memset(nxt,0,sizeof(nxt));
	memset(val,0,sizeof(val));
	memset(head,0,sizeof(head));
	for(int i=1;i<=n;i++) add(i+m,T,a[i]);
	for(int i=1;i<=m;i++) add(S,i,b[i]*t);
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++){
			if(f[i][j]) add(i,j+m,inf);
		}
	} 		
}
int dfs(int u,int rest){//dinic模版 
	if(u==T) return rest;
	int flow=0;
	for(int i=cur[u];i&&rest;i=nxt[i]){
		cur[u]=i;//当前弧优化 
		int v=to[i];
		if(dis[v]==dis[u]+1&&val[i]){
			int k=dfs(v,min(rest,val[i]));
			rest-=k;
			flow+=k;
			val[i]-=k;
			val[i^1]+=k;
		}
	}
	if(!flow) dis[u]=-1;
	return flow;
}
int bfs(){
	int flow=0;
	while(1){
		memcpy(cur,head,sizeof(head));
		memset(dis,-1,sizeof(dis));
		dis[S]=0;
		q.push(S);
		while(!q.empty()){
			int u=q.front();
			q.pop();
			for(int i=head[u];i;i=nxt[i]){
				int v=to[i];
				if(!val[i]) continue;
				if(dis[v]==-1){
					dis[v]=dis[u]+1;
					q.push(v);
				}
			}
		}
		if(dis[T]==-1) return flow;
		else flow+=dfs(S,inf);
	}
}
signed main()
{
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) {//a为生命值 
		cin>>a[i];
		a[i]*=10000;
		sum+=a[i];
	}
	for(int i=1;i<=m;i++) {//b为攻击力 
		cin>>b[i];
	}
	for(int i=1;i<=m;i++){//f为攻击目标 
		for(int j=1;j<=n;j++){
			cin>>f[i][j];
		}
	}
	int l=0,r=1e9;
	S=0,T=n+m+1;
	while(l<r){//二分答案 
		int mid=(l+r)>>1;
		build(mid);
		int maxflow=bfs();//计算最大流判断是否可行 
		if(maxflow>=sum) r=mid;
		else l=mid+1;
	}
	printf("%.5f",1.0*l/10000);//最后时间除以10000，以double类型输出 
	
	return 0;
}

```
一定要分清 $n$ 和 $m$ 以及 $i$ 和 $j$ 谁是机器人，谁是激光武器，不要搞混。
