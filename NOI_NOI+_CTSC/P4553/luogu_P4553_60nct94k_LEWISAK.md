[广告](https://www.cnblogs.com/lewisak)

##### 题目大意

每个国家只能向编号大于自己的飞，给定从 $i$ 到 $j$ 的费用（如果有航线的话）$d_{i,j}$，现在有 $m$ 个人从任意位置出发，求让第 $i$ 个国家恰好被经过 $V_i$ 次的最小费用。

##### 题解

首先把国家 $u$ 拆点拆成入点 $u$ 和出点 $u'$。

连 $s\to u,u'\to t,t\to t'$ 费用 $0$，上界 $m$，这里的最后一条边是为了防止有超过 $m$ 个人加入了这次旅行，其实前两条的上界都可以设成 $inf$ 的。

对于航线 $u\to v$，连 $u'\to v$ 费用为航线费用，最后连 $u\to u'$ 上下界都是 $V_u$，费用为 $0$ 即可。

##### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace kong{bool st;}
namespace zhu{
int tot=1,head[1001000],n,m,s,t,ys,yt,liu[1001000],all,nb,answ,ansc,vis[1001000],dis[1001000],h[1001000],js;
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
void add(int u,int v,int l,int r,int c){
	add(u,v,r-l,c);
	liu[u]-=l,liu[v]+=l;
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
	for(int i=1;i<=2*n+5;i++) vis[i]=0,dis[i]=1e18;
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
		for(int i=1;i<=2*n+5;i++){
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
	cin>>n>>m;
	ys=2*n+1,yt=ys+1,js=yt+1,s=js+1,t=s+1;
	add(yt,js,m,m,0);
	for(int i=1;i<=n;i++){
		int v;
		cin>>v;
		add(i,i+n,v,v,0);
		add(js,i,0,m,0);
		add(i+n,yt,0,m,0);
	}
	for(int i=1;i<n;i++){
		for(int j=i+1;j<=n;j++){
			int x;
			cin>>x;
			if(x!=-1){
				add(i+n,j,0,m,x);
			}
		}
	}
	for(int i=1;i<=js;i++){
		if(liu[i]>0){
			add(s,i,liu[i],0);
			all+=liu[i];
		}
		else if(liu[i]<0){
			add(i,t,-liu[i],0);
		}
	}
	PD();
	int flow=ansc;
	e[nb].w=e[nb^1].w=0;
	t=yt,s=ys;
	PD();
	return "12321";
}
}
namespace kong{bool ed;double MB(){return (&st-&ed)/1048576.0;}}
signed main(){
	cerr<<zhu::main()<<' '<<kong::MB();
	return 0;
}
```
