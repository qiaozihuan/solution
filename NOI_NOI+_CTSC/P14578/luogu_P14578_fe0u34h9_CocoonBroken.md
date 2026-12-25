题意：

一个 $n$ 个点、$m$ 条有向边的有向图 $G$，每条边有流量下界 $l_i$ 和流量上界 $r_i$。

判断是否存在一种方案使得每条边的流量 $w_i$ 满足流量限制 $l_i\leq w_i\leq r_i$，且每个点流量平衡，即每个点流入流量等于流出流量。

构造一组满足上述限制的流量方案或报告无解。

思路：

由于下界比较难以处理，所以考虑先处理下界，再进行调整使得每个点流量平衡。

先将每一条边都通过 $l_i$ 的流量。然后用数组 $w$ 记录 $i$ 这个点的净流量：

1. $w_i < 0$，说明流出的流量比流入的流量多，还要再流进来 $-w_i$ 才能守恒；
2. $w_i > 0$，说明流出的流量比流出的流量少，还要再流出去 $w_i$ 才能守恒；
3. $w_i = 0$，说明流出的流量与流出的流量一样。

然后我们可以新建一个无容量下界的图，每条边的容量为 $r_i-l_i$，那么最后的可行流就是新建的图的可行流加上 $l$。

我们可以建一个源点 $s$ 和汇点 $t$，若 $w_i > 0$ 则 $s$ 向 $i$ 连一条容量为 $w_i$ 的边；若 $w_i < 0$ 则 $i$ 向 $t$ 连一条容量为 $-w_i$ 的边。

注：这里连的边是模拟每个点的净流量。不能理解为 $w_i < 0$ 而需要流入更多流量而将 $s$ 与 $i$ 连边。

然后就可以跑 $s$ 到 $t$ 的最大流了，若与 $s$ 连的边都满流了，说明可行流。

输出方案时只需要将通过附加边上的流量加上下界 $l_i$ 即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=1e3+5;
const int M=1e4+5;
int n,m;
struct edges{
	int x,y;
	int wl,wr;
}edge[M];
int head[N],nxt[N*2+M*2],to[M*2+N*2],val[M*2+N*2];
int cnt=1;
void add(int x,int y,int w){
	nxt[++cnt]=head[x];
	head[x]=cnt;
	to[cnt]=y;
	val[cnt]=w;
	return;
}
int s,t;
int w[N];
int d[N],lst[N];
const int INF=0x3f3f3f3f;
bool bfs(){
	queue<int>q;q.push(s);
	for(int i=1;i<=n+2;++i)d[i]=0,lst[i]=head[i];
	d[s]=1;
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=nxt[i]){
			int y=to[i];
			if(d[y]||(!val[i]))continue;
			d[y]=d[x]+1;
			q.push(y);
		}
	}
	return d[t];
}
int dfs(int x,int flow){
	if(x==t)return flow;
	int Flow=0;
	for(int i=lst[x];i;i=nxt[i]){
		int y=to[i];
		if(d[x]>=d[y]||(!val[i]))continue;
		int v=dfs(y,min(flow-Flow,val[i]));
		if(v==0)d[y]=0;
		Flow+=v;
		val[i]-=v;val[i^1]+=v;
		if(Flow>=flow)break;
	}
	return Flow;
}
int Val[N][N];
int main(){
	IOS;
	cin>>n>>m;
	s=n+1;t=n+2;
	for(int i=1;i<=m;++i){
		cin>>edge[i].x>>edge[i].y;
		cin>>edge[i].wl>>edge[i].wr;
		w[edge[i].x]-=edge[i].wl;
		w[edge[i].y]+=edge[i].wl;
		add(edge[i].x,edge[i].y,edge[i].wr-edge[i].wl);
		add(edge[i].y,edge[i].x,0);
	}
	int sum=0;
	for(int i=1;i<=n;++i){
		if(w[i]>0){
			sum+=w[i];
			add(s,i,w[i]);
			add(i,s,0);
		}
		else if(w[i]<0){
			add(i,t,-w[i]);
			add(t,i,0);
		}
	}
	int res=0,flow=0;
	while(bfs()){
		flow=dfs(s,INF); 
		while(flow)res+=flow,flow=dfs(s,INF);
	}
	if(res==sum){
		cout<<"Yes"<<endl;
		for(int i=1;i<=m;++i)cout<<val[i*2+1]+edge[i].wl<<endl;
	}
	else{
		cout<<"No"<<endl;
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/254671693)。
