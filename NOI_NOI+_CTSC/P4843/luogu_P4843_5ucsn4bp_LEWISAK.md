给一个我认为比较显然的做法（

[广告](https://www.cnblogs.com/lewisak)

##### 题目大意

给定一张DAG，定义一次操作为从任意点出发，不断前进直到到达出度为 $0$ 的点，标记沿途经过的边，求标记所有边的最小操作次数。

##### 题解

注意到所有边都要至少经过一次，考虑上下界网络流。

对于所有点 $i$ 连 $s\to i$ 费用为 $1$（飞机的降落），流量无限制，$i\to t$ 费用为 $0$，流量无限制（停止滑雪），对于原图的边 $u\to v$ 连 $u\to v$ 下界为 $1$（雪道至少被经过一次），费用为 $0$，上界无限制。

跑有源汇上下界最小费用可行流即可。

##### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace kong{bool st;}
namespace zhu{
int tot=1,head[1001000],n,m,s,t,ys,yt,liu[1001000],all,nb,answ,ansc,vis[1001000],dis[1001000],h[1001000],ans=0;
queue<int> q;
struct node{
	int v,id;
	bool operator<(const node& a)const{
		return v>a.v;
	}
};
priority_queue<node> qq;
struct{
	int nxt,to,w,c;
}e[2002000],fr[2002000];
void add(int u,int v,int w,int c){
	e[++tot]={head[u],v,w,c};
	head[u]=tot;
	e[++tot]={head[v],u,0,-c};
	head[v]=tot;
	return;
}
void spfa(){
	while(!q.empty()) q.pop();
	memset(vis,0,sizeof vis);
	memset(h,0x3f,sizeof h);
	h[s]=0;vis[s]=1;
	q.push(s);
	while(!q.empty()){
		int x=q.front();
		q.pop();
		vis[x]=0;
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to,c=e[i].c;
			if(e[i].w&&h[v]>h[x]+c){
				h[v]=h[x]+c;
				if(vis[v]) continue;
				vis[v]=1;
				q.push(v);
			}
		}
	}
}
bool dij(){
	while(!qq.empty()) qq.pop();
	for(int i=1;i<=n+4;i++) vis[i]=0,dis[i]=1e18;
	dis[s]=0;
	qq.push({0,s});
	while(!qq.empty()){
		int x=qq.top().id;
		qq.pop();
		if(vis[x]) continue;
		vis[x]=1;
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to,w=e[i].c+h[x]-h[v];
			if(e[i].w&&dis[v]>dis[x]+w){
				dis[v]=dis[x]+w;
				fr[v].nxt=i;
				fr[v].to=x;
				if(!vis[v]) qq.push({dis[v],v});
			}
		}
	}
	return dis[t]!=1e18;
}
void PD(){
	answ=ansc=0;
	spfa();
	while(dij()){
		int minn=1e18;
		for(int i=1;i<=n+4;i++){
			h[i]+=dis[i];
		}
		for(int i=t;i!=s;i=fr[i].to){
			minn=min(minn,e[fr[i].nxt].w);
		}
		for(int i=t;i!=s;i=fr[i].to){
			e[fr[i].nxt].w-=minn;
			e[fr[i].nxt^1].w+=minn;
		}
		answ+=minn;
		ansc+=minn*h[t];
	}
}
string main(){
	cin>>n;
	ys=n+1,yt=ys+1,s=yt+1,t=s+1;
	for(int i=1;i<=n;i++){
		int t;
		cin>>t;
		while(t--){
			int x;
			cin>>x;
			liu[i]--;liu[x]++;
			add(i,x,1e18,0);
		}
		add(i,yt,1e18,0);
		add(ys,i,1e18,1);
	}
	add(yt,ys,1e18,0);
	for(int i=1;i<=yt;i++){
		if(liu[i]>0){
			add(s,i,liu[i],0);
			all+=liu[i];
		}
		else if(liu[i]<0){
			add(i,t,-liu[i],0);
		}
	}
	PD();
	cout<<ansc<<'\n';
	return "呜呜呜呜最小费用怎么你了";
}
}
namespace kong{bool ed;double MB(){return (&st-&ed)/1048576.0;}}
signed main(){
	cerr<<zhu::main()<<' '<<kong::MB();
	return 0;
}
```
