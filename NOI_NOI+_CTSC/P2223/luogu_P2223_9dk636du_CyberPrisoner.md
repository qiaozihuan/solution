这个数据范围一眼就是网络流，而且大概率是费用流，那么我们考虑如何建图。能用费用流的题大多数都是有一个固定的总数，这样可以在保证最大流固定的情况下求出最小的费用。对于本体来说每天需要的毛巾是固定的，那么每天毛巾数的总和就是我们要求的最大流，这个必定要连到源点或汇点，然后我们进行连边，然后不同天之间也要连边，两个点间隔刚超过毛巾清洗的时间可以建一个边，每两天直接因为脏毛巾可以继承需要连边，此时边数不能保证原有的最大流，所以我们考虑拆点，把一天拆成两个点，在不同层间转移，连接原汇的边流量设成当天的需求量，向源点额外连一条流量无线费用为新毛巾价格的边。

最后随便写个 dinic 即可

```
#include<bits/stdc++.h>
//#define int long long
using namespace std;
const int N=1010,inf=1e9+10;
int n,numedge=1,head[N*4],ans; 
int a,b,f,fa,fb,c[N*4],dis[N*4],s,t;
bool vis[N*4];
struct edge{
	int next,to;
	int cap,val;
}e[N*12];
void add(int from,int to,int cap,int val){
	e[++numedge].to=to;
	e[numedge].next=head[from];
	e[numedge].cap=cap;
	e[numedge].val=val;
	head[from]=numedge;
}
void addedge(int from,int to,int cap,int val){
	add(from,to,cap,val);
	add(to,from,0,-val);
}
bool SPFA(){
	for(int i=1;i<N*3;i++){
		dis[i]=inf;vis[i]=0;
	}
	queue<int> que;
	que.push(s);vis[s]=1;
	dis[s]=0;
	while(!que.empty()){
		int x=que.front();
		vis[x]=0;
		que.pop();
		for(int i=head[x];i;i=e[i].next){
			int y=e[i].to,z=e[i].val;
			if(!e[i].cap)continue;
			if(dis[y]>dis[x]+z){
				dis[y]=dis[x]+z;
				if(!vis[y]){
					vis[y]=1;
					que.push(y);
				}
			}
		}
	} 
	return (dis[t]!=inf);
} 
int dfs(int x,int flow){
	if(x==t)return flow;
	int res=flow,k;
	vis[x]=1;
	for(int i=head[x];i&&res;i=e[i].next){
		int y=e[i].to,z=e[i].val;
		if(!e[i].cap||dis[y]!=dis[x]+z||vis[y])continue;
		k=dfs(y,min(e[i].cap,res));
		if(!k)dis[y]=0;
		e[i].cap-=k;
		e[i^1].cap+=k;
		ans+=z*k;
		res-=k;
	}
	vis[x]=0;
	return flow-res;
}
int dinic(){
	int flow=0,res=0;
	while(SPFA()){
		while(flow=dfs(s,inf)){
			res+=flow;
		}
	}
	return res;
}
signed main(){
	cin>>n>>a>>b>>f>>fa>>fb;
	t=n*2+1;
	for(int i=1;i<=n;i++){
		cin>>c[i];
	}
	for(int i=1;i<=n;i++){
		addedge(s,i,c[i],0);
		addedge(i+n,t,c[i],0); 
		addedge(s,i+n,inf,f);
		if(i+a+1<=n)
		addedge(i,i+n+a+1,inf,fa);
		if(i+b+1<=n)
		addedge(i,i+n+b+1,inf,fb);
		if(i<n){
			addedge(i,i+1,inf,0);
		}
		
	}
	int maxflow=dinic();
	cout<<ans<<endl;
}
```
