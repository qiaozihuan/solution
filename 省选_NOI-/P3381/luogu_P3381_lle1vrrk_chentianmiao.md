Upd on 2025.7.8：修正，感谢 [TBSF_0207](https://www.luogu.com.cn/user/655088) 指出的错误！
## 思路分析
最小费用最大流（以下简称 MCMF，Min-Cost-Max-Flow），就是在满足最大流的前提下找最小费用（注意不是在最小费用前提下找最大流）。

看到费用，我们可以把他变成权值，于是似乎问题有点像最短路，于是想到了 SPFA（至于为什么不用 dijkstra，是因为反向建边时，费用为负）。

于是我们将 EK 中的 bfs 换成 SPFA，每次找费用最小的增广路，复杂度 $\mathcal O (nmf)$，$f$ 为最大流，问题解决。

## 正确性证明
即证 EK+SPFA 算法能正确求解 MCMF 问题，需要保证最优性，于是我们必须保证最小费用增广路中始终无负环。这里用反证法证明。

显然一般最开始不会有负环，否则存在零流量但负费用情况，往往不符合实际问题的设定。

假设从无负环的残量网络中，找最小费用增广路推流，新的残量网络突然出现负环。

如下图，设 $dst[p]<dst[q]$，则 $S$ 到 $T$ 的最小费用经过 $p$。

![](https://cdn.luogu.com.cn/upload/image_hosting/udy2kmx3.png)

而由 $p'$ 和 $q$ 构成负环可知 $dst[p']+dst[q]<0$，于是 $dst[q]-dst[p]<0$，进而 $dst[q]<dst[p]$，与 $dst[p]<dst[q]$ 矛盾。

![](https://cdn.luogu.com.cn/upload/image_hosting/z4syp0xj.png)

汇总就是：
起始网络无负环的情况下，EK 算法每轮增广路推流后都没有负环，满足最优性条件，每轮得到的费用都是当前流量的最小费用，最终得到最大流时费用也是最小的。

## 参考代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int INF=1e9,V=5009,E=50009*2;
int pre[V],flow[V],dst[V];
bool in[V];
struct Edge{
	int to,nxt,cap,cpu;
}e[E];
int hd[V],nE=1;
int nV,S,T,n,m;
void add(int u,int v,int cap,int cpu){
	e[++nE]=(Edge){v,hd[u],cap,cpu};
	hd[u]=nE;
}
bool SPFA(){
	fill(dst+1,dst+nV+1,INF);
	fill(in+1,in+nV+1,0);
	fill(pre+1,pre+nV+1,0);
	queue<int>q;
	dst[S]=0;
	flow[S]=INF;
	in[S]=1;
	pre[S]=-1;
	q.push(S);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		in[u]=0;
		for(int i=hd[u];i;i=e[i].nxt){
			int cap=e[i].cap;
			if(!cap){
				continue;
			}
			int v=e[i].to;
			if(dst[v]<=dst[u]+e[i].cpu){
				continue;
			}
			dst[v]=dst[u]+e[i].cpu;
			flow[v]=min(flow[u],cap);
			pre[v]=i;
			if(!in[v]){
				in[v]=1;
				q.push(v);
			}
		}
	}
	return pre[T];
}
void EK(){
	int mxFlw=0,mnCst=0;
	while(SPFA()){
		mxFlw+=flow[T];
		mnCst+=flow[T]*dst[T];
		for(int u=T;u!=S;u=e[pre[u]^1].to){
			e[pre[u]].cap-=flow[T];
			e[pre[u]^1].cap+=flow[T];
		}
	}
	cout<<mxFlw<<" "<<mnCst;
}
int main(){
	cin>>n>>m>>S>>T;
	for(int i=1;i<=m;i++){
		int u,v,cap,cpu;
		cin>>u>>v>>cap>>cpu;
		add(u,v,cap,cpu);
		add(v,u,0,-cpu);
	}
	nV=n;
	EK();
	return 0;
}
```
